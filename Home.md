**POST /students.json (not working unless logged in yet)**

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

**POST /teachers.json (not working unless logged in yet)**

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

POST   /students/api_sign_in.json (student only)
{
  "student": {
    "email": "mj@b.c", 
    "password": "123456"
  }
}

**DELETE /students/api_sign_out.json (student only)**

**GET    /teachers/check_signed_in.json (teacher only)**

**POST   /teachers/api_sign_in.json (teacher only)**

{
  "teacher": {
    "email": "kanat@mahidol.edu", 
    "password": "123456"
  }
}

**DELETE /teachers/api_sign_out.json (teacher only)**



POST   /courses/join.json (student only)
{
  "course_code": "YJETJ"
}
POST   /courses.json (teacher only)
{
  "name": "WebApp"
}
