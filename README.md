<!DOCTYPE html>
<html>
<head>
<title>College Event Management Website</title>

<style>
* {
    box-sizing: border-box;
}

body {
    margin: 0;
    font-family: Arial, sans-serif;
    background: #f4f1fc;
    color: #333;
}

header {
    background: linear-gradient(120deg,#241653,#7653b5);
    color: white;
    text-align: center;
    padding: 25px;
}

header h1 {
    font-size: 32px;
}

.student {
    background: #eee7ff;
    color: #342267;
    padding: 15px;
    width: 85%;
    margin: 15px auto;
    border-radius: 10px;
    line-height: 1.8;
}

nav {
    background: #211548;
    padding: 18px;
    text-align: center;
}

nav a {
    color: white;
    text-decoration: none;
    margin: 10px;
    font-weight: bold;
}

nav a:hover {
    color: yellow;
}

.home {
    background: #ded7fa;
    text-align: center;
    padding: 65px 20px;
}

.home h2 {
    color: #342267;
    font-size: 30px;
}

p {
    line-height: 1.8;
}

section {
    padding: 40px 8%;
    text-align: center;
}

section h2 {
    color: #49318a;
    font-size: 27px;
}

.about {
    background: white;
}

.activities {
    background: #e9e4fa;
}

.card {
    background: white;
    display: inline-block;
    vertical-align: top;
    width: 250px;
    min-height: 230px;
    padding: 20px;
    margin: 12px;
    border-radius: 12px;
    box-shadow: 0 4px 12px #ccc;
}

.card h3 {
    color: #49318a;
}

button {
    background: #49318a;
    color: white;
    padding: 12px 22px;
    border: none;
    border-radius: 6px;
    cursor: pointer;
}

button:hover {
    background: #7653b5;
}

.gallery img {
    width: 220px;
    height: 150px;
    object-fit: cover;
    margin: 10px;
    border-radius: 10px;
}

.register {
    background: #ded7fa;
}

input, select, textarea {
    width: 80%;
    max-width: 450px;
    padding: 12px;
    margin: 10px;
    border: 1px solid #aaa;
    border-radius: 6px;
}

footer {
    background: #211548;
    color: white;
    text-align: center;
    padding: 25px;
}

@media(max-width:600px) {
    nav a {
        display: inline-block;
        margin: 7px;
    }

    .card {
        width: 90%;
    }

    header h1 {
        font-size: 24px;
    }
}
</style>
</head>

<body>

<!-- HEADER -->

<header>
<h1>COLLEGE EVENT MANAGEMENT</h1>
<h3>Welcome to College Fest 2026</h3>
<p>Celebrate Talent, Creativity and Knowledge!</p>

<div class="student">
<b>Name:</b> Anjali Talapareddy<br>
<b>Roll Number:</b> 26001561<br>
<b>Branch:</b> CSE - Data Science<br>
<b>University:</b> NRI University
</div>
</header>

<!-- NAVIGATION -->

<nav>
<a href="#home">Home</a>
<a href="#about">About</a>
<a href="#events">Events</a>
<a href="#activities">Activities</a>
<a href="#gallery">Gallery</a>
<a href="#register">Register</a>
<a href="#contact">Contact</a>
</nav>

<!-- HOME -->

<div class="home" id="home">
<h2>Welcome to College Fest 2026</h2>

<p>
Welcome to our College Event Management Website.
This platform provides information about different
college events, cultural programs, technical
competitions and sports activities.
</p>

<p>
Our aim is to encourage students to participate,
develop their skills, show their talents and
create unforgettable memories.
</p>

<a href="#events">
<button>Explore Events</button>
</a>
</div>

<!-- ABOUT COLLEGE -->

<section class="about" id="about">
<h2>About Our College</h2>

<p>
NRI University is an educational institution
that focuses on academic learning, technical
knowledge and overall student development.
It provides opportunities for students to improve
their knowledge, communication skills, creativity
and professional abilities.
</p>

<p>
The university encourages students to participate
in cultural activities, technical competitions,
workshops, seminars, sports and various academic
programs. These activities help students gain
practical experience and build confidence.
</p>

<p>
College events play an important role in student
life. They provide a platform to express talents,
exchange ideas, learn new skills and interact
with other students.
</p>
</section>

<!-- ABOUT WEBSITE -->

<section>
<h2>About Our Website</h2>

<p>
The College Event Management Website is designed
to provide all event-related information in one
place. Students can view upcoming events, check
event dates, learn about activities and register
for their favourite programs.
</p>

<p>
This website makes event information easy to
access. It helps students stay updated about
college celebrations and participate in different
activities.
</p>
</section>

<!-- EVENTS -->

<section id="events" class="activities">
<h2>Upcoming College Events</h2>

<p>Explore our exciting events and participate
in different activities.</p>

<div class="card">
<h3>💻 Technical Fest</h3>
<p>Participate in coding competitions,
project presentations and technology quizzes.</p>
<p><b>Date:</b> 15 December 2026</p>
<button onclick="alert('Please fill the registration form!')">Register</button>
</div>

<div class="card">
<h3>🎭 Cultural Fest</h3>
<p>Enjoy dance, music, singing, drama
and cultural performances.</p>
<p><b>Date:</b> 18 December 2026</p>
<button onclick="alert('Please fill the registration form!')">Register</button>
</div>

<div class="card">
<h3>🏆 Sports Meet</h3>
<p>Participate in indoor games, outdoor games
and sports competitions.</p>
<p><b>Date:</b> 20 December 2026</p>
<button onclick="alert('Please fill the registration form!')">Register</button>
</div>

<div class="card">
<h3>🎨 Art Competition</h3>
<p>Show your creativity through drawing,
painting and craft activities.</p>
<p><b>Date:</b> 22 December 2026</p>
<button onclick="alert('Please fill the registration form!')">Register</button>
</div>
</section>

<!-- ACTIVITIES -->

<section id="activities">
<h2>Our College Activities</h2>

<div class="card">
<h3>Workshops</h3>
<p>Workshops help students learn practical
skills and gain knowledge about new
technologies.</p>
</div>

<div class="card">
<h3>Seminars</h3>
<p>Seminars provide useful information
and improve communication and learning
skills.</p>
</div>

<div class="card">
<h3>Competitions</h3>
<p>Competitions encourage creativity,
confidence, teamwork and problem-solving
skills.</p>
</div>
</section>

<!-- GALLERY -->

<section id="gallery" class="activities">
<h2>College Event Gallery</h2>

<p>Some memorable moments of college activities.</p>

<div class="gallery">

<img src="https://images.unsplash.com/photo-1540575467063-178a50c2df87?w=500"
alt="College conference">

<img src="https://images.unsplash.com/photo-1506157786151-b8491531f063?w=500"
alt="Music event">

<img src="https://images.unsplash.com/photo-1523580494863-6f3031224c94?w=500"
alt="Students">

<img src="https://images.unsplash.com/photo-1511578314322-379afb476865?w=500"
alt="College celebration">

</div>
</section>

<!-- REGISTRATION -->

<section class="register" id="register">
<h2>Event Registration</h2>

<p>Enter your details to participate in college events.</p>

<form onsubmit="submitForm(event)">

<input type="text"
placeholder="Enter Your Name" required>
<br>

<input type="text"
placeholder="Enter Roll Number" required>
<br>

<input type="email"
placeholder="Enter Email Address" required>
<br>

<select required>
<option value="">Select Event</option>
<option>Technical Fest</option>
<option>Cultural Fest</option>
<option>Sports Meet</option>
<option>Art Competition</option>
</select>
<br>

<textarea rows="4"
placeholder="Enter Your Message"></textarea>
<br>

<button type="submit">Submit Registration</button>

</form>
</section>

<!-- CONTACT -->

<section id="contact">
<h2>Contact Us</h2>

<p>
For more information about college events,
registration and upcoming programs, students
can contact our event management team.
</p>

<p><b>University:</b> NRI University</p>
<p><b>Email:</b> collegeevents@gmail.com</p>
<p><b>Location:</b> Andhra Pradesh, India</p>
<p><b>Student:</b> Anjali Talapareddy</p>
<p><b>Roll Number:</b> 26001561</p>
</section>

<!-- FOOTER -->

<footer>
<h3>COLLEGE EVENT MANAGEMENT</h3>
<p>Making College Life More Exciting and Memorable!</p>
<p>Designed by Anjali Talapareddy</p>
<p>Roll Number: 26001561</p>
<p>© 2026 College Event Management. All Rights Reserved.</p>
</footer>

<script>
function submitForm(event) {
    event.preventDefault();
    alert("Registration Submitted Successfully!");
    event.target.reset();
}
</script>

</body>
</html>
