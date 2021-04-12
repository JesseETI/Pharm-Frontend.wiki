Assets - This folder contains all media and can be referenced in files as "~assets/<media-file>"

Layouts - This folder contains the default layout file that is used to set the default styling for every single template file.

Components - These files are independent parts of a page that can then be reused in various parts of the website.
Ex. Header.vue can be called on all pages as <Header/>

Pages - These are the various pages of the website which can then be found by following the path of the names of the files.
Pages named _<page-name> can be replaced with any name (such as an ID or code).

Plugins - This contains files for the imported plugins' configurations 
* PerisistedState uses Cookies to save authentication information for the current user
* VueSlideout is the plugin resposnible for the sliding effect of the cart.

Store - This is used to keep a centralized store of data, mutations and state so that data can be shared to various components and pages of the website. Mostly, reusable and complex methods and states were put into this store to ensure Separation of Concerns was followed.

*.config.js files - These are the configuration files for the respective * plugin or component belonging to the web framework.