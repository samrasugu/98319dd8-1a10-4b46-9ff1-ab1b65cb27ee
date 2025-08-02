# Python Django: Student Management API

## Setup Instructions

### Environment Setup
1. **Install dependencies:**
```bash
pip3 install -r requirements.txt
```

2. **Configure environment variables:**
   - Copy `.env.example` to `.env`
   - Generate a new SECRET_KEY for your environment:
   ```bash
   openssl rand -base64 32
   ```
   - Update the `.env` file with your secret key and other settings

3. **Run the application:**
```bash
python3 manage.py makemigrations && python3 manage.py migrate --run-syncdb && python3 manage.py runserver 0.0.0.0:8000
```

4. **Run tests:**
```bash
python3 manage.py test
```

## Security Notice
⚠️ **Important**: Never commit `.env` files or expose secret keys in your code. The `.env` file contains sensitive information and should remain local to your development environment.

## Read-Only Files:
- app/tests.py
- app/models.py
- manage.py

## Question description

In this challenge, your task is to implement a simple REST API to manage a collection of students in the school system.

Each student record has the following set of fields:

- `id`: The unique ID of the student. (Integer)
- `first_name`: The name of the student. (String)
- `last_name`: The last name of the student. (String)
- `date_of_birth`: The date of birth of the student. (Date)
- `grade`: The grade of the student. (Integer)
- `phone`: The phone number of the student. (String)
- `email`: The email of the student. (String)

### Example of a student data JSON object:
```
{
    "id": 1,
    "first_name": "Scarlett",
    "last_name": "Evans",
    "date_of_birth": "2010-05-01",
    "grade": 8,
    "phone": "+11111111111",
    "email": "scarlet@email.com"
}
```

## Requirements:

You are provided with the implementation of the Student model. The REST service must expose the `/students` endpoint, which allows for managing the collection of student records in the following way:

`POST /students`:

- creates a new student record
- expects a JSON student object without an id property as a body payload. You can assume that the given object is always valid.
- adds the given student object to the collection of student records and assigns a unique integer id to it. The first created student record must have id 1, the second one 2, and so on.
- the response code is 201, and the response body is the created student record

`GET /students`:

- returns a collection of all student records
- the response code is 200, and the response body is an array of all student records ordered by their ids in increasing order

`GET /students/<id>`:

- returns a student record with the given id
- if the matching student exists, the response code is 200 and the response body is the matching student record
- if there is no student with the given id in the collection, the response code is 404

`PATCH /students/<id>`:

- updates a student record with the given id
- expects a JSON student object without an id property as a body payload. You can assume that the given object is always valid.
- the response code is 200, and the response body is the updated student record
- if there is no student with the given id in the collection, the response code is 404
