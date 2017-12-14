# MVP requirements
## v1
* As a TM I should be able to sign up to HTM-project using an invite link
* As a TM I should be able to see my guest list
* As a TM I should be able to sort my guest list
* As a HTM user I can get an invite link
## Data model
### Mentor
* Name
* Email
* Phone Number
* Suffix (Mr. Mrs.)
* Preferred Contact Method
* Birthdate
* Address
* Local Church
* Picture
### MentorGuest
* MeetingLocation
* MeetingTime
* Primary (boolean)
* LastContacted
### Guest
* Name
* Picture
* Address
* Email
* Phone Number
* Suffix (Mr. Mrs.)
* Preferred Contact Method
* Status
    * don't call now because their not happy at the moment
    * eager to learn!
* BlessingLevel
    * Acquainted
    * Holy Wined
    * Blessed
    * Complete 5 steps
* EducationLevel
    * Studied DP
    * Come to Program
    * 1 day workshop
    * 7 day workshop
    * IPEC
* Birthdate