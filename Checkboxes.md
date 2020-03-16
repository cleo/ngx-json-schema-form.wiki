This form type can never be required. 

| Property    | Value       | Use         | Example     |
| ----------- | ----------- | ----------- | ----------- |
|*type|"boolean"|Indicates that the schema object should be rendered as a checkbox.|`"type": "boolean"`|
|*name|String|The corresponding label for the form element.|`"name": "Form Display Name"`|
|helpText|String|Will display as an information icon next to the form element. The provided string will display when the user hovers over the icon.|`"helpText": "This is help text that can be very long."`|
|tooltip|String|The tooltip that will display when hovering over the form element.|`"tooltip": "Tool tip for the form element."`|
|default|boolean|The default value that should be in the input.|`"default": true`|
|isReadOnly|boolean|This property indicates that the input control cannot be changed by the user. Any data within a readonly field will not be returned upon form submission.|`"isReadOnly": true`|
|isHidden|boolean|This flag will hide the element from view of the user. However, this can still be programmatically set.|`"isHidden": true`|
|* = required property|


**Example**
```
"sync": {
    "type": "boolean",
    "name": "Synchronize photos"
}
```

## [Revision History](https://github.com/cleo/ngx-json-schema-form/blob/master/CHANGELOG.md)
### 2.0.0
* **Enhancement:** Added the ability to make a control readonly
* **Enhancement:** Added the ability to hide a form control

### [1.0.0](https://github.com/cleo/ngx-json-schema-form/releases/tag/1.0.0)
* **Enhancement:** Added the basic checkbox functionality