# Endpoint description

This endpoint takes a parameter - the student's id, for whom we want to retrieve data. 

# Method & URL
```GET /student/student-profile/:id```

***

Firstly, it checks whether a student with the provided id exists in the database. 
If not, it returns:
```json
{
	"message": "User with the specified id not found.",
	"error": "Not Found",
	"statusCode": 404
}
```
If the student is found, it retrieves the student from the database and returns:
```c

{
	"studentDetails": {} //Object with student details
}
```
Whereas, in case of a server error:
```json
{
	"message": "Internal Server Error",
	"statusCode": 500
}
```

## Request Response
```c
{
	"studentDetails": {
		"student_FIRST_NAME": string,
		"student_LAST_NAME": string,
		"student_PHONE_NUMBER": string,
		"student_GITHUB_USERNAME": string,
		"student_BIO": string,
		"student_EXPECTED_WORK_TYPE": workTypeEnum,
		"student_TARGET_WORK_CITY": string,
		"student_CONTRACT_TYPE": contractTypeEnum,
		"student_EXPECTED_SALARY": number,
		"student_CAN_TAKE_APPRENTICESHIP": boolean,
		"student_MONTHS_OF_COMMERCIAL_EXPERIENCE": number,
		"student_EDUCATION": string,
		"student_WORK_EXPERIENCE": string,
		"student_COURSES": string,
		"user_EMAIL": string,
		"bonusProjectUrls": string,
		"portfolioUrls": string,
                "courseCompletion": number,
		"courseEngagement": number,
		"projectDegree": number,
		"teamProjectDegree": number
	}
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

## Usage exmaple
* URL: //student/student-profile/:id
* Method: GET
* Response:
```json
{
	"studentDetails": {
		"student_FIRST_NAME": "John",
		"student_LAST_NAME": "Doe",
		"student_PHONE_NUMBER": "+48 666-666-666",
		"student_GITHUB_USERNAME": "ssss",
		"student_BIO": "Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua",
		"student_EXPECTED_WORK_TYPE": "2",
		"student_TARGET_WORK_CITY": "Crocow",
		"student_CONTRACT_TYPE": "1",
		"student_EXPECTED_SALARY": 1000,
		"student_CAN_TAKE_APPRENTICESHIP": 1,
		"student_MONTHS_OF_COMMERCIAL_EXPERIENCE": 5,
		"student_EDUCATION": "Sit amet risus nullam eget felis eget nunc. Enim nunc faucibus a pellentesque sit amet porttitor eget dolor. Sit amet justo donec enim. Aliquet risus feugiat in ante metus dictum at. Eu mi bibendum neque egestas congue quisque egestas diam. Nibh venenatis",
		"student_WORK_EXPERIENCE": "Adipiscing diam donec adipiscing tristique risus. Risus ultricies tristique nulla aliquet enim tortor at. Ullamcorper dignissim cras tincidunt lobortis feugiat vivamus. Magna fermentum iaculis eu non diam. Ipsum a arcu cursus vitae congue mauris rhoncus aenean. Egestas pretium aenean pharetra magna ac placerat vestibulum lectus. Donec enim diam vulputate ut pharetra sit amet. Ipsum dolor sit amet consectetur adipiscing elit pellentesque habitant. Quam elementum pulvinar etiam non quam. Quis vel eros donec ac odio tempor. Ultrices dui sapien eget mi proin sed libero enim sed. Gravida rutrum quisque non tellus orci. Netus et malesuada fames ac turpis egestas maecenas. Interdum consectetur libero id faucibus. Suspendisse ultrices gravida dictum fusce ut. Metus dictum at tempor commodo. Auctor elit sed vulputate mi sit",
		"student_COURSES": "course1, course2, course3, …., course n",
		"user_EMAIL": "example@exampl.com",
		"bonusProjectUrls": "https://github.com/project_BE,https://github.com/project_FE",
		"portfolioUrls": "https://example.com/url1,https://example.com/url2,https://example.com/url3,https://example.com/url4,https://forexample.com/url1,https://forexample.com/url2,https://forexample.com/url3",
                "courseCompletion": 4,
		"courseEngagement": 4,
		"projectDegree": 3,
		"teamProjectDegree": 4
	}
}
```




