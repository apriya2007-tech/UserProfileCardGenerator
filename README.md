User Profile Card Generator

Project Description

The User Profile Card Generator is a web application developed using Python Flask, HTML, CSS and JavaScript. It allows users to enter their name, bio and profile image URL to generate a formatted profile card.

Technologies Used

- Python 3.14.6
- Flask 3.1.3
- HTML
- CSS
- JavaScript

Features

- User profile creation
- Server-side input validation
- Bio length validation (maximum 200 characters)
- HTTPS image URL validation
- Safe display of user-entered HTML text
- Clear error messages for invalid inputs
- Dynamic profile card generation without page reload

Project Structure

UserProfileCardGenerator/
├── app.py
├── templates/
│   └── index.html
├── static/
│   └── style.css
└── README.md

Installation and Setup

1. Install Python.
2. Install Flask:

py -m pip install flask

How to Run

1. Open the project folder in VS Code.
2. Open the terminal.
3. Run:

py app.py

4. Open your browser.
5. Visit:

http://127.0.0.1:5000

Validation

- Empty fields are rejected.
- Bio must not exceed 200 characters.
- Image URL must start with https://.
- Invalid requests return HTTP 400.
- User-entered HTML is displayed safely as text.


## Screenshots

### Successful Profile Creation
![Valid Profile](screenshots/valid-profile.png)

### Invalid Input
![Invalid Input](screenshots/invalid-input.png)

Author

Developed as part of the VirtualWorks Lab Full Stack Development Internship.