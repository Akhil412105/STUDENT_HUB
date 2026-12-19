# Student Hub – Student Productivity Management System

## Project overview
Student Hub is a browser-based student productivity website built with HTML5, CSS3 and vanilla JavaScript. It helps students organise tasks, keep study notes, view a weekly timetable and use a focus timer.

## Technologies
- HTML5: page structure and accessible form controls
- CSS3: layout, responsive design and visual styling
- JavaScript: page navigation, task and note management, timetable editing and timer logic
- Browser LocalStorage: saves tasks, notes and timetable changes on the current browser

## Project structure
```text
STUDENT_HUB/
├── index.html
├── css/
│   └── style.css
├── js/
│   └── script.js
└── README.md
```

## How to run
1. Extract the project folder.
2. Open the folder in Visual Studio Code.
3. Open `index.html` with the Live Server extension, or open the file directly in a modern browser.
4. Use the left navigation to open Dashboard, My Tasks, My Notes, Timetable and Focus Room.

## Main functions
- Add tasks with a due date and priority.
- Mark tasks as completed, filter them and delete them.
- Create and delete study notes.
- Edit timetable cells by selecting them.
- Start, pause and reset the focus timer.
- View task completion and note counts on the dashboard.

## Data storage
The website uses LocalStorage, so information remains saved in the same browser on the same device. Clearing browser site data will remove the saved information. This project does not use a server or online database.

## Customisation
You can change the sample timetable subjects and time slots in `js/script.js`. Update colours and layout in `css/style.css`.
