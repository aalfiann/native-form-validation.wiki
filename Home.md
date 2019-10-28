Welcome to the native-form-validation wiki!

## Table of Contents
- [Getting Started](#getting-started)
- [Method](#method)

### Getting Started

#### Install using NPM
```bash
$ npm install native-form-validation
```

**Or simply use with CDN**
```html
<script src="https://cdn.jsdelivr.net/npm/native-form-validation@1.0.0/dist/formvalidation.min.js"></script>
```

#### Usage
```javascript
var form = new FormValidation();

// Set the rules
form.rules({
    username: {
        required: true,
        message: 'Username must be min 3-20 chars!',
        minLength:3,
        maxLength:20,
        regex: /^[a-zA-Z0-9]/,
        errorPlace:'username-error',
        errorAddClass: {
            username_group:'has-danger',
            username:'is-invalid'
        }
    },
    email: {
        regex: /^(([^<>()[\]\\.,;:\s@\"]+(\.[^<>()[\]\\.,;:\s@\"]+)*)|(\".+\"))@((\[[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\])|(([a-zA-Z\-0-9]+\.)+[a-zA-Z]{2,}))$/,
        errorPlace:'email-error',
        errorAddClass: {
            email_group:'has-danger',
            email:'is-invalid'
        }
    }
});

// Validate
form.validate();

// is Valid
if(form.isValid()) {
    // run your code
}
```

### Method
- [form.rules(options)](#formrules) - Set the rules for validation.


#### form.rules(options)
First we have to create the rules for form validation.  

Example:
```javascript
form.rules({
  username: {
    required: true,
    message: 'Username must be min 3-20 chars!',
    minLength:3,
    maxLength:20,
    errorPlace:'username-error',
    errorAddClass: {
      username_group:'has-danger',
      username:'is-invalid'
    }
  });
```
Based from example above, now we explain the available options in `form.rules()`.
#### Options in form.rules()
- **username** {object} : Create rules for username. username is the element id from input tags.
- **required** {bool} : Make sure the input is not empty. [`optional`]