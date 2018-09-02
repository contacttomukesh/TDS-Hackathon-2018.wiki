# Introduction
This a Plugin built with [Alchemy Framework](http://www.alchemywebstore.com/help/for-users/category/introduction/about-a4t) to extend the Tridion GUI. The plugin adds a Ribbon toolbar Button 'Export Item List' to the Dashboard and Publishing Queue Views. On clicking the button items in the right panel are exported as a CSV file.

# Generating .A4T File
Get the code and build it. This will result in a .A4T file in "bin" folder.

# Installing the Plugin.
Just drag and drop the .a4t file on the Alchemy Page inside Tridion. Once installation finishes, the "Export ItemList" button will be added to Ribbon Toolbar in Tridion GUI.

# Using the Plugin
The plugin appears in the ribbon toolbar of the pages below:
* Dashboard View:

On the page, a user selects any organizational item in the left panel, in the right panel, there is a list of the items inside that organizational item. By clicking the "Export Items List" button, a CSV file can be downloaded having the list of the items.
* Search View:

A user can do the advanced search and the resulted list could be exported as CSV file by clicking the "Export Items List" button.

* Publishing Queue view:

On publishing queue page, the list of publishing transaction could be exported by clicking the "Export Item List" button in the ribbon toolbar at the top of the page.

# Technical Details:
This is a RibbonToolbarExtension type extension and built with the Alchemy version 1.0.1.1.


