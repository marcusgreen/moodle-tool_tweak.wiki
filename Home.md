# Moodle Page Tweak

## What it does
The Moodle tweak tool plugin allows administrators to create tweaks to the output. These can be applied on various parameter. For instance you can remove some non essential elements to a form based on membership of a cohort (site wide groups). Teachers can add a tweak to an instance of a plugin by adding a tag. . For example if you had a tweak called big-question-font you could add the matching tag to an instance of quiz and it would increase the size of the question font for that quiz.  You can create and edit cohort membership from yourmoodle ..../cohort/index.php

The implementation can add combinations of CSS, Javascript and HTML to the end of a Moodle page. The CSS can modify appearance (e.g. change the font size of a div based on id or name, and the javascript can change behaviour and appearance, e.g. hide or move items and show popups.

The code for this plugin is available under the GPL License from https://github.com/marcusgreen/moodle-tool_tweak

## Why it was created.

It was designed with the quiz module in mind and is strongly influenced by the work of Dominique Bauer who has over many years created javascript snippets to alter behaviour and appearance of Moodle for users, particularly of the quiz. You can see Dominiques work at https://dynamiccourseware.org/. 

The drawback to adding arbitrary javascript is that it is easy to get wrong and requires an understanding of Moodle and javascript beyond many teachers. This plugin allows non technical people to simply add one or more tags to an activity and the pre-defined script will be applied to the selected page. It includes the ability for administrators to export and import tweaks in json format, making it easy to share ideas.

## Who created it
It was created by Marcus Green, creator of the Gapfill and Wordselect question types with over 20 years of experience with Moodle. Currently employed by Moodle certified Partner Catalyst EU. I feel privileged to work for them as they are incredibly knowledgable about Moodle and focused on Free/Libre code. For consulting, hosting and more go to https://www.catalyst-eu.net. More about me here https://examulator.com/marcus/

## Who can create tweaks?
Admin access is required to add/edit/delete tweak, the editing interface can be found from Moodle root at admin/tool/tweak/db/tweak_edit.php
Knowledge of HTML/CSS/Javascript is required. However it is hoped that a body of tweaks will be created allowing non experts to add them.

To help with this, tweaks can be imported/and exported as plain text/json files by an admin with web access. Anyone with the ability to create instances of activities can apply tweaks by adding the matching tag. For example a normal (editing) teacher who wanted to create a quiz but with a large font size  p (paragraph) text could add a tag called  tweak-large-text to the instance. Assuming that tweak existed it would be applied to that quiz instance.

## Examples?

To change the text of quiz questions to be large and green this could be added to the CSS box of a tweak.

```css
.que .qtext {
  	font-size:2em;
  	color:green;
}
```
Dominique Bauer has a script for the quiz that adds a "Are you sure" box when
you click the next button.
https://dynamiccourseware.org/course/view.php?id=77&section=28

![settings](https://github.com/marcusgreen/moodle-tool_tweak/assets/732202/c1c910d7-a872-45fb-9510-e1b52d4086f7)

## Create and setup Filtering

Tweaks can be filtered on pagetype,tag,profile field and cohort membership.

profile fields must be of checkbox type. They can be added through the url yourmoodle ..../user/profile/index.php


![filter_criteria](https://github.com/marcusgreen/moodle-tool_tweak/assets/732202/9406d3ef-367d-4231-94d4-528bc92853c2)

## Add tweak content

Content can be added to a tweak through CSS, Javascript or HTML. The editing fields are enhanced with CodeMirror to enable colour syntax highlighting and popup "intellisense", to offer selectable options. This is triggered with the Control-space key combinations.

![tweak_edit](https://github.com/marcusgreen/moodle-tool_tweak/assets/732202/46b0dbe7-7542-42fa-a7f0-83f5749402a2)

If you have a preferred IDE such as VSCode it may make sense to add a link to the source in the html line e.g. pointing to a file in the root of your moodle

/var/www/html/moodle/tweak.js

Which will be pulled in according to the tweak record and then you get the advantage of a full IDE rather than the codemirror tweaks to the moodle form.

## Ideas for tweaks

Modify multiple choice questions so only a set number of items can be checked and if additional boxes are checked others become unchecked.

When creating a multiple choice question (no version), set the first item to have 100% of marks (as this is a common default)

Make a quiz much more beautiful

Modify buttons so they include an icon (like with H5p)

## Testing

When creating a new tweak be aware that tweaks are cached for the user.

## Limitations

These tweaks will NOT work with the Mobile app as it uses a different way to manage output.

Users can modify how javascript works, do not assume any degree of security within a tweak

It might be possible to make a Moodle site less secure with a tweak, consider that when creating new ones.

It cannot insert php code into a page for execution.

It has not been tested with and probably will not work with Lockdown browser

The tweaks plugin has only been tested against Moodle Core boost theme, your experience may vary with other themes, though I cannot
imagine a theme where it will not work at all.


It was created and tested under Moodle 4.2. However it should work with all recent versions of Moodle.

## Export and Import
Individual tweaks can be exported from the editing page to json format. These can then be imported into another installation of that has the plugin installed. All tweaks from an install can be exported. 
![import_export_json](https://github.com/marcusgreen/moodle-tool_tweak/assets/732202/c3fb4828-1112-4775-8cee-4607866be1ec)


## Performance
The plugin uses the 

https://docs.moodle.org/dev/Output_callbacks#before_footer 

callback which means additional processing to every page. When the first page is visited a database call to get a unique list of all tweaks available. It then checks to see if there is a tweak for that page. The list of available tweaks is stored in a user session cache.  After the first page visit each subsequent visit results in two database calls.