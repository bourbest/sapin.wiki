# High level API overview

## Validator object

An object that describes, for each property, the _Validation functions_ that should be executed in order to validate said property. Each property must be assign either : a _Validator object_, a _Validation function_ or an array of _Validation function_. The following is a simple example, see _collection_ for more info.

```js
// Load validation functions
import {validate, required, collection, isInteger} from 'sapin'
import {isPhone} from 'myCustomValidators'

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

## Validation function / custom Validation function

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
const err = {
 error: 'string that uniquely identify the error, or the message to be displayed',
params: {
  someParam: 56
}
```
The _params_ member should contain any value that will be needed later in order to translate the error (see _config.formatError_). This member can be null if no parameters are needed.

## Config
This object allows access to common parameters and utility functions. It can be augmented or overriden using the _createConfig_ function. Overriding any utility function will alter the behavior of all _Validation function_ defined in Sapin. 

The config object can be created this way:
```js
// my global sapin config object
const sapingConfig = createConfig({
  useTrim: false,
  params: {
    language: 'en'
  }
}

// then later
const errors = validate(entity, ValidatorObject, sapingConfig)
```

The _createConfig_ function expects an object with any of these properties : 

**useTrim : true|false (default true)**

When true, the _validate_ function will trim the value (if it's a string) before passing it on to the _Validation functions_. It is possible to enable this behavior globally and disable it on a specific property by including _noTrim_ in it's _Validation functions_ array.

**isEmptyValue (value: any)**

A function that returns true if the value of a property should be considered empty. Note that the value it receives has been trimed if the config is set so. Unless the _Validation function_ is some kind of "required" variant, it should return no error when the given value is empty. The default behavior of this function is to consider _undefined_, _null_ and '' as empty values. 

**getValue (entity: object, path: string, validators: array of functions, config: object)**

A function that is used by the main loop to retrieve the data of _entity_ at _path_. The _validators_ parameter is provided so that the function can look for processing functions such as _noTrim_. The default behavior is to get the value and, if it is a string, trim it if _config.useTrim_ is set to true. Overriding this function will affect the behavior of all of sapin's _validation functions_.  

**getNumber (value: any)**

Used by all _numbers validation_ functions to convert value into a _Number_. The default behavior is to **first replace any coma** with a dot so that users can enter either '50.55' or '55,55'. The function should return _NaN_ for invalid values.

**formatError (error: object, config: object)**
This function is called whenever a _validation function_ returns a non null value. The default behavior simply returns the _error_ object. You can override this function if you want to translate the error before it gets inserted in the global error object (like _syncError_ of redux-forms).

**params: object**
Parameters object that needs to be passed on globally. This would be a good place to put the formatError parameters such as the locale. 

## validate (entity: object, validator: Validator, config: object = DefaultSapinConfig)

This is the main function that will iterate over each property and check if any of its corresponding validation functions produces an error. The validation functions are executed in the order they are defined. Only the first error encountered per property is returned. 

## collection (_itemValidator_: object|array|func, _collectionValidator_: func|array)

This validation function tells Sapin that the property is in fact an object or an array an that each of its value must be validated with the _itemValidator_. Errors will the set at property[index|key]. 

The collectionValidator is applied to the entire property if no errors where found in its items. The error will be set at property._error, thus conforming to redux-form way of handling errors. 

Example: 
```js
const AddressValidator = {
  civicNumber: required,
  zipCode: [required, isZipCode],
  city: [required, maxLength(50)],
  stateId: [required]
}

const twoAddressesRequired = ({value}) => {
  if (!value || value.length < 2) return 'atLeastTwoRequired'
  return null
}

const ClientFileValidator = {
   addresses: collection(AddressValidator, twoAddressesRequired),
   ...
}
```



