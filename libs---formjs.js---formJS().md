# libs / formjs.js / `formJS()`
## Overview
`formJS()` is a simple function that creates forms and quizzes with JavaScript.
## Requires
`formJS()` requires jQuery to run.
## Usage
#### JavaScript
```javascript
formJS(title,[items])
```
###### An input box that has no correct answer and has `type="text"` can be written like this as an item:
#### JavaScript
```javascript
{
q: "(question/label)",
tooltip: "(tip inside input box)"
}
```
###### An input box that has correct answers and has `type="text"` can be written like this as an item:
#### JavaScript
```javascript
{
q: "(question/label)",
a: "(semicolon-separated-answers)",
tooltip: "(tip inside input box)"
}
```
###### Anything else can be written like this as an item:
```javascript
"(HTML code)"
```
## What It Does
The code above creates a form with the `formjspro` property and returns it as a jQuery collection.
## Example
###### JavaScript
```javascript
formJS("Math Quiz",[
  {q: "Your Name"},
  {q: "2 + 2 = ",a: "4;four"},
  {q: "3 * 4 = ",a: "12;twelve"}
]).appendTo("body");
```