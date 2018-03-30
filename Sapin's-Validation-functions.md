# collection

**collection (itemValidator: object|array|func, collectionValidator: func|array)**

This validation function tells Sapin that the property is in fact an object or an array an that each of its value must be validated with the _itemValidator_. Errors will the set at property[index|key]. 

The collectionValidator is applied to the entire property if no errors where found in its items. The error will be set at property._error, thus conforming to redux-form way of handling errors. 