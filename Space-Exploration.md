### This is the template used for the Oxygen WebHelp Publishing Template [presentation video](https://www.youtube.com/watch?v=Q0rZy1oyyUk).

This Publishing Template customizes the WebHelp Responsive output by changing the font and color of several sections and by adding a background and a logo image.

# Template Resources
- **dita/space-exploration/** - Contains the DITA map sample that can be published using this template
- **templates/space-exploration/** - The _Space Exploration_ Publishing Template package (read more about the [package contents](https://www.oxygenxml.com/doc/ug-editor/topics/whr_publishing_template_contents.html))
  - **img** - Contains the logo image and the background image used in this template. It also contains the template's preview image.
  - **light.css** - The base CSS that defines the styles of the WebHelp output
  - **space.css** - Additional CSS styles
  - **Space Exploration Blue.opt** - The Publishing Template descriptor file

# How to use this template
1. Open the `dita/space-exploration/space-exploration.ditamap` DITA map in the *DITA Maps Manager* view
1. Open the *Configure Transformation Scenario(s)* dialog
1. Duplicate the *DITA Map WebHelp Responsive* built-in transformation scenario
1. Select the *Space Exploration Blue* template 
1. Click *OK* to save the scenario
1. Apply the transformation scenario to publish the DITA map to WebHelp Responsive format.