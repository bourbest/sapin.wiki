# High level API overview

## SchemaValidator class
This class accepts an object that describes the structure of the model to validate. Each property should be described by a _Type_ and optional _Validation functions_ that should be executed in order to validate said property. The following is a simple example, see _collections_ for more info.

```js
// Load validation functions
import {SchemaValidator, string, number, required, arrayOf, isInteger} from 'sapin'
import {isPhone} from './myCustomValidators'

// create a validator object
const userValidator = new SchemaValidator({
  firstName: string(required),
  lastName: string(required),
  age: number, // if no validation function are needed, you can simply specify the type
  phones: arrayOf(string(isPhone)),
  address: {
    civicNumber: string(required),
    streetName: string(required),
    city: string(required) 
  }
})

```

### validate (entity: object)

This is the main function that will iterate over each property and check if any of its corresponding validation functions produces an error. The validation functions are executed in the order they are defined. Only the first error encountered per property is returned. Note that for a collection property, the collectionValidators are executed in addition of any of its members and the error will be stored in _error.

## Property type and PropertyValidator class
Sapin defines the following types :
* string
* number
* date
* boolean
* arrayOf(type)
* dictionary(type)

You can also create your own type by defining a function that returns a PropertyValidator instance. 

**PropertyValidator (validationType: string, validators: function|array(function), typeValidator: function, transform: function, collectionValidators: function|array(function)**

* validationType: will usually be ValidationType.value. See _ValidationType_ for alternatives.
* validators: can be null, a _Validation Function_ or an array of _Validation Function_. Those will be applied in the order they are provided to validate a property's value.
* typeValidator: a _Validation function_ that is invoked to validate the type and value of a property. Like all _Validation function_, it must not return an error when the value is empty (see _isEmptyValue_).
* transform: a function that converts the value into its correct type. For example, the transformer for a number would accept '345' and return 345. A transform function should return null when the value is empty.
* collectionValidators: if the property is an array or an object, those validators will be applied on the whole collection in addition to all the validations of its members.

Here's how the MongoDB ObjectID type could be defined
```js
// Load validation functions
import {PropertyValidator, ValidationType} from 'sapin'
import {ObjectID} from 'mongodb

const mongoId = (validators) => {
 return new PropertyValidator(ValidationType.value, validators, null, ObjectID)
}

// Then it can be used as follows :
const mySchema = new SchemaValidator({
  _id: mongoId,
  ...
})

## Validation function / custom Validation function

A function whose sole purpose is to validate a single property.

**customValidation ({value: any, siblings: object, entity: object})**

A custom _Validation Function_ must accept an object with the following properties : 
* value : the value that must be validated.
* siblings: an object that contains the sibling properties of the property being validated. For example, with the userValidator schema above, a custom validation function applied to the city property would receive an object containing civicNumber, streetName and city, while the same function applied to lastName would receive firstName, lastName, age, phones and address.
* entity: the whole object being validated
 
Custom _Validation Function_ should use Sapin _isEmptyValue_ first in order to avoid returning an error on an empty field. The function should return _null_ when no errors where encountered, or either a string or an object with the following structure:
```js
// sample error object
const err = {
 error: 'string that uniquely identify the error, or the message to be displayed',
params: {
  someParam: 56
}
```
The _params_ member should contain any value that will be needed later in order to translate the error. This member can be null if no parameters are needed.

**isEmptyValue (value: any)**

A function that returns true if the value of a property should be considered empty. Unless the _Validation function_ is some kind of "required" variant, it should return no error when the given value is empty. The default behavior of this function is to consider _undefined_, _null_ and '' as empty values.  

## collections 
Sapin recognizes two types of collections :
* arrayOf (itemsType: object|PropertyValidator|function, collectionValidators: function|array(function))
* dictionary (itemsType: object|PropertyValidator|function, collectionValidators: function|array(function))

This validation function tells Sapin that the property is in fact an object or an array and that each of its value must be validated with _itemsType_. Errors will the set at property[index|key]. 

The collectionValidators is applied to the entire property. The error will be set at property._error, thus conforming to redux-form way of handling errors. 

Example: 
```js
const AddressValidator = {
  civicNumber: string(required),
  zipCode: string(required, isZipCode),
  city: string([required, maxLength(50)]),
  stateId: number(required)
}

const twoAddressesRequired = ({value}) => {
  if (!value || value.length < 2) return 'atLeastTwoRequired'
  return null
}

const ClientFileValidator = {
   addresses: arrayOf(AddressValidator, twoAddressesRequired),
   ...
}
```



