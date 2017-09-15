## Developer Sandbox
https://github.com/backlineint/foundation-patterns-sandbox

## Forking The Repository For Development

Create your fork, clone it into your local project directory and cd into foundation-patterns-sandbox.  Install docker if haven't already and follow the directions on the sandbox README. Start the docker container (from within the project directory) with docker-compose up -d.  

If you have any issues with composer due to your local php version, you can shell into the docker container and manually run any of the commands from configure-dev.sh that didn't work.  You should see it in browser at http://fpsandbox.dev:8080

## Adding Patterns to the Theme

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