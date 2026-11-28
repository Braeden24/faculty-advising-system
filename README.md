# Faculty Advising System
A full-stack advising system designed to assist Anoka Technical College faculty with advising students.
The site allows users to search through a database of available classes, add classes to a students table,
and save and export the new schedule to a student database

This project was created as the capstone project in tandem with two other people, the focus was to create a
system that the school faculty can easily use regardless of technical appitude.


## Features

- Secure database for student and class information
- Search classes by name
- Filter between core and general education classes
- Load student information to automatically populate the schedule tables and student form with available data
- Table thats organized by semester, which classes can be added to from the class list
- Form showing student information
- Overview table that shows class name across all semesters at once
- Saving function that add any new students to the database, or saves updated information of existing students 
- Export feature that downloads a stylized schedule

### Technologies Used
- HTML5
- CSS3
- JavaScript
- MySQL
- Node.js

### HTML

HTML is used to structure the site's login and advising interfaces

### CSS

CSS is used for the site's overall layout and visual design

## JavaScript
JavaScript is used to provide the site its interactive funtionallity, inculiding:
- Seaching through student and classes
- Dragging classes from the class list to the schedule table
- populating the table and form from existing selected student data

### MySQL

MySQL was used to provide a database for student information, prioritizing security
so that each students information stays between the adviser and themselves

MySQl was also used for class data, while security wasn't as big of a focus, the database
still provides and organized environment to keep the many class options

## Project Structure
photography-marketplace/
│
├── api/
│   ├── database/
|     └── db.js
│   └── server.js
│
├── html/
│   ├── index.html
│   ├── login.html
│   ├── login_script.css
│   ├── script.js
│   └── styles.css
│
└── README.md

## How It Works
### Login

The login screen provides a secure way to keep faculty as the only users to access the students information,
If the index page is brought up without going through the login page, no information will be loaded.

This was achieved by only allowing users through who are also users saved into the database itself

### Student Table

The student table is used as a secure place to save student infomration,
the table includes:
- Student Name
- Student ID
- Area of Emphasis
- Date Started
- Schedule
- Notes

### Class Table

The class table is used to provide a space to keep classes organized and accessable,
the table includes:
- Class Name
- Class ID
- Class Type (Gen ED or Core)
- Credits Worth

### Student Information Form

The student infomation from provides a simple UI to display student information that can be understood by the user and student alike,
the form includes
- Students Name
- Students ID
- Core and Gen ED credits earned
- Area of Emphassis
- Started Date

Credits are calculated automatically according to completion status of the class

### Advising Table

The advising table provides a way for faculty to work with their student to create and edit their schedule,
the table includes
- Class Name
- Class ID
- Credits Worth
- Completion Status

The table is organized by semester, and more semesters can be added if more than 4 are needed

### Notepad

The notepad can be opened by clicking notes along the top header.
The notepad provides a way for faculty to write down anything regarding the student their advising,
the note is save to that students information, and can be reffered to in future sessions.
Timestamps can also be added automatically

### 

## What I Learned

This project was my first experience with full-stack web development, Database integration and working along side a client

### Full Stack Development

This was my first look at full stack development, I gained a great foundation on what Node.js is capable off and how the
front end and back end interact

### Database Intergration

I learned how to securely connect websites to databases, and how to structure the database to best work with websites,
such as using the login screen to also log into the database

### Working along side clients

This was the first project where I was working directly along side a client, giving me a new perspective building sites

### User Experience

I spent significant time refining the layout and interaction of the site, making sure to cover client wants and needs, and 
ask questions to both help the client narrow down their needs, and help us get a better understanding of what their looking for

## Future Improvements
- Also students to log in and view their schedule through the site
- Create an easier way for administration to add new users, instead of manually adding them to the database
- Add a way to bulk add and remove students
- an easier way to update and change classes

## Author
Braeden Carlson
