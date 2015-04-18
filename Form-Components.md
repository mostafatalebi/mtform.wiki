Form components are any type of component known as a form's child-element. 
MTForm allows you to create any form component or html-content. But direct Method() invocation is supported for major components while Custom() function allows creation of any sort of component. 

List of Form Components Creator:
* `Input()`
* `Hidden()`
* `Password()`
* `Textarea()`
* `Submit()`
* `Button()`
* `Radios()`
* `Checkboxes()`
* `Select()`
* `File()`
* `Form()`
* `FormWithFile()`

Non-Form Component Creator:

* `Msg()`
* `Custom()`
* `AttachLabel()`
* `HtmlAfter()`
* `HtmlBefore()`


### Input(name, value, arguments)

**Definition:** Creates a form input.
* name `{string}` the [attribute] name of the component.
* value `{string|mixed}` the [attribute] value of the component
* arguments `{object}` an object containing key&value pairs with key
                      representing the name of the attribute and value
                      as the value of the attribute.

**Example:**

`$mtf.Input("email", "email@example.com", { placeholder : "Your Email..."});`


Flexible argument handling allows creation of form components to be easy. For example, you can skip name and value, or value and pass only the main object. Note that "name" and "value" parameters are a shortcut for key&value of the arguments object. All of the following three function calls return/create the same component:

`$mtf.Input("username", "defaultValue", { placeholder : "Your Email..."} );`

`$mtf.Input("username", { value : "defaultValue", placeholder : "Your Email..." );`

`$mtf.Input({ name : 'username', value : "defaultValue", placeholder : "Your Email..."});`


This flexible-argument handling is applicable to all methods of form component creation.


***


### Hidden(name, value, arguments)

**Definition:** Creates a hidden input.
* name `{string}` the [attribute] name of the component.
* value `{string|mixed}` the [attribute] value of the component
* arguments `{object}` an object containing key&value pairs with key
                     representing the name of the attribute and value
                     as the value of the attribute.

**Example:**

`$mtf.Input("_token", "54ew515rfds4getr4g6s6d4vfdf", { "data-id" : 25 });`

### Password(name, value, arguments)

**Definition:** Creates a password input.
* name `{string}` the [attribute] name of the component.
* value `{string|mixed}` the [attribute] value of the component
* arguments `{object}` an object containing key&value pairs with key
                     representing the name of the attribute and value
                     as the value of the attribute.

**Example:**

`$mtf.Password("password", "", { placeholder : "Your Password"});`

***

### Textarea(name, innerValue, arguments)

**Definition:** Creates a textarea.
* name `{string}` the [attribute] name of the component.
* value `{string|mixed}` the [attribute] value of the component
* arguments `{object}` an object containing key&value pairs with key
                     representing the name of the attribute and value
                     as the value of the attribute.

**Example:**

`$mtf.Submit("message", "", { placeholder : "Write Your Message"});`

***

### Submit(name, value, arguments)

**Definition:** Creates a submit button.
* name `{string}` the [attribute] name of the component.
* value `{string|mixed}` the [attribute] value of the component
* arguments `{object}` an object containing key&value pairs with key
                     representing the name of the attribute and value
                     as the value of the attribute.

**Example:**

`$mtf.Submit("submit-form", "Send", { id : "submit-form"});`

***

### Button(name, innerValue, arguments)

**Definition:** Creates a submit button.
* name `{string}` the [attribute] name of the component.
* value `{string|mixed}` the [attribute] value of the component
* arguments `{object}` an object containing key&value pairs with key
                     representing the name of the attribute and value
                     as the value of the attribute.

**Example:**

`$mtf.Submit("check-username", "Check Username", { id : "check-username"});`

***

### Radio(name, arguments)

**Definition:** Creates a set of radio inputs. This function follows a specific scheme of configuration
object. The attribute-object is down to the key "attrs" of the configuration object. 

- _**name **_{string} the [attribute] name of the component set. All radios would have this name. it can be delegated to the "name" key of the configuration object.

-_**arguments **_{object} the configuration object must have the following keys:
`"name"` {string} is the name of the radio set. Do no set this key if you have already passed the name to 
       first parameter name.

`"values"` {array} an array of values. The number of radios is determined by the length of this array. Because each value of this array is treated as a radio-input.

`"labels" `{array} an array labels. The length of this array should be the same as the length of "values" array. Because each label is attached to a one radio. Each label follows the radio in the same index as itself.

`"attrs"` this is the attribute object which is turned into a string, and is used in all "Creator" functions.

`"default" `{scalar} the value of this key must be one of the values of the "values" array. It sets the default checked Radio.

**Example:**

`$mtf.Submit("check-username", "Check Username", { id : "check-username"});`

***