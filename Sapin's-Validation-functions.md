# Required fields

**required**

Data must not be null, undefined or equal to an empty string.
```js
// usage
const Validator = {
  myField: required
  ...
}
// sample error
{
  myField: {
    error: 'required',
    params: null
  }
}
```

**requiredIfOtherFieldIsTrue(otherFieldName: string), requiredIfOtherFieldIsFalse(otherFieldName: string)**

Applies the _required_ validation function only if *sibling* property _otherFieldName_ is true|false.

```js
// usage
const Validator = {
  ...
  nestedObject: {
    someBoolean: required,
    myProp: requiredIfOtherFieldIsTrue('someBoolean')
  }
}

// sample error
{
  nestedObject: {
    myProp: {
      error: 'required',
      params: null
    }
  }
}
```


**requiredIfOtherFieldEquals(otherFieldName: string, values: string|array of strings)**

Applies the _required_ validation function only if *sibling* property _otherFieldName_ equals to one of the provided values. If an array is provided, Sapin will build a _Set_ to keep things efficient. Note that the field's value is interpreted as a string, hence the necessity of providing strings to the _value_ parameter.

```js
// usage
const Validator = {
  ...
  cityId: required,
  someQuestion: requiredIfOtherFieldEquals('cityId', ['1', '12'])
}

// sample error
{
  someQuestion: {
    error: 'required',
    params: null
  }
}
```

# Number fields

**isNumber**

Field value must be a valid number.

```js
// usage
const Validator = {
  myField: isNumber
  ...
}
// sample error
{
  myField: {
    error: 'invalidNumber',
    params: {
      value: '12d322'
    }
  }
}
```


**isInteger**

Field value must be a valid integer.

```js
// usage
const Validator = {
  age: isInteger
  ...
}
// sample error
{
  age: {
    error: 'invalidInteger',
    params: {
      value: '5.5'
    }
  }
}
```
