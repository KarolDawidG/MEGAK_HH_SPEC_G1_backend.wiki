# Endpoint description
This endpoint is used to modify student’s personal data. Modification of data can be done only by a student, and it's possible only when the student is logged in (user is retrieved from the JWT cookie). If the user is not logged in, the response is status 401 unauthorized. 
# Method and URL
```PATCH student/student-profile```
## Request Body
```c
{
	"email": string, // User’s email adress
	"phoneNumber": string, // User’s phone numer
	"firstName": string,  // User’s first name
	"lastName": string,  // User’s last name
	"githubName": string, //User’s github login
	"bio": string, // Short bio information
	"expectedWorkType": workTypeEnum,  // Expected work type
	"targetWorkCity": string,  // Target work city
	"expectedContractType": contractTypeEnum,  // Expected contract type
	"expectedSalary": string,  // Expected salary
	"canTakeApprenticeship": boolean, // Can take apprenticeship
	"monthsOfCommercialExperience": string, // Months of commercial work experience
	"education": string, //Education description
	"workExperience": string, //Work experiance description
	"courses": string, // Training & courses
	"portfolioUrl": string [], //Url links to individual projects portfolio
	"bonusProjectUrl": string [] //Url links to team project
}
```
where:
* `workTypeEnum` can take the following values:
  * 0 = No Preferences
  * 1 = On Site
  * 2 = Relocation
  * 3 = Remote
  * 4 = Hybrid

* `contractTypeEnum` can take the following values:
  * 0 = No Preferences
  * 1 = UoP
  * 2 = B2B
  * 3 = UZorUoD

## Request Response

#### From the perspective of class-validator, field validation occurs for:
* First name
* Last name
* GitHub login
* Email (format correctness)
* Phone number (format correct )
* Preferred work location, aligned with the available choices
* Preferred contract type, aligned with the available choices
* Provided months of professional experience, which must be a non-negative integer
* Provided paths to individual projects, that must be valid URL addresses
* Provided paths to bonus projects, that must contain string "https://github.com" 
 
### Example Response in case of failed validation:
```json
{
  "message": [
    "email must be an email",
    "phoneNumber must be a valid phone number",
    "firstName should not be empty",
    "lastName should not be empty",
    "githubName should not be empty",
    "each value in portfolioUrl must be a URL address",
    "each value in bonusProjectUrl must contain a https://github.com string",
    "expectedWorkType must be one of the following values: 0, 1, 2, 3, 4",
    "expectedContractType must be one of the following values: 0, 1, 2, 3",
    "monthsOfCommercialExperience must be an integer number"
  ],
  "error": "Bad Request",
  "statusCode": 400
}
```

#### Additionally, the following checks are performed:
* Whether a user with the given email address already exists in the database; if so, it returns:
```json
{
  "message": "Użytkownik o podanym adresie email już istnieje.",
  "error": "Not Acceptable",
  "statusCode": 406
}
```
* Whether the provided GitHub account exists on GitHub; if not, it returns:
```json
{
  "message": "Użytkownik Github z loginem: someRandomLogin nie istnieje",
  "error": "Not Found",
  "statusCode": 404
}
```
* Whether the provided GitHub account is unique in the database; if not, it returns:
```json
{
  "message": "Użytkownik Github z loginem: someExistingLogin już istnieje w bazie",
  "error": "Not Acceptable",
  "statusCode": 406
}
```
* Whether the user account is active; if not, it returns:
```json
{
  "message": "Konto użytkownika jest nieaktywne",
  "error": "Not Acceptable",
  "statusCode": 406
}
```
* Whether the user has a role in the system that allows access to the page; if not, it returns:
```json
{
  "message": "Użytkownik ma przypisaną rolę, która nie pozwala na podgląd tej strony",
  "error": "Not Acceptable",
  "statusCode": 406
}
```
* In case of a server error:
```json
{
	"message": "Internal Server Error",
	"statusCode": 500
}
```

### Example Response, if the fields provided for the update are correctly updated
```json
{
  "isSuccess": true,
  "message": "All affected records have been successfully updated"
}
```

## Usage exmaple
* URL: /student/student-profile
* Method: PATCH
* Request Body:
```json
{
	"email": "example@exampl.com",
	"phoneNumber": "+48 666-666-666",
	"firstName": "John",
	"lastName": "Doe",
	"githubName": "ssss",
	"bio": "Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua",
	"expectedWorkType": "2",
	"targetWorkCity": "Crocow",
	"expectedContractType": "1",
	"expectedSalary": "1000",
	"canTakeApprenticeship": true,
        "monthsOfCommercialExperience": "5",
	"education": "Sit amet risus nullam eget felis eget nunc. Enim nunc faucibus a pellentesque sit amet porttitor eget dolor. Sit amet justo donec enim. Aliquet risus feugiat in ante metus dictum at. Eu mi bibendum neque egestas congue quisque egestas diam. Nibh venenatis cras sed felis eget velit. Viverra orci sagittis eu volutpat odio facilisis",
	"workExperience": "Adipiscing diam donec adipiscing tristique risus. Risus ultricies tristique nulla aliquet enim tortor at. Ullamcorper dignissim cras tincidunt lobortis feugiat vivamus. Magna fermentum iaculis eu non diam. Ipsum a arcu cursus vitae congue mauris rhoncus aenean. Egestas pretium aenean pharetra magna ac placerat vestibulum lectus. Donec enim diam vulputate ut pharetra sit amet. Ipsum dolor sit amet consectetur adipiscing elit pellentesque habitant. Quam elementum pulvinar etiam non quam. Quis vel eros donec ac odio tempor. Ultrices dui sapien eget mi proin sed libero enim sed. Gravida rutrum quisque non tellus orci. Netus et malesuada fames ac turpis egestas maecenas. Interdum consectetur libero id faucibus. Suspendisse ultrices gravida dictum fusce ut. Metus dictum at tempor commodo. Auctor elit sed vulputate mi sit. A scelerisque purus semper eget duis at tellus at urna. Vitae congue eu consequat ac felis donec et odio pellentesque. Fusce ut placerat orci nulla pellentesque dignissim enim sit amet.",
	"courses": "course1, course2, course3, ……………………………………, course n",
	"portfolioUrl": [
		"https://example.com/url_1",
		"https://example.com/url_2",
		"https://example.com/url_3"
	],
	"bonusProjectUrl": [
		"https://github.com/project_BE",
		"https://github.com/project_FE"
	]
}
```
* Response:
```json
{
  "isSuccess": true,
  "message": "All affected records have been successfully updated"
}
```