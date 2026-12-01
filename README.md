
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>RAMUCHOR | BCA Student</title>

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            scroll-behavior: smooth;
        }

        body {
            background: #080b14;
            color: white;
            font-family: Arial, sans-serif;
        }

        header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 25px 8%;
            background: #0c1120;
            position: sticky;
            top: 0;
            z-index: 100;
        }

        .logo {
            font-size: 27px;
            font-weight: bold;
            color: #00e5ff;
            letter-spacing: 2px;
        }

        nav a {
            color: white;
            text-decoration: none;
            margin-left: 25px;
            font-size: 15px;
            transition: 0.3s;
        }

        nav a:hover {
            color: #00e5ff;
        }

        .hero {
            min-height: 85vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            padding: 30px;
        }

        .hero h3 {
            color: #00e5ff;
            font-size: 20px;
            margin-bottom: 20px;
        }

        .hero h1 {
            font-size: 75px;
            letter-spacing: 5px;
            margin-bottom: 15px;
        }

        .hero h1 span {
            color: #00e5ff;
        }

        .hero p {
            color: #aaa;
            font-size: 18px;
            line-height: 1.8;
        }

        .btn {
            display: inline-block;
            margin-top: 30px;
            padding: 14px 35px;
            background: #00e5ff;
            color: #080b14;
            text-decoration: none;
            border-radius: 30px;
            font-weight: bold;
            transition: 0.3s;
        }

        .btn:hover {
            background: white;
            transform: translateY(-5px);
        }

        section {
            padding: 80px 10%;
        }

        .title {
            text-align: center;
            font-size: 35px;
            margin-bottom: 45px;
        }

        .title span {
            color: #00e5ff;
        }

        .about {
            text-align: center;
            max-width: 750px;
            margin: auto;
            color: #aaa;
            font-size: 17px;
            line-height: 2;
        }

        .skills-container {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            gap: 20px;
        }

        .skill {
            background: #111a2c;
            border: 1px solid #1e3448;
            padding: 25px 40px;
            border-radius: 12px;
            color: #00e5ff;
            transition: 0.3s;
        }

        .skill:hover {
            transform: translateY(-8px);
            border-color: #00e5ff;
        }

        .education-card, .project-card {
            background: #111a2c;
            padding: 30px;
            border-radius: 15px;
            border: 1px solid #1e3448;
            max-width: 650px;
            margin: 20px auto;
            transition: 0.3s;
        }

        .education-card:hover, .project-card:hover {
            border-color: #00e5ff;
            transform: translateY(-5px);
        }

        .education-card h3, .project-card h3 {
            color: #00e5ff;
            margin-bottom: 12px;
        }

        .education-card p, .project-card p {
            color: #aaa;
            line-height: 1.8;
        }

        .contact {
            text-align: center;
        }

        .contact p {
            color: #aaa;
            margin: 15px;
        }

        footer {
            background: #0c1120;
            text-align: center;
            padding: 25px;
            color: #aaa;
        }

        footer span {
            color: #00e5ff;
        }

        @media(max-width: 700px) {
            header {
                flex-direction: column;
                gap: 20px;
            }

            nav a {
                margin: 7px;
                font-size: 13px;
            }

            .hero h1 {
                font-size: 43px;
            }

            .hero p {
                font-size: 15px;
            }

            section {
                padding: 60px 6%;
            }
        }
    </style>
</head>

<body>

    <header>
        <div class="logo">RAMUCHOR.</div>

        <nav>
            <a href="#home">Home</a>
            <a href="#about">About</a>
            <a href="#skills">Skills</a>
            <a href="#education">Education</a>
            <a href="#projects">Projects</a>
            <a href="#contact">Contact</a>
        </nav>
    </header>

    <div class="hero" id="home">
        <h3>HELLO, WELCOME TO MY WEBSITE</h3>

        <h1>I'M <span>RAMUCHOR</span></h1>

        <p>
            BCA Student | Future Developer | Tech Enthusiast
            <br>
            Learning Today, Building Tomorrow.
        </p>

        <a href="#about" class="btn">EXPLORE MORE</a>
    </div>

    <section id="about">
        <h2 class="title">ABOUT <span>ME</span></h2>

        <div class="about">
            <p>
                Hello! I am RAMUCHOR, a passionate Bachelor of
                Computer Applications (BCA) student. I love
                technology, programming, web development and
                exploring new digital ideas.

                My goal is to become a skilled software developer
                and create amazing things through technology.
            </p>
        </div>
    </section>

    <section id="skills">
        <h2 class="title">MY <span>SKILLS</span></h2>

        <div class="skills-container">
            <div class="skill">HTML</div>
            <div class="skill">CSS</div>
            <div class="skill">C Programming</div>
            <div class="skill">C++</div>
            <div class="skill">Python</div>
            <div class="skill">MS Office</div>
            <div class="skill">Problem Solving</div>
        </div>
    </section>

    <section id="education">
        <h2 class="title">MY <span>EDUCATION</span></h2>

        <div class="education-card">
            <h3>Bachelor of Computer Applications (BCA)</h3>
            <p>
                Currently Studying
                <br>
                Learning Programming, Computer Science,
                Database Management and Web Technology.
            </p>
        </div>
    </section>

    <section id="projects">
        <h2 class="title">MY <span>PROJECTS</span></h2>

        <div class="project-card">
            <h3>Personal Portfolio Website</h3>
            <p>
                A modern personal website created using HTML
                and CSS to showcase my skills and education.
            </p>
        </div>

        <div class="project-card">
            <h3>C Programming Projects</h3>
            <p>
                Practicing programming logic, loops,
                conditions and problem-solving using C.
            </p>
        </div>
    </section>

    <section id="contact">
        <h2 class="title">CONTACT <span>ME</span></h2>

        <div class="contact">
            <p>Let's connect and create something amazing!</p>
            <p>Email: yourmail@example.com</p>
            <p>Location: Nepal 🇳🇵</p>

            <a href="mailto:yourmail@example.com" class="btn">
                SEND EMAIL
            </a>
        </div>
    </section>

    <footer>
        <p>© 2026 <span>RAMUCHOR</span>. All Rights Reserved.</p>
        <p>Designed with ❤️ by RAMUCHOR</p>
    </footer>

</body>
</html>
