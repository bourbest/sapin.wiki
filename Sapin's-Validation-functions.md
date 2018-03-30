# collection

**collection (_itemValidator_: object|array|func, _collectionValidator_: func|array)**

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

const twoAddressesRequired = (collection) => {
  if (!collection || collection.length < 2) return 'atLeastTwoRequired'
  return null
}

const ClientFileValidator = {
   addresses: collection(AddressValidator, twoAddressesRequired),
   ...
}
```
