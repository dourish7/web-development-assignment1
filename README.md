# web-development-assignment1
# Web Development Assignment: Personal Portfolio (HTML)
A simple one-page personal portfolio website built with **pure HTML5**. It was created as part of the Web Development lab coursework at K.R. Mangalam University and focuses on page structure, links, images, lists, tables and forms. No CSS or JavaScript is used in this version.

## Table of Contents

 [Project Overview](#project-overview)
 [Features](#features)
 [Page Sections](#page-sections)
 [HTML Concepts Used](#html-concepts-used)
 [Project Structure](#project-structure)
 [Customization Guide](#customization-guide)
 [Learning Outcomes](#learning-outcomes)
 [Author](#author)


## Project Overview

This project is a personal portfolio page that introduces the author, lists their projects and technical skills, and provides a contact form. It is built only with HTML to practice the fundamentals of web page structure. 

## Features

- Name heading and navigation menu with in-page links
- Welcome message introducing the portfolio
- About Me section with a profile picture
- Project list with bold titles and short descriptions
- Technical Skills table showing each skill and its level
- Contact form with name, email and message fields and a Submit button
- Clean semantic structure (`header`, `nav`, `main`, `section`)

## Page Sections

| Section | Description |
|---------|-------------|
| **Header** | Author name and navigation menu (About, Contact, Projects) |
| **Welcome** | Short greeting: "Welcome to my Portfolio" |
| **About Me** | Profile image and a short line about learning web development |
| **My Projects** | List of four projects: Portfolio Website, Medium Clone, Birthday Card, Use Form |
| **Technical Skills** | Table with HTML, CSS and JavaScript, all at Beginner level |
| **Contact Me** | Form with Name, Email, Message and a Submit button |

### Technical Skills

| Skill | Level |
|-------|-------|
| HTML | Beginner |
| CSS | Beginner |
| JavaScript | Beginner |

## HTML Concepts Used

| Concept | Where it is used |
|---------|------------------|
| Document structure (`<!DOCTYPE html>`, `<html>`, `<head>`, `<body>`) | Whole page |
| Headings (`<h1>`, `<h2>`) | Name and section titles |
| Paragraphs (`<p>`) | Welcome and About text |
| Anchor links (`<a href="#id">`) | Navigation menu jumping to sections |
| Unordered lists (`<ul>`, `<li>`) | Navigation and project list |
| Text formatting (`<strong>`) | Project titles |
| Images (`<img>`) | Profile picture with `alt` text |
| Tables (`<table>`, `<tr>`, `<th>`, `<td>`) | Technical skills |
| Forms (`<form>`, `<input>`, `<label>`, `<button>`) | Contact section |
| Semantic elements (`<header>`, `<nav>`, `<main>`, `<section>`) | Page layout |
| Form validation (`required`, `type="email"`) | Contact form fields |

## Project Structure

```
portfolio/
│
├── index.html        # Main HTML file with all sections
├── images/           # (Optional) your profile picture
│   └── profile.jpg
└── README.md         # Project documentation
```
#customization guide

- **Name:** change the text inside the `<h1>` tag
- **Profile picture:** replace the `src` of the `<img>` tag with your own image path, for example `images/profile.jpg`
- **About text:** edit the paragraph in the About Me section
- **Projects:** add or edit `<li>` items in the My Projects list
- **Skills:** add or remove `<tr>` rows in the skills table
- **Form:** the form uses `action="#"`, so it does not send data anywhere yet

## Learning Outcomes

After completing this project, I learned how to:

- Structure a web page with semantic HTML5 elements
- Create in-page navigation using anchor links and element IDs
- Add images, lists and tables to a page
- Build forms with labels, inputs and validation attributes
- Organize and publish a project using Git and GitHub

## Author

**Dourish Swami**
B.Tech in Computer Science and Engineering
K.R. Mangalam University, Alwar, Rajasthan
GitHub: [@dourish7](https://github.com/dourish7)
