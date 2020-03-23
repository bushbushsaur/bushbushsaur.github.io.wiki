# libs / formjs.js / `formJSPro()`
## Overview
`formJSPro()` styles forms nicely and parses quizzes easily. It can be used for many things.
## Requires
`formJSPro()` requires that jQuery is loaded first.
## Usage
###### HTML
```HTML
<form formjspro>...</form>
```
*To create a quiz, use this format for input elements:*
``` HTML
<input type="text" answers="(semicolon-seperated-answers)" required>
```
###### JavaScript
``` javascript
formJSPro()
```
## What It Does
This will style your forms and quizzes nicely. Any elements with a `required` attribute will be shown as "incorrect" until they have at least one character. This also disables all fields after the form is submitted. Any input elements with an `answers` attribute will be checked.