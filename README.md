
# Simple Rock Paper Scissors

My beginner JavaScript practice project.

![Project Preview](project1.0.png)

## About
A simple Rock Paper Scissors game where the player chooses Rock, Paper, or Scissors, and the computer randomly selects a move.

## Concepts Practiced
- JavaScript variables and values
- Boolean expressions and conditional statements
- `if`, `else if`, and `else`
- Random numbers with `Math.random()`
- HTML buttons and click events
- Template literals

## How to Run
1. Download or clone this repository.
2. Open `simple-rock-paper-scissor.html` in a browser.
3. Click Rock, Paper, or Scissors to play.

## What I Learned
I practiced using conditional logic to compare the player's move with the computer's move and determine the result.

# Simple Calculator

A simple calculator built using HTML, CSS, and JavaScript.
![Project Preview](project2.png)

## Features
- Number buttons (0–9)
- Basic arithmetic operations (+, -, *, /)
- Calculate results using the equals button
- Clear button to reset the calculation

## Concepts Learned
- JavaScript variables
- `onclick` events
- String concatenation
- Arithmetic operations
- HTML and CSS basics

## How to Use
1. Open `calculator.html` in your browser.
2. Click the number and operator buttons to perform calculations.
3. Click `=` to calculate the result.
4. Click `clear` to start a new calculation.


#  Rock Paper Scissors

A browser-based Rock Paper Scissors game built using HTML, CSS, and JavaScript. Play against the computer, track your scores, and keep your game progress saved using Local Storage.

##  Preview

![Rock Paper Scissors Preview](final-project.png)

##  Features

- Play Rock, Paper, Scissors against the computer.
- Computer randomly generates its move.
- Automatically determines wins, losses, and ties.
- Displays both player and computer moves.
- Tracks wins, losses, and ties.
- Saves scores using browser Local Storage.
- Preserves scores even after refreshing the page.
- Reset the score at any time.

##  Technologies Used

- HTML5
- CSS3
- JavaScript
- Browser Local Storage

## How to Run

1. Clone this repository.
2. Open the project folder.
3. Open the HTML file in your browser.
4. Start playing!

##  Concepts Practiced

- JavaScript functions
- Conditional statements
- Variables and objects
- Random number generation with `Math.random()`
- DOM manipulation
- Event handling
- Template literals
- JSON serialization and parsing
- Local Storage (`getItem`, `setItem`, `removeItem`)
- Managing and updating application state

##  What I Learned

Through this project, I practiced connecting JavaScript with HTML elements, handling user interactions, managing changing data, and saving information in the browser using Local Storage.

I also gained experience building game logic and dynamically updating the user interface.

---

*Built as part of my JavaScript learning journey.*


[def]: rock-paper-scissor-final.png

# Todo List

My beginner JavaScript practice project.

![Project Preview](todoList-project.png)

## About

A simple Todo List application where users can add tasks with due dates, view their tasks, and delete individual tasks.

## Concepts Practiced

- JavaScript arrays and objects
- Object destructuring
- Functions
- `for` loops
- Array methods (`push()` and `splice()`)
- DOM manipulation using `querySelector()`
- Dynamic HTML rendering
- Template literals
- CSS Grid layout
- HTML buttons and click events

# Smart Character Counter

A simple and interactive character counter built using HTML, CSS, and JavaScript. It tracks user input in real time and provides visual feedback through a dynamic progress bar.
![Project Preview](smart-counter-pic1.png)
![Project Preview](smart-counter-pic2.png)

## Features

- Real-time character counting
- Dynamic progress bar
- Color-changing progress indicator:
  - Gray: Empty input
  - Green: Below the character limit
  - Orange: Character limit reached
  - Red: Character limit exceeded
- Dynamic warning messages
- Progress bar limited to 100%
- Configurable character limit (default: 20)
- Automatic interface initialization

## Technologies Used

- HTML5
- CSS3
- JavaScript (Vanilla JS)

## How It Works

1. The user enters text into the input field.
2. JavaScript detects changes using an `input` event listener.
3. The program calculates the character count.
4. The progress percentage is calculated using:

   `Math.min((characterCount / limit) * 100, 100)`

5. The progress bar width and color update dynamically.
6. A message displays the current character-limit status.

## Getting Started

1. Clone or download the repository.
2. Open the project folder in VS Code.
3. Open the HTML file in your browser.
4. Start typing to see the character counter in action.

No additional libraries or dependencies are required.

## What I Learned

- DOM manipulation using `querySelector()`
- Event handling with `addEventListener()`
- Conditional logic using `if`, `else if`, and `else`
- Dynamically updating CSS with JavaScript
- Working with string properties and percentages
- Using `Math.min()` to control maximum values
- Refactoring code into functions
- Testing edge cases and UI state changes

## Future Improvements

- Add mobile-responsive styling
- Improve accessibility
- Add a customizable character limit
- Add automated tests

## Project Status

Core functionality completed and manually tested.


# Password Strength Checker 🔐

A simple, interactive Password Strength Checker built using HTML, CSS, and JavaScript.

The project evaluates password length and provides real-time feedback using a three-bar strength indicator.

![Project Preview](password-checker-pic1.png)
![Project Preview](password-checker-pic2.png)
![Project Preview](password-checker-pic3.png)
![Project Preview](password-checker-pic4.png)

## Features

- Real-time password strength feedback
- Three-bar visual strength indicator
- Dynamic color changes based on password length
- Live character counter
- Show/Hide password functionality
- Automatic reset when the input is cleared
- DOM manipulation and event handling

## Password Strength Rules

| Password Length | Strength | Indicator |
|---|---|---|
| 0 characters | Empty | No active bars |
| 1–5 characters | Weak | 1 red bar |
| 6–9 characters | Medium | 2 orange bars |
| 10+ characters | Strong | 3 green bars |

**Note:** This project uses password length to demonstrate conditional logic. It is not a real-world password security assessment.

## Technologies Used

- HTML5
- CSS3
- JavaScript (Vanilla JS)

## How to Run

1. Clone or download the repository.
2. Open the HTML file in your browser.
3. Enter a sample password to see the strength indicator update.
4. Click the Show/Hide button to toggle password visibility.

## What I Learned

- Breaking project requirements into smaller tasks
- Using `document.querySelector()` to select DOM elements
- Handling `input` and `click` events
- Using conditional statements to manage different states
- Dynamically updating CSS with JavaScript
- Organizing logic into functions
- Testing boundary conditions and state changes
- Searching for syntax and adapting existing code examples

## Future Improvements

- Implement more meaningful password-strength checks
- Improve responsive design
- Refactor repetitive CSS and JavaScript
- Improve accessibility
- Add automated tests

## Project Purpose

This project was built to strengthen my JavaScript fundamentals, DOM manipulation, event handling, and independent problem-solving skills.


# Student Grade Manager

A simple, interactive Student Grade Manager built using **HTML, CSS, and vanilla JavaScript**.

This project allows users to add students, track their marks, calculate class statistics, and remove student records. All information updates dynamically without refreshing the webpage.

![Project Preview](std-grade1.png)
![Project Preview](std-grade2.png)

## Features

- Add students with their names and marks.
- Validate student names and marks (0–100).
- Accept decimal marks and zero.
- Automatically assign Pass/Fail status (passing mark: 40).
- Display the total number of students.
- Calculate average marks.
- Count passed and failed students.
- Identify the highest-scoring student.
- Remove individual students.
- Automatically update statistics after adding or removing a student.
- Handle empty student lists.
- Clear input fields after successful submissions.
- Responsive, pastel-themed interface.

## Technologies Used

- **HTML5** — Page structure
- **CSS3** — Styling, layout, and animations
- **JavaScript (ES6+)** — Application logic and DOM manipulation

## How It Works

1. The user enters a student's name and marks.
2. JavaScript validates the submitted information.
3. Valid student data is stored as an object inside an array.
4. The student list is rendered dynamically.
5. The application calculates and displays class statistics.
6. Removing a student automatically updates the list and statistics.

## JavaScript Concepts Practiced

- Arrays and objects
- Functions and return statements
- DOM manipulation
- Event listeners
- `forEach()` and `for` loops
- Conditional statements and ternary operators
- Array manipulation using `push()` and `splice()`
- Input validation using `trim()`, `Number()`, and `Number.isFinite()`
- Dynamic HTML element creation
- Early returns and edge-case handling

##  Input Validation

The application accepts:

- Non-empty student names
- Marks between 0 and 100 (inclusive)
- Decimal marks such as 85.5

It rejects:

- Empty or whitespace-only names
- Empty marks
- Negative marks
- Marks greater than 100
- Non-finite numeric values

## Testing

The application was manually tested for:

- Adding valid student records
- Pass/Fail classification
- Average marks and student counts
- Highest-scoring student calculation
- Invalid and boundary inputs
- Removing students from different positions
- Removing the last student
- Empty-array handling
- Automatic statistics updates

**Final result:** 12/12 planned regression tests passed.

##  How to Run

1. Clone or download this repository.
2. Open the project folder.
3. Open the HTML file in a web browser.
4. Enter student information and start managing records.

No additional dependencies or installation are required.

##  Limitations

- Student records are stored in memory and disappear when the page is refreshed.
- Data is not connected to a database.
- Editing existing student records is not supported.
- When multiple students share the highest marks, the first matching student is displayed.

##  Future Improvements

- Add `localStorage` to preserve student records.
- Allow users to edit existing marks.
- Add sorting and filtering.
- Introduce search functionality.
- Export student reports as CSV files.

##  Project Purpose

This project was developed to strengthen JavaScript fundamentals, independent problem-solving, debugging, input validation, and DOM manipulation skills.

It was built as part of a JavaScript learning bootcamp, with an emphasis on understanding application logic and testing edge cases.

# Interactive API Task Manager

A responsive Task Manager built using HTML, CSS, and Vanilla JavaScript. This project demonstrates REST API integration, asynchronous programming, CRUD operations, DOM manipulation, and application state management.

![Project Preview](api-task-manager1.png)
![Project Preview](api-task-manager2.png)

## Features

- Fetch existing tasks from an external API.
- Create new tasks.
- Mark tasks as completed or pending.
- Delete individual tasks.
- Filter tasks by All, Completed, and Pending.
- Dynamically update the UI without refreshing the page.
- Display loading, success, and error messages.
- Validate empty user inputs.
- Manage newly created tasks locally using unique IDs.
- Responsive user interface.

## Technologies Used

- HTML5
- CSS3
- JavaScript (ES6+)
- Fetch API
- JSONPlaceholder REST API

## HTTP Methods

| Method | Operation |
|--------|-----------|
| GET | Retrieve existing tasks |
| POST | Create new tasks |
| PATCH | Update task completion status |
| DELETE | Remove tasks |

## How It Works

The application retrieves tasks from JSONPlaceholder and stores them in a central JavaScript array.

When a user creates, updates, or deletes a task, the application updates its local state and re-renders the task list while preserving the active filter.

### Application Flow

```text
User Interaction
       |
       v
Event Listener
       |
       v
API Request / Local Operation
       |
       v
Update Application State
       |
       v
Apply Current Filter
       |
       v
Render Updated UI
```

## Key JavaScript Concepts

- Async/await
- Promises
- Fetch API
- Try/catch/finally
- Event listeners
- DOM manipulation
- Array methods: push(), filter(), and forEach()
- Object manipulation
- Function parameters and return values
- Conditional logic
- Template literals
- Application state management
- Reusable functions
- HTTP error handling

## Code Organization

| Function | Responsibility |
|----------|---------------|
| loadTask() | Fetch and store existing tasks |
| createTask() | Create and store new tasks |
| updateFunction() | Update task completion status |
| deletedTask() | Delete tasks |
| renderTask() | Render an individual task |
| renderTasks() | Render a collection of tasks |
| applyFilter() | Filter tasks and synchronize the UI |

## Handling Mock API Limitations

JSONPlaceholder simulates API write operations but does not permanently store changes.

To handle newly created tasks, the application assigns unique negative IDs and performs subsequent update and delete operations locally.

This prevents duplicate ID conflicts and unnecessary API requests.

All modifications are session-based and reset when the page is refreshed.

## Getting Started

1. Download or clone this repository.
2. Open `index.html` in your browser.
3. Start managing tasks.

An internet connection is required for API requests.

No additional dependencies or installation are required.

## What I Learned

Through this project, I developed a deeper understanding of:

- Connecting frontend applications to REST APIs.
- Handling asynchronous operations and HTTP errors.
- Synchronizing application data with the user interface.
- Breaking complex features into smaller, manageable problems.
- Designing reusable functions.
- Debugging logical errors and handling edge cases.
- Managing application state without a frontend framework.

## Future Improvements

- Persistent storage using a real backend.
- Task editing functionality.
- Search and sorting.
- Task priorities and due dates.
- Improved accessibility.
- Automated testing.
- Migration to TypeScript and React.

## Project Status

Core functionality implemented.

Built as part of my software engineering learning journey, 
with a focus on practical problem-solving, clean code, 
and understanding how frontend applications communicate 
with APIs.
