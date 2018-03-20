# i18next, redux and redux-forms example

As explained in the quick overview section, it is possible to provide a _formatError_ function to the _config_ object that can be used to translate any errors. This section demonstrates how you can achieve this using the [i18next](https://www.i18next.com/) library.

First you define error translations in your locale files:

```js
// locale.fr.json
"sapin": {
  "required", "Requis",
  "invalidInteger" : "Nombre entier invalide",
  "invalidRange" : "La valeur doit être comprise entre {{minValue}} et {{maxValue}}"
}

// locale.en.json
"sapin": {
  "required": "Required",
  "invalidInteger" : "Invalid integer number",
  "invalidRange" : "The value must be within {{minValue}} and {{maxValue}}"
}
```
Then you setup a selector to get access to the Sapin config
```js
// app selectors
import {createConfig} from 'sapin'
import {i18next} from 'i18next'
import {createSelector} from 'reselect'

// my translate error function
const translateError = ({error, params}, config) => {
  // params contains the error parameters that should be included in the error message
  // param names must match those used in the locale file, ex.: minValue, maxValue
  // see each validation function documentation
  params = params || {}
  const i18Params = {
    ...params,
    lng: config.params.locale
  }
  return i18next.t(error, i18Params)
}

// get locale from state or URL (props)
export const getLocale = (state, props) => state.app.locale

// use reselect in order to avoid creating the config object on each render
export const getSapinConfig = createSelector(
  [getLocale],
  (locale) => {
    return createConfig({
      formatError: translateError,
      params: {locale}
    }
  }
)
```

And finally validate your form component:
```js
import React from 'react'
import PropTypes from 'prop-types'

// redux
import {connect} from 'react-redux'

// actions and selectors
import {getSapinConfig} from '../../modules/app/selectors'
import {validate, required, withinRange, isInteger} from 'sapin'

const ClientValidator = {
  age: [isInteger, withinRange(18, 99)],
  firstName: required,
  lastName: required
}

class EditClientPage extends React.PureComponent {
...
  
  // if you don't use redux-form
  handleSubmit () {
    const {formValues, sapinConfig} = this.props
    const errors = validate(formValues, ClientValidator, sapinConfig)
    // do something with errors
  }
...
}

const mapStateToProps = (state, props) => {
  return {
    formValues: ClientSelector.getFormValues(state),
    sapinConfig: getSapinConfig(state, props)
  }
}

const validateClient = (values, props) => {
  return validate(values, ClientValidator, props.sapinConfig)
}

// if you use redux-forms
const ConnectedClientForm = reduxForm({
  form: 'clients',
  validate: validateClient
})(EditClientPage )
```
