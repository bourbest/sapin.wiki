# High level API overview

## Schema class
This class accepts an object that describes the structure of the model. Each property should be mapped to a _PropertyDefinition_ instance or an object whose properties are mapped to a _PropertyDefinition_ instance. A _PropertyDefinition_ has members that describe how the value should be interpreted (e.g. an integer, a string, a date, etc.), what _Validation Functions_ must be called in order to validate the property's value and how it should be transformed once validated. Sapin provides helper functions, such as _string_, _number_ and others that allow you to build a complex schema easily. The following is a simple example, see _Type functions_ and _Validation Functions_ for more info.

```js
// Load validation functions
import {Schema, string, number, integer, required, arrayOf} from 'sapin'
import {isPhone, atLeastOneIfOtherFieldIsTrue} from './myCustomValidators'

const userSchema = new Schema({
  firstName: string(required),
  lastName: string(required),
  age: number, // if no validation function are needed, you can simply specify the type
  phones: arrayOf(string(isPhone)),
  address: {
    civicNumber: string(required),
    streetName: string(required),
    city: string(required) 
  },
  acceptsNewsLetter: bool,
  newsLetterIds: arrayOf(integer, atLeastOneIfOtherFieldIsTrue('acceptsNewsLetter'))
})

```

### validate (entity: object, schema: Schema, params: any, logUnknownProperties: bool)
* entity: the object that must be validated against the schema
* schema: the schema used to validate the entity
* params: value that will be provided to each _Validation Function_
* logUnknownProperties: (default _false_) the function will treat any unexpected property as an error and set the error object corresponding property to 'sapin.unknownProperty'

This function iterates over each property of _entity_ and checks if any of its corresponding _Validation Functions_ (defined in the _schema_ instance) produces an error. The validation functions are executed in the order they are defined. Only the first error encountered per property is returned. Note that for a collection property, the collectionValidators are executed in addition to any of its members and the error will be stored in _error.

## PropertyDefinition class
**PropertyDefinition (valueType: string, getter: function, validators: function|array(function), typeValidator: function, transform: function, collectionValidators: function|array(function)**

* valueType: describes what kind of value is mapped to the property. It will usually be ValueTypes.value, but it could also be ValueTypes.collectionOfValues or ValueTypes.collectionOfObjects. 
* getter: a function that can convert the property value to the necessary for its validation. For example, you might want to store a price as a string by perform validation with its _Number_ representation. The getter function would convert the value to a _Number_, while the transform function will return it as a string.
* validators: (optional) can be a _Validation Function_ or an array of _Validation Function_. These functions will be executed by the _validate function_ in the order they are provided.
* typeValidator: (optional) a _Validation function_ that will be inserted at the beginning of _validators_. Like all _Validation Functions_, it must not return an error when the value is empty (see _isEmptyValue_).
* transform: (optional) a function that the _transform_ function will call to get the final representation of the property's value. For example, the transformer for a number would accept '345' and return 345. A transform function should return null when the value is empty.
* collectionValidators: if the property is an array or an object, those validators will be applied on the whole collection in addition to all the validations of its members.

Here's how the MongoDB ObjectID type could be defined
```js
// Load validation functions
import {PropertyDefinition, ValueTypes} from 'sapin'
import {ObjectID} from 'mongodb

const mongoId = (validators) => {
 return new PropertyDefinition(ValueType.value, validators, ObjectID)
}

// Then it can be used as follows :
const mySchema = new Schema({
  _id: mongoId,
  ...
})

## Validation function / custom Validation function

A function whose sole purpose is to validate a single property.

**customValidation ({value: any, getter: function, siblings: object, entity: object, params: any})**

A custom _Validation Function_ must accept an object with the following properties : 
* value : the value that must be validated.
* getter: a function that can convert the value to the type necessary for its validation.
* siblings: an object that contains the sibling properties of the property being validated. For example, with the userSchema above, a custom validation function applied to the city property would receive an object containing civicNumber, streetName and city, while the same function applied to lastName would receive firstName, lastName, age, phones, address, etc.
* entity: the whole object being validated
* params: the _params_ parameter given to the _validate_ function
 
Unless the custom _Validation function_ is some kind of "required" variant, it should return no error when the given value is empty. Sapin's _isEmptyValue_ can be used for that, but any logic can be applied here. The function should return _null_ when no errors where encountered, or either a string or an object with the following structure:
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

A function that returns true if the value of a property should be considered empty. The default behavior of this function is to consider _undefined_, _null_ and '' as empty values.  

## collections 
Sapin recognizes two types of collections :
* arrayOf (itemsType: object|PropertyDefinition|function, collectionValidators: function|array(function))
* dictionary (itemsType: object|PropertyDefinition|function, collectionValidators: function|array(function))

This function tells Sapin that the property is in fact an object or an array and that each of its value must be validated with _itemsType_. Errors will the set at property[index|key]. 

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