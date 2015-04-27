## Input and Output "Data"

As long as proper plugins are provided, CKEditor is able to accept any kind of data on input and output. By input and output, we mean the data that is loaded on editor creation and the final data produced by the editor when it is destroyed.

The following chart illustrates the data processing workflow:

[TODO: Add a chart illustrating the input and output of data and the phases that involve the Data Processor]

The API way to set the input and retrieve the output data at runtine is by calling the `editor.setData()` and `editor.getData()` methods, relatively.

### The "Data Processor"

By accepting different data formats, CKEditor needs a way to transform such input into a common format used during the editing experience. Being CKEditor a web oriented application, HTML is the format used for that.

The API that is responsible for transforming input data into HTML and from HTML back to the output data format is called "Data Processor". Those are usually plugins that specialize into a data format, like markdown or wiki-markup.

On input, the Data Processor expects a string in data format and converts it into a DOM Document. On output, it does exactly the opposite, as expected.

### HTML Produced by the Data Processor

There are no expectations for the Data Processor to filter the DOM produced by itself. It should work on the source data and do its best to produce HTML that better reflects it without caring about how the editor will use it. Still some best practices should be followed:

 * The document structure should have proper semantics:
   * Paragraphs should be inside `<p>`.
   * Headers and titles should be inside `<h[1-6]>`.
   * Lists should be clean.
   * Tables should be used for tabular data.
 * Actually, focus should be on semantics, not formatting.
 * Deprecated elements should be avoided.
 * Whenever possible, matching the default strategy used by CKEditor features should prevale. For example, the kind of element to use to represent colors in text.

In any case, the Data Processor should not be to strict when it comes to the above. It should focus on being reliable when it comes to converting from the original format to HTML. It will be then the editor job to filter and manipulate the DOM produced by the Data Processor according to its features and configurations.

### What if "Data" is "HTML"?

The most common format of "data" used for input and output in CKEditor though is HTML. In such case, the role of the "HTML Data Processor" is to simply create a DOM Document out of the HTML string received on input and "stringify" it again on output.

## Input and Output "HTML"

The one and only data format used by the editor at runtime is HTML. This touches input on load and output on destroy but also other kinds of external data injection, like clipboard pasting or drag-and-drop.

Whenever HTML is inputted, the editor receives it in the format of a DOM Document and prepares it to be used. This process involves another API, called "HTML Data Processor".

The following are features of the HTML Data Processor, in the input point of view:

 * ACF: Filters the DOM, by removing, transforming or replacing nodes, based on features implemented by plugins.
 * Do the necessary tweaks on the DOM to make it properly editable inside browsers. 
 * Apply DOM modification introduced by plugins, usually related to UX features.
 * Filter security issues that may impact the editing experience (see "Security Concerns" bellow).
 
The HTML Data Processor participates on the output as well. It generates a "clean" DOM, by removing the above tweaks and modifications, producing the expected output, still in HTML. Following that, this HTML is passed to the final Data Processor convertion.

## Security Concerns

 * There is the assumption that **the initial data loaded into the editor IS safe**.
 * There is the assumption that **the ouput of the editor MAY NOT be safe**. Any security filtering on it must be done by the application on when receiving the data on the server side.
 * There must be features to protect agains execution of scripts duing the use of the editor.
 * Any HTML string to be loaded should be processed with the [DomParser](https://developer.mozilla.org/en-US/docs/Web/API/DOMParser) class.
