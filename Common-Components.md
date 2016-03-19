# Common Components
A list of common components and how to use them

## Input fields
Need an input field? Use `Input` from `frontend/src/js/common/input.jsx`. The basic styling is fixed, but the width, height and display type can be passed in as props, as well as any other valid jsx attribute for the `input` tag.
```html
<Input type='text' placeholder='Type here ...'/>
<Input width='80%' display='block' type='number'/>
<Input height='2em' display='inline' type='submit'/>
```
