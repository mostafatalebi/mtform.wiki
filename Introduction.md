[the following text is a draft and under editing - the script is not yet stable]
Welcome to MTForm.JS Documentation. Here you fill find a full explanation of the mtform.js and its API.

### What is MTForm.js and what it does?
MTForm.js is a script which gives a fully equipped javascript interface for creating, editing, validating and submitting all HTML form components. It allows automatic components and provides several types of methods for accomplishing a single task.

## Get Started
It is enough to just add a script tag `<script type='text/javascript' src='mtform.js' />`. And then you can initialize the MTForm object:

`var mtform = new MTFormInit();`

Or you may pass a default form Element to the constructor, which adds all the components into it. However you can edit it later with `setContainer()` method.

`var formContainer = document.getElementById("main-form");`

`var mtform = new MTFormInit(formContainer);`



