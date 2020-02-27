# EJS

* EJS is used to include repeatable parts of our site (partials) and pass data to our views.
* When using EJS it is good practice to create *partials* for code blocks that will be reused across multiple pages, like the **head** **header** and **footer**.
* To use EJS you must wrap your code snipets in *wonky ducks* `<%= %>`.
* Code blocks that you want to be displayed should include the *=* with the wonky duck. ex `<%= %>`. 
* Code blocks that you do not want to be displayed will not include the *=*. ex `<% %>`.
* You can loop over objects/arrays to return the desired objects within the EJS.
* EJS let's us spin up quick applications when we don't need anything too complex. By using partials and having the ability to easily pass variables to our views, we can build some great applications quickly.