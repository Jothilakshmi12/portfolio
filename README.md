# Ex01- Portfolio
## Name: JOTHILAKSHMI PALANI
## RegNo: 212223110017
## Date: 02/02/2026

## AIM
To create a Portfolio using HTML and CSS.

## ALGORITHM
### STEP 1
Create an HTML file (index.html)

### STEP 2
Create a CSS file (style.css)

### STEP 3
Include a navigation bar with links to different sections.

### STEP 4
Add structured sections for introduction, about, projects, and contact details.

### STEP 5
Define global styles for fonts, colors, and layout.

### STEP 6
Style the header, navigation bar, and sections.

### STEP 7
Use Flexbox or CSS Grid for layout design.

### STEP 8
Add hover effects and transitions for interactivity.

### STEP 9
Add Images and Media.

### STEP 10
Use optimized images for a professional look.

### STEP 11
Open the HTML file in a browser to check layout and functionality.

### STEP 12
Fix styling issues and refine content placement.

### STEP 13
Deploy the Portfolio.

### STEP 14
Upload to GitHub Pages for free hosting.

## PROGRAM

## index.html
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My Portfolio</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <header>
        <nav>
            <ul>
                <li><a href="#intro">Introduction</a></li>
                <li><a href="#skills">Skills</a></li>
                <li><a href="#education">Education</a></li>
                <li><a href="projects.html">Projects</a></li>
                <li><a href="contact.html">Contact</a></li>
            </ul>
        </nav>
        <button id="theme-toggle" class="theme-toggle">🌙</button>
    </header>
    <main>
        <section id="intro">
            <div class="intro-text">
                <h1>HELLO!</h1>
                <h2>I'm JOTHILAKSHMI PALANI</h2>
                <p><strong>Name:</strong> JOTHILAKSHMI PALANI </p>
                <p><strong>Job Role:</strong> Student</p>
                <p><strong>Address:</strong> Chennai, Tamil Nadu</p>
                <p><a href="https://github.com/jothijo0512" target="_blank">MY GITHUB</a></p>
            </div>
            <img src="images/jothi.jpeg" alt="Professional Image">
        </section>
        <section id="skills">
            <h2>Skills</h2>
            <ul>
                <li>HTML5 & CSS3</li>
                <li>JavaScript & TypeScript</li>
                <li>React & Node.js</li>
                <li>Python & Django</li>
                <li>Database Management</li>
                <li>Web Development</li>
                <li>Mobile App Development</li>
                <li>Machine Learning</li>
            </ul>
        </section>
        <section id="education">
            <h2>Education</h2>
            <div class="education-item">
                <h3>Bachelor's in Computer Science</h3>
                <p>Saveetha Engineering College | 2023 - 2027</p>
                <p>Graduated. Specialized in Internet Of Things.</p>
            </div>
        </section>

        <!-- Profile Modal -->
        <div id="profile-modal" class="modal">
            <div class="modal-content">
                <span class="close" id="profile-close">&times;</span>
                <h2>About Me</h2>
                <img src="images/jothi.jpeg" alt="Professional Image" style="width: 200px; height: 200px; border-radius: 50%; margin: 1rem auto; display: block;">
                <p>Hi, I'm JOTHI JO, a passionate software developer specializing in web and mobile applications. I love creating innovative solutions and exploring new technologies.</p>
                <p>Feel free to explore my portfolio and get in touch!</p>
            </div>
        </div>
    </main>
    <footer>
        <p>&copy; 2026 My Portfolio. All rights reserved.</p>
    </footer>
    <script src="script.js"></script>
```
## style.css
```
@import url('https://fonts.googleapis.com/css2?family=Roboto:wght@300;400;500;700&display=swap');

:root {
    --primary-bg: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    --secondary-bg: rgba(255, 255, 255, 0.95);
    --header-bg: rgba(51, 51, 51, 0.9);
    --text-color: #333;
    --link-color: #667eea;
    --hover-color: #ffcc00;
    --shadow: 0 8px 32px rgba(0,0,0,0.1);
}

[data-theme="dark"] {
    --primary-bg: linear-gradient(135deg, #2c3e50 0%, #34495e 100%);
    --secondary-bg: rgba(44, 62, 80, 0.95);
    --header-bg: rgba(52, 73, 94, 0.9);
    --text-color: #ecf0f1;
    --link-color: #3498db;
    --hover-color: #f39c12;
    --shadow: 0 8px 32px rgba(0,0,0,0.3);
}

/* Global Styles */
body {
    font-family: 'Roboto', Arial, sans-serif;
    margin: 0;
    padding: 0;
    color: var(--text-color);
    background: var(--primary-bg);
    min-height: 100vh;
    animation: fadeIn 1s ease-in;
    transition: background 0.3s, color 0.3s;
}

@keyframes fadeIn {
    from { opacity: 0; }
    to { opacity: 1; }
}

header {
    background: var(--header-bg);
    color: white;
    padding: 1rem;
    backdrop-filter: blur(10px);
    box-shadow: var(--shadow);
    display: flex;
    justify-content: space-between;
    align-items: center;
}

nav ul {
    list-style: none;
    display: flex;
    justify-content: center;
    margin: 0;
    padding: 0;
}

nav li {
    margin: 0 1.5rem;
}

nav a {
    color: white;
    text-decoration: none;
    font-weight: 500;
    transition: all 0.3s ease;
    position: relative;
}

nav a::after {
    content: '';
    position: absolute;
    width: 0;
    height: 2px;
    bottom: -5px;
    left: 50%;
    background-color: var(--hover-color);
    transition: all 0.3s ease;
}

nav a:hover::after {
    width: 100%;
    left: 0;
}

nav a:hover {
    color: var(--hover-color);
    transform: translateY(-2px);
}

.theme-toggle {
    background: none;
    border: none;
    color: white;
    font-size: 1.5rem;
    cursor: pointer;
    transition: color 0.3s;
}

.theme-toggle:hover {
    color: var(--hover-color);
}

main {
    display: grid;
    grid-template-columns: 1fr;
    gap: 2rem;
    padding: 2rem;
}

section {
    background: var(--secondary-bg);
    padding: 2rem;
    border-radius: 12px;
    box-shadow: var(--shadow);
    backdrop-filter: blur(10px);
    border: 1px solid rgba(255, 255, 255, 0.2);
    animation: slideUp 0.5s ease-out;
    transition: background 0.3s, box-shadow 0.3s;
}

@keyframes slideUp {
    from { transform: translateY(20px); opacity: 0; }
    to { transform: translateY(0); opacity: 1; }
}

h1, h2, h3 {
    color: var(--text-color);
    margin-bottom: 1rem;
    transition: color 0.3s;
}

h1 {
    font-size: 2.5rem;
    background: linear-gradient(45deg, var(--link-color), #764ba2);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
}

p, li {
    line-height: 1.6;
    color: var(--text-color);
    transition: color 0.3s;
}

img {
    max-width: 100%;
    height: auto;
    border-radius: 8px;
    transition: transform 0.3s ease;
}

img:hover {
    transform: scale(1.05);
}

footer {
    background: var(--header-bg);
    color: white;
    text-align: center;
    padding: 1rem;
    margin-top: 2rem;
    backdrop-filter: blur(10px);
}

footer p {
    margin: 0;
    color: white;
}

#projects {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
    gap: 1.5rem;
}

.project {
    border: 1px solid rgba(221, 221, 221, 0.5);
    padding: 1.5rem;
    border-radius: 8px;
    background: var(--secondary-bg);
    transition: all 0.3s ease;
    position: relative;
    overflow: hidden;
    cursor: pointer;
}

.project::before {
    content: '';
    position: absolute;
    top: 0;
    left: -100%;
    width: 100%;
    height: 100%;
    background: linear-gradient(90deg, transparent, rgba(255, 204, 0, 0.2), transparent);
    transition: left 0.5s;
}

.project:hover::before {
    left: 100%;
}

.project:hover {
    transform: translateY(-10px);
    box-shadow: var(--shadow);
}

.project h3 {
    margin-top: 0;
    color: var(--link-color);
}

.project a {
    color: var(--link-color);
    text-decoration: none;
    font-weight: 500;
    transition: color 0.3s;
}

.project a:hover {
    color: var(--hover-color);
}

/* Skills */
.skills {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
    gap: 1rem;
    margin-top: 1rem;
}

.skill {
    text-align: center;
}

.skill-bar {
    background: rgba(255, 255, 255, 0.2);
    border-radius: 10px;
    height: 10px;
    margin: 0.5rem 0;
    overflow: hidden;
}

.skill-fill {
    height: 100%;
    background: var(--link-color);
    border-radius: 10px;
    transition: width 1s ease;
}

/* Experience and Education */
.experience-item, .education-item {
    margin-bottom: 2rem;
    padding: 1rem;
    background: rgba(255, 255, 255, 0.1);
    border-radius: 8px;
}

.experience-item h3, .education-item h3 {
    margin-top: 0;
    color: var(--link-color);
}

.experience-item p:first-of-type, .education-item p:first-of-type {
    font-weight: bold;
    color: var(--hover-color);
}

/* Contact Form */
.contact-form {
    max-width: 500px;
    margin: 0 auto;
}

.form-group {
    margin-bottom: 1rem;
}

label {
    display: block;
    margin-bottom: 0.5rem;
    font-weight: 500;
}

input, textarea {
    width: 100%;
    padding: 0.75rem;
    border: 1px solid rgba(255, 255, 255, 0.3);
    border-radius: 4px;
    background: rgba(255, 255, 255, 0.1);
    color: var(--text-color);
    transition: border-color 0.3s;
}

input:focus, textarea:focus {
    outline: none;
    border-color: var(--link-color);
}

button {
    background: var(--link-color);
    color: white;
    border: none;
    padding: 0.75rem 1.5rem;
    border-radius: 4px;
    cursor: pointer;
    transition: background 0.3s;
}

button:hover {
    background: var(--hover-color);
}

/* Modal */
.modal {
    display: none;
    position: fixed;
    z-index: 1000;
    left: 0;
    top: 0;
    width: 100%;
    height: 100%;
    background: rgba(0, 0, 0, 0.8);
    backdrop-filter: blur(5px);
}

.modal-content {
    background: var(--secondary-bg);
    margin: 15% auto;
    padding: 2rem;
    border-radius: 12px;
    width: 80%;
    max-width: 600px;
    box-shadow: var(--shadow);
}

.close {
    color: var(--text-color);
    float: right;
    font-size: 28px;
    font-weight: bold;
    cursor: pointer;
}

.close:hover {
    color: var(--hover-color);
}

/* Intro Layout */
#intro {
    display: flex;
    align-items: center;
    gap: 2rem;
    flex-wrap: wrap;
}

#intro .intro-text {
    flex: 1;
    min-width: 300px;
}

#intro img {
    flex: 0 0 400px;
    width: 400px;
    height: 400px;
    object-fit: cover;
    border-radius: 50%;
    box-shadow: var(--shadow);
    transition: all 0.3s ease;
    cursor: pointer;
}

#intro img:hover {
    transform: scale(1.1);
    box-shadow: 0 20px 40px rgba(0,0,0,0.3);
}
```

## OUTPUT
<img width="1919" height="1079" alt="Screenshot 2026-02-02 160038" src="https://github.com/user-attachments/assets/c4315818-ab91-4256-b619-1bf5ab9f6985" />
<img width="1919" height="1079" alt="Screenshot 2026-02-02 160046" src="https://github.com/user-attachments/assets/dd938fc9-39c5-4821-b775-55cbf63e7c6f" />
<img width="1919" height="1079" alt="Screenshot 2026-02-02 160059" src="https://github.com/user-attachments/assets/ae71626b-d0f0-4e41-bfad-50977693375c" />
<img width="1919" height="1079" alt="Screenshot 2026-02-02 160115" src="https://github.com/user-attachments/assets/9294021b-794a-4cc0-8e4b-9b3b4e2633e7" />


## RESULT
The program for creating Portfolio using HTML and CSS is executed successfully.
