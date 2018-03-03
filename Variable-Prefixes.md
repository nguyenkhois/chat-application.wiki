### Overview
| [FORMS](https://github.com/nguyenkhois/chat-application/wiki/_new#on-forms)             |              |
|---------          |:------:      |
| **HTML elements** | **Prefixes** |
| `<input>`         | txt_         |
| `<textarea>`      | txt_         |
| `<button>`        | btn_         |
| `<form>`          | frm_         |

| [CODE](https://github.com/nguyenkhois/chat-application/wiki/_new#in-js-code)          |              |
|---------      |:------:      |
| **Variables** | **Prefixes** |
| HTML element  | ele_         |
| String        | str_         |

View below details of examples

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