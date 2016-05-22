(in progress)

Requirements:
* Based on Laravel x.x

Functionality Requirements:
# When I click "Create Unit", a Unit is created. We can see a link to its own wiki, forum, and chat. Each unit has its own FWC. That means we can search within a Unit's forum and it will not search another Unit's forum. Similarly all other features of a FWC are isolated from other Unit's FWC features.
# Customization site menu can be changed by editing the page "Site_Menu". Menu allows a user to change the order of links, names of the text for the link, the actual link, add a new link, delete a link, Formatting options: Add bold/italics emphasis, allow nested link items, allow Horizontal separators. These are all possible if the menu is treated like a menu page.
* Database for wiki and forum will be the same for all Units. You can use Unit ID to differentiate.
* 
# Each Forum must have customization forum sections