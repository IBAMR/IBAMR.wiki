This documentation is intended to provide information on editing the Docs page of ibamr.github.io. All ibamr.github.io files are stored in https://github.com/IBAMR/ibamr.github.io.
## Contents

 - [Updating Doxygen documentation](#updating-doxygen-documentation)
 - [Adding a new page of documentation](#adding-a-new-page-of-documentation)
 - [Editing existing documentation](#editing-existing-documentation)


## Updating Doxygen Documentation

Currently all Doxygen generated documentation is stored in the **gh-pages** branch of the main ibamr repository. To view this documentation externally, click [here](http://ibamr.github.io/IBAMR/ibamr/html/). It is displayed on ibamr.github.io using an html iframe that is linked to that url. To update this documentation, simply run the doxygen program again and update the **gh-pages** branch of the main IBAMR repository. The iframe on ibamr.github.io will automatically be updated.

## Adding a New Page of Documentation
To add a new page of documentation, you must create an html file in the **_includes** folder in the ibamr.github.io repository. This is difficult to do directly, because we want to maintain the stylistic elements the Jekyll theme provides. Instead, first create a markdown file in the ibamr.github.io repository. At the beginning of the file add 

    ---
    title: myTitle 
    layout: myLayout.html
    permalink: /myLink
    ---
For example, the markdown document for the building page begins with

    ---
    title: Building
    layout: building.html
    permalink: /building
    ---
    *Documentation*
 Now add your documentation in the markdown document below these lines.
 Jekyll will use this to create an html page styled by the layout you have chosen. Next we want to create the layout in the **_layouts** folder of the ibamr.github.io repository. Create a copy of default.html in this folder, and name it the same name as the layout you added in the markdown file. Now if you navigate to this page using the permalink shown, i.e. go to ibamr.github.io/myLink  the markdown should have been converted to html and styled according to the chosen Jekyll theme. 
 Now we can take this converted html and add it to the **_includes** folder of the ibamr.github.io. Create an html file in this folder (myDocs.html), and copy the converted html visible in the browser onto this file. This will be the actual file displayed on the docs page of ibamr.github.io. Now that the html file has been created, the docs.html file needs to be edited so that the new page can be displayed on the Docs page of ibamr.github.io. For each new documentation page you create, add the lines 
 

    <div id="myDocs" class="layout1">
        {% include myDocs.html %}
    </div>
   
before the footer on docs.html. To create a tab that links to the documentation page add this line in the div with id "docsTab": 

    <a href="javascript:void(0)" class="tablink1 docs-button3 docs-border" onclick="openLayout1(event, 'myDocs')">myTitle</a>

where "myTitle" is the title you want displayed on the tab, and "myDocs" is the id you used when you created the div above. 

## Editing Existing Documentation

Existing documentation is stored in the **_includes** folder of the ibamr.github.io repository. To edit this, either edit the html documents directly, or edit the markdown documents stored in the main folder of the ibamr.github.io repository. If you choose to edit the markdown, after making the edits, navigate to that page, i.e. go to ibamr.github.io/myLink, and retrieve the converted HTML. Use this to update the corresponding html that is stored in the **_includes** folder. 
