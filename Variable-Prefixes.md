## OVERVIEW
* [JavaScript Style Guide and Coding Conventions](https://www.w3schools.com/js/js_conventions.asp)
* [JavaScript Performance](https://www.w3schools.com/js/js_performance.asp)
   > Accessing the HTML DOM is very slow, compared to other JavaScript statements.If you expect to access a DOM element several times, access it once, and use it as a local variable.
* Prefixes

| [FORMS](https://github.com/nguyenkhois/chat-application/wiki/_new#on-forms)             |              |
|---------          |:------:      |
| **HTML elements** | **Prefixes** |
| `<input>`         | txt_         |
| `<textarea>`      | txt_         |
| `<button>`        | btn_         |
| `<form>`          | frm_         |
| `<table>`         | tb_          |
| `<a>`             | lnk_         |
| display area      | dsp_         |

| [CODE](https://github.com/nguyenkhois/chat-application/wiki/_new#in-js-code)          |              |
|---------      |:------:      |
| **Variables** | **Prefixes** |
| HTML element  | ele_         |
| String        | str_         |
| Object        | obj_         |
| Array         | arr_         |

View below details of descriptions

## DESCRIPTIONS
### On forms
* `<input>, <textarea>`: txt_
```
<input type="text" id="txtFirstName">
```
* `<button>`: btn_
```
<button type="button" id="btnSignIn">Sign in here</button>
```
* `<form>`: frm_
```
<form id="frmSignIn" action="#"></form>
```

### In JS code
* HTML element: ele_
* String variable: str_
```
let eleEmail = $("#txtEmail");
let elePassword = $("#txtPassword");

eleEmail.focus(); //focus to the HTML form element "txtEmail"
elePassword.val(""); //clear this field
```