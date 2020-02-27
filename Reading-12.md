# Components/Partials

* Partials come in handy when you want to reuse the same HTML across multiple views.
* To use a partial you will store the HTML data in an EJS file within the view folder.
* You will then inject that partial onto other pages with the syntax `<%- include('partials/footer') %>`.
* Partials help when you need to change elements on multiple pages that are all going to be the same. You can change just the partial and not have to navigate every page.