Руководство пользователя
========================

Руководство пользователя KefirBB, версия 1.2, русский язык.

Введение
--------

KefirBB &mdash; это Java-библиотека для преобразования текста между различными форматами. Изначально KefirBB разрабатывалась для преобразования BB-кодов в HTML. Однако гибкие возможности конфигурирования позволили использовать её и для других преобразований. Например, для преобразования XML в HTML или для фильтрации HTML-тэгов.

Новое в версии 1.2
------------------

* Полная поддержка Textile от [TxStyle](https://txstyle.org).
* Частичная поддержка Markdown от [Markdown](https://daringfireball.net/projects/markdown/syntax).
* Тэги для URL-адресов и Email: `<url/>`, `<email/>` &mdash; соответственно.
* Условный тэг для шаблонов.

Новое в версии 1.1
------------------

* Добавлены тэги паттерна начала строки, конца строки и пустой строки: `<bol/>`, `<eol/>`, `<blankline/>` &mdash; соответственно.
* В паттерне можно указывать тэги-призраки (ghost). Если парсер увстречает такой тэг, позиция курсора не меняется.
* Добавлены действия для переменных.
* Можно указывать несколько паттернов в одном коде.

Новое в версии 1.0
------------------

* Изменены названия пакетов на `org.kefirsf.bb`.
* Добавлена возможность не учитывать регистр при создании кодов.
* Значительно увеличена производительность.
* Добалено ограничение на максимальную вложенность кодов для предотвращения `java.lang.StackOverflowError`
* Конфигурация для фильтрации HTML.

Начало работы
-------------

Для начала, Вам нужно подключить библиотеку **kefirbb** к вашему проекту. Для Maven-проектов достаточно прописать зависимость.

```xml
<dependency>
    <groupId>org.kefirsf</groupId>
    <artifactId>kefirbb</artifactId>
    <version>1.2</version>
</dependency>
```
Для остальных проектов достаточно скачать [kefirbb-1.2.jar](https://bintray.com/kefirsf/libs/org.kefirsf%3Akefirbb/1.2/view) и проследить, чтобы он был добавлен в `classpath` приложения.

Преобразованием текста занимаются объекты, реализующие интерфейс `org.kefirsf.bb.TextProcessor`.

```java
public interface TextProcessor {
    public CharSequence process(CharSequence source);
    public String process(String source);
    public StringBuilder process(StringBuilder source);
    public StringBuffer process(StringBuffer source);
}
```

Как видно, интерфейс содержит несколько простых методов, которые получают на вход текст в объектах различных типов, преобразовывают его, а затем возращают преобразованный текст в объекте того же типа.

Чтобы получить стандартный `TextProcessor` для преобразования BB-кодов в HTML, нужно воспользоваться фабрикой `org.kefirsf.bb.BBProcessorFactory`.

```java
TextProcessor processor = BBProcessorFactory.getInstance().create();
```
Теперь мы можем использовать его для преобразования нашего текста.

```java
assert "<b>text</b>".equals(processor.process("[b]text[/b]"));
```

Объект `processor` является потокобезопасным. Это означает, что его можно использовать в нескольких потоках одновременно.

Дополнительные возможности
--------------------------

Библиотека KefirBB имеет очень гибкую конфигурацию, которая позволяет использовать её не только для преобразования BB-кодов в HTML, но и для других преобразований текста. Например, для фильтрации HTML, введенного пользователем или для исключения специальных символов. Пользовтель, так же, может создать свою конфигурацию, практически для любого преобразования текста.

### Фильтрация HTML ###

В составе библиотеки KefirBB содержится конфигурация для фильтрации HTML. Фильтрацию HTML необходимо применять над текстами, введенными пользователем, для предотвращения XSS-атак, а так же во избежание проблем с версткой.

```java
TextProcessor processor = BBProcessorFactory.getInstance()
    .createFromResource(ConfigurationFactory.SAFE_HTML_CONFIGURATION_FILE);
assert "<b>text</b>".equals(processor.process("<b onclick=\"alert('Attack!');\">text</b>"));
```

### Textile ###

KefirBB полностью поддерживает язык разметки Textile. Описание конфигурации можно найти по адресу [TxStyle](https://txstyle.org).

```java
TextProcessor processor = BBProcessorFactory.getInstance()
    .createFromResource(ConfigurationFactory.TEXTILE_CONFIGURATION_FILE);
assert "<p><b>text</b></p>".equals(processor.process("**text**"));
```

### Markdown ###

В версию 1.2 включена частичная поддержка языка разметки Markdown. Описание синтаксиса можно найти на странице [Markdown Syntax](https://daringfireball.net/projects/markdown/syntax). Текущая реализация не поддерживает в полной мере списки и цитирование.

```java
TextProcessor processor = BBProcessorFactory.getInstance()
    .createFromResource(ConfigurationFactory.MARKDOWN_CONFIGURATION_FILE);
assert "&lt;p&gt;&lt;strong&gt;text&lt;/strong&gt;&lt;/p&gt;".equals(processor.process("**text**"));
```

### Исключение специальных последовательностей ###

Часто встает задача исключения специальных последовательностей символов из текста и замены их другими последовательностями. Для этой цели, библиотека KefirBB содержит специальный класс `org.kefirsf.bb.EscapeProcessor`. Класс содержит конструктор, на вход которому подается массив последовательностей для исключения и замены.

```java
TextProcessor processor = new EscapeProcessor(
    new String[][]{
        {"a", "4"},
        {"e", "3"},
        {"l", "1"},
        {"o", "0"}
    }
);
assert "4bcd3fghijk1mn0pqrstuvwxyz".equals(processor.process("abcdefghijklmnopqrstuvwxyz"));
```

### Исключение специальных символов XML ###

Исключение специальных символов XML может понадобиться для вставки произвольного текста в XML или HTML документ. Эта задача появлется достаточно регулярно, поэтому библиотека KefirBB содержит специальную фабрику, которая строит объект <code>org.kefirsf.bb.EscapeProcessor</code>, сконфигурированный для исключения специальных символов XML.

```java
TextProcessor processor = EscapeXmlProcessorFactory.getInstance().create();
assert "&lt;escape tag&gt;".equals(processor.process("<escape tag>"));
```

### Конфигурация пользователя ###

Программист может создать свою собственную конфигурацию процессора для своих специфических нужд. Конфигурация может быть задана декларативно в XML файле или программно. Существует несколько способов использовать свою конфигурацию.

Первый способ &mdash; это назвать файл конфигурации `kefirbb.xml` и поместить его в корень в `classpath`. После чего, воспользоваться стандартной фабрикой.

```java
TextProcessor processor = BBProcessorFactory.getInstance().create();
```
Фабрика сначала ищет конфигурацию по пути `classpath*:kefirbb.xml` и только если не находит, получает стандартную конфигурацию по пути `classpath*:org/kefirsf/bb/default.xml`. Отдельные параметры конфигурации могут быть вынесены в файлы `kefirbb.properties` и `kefirbb.properties.xml`, имеющие стандартный синтаксис `java.util.Properties`.

Однако, первый способ не может удовлетворить все потребности. Иногда требуется использовать несколько конфигураций или нет возможности разместить файл конфигурации в корне `classpath`. В этом случае можно использовать загрузку конфигурации из ресурсов.

```java
TextProcessor processor = BBProcessorFactory.getInstance().createFromResource("my/package/config.xml");
```

Можно получить конфигурацию из файла одним из двух способов.

```java
TextProcessor processor = BBProcessorFactory.getInstance().create("config.xml");
```
или
```java
TextProcessor processor = BBProcessorFactory.getInstance().create(new File("config.xml"));
```

Можно использовать конфигурацию, созданную программно.

```java
Configuration configuration  = new Configuration();
...
TextProcessor processor = BBProcessorFactory.getInstance().create(configuration);
```

Программную конфигурацию можно получить из XML-конфигурации при помощи фабрики `org.kefirsf.bb.ConfigurationFactory`.

Конфигурация
------------
### Декларативная конфигурация

Файл конфигурации &mdash; это XML-файл описывающий преобразование текста. Постоянный адрес схемы в Интернет (http://kefirsf.org/kefirbb/schema/kefirbb-1.2.xsd). В качестве корневого должен быть использован тэг `configuration` без атрибутов.

Пример простой конфигурации для процессора, фильтрующего спецсимволы XML:

```xml
<?xml version="1.0" encoding="utf-8"?>
<configuration xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
               xmlns="http://kefirsf.org/kefirbb/schema"
               xsi:schemaLocation="http://kefirsf.org/kefirbb/schema http://kefirsf.org/kefirbb/schema/kefirbb-1.2.xsd">
    <code>
        <pattern>&amp;</pattern>
        <template>&amp;amp;</template>
    </code>
    <code>
        <pattern>&apos;</pattern>
        <template>&amp;apos;</template>
    </code>
    <code>
        <pattern>&lt;</pattern>
        <template>&amp;lt;</template>
    </code>
    <code>
        <pattern>&gt;</pattern>
        <template>&amp;gt;</template>
    </code>
    <code>
        <pattern>&quot;</pattern>
        <template>&amp;quot;</template>
    </code>
</configuration>
```

#### Коды

Код &mdash; это основная единица преобразования текста. Именно код определяет какой фрагмент текста должен быть преобразован и как он должен быть преобразован.

Код определяется при помощи тэга <code>code</code>. Внутри которого обязательны 2 тэга:
* `pattern` &mdash; образец по которому находится фрагмент текста, который должен быть обработан, начиная с версии 1.1, паттернов может быть несколько в одном коде;
* `template` &mdash; шаблон для генерации нового текста.

Так же у тэга `code` определены 2 аттрибута:

* `name` &mdash; название кода;
* `priority` &mdash; приоритет кода (чем больше тем выше приоритет, по умолчанию "0").

Пример тэга `code`:
```xml
<code name="bold">
    <pattern ignoreCase="true">[b]<var inherit="true"/>[/b]</pattern>
    <template>&lt;b&gt;<var/>&lt;/b&gt;</template>
</code>
```
Тэг `code` может быть определен непосредственно внутри тэга `configuration` или внутри тэга `scope`.

##### Паттерны
Тэг `pattern` может содержать текст и тэги: `var`, `constant`, `junk`, `bol`, `eol`, `blankline`, `url`, `email`. Во время обработки, процессор ищет фрагменты текста соответствующие тексту и константам в тэге <code>pattern</code> кода. Для тэга `pattern` можно так же указать атрибут `ignoreCase`, типа `boolean`. Если значение атрибута `ignoreCase` равно `true`, сравнение текста с образцом не будет зависеть от регистра.

Тэг `var` введен для определения переменных значений и имеет следующие атрибуты:
* `name` &mdash; название переменной, по умолчанию `variable`;
* `parse` &mdash; флаг указывающий на то, требуется ли обработка текста переменной, по умолчанию `true`;
* `regex` &mdash; регулярное выражение, которому должна удовлетворять переменная, используется только если `parse=false`;
* `scope` &mdash; определяет область видимости, которая будет использована для обработки текста переменной, используется только если `parse=true`, по умолчанию `ROOT`;
* `inherit` &mdash; определяет что нужно унаследовать область видимости от внешнего кода, по умолчанию `false`;
* `transparent` &mdash; определяет что переменная должна быть видна внешнему коду, по умолчанию `false`, введен для обработки атрибутов;
* `action` &mdash; действие, которую нужно проделать с переменной:
    + `rewrite` &mdash; переписывает значение переменной, поведение по умолчанию;
    + `append` &mdash; добавляет к уже имеющемуся значению переменной новое значение;
    + `check` &mdash; проверяет что текущее значение переменной совпадает с тем что в тексте.
* `ghost` &mdash; указывает на то что позицию курсора менять не нужно.

Тэг `constant` используется для обозначения константных значений в тэге `pattern`. Имеет следующие атрибуты:
* `value` &mdash; значение константы;
* `ignoreCase` &mdash; указывает на необходимость игнорировать регистр символов;
* `ghost` &mdash; указывает на то что позицию курсора менять не нужно.

Тэг `junk` игнорирует все символы в исходном тексте до терминатора.

Тэг `bol` служит индикатором начала строки. Многие языки разметки, опираются на начало строки, поэтому он и был введен. Следует учесть, что при обработке тэга `bol` текущая позиция не изменяется и курсор по прежнему будет находиться на начале строки, поэтому нельзя после тэга `bol` ставить тэг `var` с областью видимости, включающей этот же код. Это приведет к появлению бесконечного цикла.

Тэг `eol` &mdash; конец строки. Обрабатывает символы конца строки, независимо от системы, в которой они были поставлены. Имеет следующие аттрибуты:

* `ghost` &mdash; указывает на то что позицию курсора менять не нужно.

Тэг `blankline` &mdash; пустая строка. Имеет следующие аттрибуты:

* `ghost` &mdash; указывает на то что позицию курсора менять не нужно.

Тэг `url` испольуется для обозначения URL-адресов. Имеет следующие аттрибуты:
* `name` &mdash; название переменной, в которую будет помещен URL-адрес, по умолчанию `url`;</li>
* `local` &mdash; позволяет использовать локальные адреса;
* `schemaless` &mdash; позволяет использовать адреса без указания схемы, в этом случае все адреса будут HTTP;
* `ghost` &mdash; указывает на то что позицию курсора менять не нужно.

Тэг `email` &mdash; парсит email-адреса. Имеет следующие аттрибуты:
* `name` &mdash; название переменной, в которую будет помещен email-адрес, по умолчанию `email`;
* `ghost` &mdash; указывает на то что позицию курсора менять не нужно.

##### Шаблоны

Тэг `template` может содержать текст и тэги `var` и `if`.

Тэг `var` используется для подстановки в результирующий текст значений переменных. Имеет следующие аттрибуты:
* `name` &mdash; название переменной, значение которой нужно подставить в текст;
* `function` &mdash; позволяет модифицировать значение переменной перед подстановкой. В настоящее время доступны следующие функции:
    + `value` &mdash; значение переменной, поведение по умолчанию;
    + `length` &mdash; длина текста переменной.

Условный тэг `if` содержит аттрибут `name` и проверяет, была ли ранее проинициализирована переменная с данным именем. Если переменная с данным именем действительно была проинициализирована в данном коде, то в результирующий текст попадет содержимое тэга `if`. В противном случае &mdash; нет. Тэг `if`, так же как и тэг `template` может содержать текст, тэги `var` и `if`.

#### Область видимости

Область видимости определяет какие коды могут быть использованы для обработки фрагмента текста. По умолчанию, используется область видимости с именем `ROOT`. Даже если она не определена в конфигурации то она все равно будет создана и в нее будут включены все коды определенные в тэге `configuration` но не в тэгах `scope`. Это удобно &mdash; для простых конфигурация с небольшим количеством кодов, разработчик может вовсе не заботиться об областях видимости.

Область видимости определяется при помощи тэга `scope`, который может находиться внутри тэга `configuration`. Для тэга `scope` определны следующие атрибуты:
* `name` &mdash; название области видимости;
* `parent` &mdash; область видимости из которой будут унаследованы все коды;
* `ignoreText` &mdash; означает что при обработке текста в этой области видимости нужно игнорировать весь текст, который не относится ни к одному из допустимых внутри этой области видимости кодов;
* `strong` &mdash; указывает на то что в тексте могут содержаться только тэги из данной области видимости;
* `min` &mdash; указывает минимальное количество тэгов из данной области видимости, которые должны содержаться в тексте, по умолчанию `-1` &mdash; не определено;
* `max` &mdash; указывает максимальное количество тэгов из данной области видимости, которые могут содержаться в тексте, по умолчанию `-1` &mdash; не определено.

Внутри тэга `scope` допустимы тэги:
* `code` &mdash; для определения кода (см. выше);
* `coderef` &mdash; для ссылки на код, определенный вне тэга `scope`. У тэга `coderef` определен один атрибут `name`, который должен совпадать с именем кода.

#### Параметры

Параметры &mdash; это заранее определенные переменные, которые могут быть использованы при генерации текста в кодах, префиксе и суффиксе. Параметры определяются внутри тэга `params` при помощи тэгов `param`, у которых есть 2 атрибута:
* `name` &mdash; название переменной;
* `value` &mdash; значение.

Например:
```xml
<params>
    <param name="music" value="Punk"/>
</params>
```

Так же параметры могут быть заданы в отдельном файле `kefirbb.properties` или `kefirbb.properties.xml` в `classpath`. Форматы файлов определены в классе `java.util.Properties`.

#### Префикс и суффикс

Префикс и суффикс добавляются в начале и конце обрабатываемого текста соответственно. Определяются при помощи тэгов `prefix` и `suffix`, аналогично тэгу `template`.

```xml
<prefix>&lt;!-- bbcodes begin --&gt;</prefix>
<suffix>&lt;!-- bbcodes end --&gt;</suffix>
```

### Программная конфигурация

Программная кофигурация задается классом `org.kefirsf.bb.conf.Configuration`. Пример:

```java
// Create configuration
Configuration cfg = new Configuration();

// Set the prefix and suffix
cfg.setPrefix(new Template(Arrays.asList(new Constant("["))));
cfg.setSuffix(new Template(Arrays.asList(new Constant("]"))));

// Configure default scope
Scope scope = new Scope(Scope.ROOT);

// Create code and add it to scope
Code code = new Code();
code.setPattern(new Pattern(Arrays.asList(new Constant("val"))));
code.setTemplate(new Template(Arrays.asList(new NamedValue("value"))));

Set<Code> codes = new HashSet<Code>();
codes.add(code);
scope.setCodes(codes);

// Set scope to configuration
cfg.setRootScope(scope);

// Set the parameter
Map<String, Object> params = new HashMap<String, Object>();
params.putAll(cfg.getParams());
params.put("value", "KefirBB");
cfg.setParams(params);

// Test the configuration
TextProcessor processor = BBProcessorFactory.getInstance().create(cfg);
assert "[KefirBB]".equals(processor.process("val"));
```
