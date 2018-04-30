# Types
The following functions return a _PropertyDefinition_ that perform standard transformations and type validations.
* string(validators: function|array(function))
* number(validators: function|array(function))
* integer(validators: function|array(function))
* date(validators: function|array(function))
* boolean(validators: function|array(function))

## collections
arrayOf(itemValidators: object|function|PropertyDefinition, collectionValidators: function|array(function))

dictionary(itemValidators: object|function|PropertyDefinition, collectionValidators: function|array(function))

* itemValidators: function that returns a _PropertyDefinition_ instance or an object that describe the objects expected in the collection.
* collectionValidators: validators that will be applied to the whole collection. Any error will be set to [propName]._error

# Validation Functions
## Required fields

**required**

Data must not be null, undefined or equal to an empty string.
```js
// usage
const Validator = {
  myField: string(required)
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
    someBoolean: boolean(required),
    myProp: string(requiredIfOtherFieldIsTrue('someBoolean'))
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
  cityId: integer(required),
  someQuestion: string(requiredIfOtherFieldEquals('cityId', ['1', '12']))
}

// sample error
{
  someQuestion: {
    error: 'required',
    params: null
  }
}
```

## Number fields

**isNumber**

Field value must be a valid number.

```js
// usage
const Validator = {
  myField: string(isNumber)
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
  age: string(isInteger)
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
**isPositive, isNegative**

Field value must be a number >= 0 ('valueShouldBePositive') or < 0 ('valueShouldBeNegative').

```js
// usage
const Validator = {
  age: integer(isPositive)
  ...
}
// sample error
{
  age: {
    error: 'valueShouldBePositive',
    params: {
      value: '-7'
    }
  }
}
```

## Comparison
**isGt(value: Number|Date|String), isGte(value: Number|Date|String), isLt(value: Number|Date|String), isLte(value: Number|Date|String)**

Field's value is converted with the getter function and then compared to value. Each function returns one of the following:
* Gt: 'valueShouldBeGt'
* Gte: 'valueShouldBeGte'
* Lt: 'valueShouldBeLt'
* Lte: 'valueShouldBeGte'

```js
// usage
const Validator = {
  age: integer(Gte(21))
  ...
}
// sample error
{
  age: {
    error: 'valueShouldBeGte',
    params: {
      value: '20',
      threshold: 21
    }
  }
}
```

**isGtField(otherFieldName: string, otherFieldLabel: string), isGteToField(otherFieldName: string, otherFieldLabel: string), isLtField(otherFieldName: string, otherFieldLabel: string), isLteToField(otherFieldName: string, otherFieldLabel: string)**

Field's value is converted with the getter function then compared to the _sibling_ property _otherFieldName_. Note that the property _otherFieldName_ is is also converted using the getter function and that no validation occurs if the converted value is null (and thus no error is returned). Each function returns one of the following:
* isGtField: 'valueShouldBeGtField'
* isGteToField: 'valueShouldBeGteField'
* LtField: 'valueShouldBeLtField'
* LteToField: 'valueShouldBeLteField'

```js
// usage
const Validator = {
  salary: number,
  paidTax: number(isLteToField('salary', 'your salary'))
  ...
}
// sample error
{
  age: {
    error: 'valueShouldBeLteField',
    params: {
      value: '10 000',
      otherFieldValue: '11 000',
      otherFieldLabel: 'your salary'
    }
  }
}
```

**withinRange(minValue: Number|Date|String, maxValue: Number|Date|String)**

Field's value is converted using the getter function and then compared to _minValue_ and _maxValue_. The function returns 'valueNotInRange' if the value falls outside the acceptable range, or null if the converted value is null.

```js
// usage
const Validator = {
  quantity: integer(withinRange(1, 10))
  ...
}
// sample error
{
  quantity: {
    error: 'valueNotInRange',
    params: {
      value: '17',
      minValue: 1,
      maxValue: 10
    }
  }
}
```

## String fields

**maxLength(maxLength: Number), minLength(minLength: Number)**

Validate that the string length is at least/most _length_. Note that minLength does not mean the value is required. This behavior allows the user to leave the field empty, but if the user provides a value, it must be at least that long.
* maxLength: 'valueTooLong'
* minLength: 'valueNotLongEnough'

```js
// usage
const Validator = {
  password: string([required, minLength(6)])
  ...
}
// sample error
{
  quantity: {
    error: 'valueNotLongEnough',
    params: {
      value: 'aaaaa',
      minLength: 6
    }
  }
}
```
