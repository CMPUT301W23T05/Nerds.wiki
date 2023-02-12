

## Player
### Player Profile 
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Player can choose what info they wanna show| QR collector |
| Show Unique username | Account |
| Display Contact information | Username list |
| Edit palyers'personal info | Passwords list |
| | Total score  |


### Player list
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Display a list of players with related username | Player profile |
| View other player’s profile  | Account |
|  | Search |
|  | View |

### Username list
| Responsibilities | Collaborators |
| ------------- | ------------- |
| save all usernames have created by players | Account  |
|   | Privacy |
|  | Player profile  |
|  | System |
|  | Search |
|  | Player list |
|  | Player profile |

## QR
### QR collector
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Scan QR codes | System |
| Record Geolocation(YES/NO)  | Wallet  |
| Count numbers of QR code scanned | Photo camera  |
|  | Privacy |
|  | Geolocation |
|  | Map |
|  | QR code |

### Phone Camera
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Add QR code to wallet | QR code  |
| Scan a photo of the QR code  | Wallet  |
|  | QR collector  |
|  | Photo |

### QR code scorer
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Calculate the score of the QR cdoe | QR collector  |
|   | System  |


## System
### System
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Prompts QR collector for the photo of the object scanned | QR collector |
| Tell the user score of QR code | QR code scorer |
| Add QR score from scorer to total score | total score |
| Records hash of QR code | map |
| Save picture or not | Geolocation  |
| get geolocation info |  |