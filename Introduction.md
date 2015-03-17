[the following text is a draft and under editing - the script is not yet stable]
Welcome to MTForm.JS Documentation. Here you fill find a full explanation of the mtform.js and its API.

### What is MTForm.js and what it does?
MTForm.js is a script which gives a fully equipped javascript interface for creating, editing, validating and submitting all HTML form components. It allows automatic components and provides several types of methods for accomplishing a single task.

## Get Started
It is enough to just add a script tag `<script type='text/javascript' src='mtform.js' />`.

And then you can use `$mtf` global variable every where in your page.

Or you may want to initialize a new instance:

`var mtform = new MTFormInit();`

Your form must be place somewhere, all you should do is to use a custom CSS selector to set a container for all your form's stuff.

`$mtf.setContainer("#form_wrapper");`

Let's create simple login form:

`$mtf.setContainer("#form_wrapper")

.Form("login_form", { action : 'http://site.com/login', method : 'POST' })

.Input("username", { placeholder : "Your Username"})

.Password("password", { placeholder : "Your Password"})

.Submit("login", "Login!")

.Make();`

With the above statement you will have a form which logs into your application.

which is just an example, for more examples and more complex creations, visit the Documentation.