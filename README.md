# Responsive Sidebar Navigation Menu

A modern and responsive Sidebar Navigation Menu built using **HTML5** and **CSS3** without using JavaScript.

This project demonstrates how a sidebar can be opened and closed using the **CSS Checkbox Hack**, where a hidden checkbox controls the sidebar's visibility through CSS selectors.

## Features

* Responsive Sidebar Navigation
* Smooth Slide-In and Slide-Out Animation
* CSS Transitions
* Hover Effects
* Social Media Icons
* Modern UI Design
* No JavaScript Used
* Pure HTML & CSS Implementation

## Technologies Used

* HTML5
* CSS3
* Font Awesome Icons

## How It Works

Instead of using JavaScript, this project uses a hidden checkbox input.

### Sidebar Closed State

The sidebar is initially hidden by positioning it outside the viewport:

```css
.sidebar_menu{
    left: -360px;
}
```

### Sidebar Open State

When the checkbox is checked, CSS changes the sidebar position:

```css
#check:checked ~ .sidebar_menu{
    left: 0;
}
```

This creates a smooth sliding effect using CSS transitions.

### Transition Effect

```css
transition: all 0.3s linear;
```

The sidebar smoothly moves from the hidden position to the visible position without any JavaScript.

## Project Structure

```text
project/
│
├── index.html
├── style.css
├── photo.jpg
└── README.md
```

## Learning Outcomes

Through this project, I learned:

* CSS Positioning
* Sidebar Navigation Design
* CSS Checkbox Hack
* CSS Transitions and Animations
* Responsive UI Components
* Hover Effects
* Clean Frontend Development Practices

## Future Improvements

* Mobile Optimization
* Dark Mode Support
* Multi-Level Navigation Menu
* Accessibility Enhancements
* Improved Responsive Design

## Author

Sumed Kumar

B.Tech CSE Student
VIT Bhopal University

Learning Journey:
Web Development | AI & Machine Learning | Python | JavaScript

## Connect With Me

LinkedIn: linkedin.com/in/sumedkumar

Email: [kumarsumed205@gmail.com](mailto:kumarsumed205@gmail.com)
