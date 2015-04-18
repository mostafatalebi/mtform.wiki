Form components are any type of component known as a form's child-element. 
MTForm allows you to create any form component or html-content. But direct Method() invocation is supported for major components while Custom() function allows creation of any sort of component. 

### Input(name, value, arguments)

**Definition:** Creates a form input.
- name {string} the [attribute] name of the component.
- value {string|mixed} the [attribute] value of the component
- arguments {object} an object containing key&value pairs with key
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

### Password(name, value, arguments)

**Definition:** Creates a password input.
- name {string} the [attribute] name of the component.
- value {string|mixed} the [attribute] value of the component
- arguments {object} an object containing key&value pairs with key
                     representing the name of the attribute and value
                     as the value of the attribute.

**Example:**

`$mtf.Password("password", "", { placeholder : "Your Password"});`


***


### Hidden(name, value, arguments)

**Definition:** Creates a hidden input.
- name {string} the [attribute] name of the component.
- value {string|mixed} the [attribute] value of the component
- arguments {object} an object containing key&value pairs with key
                     representing the name of the attribute and value
                     as the value of the attribute.

**Example:**

`$mtf.Input("_token", "54ew515rfds4getr4g6s6d4vfdf", { "data-id" : 25 });`