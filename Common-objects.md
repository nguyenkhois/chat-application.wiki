# Common objects
| Object                              | Created by        | Used by      | Removed by   | Notes        |
| ----------------------------------- |:-----------------:|:------------:|:------------:|:------------:|
| localStorage.chatappCurrentUserInfo | Sign in - Sign up | Chat app     | Sign out     | HTML5 web storage |
| localStorage.chatappChannelId       | Chat app          | Chat app     | Sign out     | HTML5 web storage |

## localStorage.chatappCurrentUserInfo
This object stores the current user information into localStorage and reuse in app without query again from Firebase database. The object structure is below (JSON):
```
let objCurrentUserInfo = {userId: "XyZadCdF12zasLP",
                          displayName: "Maria",
                          phoneNumber: "0793098125",
                          photoUrl: "http://www.none.com/photo.jpg"};
```

* Sign in and Sign up: create this object chatappCurrentUserInfo into the localStorage
* Chat main page: uses this object for viewing or editing the current user information
* Sign out: clear this object out the client