[](#top)
## I've broken this section down into three parts. Also Included are screen shots for each feature.

* [User Features](#user)
* [Admin Features](#admin)
* [Validation](#valid)

### User Features<a name = "user"></a>   
| Login | Register |
| ------| -------- |
| This page logs the user into the application.  | This page registers a new user. |
|![alt text](https://github.com/moranpatrick/ThirdYearProject/blob/master/design-doc-assets/login.png)| ![alt text](https://github.com/moranpatrick/ThirdYearProject/blob/master/design-doc-assets/register.png) |

<br />

| Vote For Track | Booking Enquiry |
| ------| -------- |
| The User can select any song to vote for.  | User fills out a form and an email will be automatically sent to the DJ|
|![alt text](https://github.com/moranpatrick/ThirdYearProject/blob/master/design-doc-assets/vote.png)| ![alt text](https://github.com/moranpatrick/ThirdYearProject/blob/master/design-doc-assets/booking.png) |

<br />

| Send Shout Out | Logout |
| ------| -------- |
| The user can send their name and shout out to the DJ | This logs the user out of the application. |
|![alt text](https://github.com/moranpatrick/ThirdYearProject/blob/master/design-doc-assets/shoutOut.png)| ![alt text](https://github.com/moranpatrick/ThirdYearProject/blob/master/design-doc-assets/profile.png) |

#### Automatic Sent Email
When the user enquirers about booking the DJ, they fill out a form and an email is automatically sent to the DJ. I achieved this using [PHP Mailer](https://github.com/PHPMailer/PHPMailer). PHP has a mail() function but I was unable to use this as I'm running wamp on localhost on my server.

| Send Email In App | View Email Recieved |
| ------| -------- |
|![alt text](https://github.com/moranpatrick/ThirdYearProject/blob/master/design-doc-assets/booking_email.png)  | ![alt text](https://github.com/moranpatrick/ThirdYearProject/blob/master/design-doc-assets/email.png)  |

[Top](#top)  
### Admin Features<a name = "admin"></a>   
| List of Voted Songs | List of Shout Outs |
| ------| -------- |
| View a list of voted songs in order from newest to oldest. | View a list of shout outs in order from newest to oldest. |
|![alt text](https://github.com/moranpatrick/ThirdYearProject/blob/master/design-doc-assets/adminVote.png)| ![alt text](https://github.com/moranpatrick/ThirdYearProject/blob/master/design-doc-assets/adminShout.png) |

<br />

| Delete | Filter|
| ------| -------- |
|The Admin can delete any shout out or voted for track. | Search through voted for tracks by using a filter. Genre, Artist or title|
|![alt text](https://github.com/moranpatrick/ThirdYearProject/blob/master/design-doc-assets/adminDelete.PNG)| ![alt text](https://github.com/moranpatrick/ThirdYearProject/blob/master/design-doc-assets/adminFilter.PNG) |

[Top](#top)  

### Validation<a name = "valid"></a>   
All forms in this application have validation, certain restrictions are in place in order to process the form.
###### Validation Restrictions
* Valid Email 
* Minimum Password length
* Passwords must Match 
* Some input must be required
* Max number of characters for shout out name and message

| Validation Example |
| ------------------ |
| ![alt text](https://github.com/moranpatrick/ThirdYearProject/blob/master/design-doc-assets/valid.PNG) |

[Top](#top)  
### Index
* [Home](https://github.com/moranpatrick/ThirdYearProject/wiki)
* [Introduction](https://github.com/moranpatrick/ThirdYearProject/wiki/Introduction)
* [System Requirements](https://github.com/moranpatrick/ThirdYearProject/wiki/System-Requirements)
* [Technologies Used and Why?](https://github.com/moranpatrick/ThirdYearProject/wiki/Technologies-Used)
* [Architecture of the Solution](https://github.com/moranpatrick/ThirdYearProject/wiki/Architecture-Of-The-Solution)
* [Design Methodology](https://github.com/moranpatrick/ThirdYearProject/wiki/Design-Methodology)
* [Future Development](https://github.com/moranpatrick/ThirdYearProject/wiki/Future-Development)
* [Known Bugs](https://github.com/moranpatrick/ThirdYearProject/wiki/Known-Bugs)
* [Conclusions](https://github.com/moranpatrick/ThirdYearProject/wiki/Conclusions)
* [References](https://github.com/moranpatrick/ThirdYearProject/wiki/References)
 