## Developer Sandbox
https://github.com/backlineint/foundation-patterns-sandbox

## Forking The Repository For Development

Create your fork, clone it into your local project directory and cd into foundation-patterns-sandbox.  Install docker if haven't already and follow the directions on the sandbox README. Start the docker container (from within the project directory) with docker-compose up -d.  

If you have any issues with composer due to your local php version, you can shell into the docker container and manually run any of the commands from configure-dev.sh that didn't work.  You should see it in browser at http://fpsandbox.dev:8080

## Adding Patterns to the Theme

### New Building Block Directories

* Create a new directories in foundations-patterns/pattern-lab/source/_patterns and foundations-patterns/templates/patterns, named for your chosen Foundation Building Block

* On your chosen Foundation Building Block page (http://foundation.zurb.com/building-blocks/blocks/testimonial-slider.html, e.g.) copy the HTML into a twig template in your new directory within /templates.  copy the block's SASS into a scss file within the same directory.  

* In order to get the sass-compiling task-runners to recognize the new scss file, you may need to make a small change a different, pre-existing template's sass file.  you should see that pre-existing template's CSS file update, and you also see a css file generated for your new template.  at this point, you can revert your change to the pre-existing template.

* create a file named [your-template-directory].patterns.yml  Define the ui_pattern with the building block name, a label, a description, and a set of fields.  "use" will refer to the twig template in this component directory, libraries will refer to the component CSS file, or possibly to other ui_pattern declarations if this particular component is a child of another.

Look at your twig template.  Find the lines of text or image path urls that are currently FPO, but will be replaced by field data from within Drupal. Highlight and cut, replace it with a twig print variable statement: {{ variable_name }}.  In your patterns.yml, write the variable as an element in the fields array, paste the FPO content into an attribute called preview.  Label the field declaration appropriately.

### Prototype In Patternlab (http://fpsandbox.dev:8080/themes/foundation_patterns/pattern-lab/public/)

* In your new pattern-lab/source directory, create a twig file.  with a {% include %} statment, this twig points to the twig template in the drupal directory.  twigNamespace aliases can be created or edited in pattern-lab/config/config.yml.  The yml file for preview data in pattern-lab is a simplified version of what is the pattern.yml file.
## Adding Paragraphs to the Configuration Module

(Note: this section might instead belong in the [foundation patterns config wiki](https://github.com/backlineint/foundation_patterns_config))

### Configure the Building Block Pattern as a Paragraph Type in the Drupal Admin UI

* Under admin/structure/paragraphs_type add a new paragraphs type.
* The label should match the name of the Foundation Building Block you're creating - 'Marketing Site Hero Section' for example.
* Edit the machine name to add the 'fpc' namespace in order to prevent conflicts and make it easier to track down our configuration.  For example, 'marketing_site_hero_section' should be changed to 'fpc_marketing_site_hero_section'
* Click save and manage fields.
* Add the fields needed by your building block. These will vary depending on the building block / paragraph.  Similar to the paragraph, be sure to namespace the field machine name. If it is a field used with a marketing site building block (Marketing Site Hero Section, for example) namespace with 'fpcm'.  If it is a generic building block (Vertical Testimonial Block, for example) just use 'fpc'.
For example, the header field for the Marketing Site Hero Section would have the machine name field_fpcm_header.
* Under the Manage Display tab in the Layout Settings section, select the pattern that was created for this building block kit.
* Under Pattern Settings specify if the default field templates should be used, or if only content should be printed. I find that 'only content' typically works best, but your mileage may vary.
* Save the form.
* You will now be able to drag and drop the fields you created in your paragraph into the fields defined in the pattern.  This maps Drupal's data into the building block pattern we created.
* Save the form.
* You can now test the paragraph out by adding a paragraph reference field to a content type, and then adding some data.

### Exporting the Paragraph Type Configuration and Adding to the Configuration Module.

## Submitting Pull Requests