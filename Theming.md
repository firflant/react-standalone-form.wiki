### Theme configuration

React-standalone-form has its own default theme provided by `FormThemeProvider`. You must wrap your entire app, or at least part where you plan to use forms to let them work. Any parameter in a theme can be overridden by a custom value. Check _Default theme structure_ to see available parameters. To customize your own theme, pass an  object to `theme` prop like on example.

#### Example. Change primary color and input height:
```jsx
<FormThemeProvider theme={{ colors: { accent: 'blue' }, sizes: { inputHeight: 30 } }}>
```

### Default theme structure

```js
{
  sizes: {
    inputHeight: 40,
    inputWidth: '100%',
    inputGutterBottom: 30,
    inputSidePaddings: 10,
    labelGutterBottom: 10,
    narrowInputWidth: 140,
    inlineLabelWidth: 130,
    borderRadius: 0,
    borderWidth: 1,
    formRowGutter: 50,
    formActionsDistance: 60,
    onlyBottomBorder: false,
    moveAddonToLeft: false,
    addonSpacing: 10,
  },
  colors: {
    accent: '#1fc59c',
    inputText: '#3d4348',
    inputBorder: '#e6edf4',
    inputBg: 'white',
    inputFocusShadow: 'none',
    label: 'inherit',
    fill: '#e6edf4',
    placeholder: '#c3d4e4',
    success: '#00a651',
    error: '#e50038',
  },
  typography: {
    inputFontSize: 16,
    inputFontWeight: 'normal',
    labelFontSize: 14,
    labelFontWeight: 'normal',
    helpFontSize: 12,
  },
  breakpoints: {
    xs: 0,
    sm: '768px',
    md: '1000px',
    lg: '1400px',
  },
  textLabels: {
    formInvalid: 'Form contains errors. Check all fields.',
    requiredField: 'This field is required.',
    minChars: 'This field should have at least :length: characters.',
    passwordInvalid: 'Password should be at least 6 characters long.',
    emailInvalid: 'This is not a valid email address.',
    urlInvalid: 'This is not a valid URL.',
    phoneInvalid: 'This is not a valid phone number.',
    postCodeInvalid: 'This is not a valid postal code.',
    jsonInvalid: 'Enter a valid JSON.',
  },
  toastContainerProps: {
    hideProgressBar: true,
    autoClose: 5000,
  },
  errorNotificationFunc: message => toast.error(message),
  customValidationFunction: (value, type) => false,
}
```

## Custom component as a button

Common elements in forms are buttons. This package focuses on forms, but provides you a default styled button that corresponds to global theme. However, you may like to use your own `Button` component that appears in other places of the app.

There are two components in react-standalone-form where button element is used. Let's discuss them on examples below. 


### Custom submit button

If you want to use equivalent of following example as a submit button

```jsx
<MyButton variant='primary' size='large'>Submit</MyButton>
```

the code will go like this:

```jsx
<FormButton
  component={MyButton}
  variant='primary'
  size='large'
  callback={fields => console.log(fields)}
>Submit</FormButton>
```
You can pass here any props that are required to style MyButton correctly.

### Custom "Add more" button in MultiFormInput

Similar approach is introduced for "Add more" button in `MultiFormInput`, but you need to use different method to pass props and button label.

The equivalent of

```jsx
<MyButton variant='light' size='small'>Add another job</MyButton>
```

will work as this: 

```jsx
<MultiFormInput
  name='career'
  label='My job experience'
  form={SingleJobForm}
  moreComponent={myButton}
  moreComponentProps={{ variant: 'light', size='small' }}
  moreLabel='Add another job'
/>
