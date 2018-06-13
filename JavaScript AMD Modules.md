Demonstrates how to include JavaScript AMD modules in a Publishing Template.

# Use case
Let's assume that you want to contribute in the output a JavaScript module that uses the Asynchronous Module Definition (AMD) format.
Unlike the traditional JavaScript resources that are loaded using `<script>` tags, these modules are loaded using the RequireJS library.
The standard procedure to contribute your JavaScript library to the output would be to include the `<script>` element referencing your file in an HTML fragment file as descibed in the 
[User Manual](https://www.oxygenxml.com/doc/versions/20.0/ug-webhelp-responsive/topics/wh-add-custom-html.html "User Manual"). 

The main page template declares a component for the footer section that looks like this:
```html
<html>
  <script type="text/javascript" src="${oxygen-webhelp-output-dir}/js/template-main.js"/>
</html>
```

# Problem

Although following the above procedure would result in having your JS file included in the final output HTML files, loading the JS code in the browser will throw an error. Since your JS module is using the 
[AMD API](https://github.com/amdjs/amdjs-api/blob/master/AMD.md "AMD API") it cannot be loaded using a `<script>` element.
For example, because many jQuery plugins are using the AMD format it will be difficult for you to use those libraries in your custom WebHelp output.

Such a module should be loaded in one of the following ways:
* **as a top-level script**, using the `data-main` attribute of the `<script>` element used to load the RequireJS library. Since WebHelp already loads its internal JS modules using RequireJS, a top level script is already specifed and you cannot specify another top level script in the same page. In conclusion this aproach can not be used to load your custom JS module, leaving you with with only the following option.
```html
<script data-main="js/template-main.js" src="js/require.js"></script>
```
 * **as a dependency module**, using a "require" call from the top level (main) script or from one of its dependency modules. This means that you would to alter one of the WebHelp core JS libraries and inject a `require()` call to load your custom module:
```javascript
require(['js/template-main.js']);
```
:notebook: **Note**: Altering the WebHelp core libraries is not recommended because when you will upgrade the WebHelp library to a newer version those modifications will be lost.

# Solution

WebHelp comes with a feature that lets you specify an AMD JavaScript module in the Publishing Template descriptor. This module is automatically copied in the output directory and it is automatically loaded in the output HTML pages using a `require()` call. There is no need for you to alter the WebHelp's core JS libraries.
This module may contain all your custom functionality or can be used to load other AMD JavaScript modules that are bundled in your custom Publishing Template. You can also load remote JavaScript modules taht are not stored in your template. 

:notebook: **Note**: To enable JS module loading you should set the `webhelp.enable.template.js.module.loading` parameter to `yes` (the default value is `no`) in the Publsihing Template descriptor file or in the transformation scenario.

# Examples

## Single module example
:notebook: **Note**: This example is not included in the current template.
The template contains a single JavaScript module that is used to change font color of the publication title in each output page.
 * The JavaScript module, named `template-main.js`, would look like this:
```javascript
define(["jquery"], function ($) {
	$(document).ready(function () {
		// Make the title red
		$('.wh_publication_title a').attr('style', 'color:red');
	});
});
```  
 * The module should be referenced in the Publishing Template descriptor file specifying its path relative to the base directory of the template:

```xml
<publishing-template>
    ..................
    <webhelp>
        <resources>
            ..........................
            <js-amd-module file="js/template-main.js"/>
			.......................
        </resources>
    </webhelp>
</publishing-template>
```

## Multi-module example
This example describes the case when your main JavaScript module loads additional modules that are bundled in your current template or stored in a remote location on the internet.
Let's assume that you have three modules, one that changes the font color of your publication title, one that changes the font style of your publication title and a third one that is used to load a third-party library stored on a CDN.
The layout of the publishing template directory is as follows:
```	
[template-dir]
    [js]
        template-main.js
        italic.js
        red.js
        tables.js
```		

* `template-main.js`
```javascript
define(['require'], function (require) {
    require(['./red', './italic', './tables']);
});
```
:notebook: **Note**: The main module can reference other modules bundled in the publishing template package as follows:
		 * relative to template directory - prefix their paths with the ID of the template direcory: `template-base-dir` (`template-base-dir/js/italic`)
		 * relative to the name of the current JS module - use `./` to prefix the paths of the referenced modules
:notebook: **Note**: The `.js` extension should be ommitted because the RequireJS library will add it automatically.

* `italic.js`
```javascript
define(["jquery"], function ($) {
    $(document).ready(function () {
        // Make the title italic
        $('.wh_publication_title a').wrapInner('<i></i>');
    });
});
```

* `red.js`
```javascript
define(["jquery"], function ($) {
    $(document).ready(function () {
        // Make the title red
        $('.wh_publication_title a').attr('style', 'color:red');
    });
});
```

* `tables.js`
```javascript
define(["jquery", "https://cdn.datatables.net/1.10.16/js/jquery.dataTables.min.js"], function ($) {
    $(document).ready(function () {
        $('.table').DataTable();
    });
});
```

:notebook: **Note**: 
The main JS module is copied automatically to the output directory, but the submodules are not. In order to instruct the publishing template engine to copy those modules to the output directory you shoud include in the Publishing Template descriptor file a `<fileset>` section as follows:

```xml
<publishing-template>
    .................................
    <webhelp>
        ...............................
        <resources>
            ...............................
            <js-amd-module file="js/template-main.js"/>
            <fileset>
                <include name="js/*.js"/>
            </fileset>
        </resources>
    </webhelp>
</publishing-template>
```

# Template Resources
- **dita/flowers/** - Contains the DITA map sample that can be published using this template
- **templates/generation-time/** - The _JS Modules_ Publishing Template package (read more about the [package contents](https://www.oxygenxml.com/doc/ug-editor/topics/whr_publishing_template_contents.html))
  - **js/** - Contains the JavaScript module files. 
  - **js-modules.css** - The base CSS that defines the styles of the WebHelp output
  - **js-modules.png** - Preview image.
  - **js-modules.opt** - The Publishing Template descriptor file

# How to use this template
1. Open the `dita/flowers/flowers.ditamap` DITA map in the *DITA Maps Manager* view
1. Open the *Configure Transformation Scenario(s)* dialog
1. Duplicate the *DITA Map WebHelp Responsive* built-in transformation scenario
1. Select the *JS Modules* template 
1. Click *OK* to save the scenario
1. Apply the transformation scenario to publish the DITA map to WebHelp Responsive format.