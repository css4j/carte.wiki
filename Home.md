# Carte wiki

Carte is a small, simple Report-Template Engine based primarily on SVG charts, but can use other charts as well.

It is not a stand-alone application, but helps you to easily produce a reporting app in Java. Carte is like a glue that can combine almost any reporting solution, existing or new, but requires customization (see the JMH reporter as an example later).

It provides unique reports and that's why I use it, but it is not ready for widespread usage.

In Carte, you write a custom XML file which defines how to produce and store the charts. **At this moment, the report engine is somewhat limited (bar charts only) because new chart types are only being added as needed.** If you come up with your own charts, you are invited to contribute them.

<br/>

## Why Carte

The existing charting solutions did not give the flexibility and appearance that I was looking for, so I started the project. The initial implementation, which was deprecated more than a decade ago, was sort of an XHTML "chart-enabled template" that was annotated inside the XHTML itself by heavily using namespaces, but that was obsoleted by HTML5.

The current (very small) implementation assumes nothing about the documents being used, but provides a `DocumentStore` (which includes an `HTMLTableStore`) that are based on HTML (XHTML is no longer assumed nor required), and are generally what you want.

The SVG charts are stored inline in the `DocumentStore` document, although you can generate rasterized images with your favourite chart solution as well. It will also provide fallback images for the SVGs (generated with EchoSVG).

<br/>

## The configuration file

An XML configuration file is at the center of Carte. There are examples of such a file in the [`examples`](https://github.com/css4j/carte/tree/master/carte-jmh/examples) directory of carte-jmh, like [sac-benchmark.xml](https://github.com/css4j/carte/blob/master/carte-jmh/examples/sac-benchmark.xml).

The document root is a `<reportdef>` element in the `http://carte.sourceforge.io/report` namespace, with its `id` attribute being the ID of the report. The `<name>` child element gives the report name, and then there are other important elements.

<br/>

### The `reportset`

The `<reportset>` element tells which reports you are going to produce.

For example:

```xml
<reportset basedir="templates">
    <report>
        <renderer>io.sf.carte.chart.SVGBarChartRenderer</renderer>
        <template>barchart.svg</template>
        <store-id>fileStore</store-id>
        <store-id>documentStore</store-id>
    </report>
    <report>
        <renderer>io.sf.carte.chart.external.XChartRenderer</renderer>
    </report>
</reportset>
```
tells Carte that there will be two report renderers. First, `SVGBarChartRenderer` renderer will be used together with the `fileStore` and `documentStore` stores. Then, `XChartRenderer` will be used.

Now let's talk about the stores.

<br/>

### `storage` and `store`

The `<storage>` element has one or more `<store>` child elements that define how the charts will be used.

You generally use `DocumentStore` (which internally uses `HTMLTableStore` if the document contains `<table>` elements with the `carteitem` class) and `FileStore`.

<br/>

### `DocumentStore`

The `DocumentStore` is just an HTML file where certain elements have the `carteitem` class.

In the XML configuration, the document specified by the `<pathname>` element (in the next example, `doc_store.html`) is the store, and the fallback images will be in the PNG format, stored at the `my_fallback_dir` directory which will be visible over HTTP with the uri `imagefallback` as given by the `baseuri` attribute (typically, `baseuri` will coincide with the last part of the `<fallback>` element contents).

```xml
    <storage>
        <store id="documentStore" classname="io.sf.carte.report.DocumentStore">
            <pathname>${user.home}/path/to/doc_store.html</pathname>
            <fallback baseuri="imagefallback" format="png">
               ${user.home}/path/to/my_fallback_dir
            </fallback>
        </store>
    </storage>
```

It also uses a `HTMLTableStore` to look for HTML tables in the document.

<br/>

### `HTMLTableStore`

Stores data into an HTML table. 

In the XML configuration file, you can use an optional `<css-classes>` element where you tell which class attribute the numbers and units will have (by default, `number` for numbers and no class for units).

```xml
 <css-classes>
     <number>numberclass</number>
     <unit>unitclass</unit>
 </css-classes>
```

Then, it will retrieve all the HTML tables with a `carteitem` class and fill in the report data accordingly. 

<br/>

### `FileStore`

Stores charts in a directory. 

In the following example, the store will be the `$TMP/chart_dir` directory:
```xml
    <storage>
        <store id="fileStore" classname="io.sf.carte.report.FileStore">
            <directory>${java.io.tmpdir}/chart_dir</directory>
        </store>
    </storage>
```

<br/>

## The JMH Reporter

The [JMH reporting application](JMH) is a good example of how to write an application that uses Carte.