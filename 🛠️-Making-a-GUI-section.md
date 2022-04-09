## `ygui.buildGUIsection(fields, container)`
- `fields`: An array of field objects (see below).
- `container`: a DOM element which the GUI will be inserted into.

Returns an Object, with each input's `id` as a key, and the DOM element itself as the corresponding value.

## Field objects
Structured like:
```
{
  id: "input id",
  label: "label text",
  type: "input type",
  attr: {  },
  options: ["opt1", "opt2"] // only for select type
}
```
- `id`: DOM id of the input element to be created
- `label`: label text
- `type`: field type: can be any valid HTML `input` `type`, or `select`. If `select`, specify `options` parameter (an array of strings, the options).
- `attr`: an object containing attributes for the input element to be created. For example, value, min, max, step...