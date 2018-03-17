# Api documentation
Work In progress

## Concepts
**Validator object**

An object that describes, for each property, the _Validation functions_ that should be executed in order to validate said property. Each property must be assign either : a _Validator object_, a _Validation function_ or an array of _Validation function_. The following is a simple example, see _collection_ for more info.

```js
// Load validation functions
import {validate, required, collection, isPhone, isInteger} from 'sapin'

// create a validator object
const UserValidator = {
  firstName: required,
  lastName: required,
  age: [required, isInteger],
  phones: collection(isPhone),
  address: {
    civicNumber: required,
    streetName: required,
    city: required
  }
}
```

**Validation function / custom Validation function**

A function whose sole purpose is to validate a single property.

**customValidation ({value: any, siblings: object, entity: object, config: object})**

A custom _validation function_ must accept an object with the following properties : 
* value : the value that must be validated.
* siblings: an object that contains the sibling properties of the property being validated. For example, with the _Validator object_ just above, a custom validation function applied to the city property would receive an object containing civicNumber, streetName and city, while the same function applied to lastName would receive firstName, lastName, age, phones and addresses.
* entity: the whole object being validated
* config: the config object that was given to the validate function (see below)
 
Custom Validation function should use _config.isEmptyValue_ first in order to avoid returning an error on an empty field. The function should return _null_ when no errors where encountered, or either a string or an object with the following structure:
```js
// sample error object
const UserValidator = {
 error: 'string that uniquely identify the error, or the message to be displayed',
params: {
  someParam: 56
}
```
The _params_ member should contain any value that will be needed later in order to translate the error (see _config.formatError_)

**entity**

The object that needs to be validated against a _Validator object_

**config**
Object that is passed on to each _Validation function_. This object allows access to common parameters and utility functions. Overriding any utility function will alter the behavior of all _Validation function_ defined in Sapin. If no config object is passed to the _validate_ function, the following default configuration will be used: 

* useTrim : true|false : (default true) When true, the validate function will trim the value (if it's a string) before passing it to the Validation functions. It is possible to enable this behavior globally and disable it on any property by including the _noTrim_ Validation function in the corresponding property Validation functions array.

* isEmptyValue (value: any) : returns true if the value is empty. Unless the Validation function is some kind of "required" variant, it should return no error when the given value is empty. The default behavior of this function is to consider _undefined_, _null_ and '' as empty values. 

 
## API 
**validate (entity: object, validator: Validator, config: object)**

This is the main function that will iterate over each property and check if any of its corresponding validation functions produces an error. The validation functions are executed in the order they are defined. The validation function stops at the first error encountered. 




