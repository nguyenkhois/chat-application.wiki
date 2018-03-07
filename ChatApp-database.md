### Google Authentication
| Google-Users  |               |              |              |              |
| ------------- |:-------------:|:------------:|-------------:|:------------:|
| **Properties**| **Data Types**|**Allow null**|**Max length**|**Validation**|
| uid           | string        |              | Auto         | master key   |
| email         | string        | No           | 6->50        | Yes          |
| password      | string        | No           | 6->50        | a-z, A-Z, 0-9|

### Our database
| Users         |               |              |              |                                |
| ------------- |:-------------:|:------------:|-------------:|:------------------------------:|
| **Properties**| **Data Types**|**Allow null**|**Max length**|**Validation**                  |
| userId        | string        | No           |              | master key (get this key from Google-Users)|
| displayName   | string        | No           | 3->50        | a-z, A-Z, 0-9, äöå, ÄÖÅ        |
| phoneNumber   | number        | Yes          | 6->20        | 0-9                            |
| photoUrl      | string        | Yes          | 10->200      |                                |
| isOnline      | boolean       | true/false   |              | No                             |

| Channels      |               |              |              |              |
| ------------- |:-------------:|:------------:|-------------:|:------------:|
| **Properties**| **Data Types**|**Allow null**|**Max length**|**Validation**|
| channelId     | number        | No           | 10           | master key   |
| channelName   | string        | No           | 50           | a-z, A-Z, 0-9|
| defaultChannel| boolean       | true/false   |              | No           |


| Messages      |               |              |              |              |
| ------------- |:-------------:|:------------:|-------------:|:------------:|
| **Properties**| **Data Types**|**Allow null**|**Max length**|**Validation**|
| messageId     | string        | No           | get by key() | master key   |
| userId        | string        | No           |              | foreign key  |
| channelId     | number        | No           |              | foreign key  |
| content       | string        | No           | 1->200       | Yes          |
| timeStamp     | string        | No           | Auto         | No           | 
| displayName   | string        | No           | 3->50        | a-z, A-Z, 0-9, äöå, ÄÖÅ|