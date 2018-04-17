### Template containing XSLT extensions that add the generation date & time to the WebHelp Responsive footer.

# Use case
A possible customization for the WebHelp Responsive pages is to add the generation time in the footer area. We will use a transformation parameter to control if this customization is active or not.

![images/generation-time.png](images/generation-time.png "Generation time added in the WebHelp footer")

In order to modify the content of the footer section, first we need to identify the XSLT template that generates this compoent.
We will use the XSLT stylesheet that generates the main page as a starting point. It is located in: `DITA-OT-DIR\plugins\com.oxygenxml.webhelp.responsive\xsl\mainFiles\createMainPage.xsl`. This XSLT stylesheet declares the `copy_template` mode that processes the main page template to expand its components. 

The main page template declares a component for the footer section that looks like this:
```html
<div class=" footer-container text-center ">
  <whc:include_html href="${webhelp.fragment.footer}"/>
</div>
```

The extension stylesheet will add a template that matches this component. It applies the default processing and adds the current time at the end.
```xslt
<xsl:template match="*:div[contains(@class, 'footer-container')]" mode="copy_template">
  <!-- Apply the default processing -->
  <xsl:next-match/>

  <!-- Add a div containing the cuurent date and time -->
  <xsl:if test="oxyf:getParameter('webhelp.footer.add.generation.time') = 'yes'">
    <div class="generation_time">
      Generation date: <xsl:value-of 
      select="format-dateTime(
                     current-dateTime(), 
                     '[h1]:[m01] [P] on [M01]/[D01]/[Y0001].')"/>
    </div>
  </xsl:if>
</xsl:template>
```
:information_source: **Note**: You can read the value of a WebHelp transformation parameter from your XSLT extension stylesheets by using the `getParameter(param.name)` function from the `http://www.oxygenxml.com/functions` namespace.

The Publishing Template descriptor file contributes the extension stylesheet on the available XSLT extension points and sets a default value for the `webhelp.footer.add.generation.time` parameter.

```xml
<publishing-template>
  <name>Generation Date &amp; Time</name>
  <!-- .... -->
  <webhelp>
    <!-- .... -->
    <xslt>
      <extension file="xslt/generation-time.xsl" id="com.oxygenxml.webhelp.xsl.createMainPage"/>
      <extension file="xslt/generation-time.xsl" id="com.oxygenxml.webhelp.xsl.dita2webhelp"/>
      <extension file="xslt/generation-time.xsl" id="com.oxygenxml.webhelp.xsl.createSearchPage"/>
      <extension file="xslt/generation-time.xsl" id="com.oxygenxml.webhelp.xsl.createIndexTermsPage"/>
    </xslt>
    <!-- .... -->
    <parameters>
      <parameter name="webhelp.footer.add.generation.time" value="yes"/>
    </parameters>        
  </webhelp>
</publishing-template>
```

# Template Resources
- **dita/it-book/** - Contains the DITA map sample that can be published using this template
- **templates/generation-time/** - The _Generation Date & Time_ Publishing Template package (read more about the [package contents](https://www.oxygenxml.com/doc/ug-editor/topics/whr_publishing_template_contents.html))
  - **resources/images** - Contains the background images used in this template.
  - **resources/xslt** - Contains the XSLT extension files. 
  - **oxygen.css** - The base CSS that defines the styles of the WebHelp output
  - **oxygen-tiles.png** - Preview image.
  - **generation-time.opt** - The Publishing Template descriptor file

# How to use this template
1. Open the `dita/it-book/taskbook.ditamap` DITA map in the *DITA Maps Manager* view
1. Open the *Configure Transformation Scenario(s)* dialog
1. Duplicate the *DITA Map WebHelp Responsive* built-in transformation scenario
1. Select the *Generation Date & Time* template 
1. Click *OK* to save the scenario
1. Apply the transformation scenario to publish the DITA map to WebHelp Responsive format.