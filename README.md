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

This project helped me strengthen my understanding of front-end web development and JavaScript-driven user interfaces.

### Responsive Web Design

I gained more experience creating layouts that adapt to different screen sizes. In particular, I worked with Flexbox, responsive sizing, media queries, and retractable sidebars.

### JavaScript and DOM Manipulation

This project gave me more experience using JavaScript to dynamically create and update page content rather than hard-coding every photograph into the HTML.
I also worked with event listeners and DOM manipulation to create interactive features such as filtering, searching, cart updates, and checkout functionality.

### Building an E-Commerce Interface

The project helped me understand how different parts of an e-commerce experience work together. I built a workflow that allows a user to browse products, select options, add items to a cart, review an order, and complete a simulated checkout.

### Local Storage

I learned how browser localStorage can be used to preserve application data between pages. This allowed the shopping cart to remain available when navigating from the gallery to the checkout page.

### User Experience

I spent significant time refining the layout and interaction of the site, including retractable sidebars, search and filtering, larger photography cards, cart controls, and responsive layouts.
This helped me better understand how functionality and visual design need to work together to create a usable interface.

## Future Improvements
- Connecting the site to a backend database
- Adding user accounts
- Adding photographer accounts and photo uploads
- Expanding the photography catalog
- Adding more advanced filtering options
- Improving accessibility
- Adding additional responsive design refinements

## Author
Braeden Carlson
