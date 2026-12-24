# Sign-Up-Form
Static sign-up form with custom error styles and validations using `Constraint Validation API`. 

![Project Image](/images/image.png)
[View Live Demo](https://leejanalipio.github.io/sign-up-form/)

## Features
- Validates input values before submitting.
- Custom error styles.

## What I've Learned
- How to remove built-in error styles in form using `novalidate` attribute
- Validate input values using `Constraint Validation API`, specifically, by using the following properties of `validity` property:
  1. `valueMissing` - Checks if there's a value
  2. `typeMismatch` - Checks if the value is exactly the type it should be.
  3. `tooShort` - Checks if the value is shorter than the specified minlength attribute.
  4. `valid` - Check if the value is valid. It essentialy checks the whole validation. 
