## Handling asynchronous API calls

It is highly recommended to add _loading_ prop to a submit button. It blocks users against triggering parallel requests and gives the visual output about the idle state.

To see a correct implementation of API call, check out this [registration form example](https://codesandbox.io/s/w27zrp9py8).


## Uploading files to Amazon S3.

How to deal with image inputs when using the most popular cloud storage service. Coming soon.


## Creating custom inputs

To create custom widget, compatible with all react-standalone-form feature, use `withFormControl` Higher Order Component. It will wrap your input into neighbor elements, like label, help text and wrapping div responsible for paddings, positioning etc. This HOC also provides various _props_, where following ones are crucial to let input work seamlessly with a react-standalone-form, but you are free to add as lot as you want:

| Prop     | Type       | Description                                                         |
|----------|------------|---------------------------------------------------------------------|
| name     | *string*   | Unique identifier of the field in a form.                           |
| value    | *any*      | Value of the field retrieved from a form state.                     |
| required | *bool*     | Flag that distinguishes the logic for required and optional fields. |
| setValue | *function* | Function that updates the form state.                               |


Usage of updater function must be following: `setValue(name, newValue, required)`, where `newValue` is a new value returned by the input.

Here is a basic functional example of custom input.

```jsx
import React from 'react'
import { withFormControl } from 'react-standalone-form'

const MyCustomInput = ({
  name,
  value,
  required,
  setValue,
}) =>
  <input
    value={value}
    onChange={e => setValue(name, e.target.value, required)}
  />

export default withFormControl(MyCustomInput)
```

For more examples, [check out a code of built-in inputs](https://github.com/frontcraft/react-standalone-form/tree/master/src/default).

### While creating custom inputs, it is good to keep a following rules in mind:

* Make sure that yours component returns a single DOM element. Do not wrap it into `React.Fragment`. It may cause layout issues.
* If you want to use styling of a standard text input, add `form-input` class to an input.

## Custom validation rules

While building custom inputs, you may also want to create a custom validation rule. New validation rules can be defined with help of `customValidationFunction`, which is a part of theme configuration object.  

Let's consider an example with custom text input for entering geo coordinates. Input should check whether entered content is a valid coordinates format with a help of [coord-parser](https://www.npmjs.com/package/coord-parser) plugin. The parser function is being imported here by a following statement: `import parse from 'coord-parser'`

### How to declare the custom validation rules?

In a place where you define the [theme object](https://github.com/frontcraft/react-standalone-form/wiki/Theming) , which is given as a prop of [FormThemeProvider](https://github.com/frontcraft/react-standalone-form/wiki/Components-API#FormThemeProvider), add a customValidationFunction property, which should be a function that gets two arguments: a `value` - which is a value from an input and a `type` - which is an identifier for a rule that gives possibility to define as many rules as necessary. A content of this function should be a *switch* statement that operates on `type` argument and returns *false* when validation is successful or a `string` with a content of error message when validation is unsuccessful.

```js
customValidationFunction: (value, type) => {
  switch (type) {
    case 'coordinates':
      // Rule for coordinates input:
      try {
        parse(value)
        return false
      } catch (err) {
        return 'Incorrect coordinates format.'
      }

    default:
      return false
  }
},
```

### How to use the custom validation rules:

In a place, where you use the `setValue` function in your custom input (please refer to [Creating custom inputs](https://github.com/frontcraft/react-standalone-form/wiki/Advanced-usage#creating-custom-inputs) for more details), put `{ type: 'coordinates' }` as an optional, fourth argument:
```js
setValue(name, value, required, { type: 'coordinates' })
```

## Customizing notifications.

By default, **react-standalone-form** uses [react-toastify](https://www.npmjs.com/package/react-toastify) package to display the error messages. You can customize its behavior with a `toastContainerProps` property of a theme. This property can take all options mentioned in **react-toastify** documentation. See [theme object](https://github.com/frontcraft/react-standalone-form/wiki/Theming) for example.

Optionally, you can replace the *react-toastify* with any other notification plugin. Let's say you want to use the [notistack](https://www.npmjs.com/package/notistack) instead. Import it (`import { useSnackbar } from 'notistack'), then set it as a `errorNotificationFunc` property of theme configuration object in a following way:
```js
errorNotificationFunc: message => enqueueSnackbar(message, { variant: 'error' }),
```
`errorNotificationFunc` is a function that gets one argument - a content of a message.
