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
**isPositive, isNegative**

Field value must be a number >= 0 ('valueShouldBePositive') or < 0 ('valueShouldBeNegative').

```js
// usage
const Validator = {
  age: isPositive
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

**isGt(value: Number), isGte(value: Number), isLt(value: Number), isLte(value: Number)**

Field's value is converted to a _Number_ and then compared to value. Each function returns 'invalidNumber' if the field's value is _NaN_, or one of the following:
* Gt: 'valueShouldBeGt'
* Gte: 'valueShouldBeGte'
* Lt: 'valueShouldBeLt'
* Lte: 'valueShouldBeGte'

```js
// usage
const Validator = {
  age: Gte(21)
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

Field's value is converted to a _Number_ and then compared to the _sibling_ property _otherFieldName_. Note that if property _otherFieldName_ is _NaN_ then no validation occurs (and thus no error is returned). Each function returns 'invalidNumber' if the field's value is _NaN_, or one of the following:
* isGtField: 'valueShouldBeGtField'
* isGteToField: 'valueShouldBeGteField'
* LtField: 'valueShouldBeLtField'
* LteToField: 'valueShouldBeLteField'

```js
// usage
const Validator = {
  salary: isNumber,
  paidTax: [isNumber, isLteToField('salary', 'your salary')]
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

**withinRange(minValue: Number, maxValue: Number)**

Field's value is converted to a _Number_ and then compared to _minValue_ and _maxValue_. The function returns 'invalidNumber' if the field's value is _NaN_, or 'valueNotInRange' if the value falls outside the acceptable range.

```js
// usage
const Validator = {
  quantity: [isInteger, withinRange(1, 10)]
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

# String fields

**maxLength(maxLength: Number), minLength(minLength: Number)**

Validate that the string length is at least/most _length_. Note that minLength does not mean the value is required. This behavior allows the user to leave the field empty, but if the user provides a value, it must be at least that long.
* maxLength: 'valueTooLong'
* minLength: 'valueNotLongEnough'

```js
// usage
const Validator = {
  password: [required, minLength(6)]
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
