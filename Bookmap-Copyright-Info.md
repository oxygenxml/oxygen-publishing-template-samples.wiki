### Template containing XSLT extensions that can transfer meta information specified in the DITA map to the WebHelp Responsive footer.

# Template Resources
- **dita/it-book/** - Contains the DITA map sample that can be published using this template
- **templates/bookmap-copyright-info/** - The _Bookmap Copyright Info_ Publishing Template package (read more about the [package contents](https://www.oxygenxml.com/doc/ug-editor/topics/whr_publishing_template_contents.html))
  - **resources/images** - Contains the background images used in this template.
  - **resources/xslt** - Contains the XSLT extension files. 
  - **oxygen.css** - The base CSS that defines the styles of the WebHelp output
  - **oxygen-tiles.png** - Preview image.
  - **bookmap-copyright.opt** - The Publishing Template descriptor file

# How to use this template
1. Open the `dita/it-book/taskbook.ditamap` DITA map in the *DITA Maps Manager* view
1. Open the *Configure Transformation Scenario(s)* dialog
1. Duplicate the *DITA Map WebHelp Responsive* built-in transformation scenario
1. Select the *Bookmap Copyright Info* template 
1. Click *OK* to save the scenario
1. Apply the transformation scenario to publish the DITA map to WebHelp Responsive format.