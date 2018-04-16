### Template containing XSLT extensions that can transfer meta information specified in the DITA map to the WebHelp Responsive footer.

# Use case
Suppose you want to customize the WebHelp Responsive main page by adding information about the legal rights associated with the book in the footer (for example, copyright dates and owner). This information is specified in the bookmap:

    <bookrights>            
      <copyrfirst>
        <year>2002</year>
      </copyrfirst>
      <copyrlast>
        <year>2017</year>
      </copyrlast>
      <bookowner>
        <organization>SyncRO Soft SRL</organization>                
      </bookowner>
    </bookrights>

The XSLT stylesheet that generates the main page is located in: `DITA-OT-DIR\plugins\com.oxygenxml.webhelp.responsive\xsl\mainFiles\createMainPage.xsl`. This XSLT stylesheet declares the `copy_template` mode that processes the main page template to expand its components. The main page template declares a component for the footer section that looks like this:

    <div class=" footer-container text-center ">
      <whc:include_html href="${webhelp.fragment.footer}"/>
    </div>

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