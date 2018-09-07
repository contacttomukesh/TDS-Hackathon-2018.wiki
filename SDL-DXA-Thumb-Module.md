## Introduction - 

Sometimes we have requirements to display the thumbnail icons for the multimedia items from the multimedia item itself. This helps the visitor to easily understand what kind of page document it is.
The idea behind the thumbnail generator module is to grab the image from the current pdf file and use it as the icon for that file. Currently, it is limited to the pdf file but it can be used for xlxs, ppt or world file extensions to show their default icons. 
This module has functionality to create thumb for any multimedia file.

Along with that we have implemented DXA Theming which is a way two construct and manage the entire css/js structure from CMS itself. It is widely used module these days. We can build and upload the HTML design package in CMS and publish from there. It provides the way to minify and club multiple less files into single CSS file. DXA theming is based on Node.js.
Before using the theming you have to install third party softwares (Node.js, npm, Grunt and Bower) one time.



## Support
This module is part of community open-source code. You can download, extend, update the module as per project requirement.

## Procedure

### Create the Multimedia Schema in CMS -
Create a multimedia schema and allow the supported types of multimedia items. The schema has metadata fields to customize the generated image icon like size, description, hide/show fields

### DXA code implementation -
This creates a thumbnail icon for a multimedia item based on the URL of the item. It first checks if the items exist on the given path then it ignores otherwise it creates a jpg icon for that multimedia file.

The below code reads the path of the multimedia file from MediaFileItem model. Then creates the file and directory if it doesn't exist. This internally uses GhostScript Sharp API to generate the icon
For More details go to [Blog](https://wordpress.com/post/manishmehmood.wordpress.com/150) posted by Manish Mehmood
## Branches
There are multiple branches referring to different stages of codebase. It is advised to use master branch codebase as that is the best stable codebase.

## License
License is covered under GNU General Public License v3.0.