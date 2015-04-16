In this section, we create a simple login form with validation and AJAX Submission. MTForm is shipped with several handy and necessary plugins to allows more control over form creation. To create a simple form, you would use `$mtf` global variable:

`$mtf.Form("", { id : 'main-form' }).Input("email").Password("password").Submit("submit", { id: "submit" }).Make();`

The above single line creates a form with two inputs which respectively are "username" and "password". But this is not the end, you may want to add validations to your inputs, MTform comes with several validation rule, but you can also define your own validation (read more about it in the Validations section). To add rules to an input you should do it right after it is called(created), so we change our code to:

`$mtf.Form("", { id : 'main-form' }).Input("username").VAdd("email").Password("password").VAdd("min", 6).VBind().Submit("submit", { id: "submit" }).Make().VEventize();`

Now our form is validated against those two rules. 
Let's add AJAX functionality to the form(though principally it is not necessary, but many might like to utilize it!):

Rewrite last code to:

`$mtf.Form("", { id : 'main-form' }).Input("username").VAdd("email").Password("password").VAdd("min", 6).VBind().Submit("submit", { id: "submit" }).Make().VEventize().;`
`$mtf.Ajax( { url : "form-processor.php", type : "post"}, "click", "#main-form", "#submit");`

The above code creates a login form with two inputs and one submit button. Each input is then bound to a rule. Eventually the form can be sent via AJAX definition.
