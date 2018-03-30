# Required fields

**required**
Data must not be null, undefined or equal to an empty string.
```js
// sample error
{
  error: 'required',
  params: null
}
```
**requiredIfOtherFieldIsTrue(otherFieldName), requiredIfOtherFieldIsFalse(otherFieldName)**
Applies the _required_ validation function only if *sibling* property _otherFieldName_ is true|false.


```js
// the following does not work as otherFieldName is not a sibling of the property being validated
{
  someBoolean: required,
  nestedObject: {
    myProp: requiredIfOtherFieldIsTrue('someBoolean') // BAD, does not use a sibling
  }
}

// Good
{
 ...
  nestedObject: {
    someBoolean: required,
    myProp: requiredIfOtherFieldIsTrue('someBoolean') // will work properly
  }
}
```