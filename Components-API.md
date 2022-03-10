* [Form](#Form)
* [Inputs](#Inputs)
  * [Checkbox](#Checkbox)
  * [Checkboxes](#Checkboxes)
  * [ImageSelect](#ImageSelect)
  * [ImageUpload](#ImageUpload)
  * [Input](#Input)
  * [Fieldgroup](#Fieldgroup)
  * [MultiImageUpload](#MultiImageUpload)
  * [MultiSelect](#MultiSelect)
  * [Radio](#Radio)
  * [Select](#Select)
  * [Slider](#Slider)
  * [Switch](#Switch)
  * [Switches](#Switches)
  * [TextArea](#TextArea)
* [Various](#Various)
  * [FormThemeProvider](#FormThemeProvider)
  * [FormButton](#FormButton)
  * [FormActions](#FormActions)
  * [FormRow](#FormRow)
  * [Compound](#Compound)


## Form

Initiates a form context and stores the whole form state. You must wrap all
Inputs into a Form to let them work.

| Prop                 | Type       | Description                                             |
|----------------------|------------|---------------------------------------------------------|
| fields               | *array*    | Names of all fields prescribed for a form.              |
| mandatory            | *array*    | Names of fields that should be mandatory.               |
| allMandatory         | *bool*     | Sets all fields as mandatory.                           |
| onChange             | *function* | Function to run on each fields change.                  |
| runOnChangeInitially | *bool*     | Runs onChange function also on initial render.          |
| onEnterPress         | *function* | Submit function called when pressing enter within input.|
| component            | *node*     | Replace <form> with another HTML tag or component.      |
| className            | *string*   | Give form element a class.                              |


## Inputs

#### Common input props

These props are available for all inputs.

| Prop           | Type          | Description                                  |
|----------------|---------------|----------------------------------------------|
| name           | *string*      | Field identifier unique for a form.          |
| label          | *string*      | Field label.                                 |
| initialValue   | *bool/string* | Default value of a field.                    |
| help           | *string*      | Text displayed under a field.                |
| noBottomGutter | *bool*        | Disables the bottom margin.                  |
| inlineLabel    | *bool*        | Move label from top to left.                 |
| disabled       | *bool*        | Turns off the interaction with field.        |
| className      | *string*      | Give input control wrapper a class.          |


### Checkbox

A single checkbox that operates on a boolean value.

[Example](https://codesandbox.io/s/lllynl7kyq)

| Prop         | Type          | Description                                   |
|--------------|---------------|-----------------------------------------------|
| text         | *string*      | Text for checkbox.                            |
| small        | *bool*        | Makes checkbox text smaller.                  |

> Inherits [common input props](#common-input-props).


### Checkboxes

A list of checkboxes, where user can pick many options.

[Example](https://codesandbox.io/s/lllynl7kyq)

| Prop         | Type       | Description                                      |
|--------------|------------|--------------------------------------------------|
| options      | *array*    | Available options: `{ label, value }` or `string`|
| small        | *bool*     | Makes checkbox text smaller.                     |
| inline       | *bool*     | Displays all options in one line.                |

> Inherits [common input props](#common-input-props).


### ImageSelect

A list of selectable options, where each one is represented by an image and text.

[Example](https://codesandbox.io/s/6216wm1om3)

| Prop         | Type       | Description                                      |
|--------------|------------|--------------------------------------------------|
| options      | *array*    | Available options: `{ image, label, value }`     |
| multiple     | *bool*     | Allow selecting multiple values.                 |

> Inherits [common input props](#common-input-props).


### ImageUpload

Widget for a single image upload. Displays current image as a thumbnail.

[Example](https://codesandbox.io/s/5wrp1q801x)

| Prop         | Type          | Description                                   |
|--------------|---------------|-----------------------------------------------|
| placeholder  | *string*      | Replaces the word *image* on labels           |

> Inherits [common input props](#common-input-props).


### Input

A standard input field. Can be one of following types: `text`, `email`,
`password`, `url`, `tel`, `number`, `search`, `file`, `date`, `datetime-local`,
`month`, `week`, `time`, `postcode`.

[Example](https://codesandbox.io/s/y7qpq8rj4v)

| Prop         | Type          | Description                                   |
|--------------|---------------|-----------------------------------------------|
| type         | *string*      | One of types from above. `text` by default.   |
| placeholder  | *string*      | Displayed when value is empty.                |
| min          | *number*      | Minimum characters.                           |
| accept       | *string*      | Limit allowed file mime types for file input. |
| addon        | *node*        | Decorates a field with a symbol, unit etc.    |
| narrow       | *bool*        | Decreases input width                         |
| large        | *bool*        | Increases input height                        |

> Inherits [common input props](#common-input-props).


### Fieldgroup

Makes possible to build a nested form structure. Put form into another form to
create a multivalue field group.

[Example](https://codesandbox.io/s/438j7x33w9)

| Prop               | Type          | Description                             |
|--------------------|---------------|-----------------------------------------|
| fields             | *array*       | Names of inputs in a group.             |
| moreLabel          | *string*      | Custom label for *add more* button.     |
| moreComponent      | *node*        | Replace the default more button.        |
| moreComponentProps | *object*      | Props for custom more button component. |
| deleteIcon         | *node*        | Replace the default delete icon.        |

> Inherits [common input props](#common-input-props).


### MultiImageUpload

Allows to upload whole gallery of images.

[Example](https://codesandbox.io/s/multiimageupload-so6kt)

| Prop               | Type          | Description                             |
|--------------------|---------------|-----------------------------------------|
| columns            | *number*      | Maximum amount of columns in grid.      |

> Inherits [common input props](#common-input-props).


### MultiSelect

A multiple select dropdown.

[Example](https://codesandbox.io/s/2pmvv14nqp)

| Prop         | Type          | Description                                   |
|--------------|---------------|-----------------------------------------------|
| options      | *array*    | Available options: `{ label, value }` or `string`|
| placeholder  | *string*      | Displayed when value is empty.                |
| addon        | *node*        | Decorates a field with a symbol, unit etc.    |
| narrow       | *bool*        | Decreases input width                         |
| large        | *bool*        | Increases input height                        |

> Inherits [common input props](#common-input-props).


### Radio

A list of options, where user can pick only one.

[Example](https://codesandbox.io/s/jl21lkvl53)

| Prop         | Type       | Description                                      |
|--------------|------------|--------------------------------------------------|
| options      | *array*    | Available options: `{ label, value }` or `string`|
| small        | *bool*     | Makes radio text smaller.                        |
| inline       | *bool*     | Displays all options in one line.                |

> Inherits [common input props](#common-input-props).


### Select

A select dropdown, where user can pick only one option.

| Prop         | Type       | Description                                      |
|--------------|------------|--------------------------------------------------|
| options      | *array*    | Available options: `{ label, value }` or `string`|
| small        | *bool*     | Makes radio text smaller.                        |
| inline       | *bool*     | Displays all options in one line.                |

> Inherits [common input props](#common-input-props).


### Slider

A range input where user chooses a value by moving a dot on a trail.

[Example](https://codesandbox.io/s/o764r3mxxy)

| Prop         | Type       | Description                                      |
|--------------|------------|--------------------------------------------------|
| min          | *number*   | Minimal value.                                   |
| max          | *number*   | Maximal value.                                   |
| step         | *number*   | Interval between available values.               |
| unit         | *string*   | Displayed unit.                                  |

> Inherits [common input props](#common-input-props).


### Switch

A single switcher that can be a visual alternative for checkbox. Operates on a
boolean value.

[Example](https://codesandbox.io/s/9oml9y962w)

| Prop         | Type          | Description                                   |
|--------------|---------------|-----------------------------------------------|
| text         | *string*      | Text for a switch.                            |
| small        | *bool*        | Makes switch text smaller.                    |

> Inherits [common input props](#common-input-props).


### Switches

A list of switches, where user can pick many options.

[Example](https://codesandbox.io/s/9oml9y962w)

| Prop         | Type          | Description                                   |
|--------------|---------------|-----------------------------------------------|
| options      | *array*    | Available options: `{ label, value }` or `string`|
| small        | *bool*        | Makes switch text smaller.                    |

> Inherits [common input props](#common-input-props).


### TextArea

Multiple rows input for entering longer paragraphs of text.

[Example](https://codesandbox.io/s/rw5lm3nz5m)

| Prop         | Type          | Description                                   |
|--------------|---------------|-----------------------------------------------|
| rows         | *number*      | Initial amount of rows.                       |
| placeholder  | *string*      | Displayed when value is empty.                |
| addon        | *node*        | Decorates a field with a symbol, unit etc.    |
| min          | *number*      | Minimum characters.                           |
| narrow       | *bool*        | Decreases input width                         |
| large        | *bool*        | Increases input height                        |

> Inherits [common input props](#common-input-props).


## Various

### FormThemeProvider

A wrapper to entire app that provides default theme context, that can be overridden with custom values. 

See [Theming section](https://github.com/frontcraft/react-standalone-form/wiki/Theming).


| Prop             | Type      | Description                                   |
|------------------|-----------|-----------------------------------------------|
| theme            | *object*  | Overrides for default theme.                  |
| noToastContainer | *bool*    | Disables built in toast notification system.  |

### FormButton

A button to submit current form state.

[Example](https://codesandbox.io/s/0x2p6zm37w)

| Prop                 | Type          | Description                                         |
|----------------------|---------------|-----------------------------------------------------|
| onClick              | *function*    | Callback function to submit a form                  |
| component            | *node*        | Custom component to be used as a button.            |
| loading              | *bool*        | Puts button into loading state.                     |
| reset                | *bool*        | Resets all form values after submit.                |
| suppressErrorMessage | *bool*        | Prevents showing error message when form is invalid.|

### FormActions

A wrapper for form action buttons that puts them in one line and set additional
whitespace.

| Prop         | Type          | Description                                   |
|--------------|---------------|-----------------------------------------------|
| align        | *string*      | Justify element to `left` or `right`.         |

### FormRow

A wrapper to put multiple form items into one line. By default, for the purpose
of better RWD experience, it keeps a column layout for mobile devices.

| Prop           | Type        | Description                                   |
|----------------|-------------|-----------------------------------------------|
| mobile         | *bool*      | Keeps row layout also for mobile devices.     |
| noBottomGutter | *bool*      | Disables bottom margin.                       |
| className      | *string*    | Allows to set additional classes.             |


### Compound

Combines multiple inputs and eg. button into a condensed composition. A good
example of usage is a subscribe box or a search input.
