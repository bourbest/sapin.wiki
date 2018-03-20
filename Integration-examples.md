# i18next and redux example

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
Then you setup your Sapin configuration file and provide it with the translate function
```js
// app-reducer.js
import {createConfig} from 'sapin'
import {i18next} from 'i18next'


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

const initialState = {
  sapinConfig: createConfig({
    formatError: translateError,
    params: {locale: 'fr'}
  }, 
  locale: 'fr'
}

// global app reducer
const appReducer = (state = initialState, action = {}) => {
  const newState = {...state}
  switch (action.type) {
    case Actions.SET_LOCALE:
      newState.locale = action.locale
      newState.sapinConfig = createConfig({
        formatError: translateError,
        params: {locale: action.locale}
      }  
      return newState

    default:
      return state
  }
}
```

Expose a selector for your components to get access to the configuration
```js
// app selectors
export const getSapinConfig = (state) => state.app.sapinConfig
```

And finally validate your form component:
```js
import React from 'react'
import PropTypes from 'prop-types'

// redux
import {connect} from 'react-redux'

// actions and selectors
import {getSapinConfig} from '../../modules/app/selectors'
import {validate} from 'sapin'

const ClientValidator = {
  age: [isInteger, withinRange(18, 99)],
  firstName: required,
  lastName: required
}

class EditClientPage extends React.PureComponent {
...
  
  handleSubmit () {
    const {formValues, sapinConfig} = this.props
    const errors = validate(formValues, ClientValidator, sapinConfig)
    // do something with errors
  }

  
  render () {
    ...
  }
}

const mapStateToProps = (state) => {
  return {
    formValues: ClientSelector.getFormValues(state),
    sapinConfig: getSapinConfig(state)
  }
}

EditClientPage.propTypes = {
  formValues: PropTypes.object,
  sapinConfig: PropTypes.object.isRequired
}

const ConnectedEditClientPage = connect(mapStateToProps)(EditClientPage)

export default ConnectedEditClientPage
```
