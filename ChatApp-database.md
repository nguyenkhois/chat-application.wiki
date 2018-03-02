### Google Authentication
| Google-Users  |               |              |              |              |
| ------------- |:-------------:|:------------:|-------------:|:------------:|
| **Properties**| **Data Types**|**Allow null**|**Max length**|**Validation**|
| uid           | string        |              |              | master key   |
| email         | string        | No           | 50           | Yes          |
| password      | string        | No           | 50           | a-z, A-Z, 0-9|

### Our database
| Users         |               |              |              |                                |
| ------------- |:-------------:|:------------:|-------------:|:------------------------------:|
| **Properties**| **Data Types**|**Allow null**|**Max length**|**Validation**                  |
| userId        | string        | No           |              | master key (get this key from Google-Users)|
| displayName   | string        | No           | 50           | a-z, A-Z, 0-9, äöå, ÄÖÅ        |
| phoneNumber   | number        | Yes          | 20           | 0-9                            |
| photoURL      | string        | Yes          | 200          |                                |
| isOnline      | boolean       | true/false   |              | No                             |

| Channels      |               |              |              |              |
| ------------- |:-------------:|:------------:|-------------:|:------------:|
| **Properties**| **Data Types**|**Allow null**|**Max length**|**Validation**|
| channelId     | number        | No           | 10           | master key   |
| channelName   | string        | No           | 50           | a-z, A-Z, 0-9|


| Messages      |               |              |              |              |
| ------------- |:-------------:|:------------:|-------------:|:------------:|
| **Properties**| **Data Types**|**Allow null**|**Max length**|**Validation**|
| messageId     | string        | No           | get by FB key| master key   |
| userId        | string        | No           |              | foreign key  |
| channelId     | number        | No           |              | foreign key  |
| content       | string        | No           | 200          | Yes          |
| timeStamp     | string        | No           | auto         | No           | 