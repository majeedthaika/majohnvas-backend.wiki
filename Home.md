**POST /students.json (not working unless logged in yet) - create new student**

payload: {
  "student": {
    "email": "bossy123@gmail.com",
    "password": "123456"
  }
}

response: {
  "id": 427928627,
  "first_name": null,
  "last_name": null,
  "created_at": "2017-03-26T07:35:02.115Z",
  "updated_at": "2017-03-26T07:35:02.125Z",
  "email": "bossy123@gmail.com"
}

**POST /teachers.json (not working unless logged in yet) - create new teacher**

payload: {
  "teacher": {
    "email": "piti@gmail.com",
    "password": "123456"
  }
}

response: {
  "id": 121730573,
  "first_name": null,
  "last_name": null,
  "created_at": "2017-03-26T08:15:03.897Z",
  "updated_at": "2017-03-26T08:15:03.904Z",
  "email": "piti@gmail.com"
}

**GET    /students/check_signed_in.json (student only)**

response: {"success":true}

**POST   /students/api_sign_in.json (student only)**

payload: {
  "student": {
    "email": "mj@b.c", 
    "password": "123456"
  }
}

response: {"success":true}

**DELETE /students/api_sign_out.json (student only)**

response: {"success":true,"status":"unauthorized"}

**GET    /teachers/check_signed_in.json (teacher only)**

response: {"success":true}

**POST   /teachers/api_sign_in.json (teacher only)**

payload: {
  "teacher": {
    "email": "kanat@mahidol.edu", 
    "password": "123456"
  }
}

response: {"success":true}

**DELETE /teachers/api_sign_out.json (teacher only)**

response: {"success":true,"status":"unauthorized"}

**POST   /courses/join.json (student only) - join a course**

payload: {
  "course_code": "YJETJ"
}

response: {
  "course_code": "YJETJ",
  "teacher_id": 173817883,
  "created_at": "2017-03-25T19:43:52.027Z",
  "updated_at": "2017-03-25T19:43:52.027Z",
  "name": "WebApp"
}

**POST   /courses.json (teacher only) - make new course**

payload: {
  "name": "WebApp"
}

response: {
  "course_code": "WSEXC",
  "name": "WebApp",
  "teacher_id": 173817883,
  "created_at": "2017-03-26T08:24:34.084Z",
  "updated_at": "2017-03-26T08:24:34.084Z",
  "url": "http://localhost:3000/courses/WSEXC.json"
}

**GET   /courses.json (teacher/student) - if teacher, show courses created. if student, show courses joined.**

response: [{"course_code":"YJETJ","name":"WebApp","teacher_id":173817883,"created_at":"2017-03-25T19:43:52.027Z","updated_at":"2017-03-25T19:43:52.027Z","url":"http://localhost:3000/courses/YJETJ.json"},{"course_code":"FZZLH","name":"IntPro","teacher_id":439886304,"created_at":"2017-03-25T19:49:32.188Z","updated_at":"2017-03-25T19:49:32.188Z","url":"http://localhost:3000/courses/FZZLH.json"}]

**GET   /courses/<course_code>.json (teacher/student) - get specific course details (if authorized - teacher who created the course or student who joined)**

response: {"course_code":"YJETJ","name":"WebApp","teacher_id":173817883,"created_at":"2017-03-25T19:43:52.027Z","updated_at":"2017-03-25T19:43:52.027Z","url":"http://localhost:3000/courses/YJETJ.json"}

**GET   /courses/<course_code>/posts.json (teacher/student) - get all posts in course.**

response: [{"id":15,"title":"Foo","content":"Bar","course_code":"YJETJ","author_id":977328755,"author_type":"Student","created_at":"2017-03-26T06:15:51.709Z","updated_at":"2017-03-26T06:15:51.709Z"},{"id":16,"title":"Foo","content":"Bar","course_code":"YJETJ","author_id":173817883,"author_type":"Teacher","created_at":"2017-03-26T06:24:24.621Z","updated_at":"2017-03-26T06:24:24.621Z"},{"id":17,"title":"Foo","content":"Bar","course_code":"YJETJ","author_id":173817883,"author_type":"Teacher","created_at":"2017-03-26T06:24:46.601Z","updated_at":"2017-03-26T06:24:46.601Z"}]

**GET   /courses/<course_code>/posts/<post_id>.json (teacher/student) - get specific post in course.**

response: {"id":1,"title":"hello","content":"world","course_code":"FZZLH","author_id":173817883,"author_type":"Teacher","created_at":"2017-03-25T21:01:05.400Z","updated_at":"2017-03-25T21:01:05.400Z"}

**POST   /courses/<course_code>/posts.json (teacher/student) - make new post in course.**

payload: {
  "title": "Homework 1",
  "content": "Write Hello World program."
}

response: {"id":18,"title":"Homework 1","content":"Write Hello World program.","course_code":"FZZLH","author_id":977328755,"author_type":"Student","created_at":"2017-03-26T08:42:19.319Z","updated_at":"2017-03-26T08:42:19.319Z"}

**GET   /courses/<course_code>/posts/<post_id>/comments.json (teacher/student) - get all comments in post.**

response: [{"id":4,"content":"Test2","post_id":2,"author":{"id":173817883,"first_name":"Kanat","last_name":"Tangwongsan","created_at":"2017-03-25T19:42:36.443Z","updated_at":"2017-03-25T19:42:36.443Z","email":"kanat@mahidol.edu"},"created_at":"2017-03-26T06:29:23.152Z","updated_at":"2017-03-26T06:29:23.152Z"},{"id":5,"content":"Test2","post_id":2,"author":{"id":173817883,"first_name":"Kanat","last_name":"Tangwongsan","created_at":"2017-03-25T19:42:36.443Z","updated_at":"2017-03-25T19:42:36.443Z","email":"kanat@mahidol.edu"},"created_at":"2017-03-26T07:21:53.584Z","updated_at":"2017-03-26T07:21:53.584Z"}]

**GET   /courses/<course_code>/posts/<post_id>/comments/1.json (teacher/student) - get specific comment in post.**

response: {"id":5,"content":"Test2","post_id":2,"author":{"id":173817883,"first_name":"Kanat","last_name":"Tangwongsan","created_at":"2017-03-25T19:42:36.443Z","updated_at":"2017-03-25T19:42:36.443Z","email":"kanat@mahidol.edu"},"created_at":"2017-03-26T07:21:53.584Z","updated_at":"2017-03-26T07:21:53.584Z"}

**POST   /courses/<course_code>/posts/<post_id>/comments.json (teacher/student) - make new comment in post.**

payload: {
  "content": "Test"
}

response: {"id":6,"content":"Test","post_id":2,"author":{"id":977328755,"first_name":"Majeed","last_name":"Thaika","created_at":"2017-03-25T19:42:36.593Z","updated_at":"2017-03-25T19:42:36.593Z","email":"mj@b.c"},"created_at":"2017-03-26T08:48:38.708Z","updated_at":"2017-03-26T08:48:38.708Z"}