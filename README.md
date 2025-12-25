# Plan With Arsh – Tours React Application

## Project Overview

Plan With Arsh is a beginner-friendly React application that displays a list of tour destinations. Users can browse tours, read details about each destination, remove tours they are not interested in, and refresh the list once all tours have been removed. The project focuses on understanding React fundamentals such as components, props, state management, and conditional rendering.

---

## Project Structure

```
PLAN-WITH-ARSH-PROJECT
│
├── node_modules/                # Project dependencies
├── public/
│   ├── favicon.ico
│   └── index.html               # Root HTML file
│
├── Screenshots/                 # Application screenshots
│   ├── Interface.png
│   ├── Not Interested.png
│   └── Refresh.png
│
├── src/
│   ├── components/              # Reusable React components
│   ├── App.js                   # Main application logic
│   ├── data.js                  # Static tour data
│   ├── index.css                # Global styling
│   └── index.js                 # Application entry point
│
├── .gitignore
├── package.json
├── package-lock.json
└── README.md
```

---

## Features

* Displays a list of tour destinations with image, price, and description
* Expand and collapse tour descriptions using a read more / show less option
* Remove tours using a "Not Interested" action
* Refresh the tour list when all tours are removed
* Responsive card-based layout using CSS Flexbox

---

## Application Logic

### App.js

* Uses the `useState` hook to manage tour data
* Removes tours using the `filter()` method
* Conditionally renders a refresh screen when no tours are left

### data.js

* Stores static data for tours including name, description, image URL, and price

### Components

* Responsible for rendering individual tour cards and handling user interactions

---

## Screenshots

### Main Interface

![Main Interface](./Screenshots/Interface.png)

### Removing a Tour (Not Interested)

![Not Interested](./Screenshots/Not%20Interested.png)

### Refresh Screen (No Tours Left)

![Refresh](./Screenshots/Refresh.png)

---

## Installation and Setup

1. Clone the repository

   ```bash
   git clone <repository-url>
   ```

2. Navigate to the project directory

   ```bash
   cd PLAN-WITH-ARSH-PROJECT
   ```

3. Install dependencies

   ```bash
   npm install
   ```

4. Start the development server

   ```bash
   npm start
   ```

---

## Technologies Used

* React (Functional Components and Hooks)
* JavaScript (ES6)
* HTML5
* CSS3

---

## Future Enhancements

* Integrate API-based tour data
* Add search and filter functionality
* Improve mobile responsiveness
* Add loading and error handling states

---

## Author

Arshnoor Singh
