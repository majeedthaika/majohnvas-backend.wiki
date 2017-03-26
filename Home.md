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

