# nilaysingha.github.io
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Nilay Singha - AI & ML Portfolio</title>
    <!-- Google Fonts -->
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@600;700&family=Roboto&display=swap" rel="stylesheet">
    <!-- CSS Styles -->
    <style>
        /* Global Styles */
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Roboto', sans-serif;
        }

        body {
            background-color: #0f172a;
            color: #ffffff;
            line-height: 1.6;
            scroll-behavior: smooth;
        }

        a {
            color: #3b82f6;
            text-decoration: none;
        }

        header {
            background-color: #1e293b;
            padding: 20px 50px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            position: fixed;
            width: 100%;
            top: 0;
            z-index: 1000;
        }

        header h1 {
            font-family: 'Poppins', sans-serif;
            font-size: 24px;
            color: #3b82f6;
        }

        nav a {
            margin-left: 20px;
            font-weight: 500;
        }

        section {
            padding: 100px 50px;
            min-height: 100vh;
        }

        .hero {
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            background-color: #0f172a;
        }

        .hero h2 {
            font-family: 'Poppins', sans-serif;
            font-size: 36px;
            margin-bottom: 10px;
            color: #3b82f6;
        }

        .hero p {
            font-size: 18px;
            max-width: 600px;
            margin-bottom: 20px;
        }

        .hero button {
            padding: 10px 20px;
            background-color: #3b82f6;
            border: none;
            border-radius: 5px;
            cursor: pointer;
            color: #ffffff;
            font-weight: bold;
            transition: background-color 0.3s;
        }

        .hero button:hover {
            background-color: #6366f1;
        }

        /* About Section */
        #about h2, #skills h2, #services h2, #projects h2, #contact h2 {
            font-family: 'Poppins', sans-serif;
            font-size: 28px;
            color: #3b82f6;
            margin-bottom: 20px;
        }

        #about p, #skills p {
            max-width: 800px;
            margin-bottom: 15px;
        }

        /* Skills Section */
        .skill-bar {
            margin-bottom: 15px;
        }

        .skill-bar span {
            display: block;
            font-weight: 500;
        }

        .skill-bar div {
            background-color: #1e293b;
            border-radius: 5px;
            overflow: hidden;
            margin-top: 5px;
        }

        .skill-bar div div {
            height: 20px;
            background-color: #3b82f6;
            width: 0;
        }

        /* Services Section */
        .services-container {
            display: flex;
            flex-wrap: wrap;
            gap: 20px;
        }

        .service-card {
            background-color: #1e293b;
            padding: 20px;
            border-radius: 10px;
            flex: 1 1 250px;
            transition: transform 0.3s;
        }

        .service-card:hover {
            transform: translateY(-5px);
        }

        /* Projects Section */
        .projects-container {
            display: flex;
            flex-wrap: wrap;
            gap: 20px;
        }

        .project-card {
            background-color: #1e293b;
            padding: 20px;
            border-radius: 10px;
            flex: 1 1 300px;
            transition: transform 0.3s;
        }

        .project-card:hover {
            transform: translateY(-5px);
        }

        .project-card a {
            display: inline-block;
            margin-top: 10px;
            color: #3b82f6;
        }

        /* Contact Section */
        #contact form {
            max-width: 500px;
            margin-top: 20px;
        }

        #contact input, #contact textarea {
            width: 100%;
            padding: 10px;
            margin-bottom: 10px;
            border-radius: 5px;
            border: none;
            background-color: #1e293b;
            color: #ffffff;
        }

        #contact button {
            padding: 10px 20px;
            background-color: #3b82f6;
            border: none;
            border-radius: 5px;
            cursor: pointer;
            font-weight: bold;
        }

        #contact button:hover {
            background-color: #6366f1;
        }

        /* Footer */
        footer {
            text-align: center;
            padding: 20px;
            background-color: #1e293b;
        }

        /* Responsive */
        @media (max-width: 768px) {
            header {
                flex-direction: column;
            }

            nav {
                margin-top: 10px;
            }

            .services-container, .projects-container {
                flex-direction: column;
            }
        }
    </style>
</head>
<body>
    <!-- Header -->
    <header>
        <h1>Nilay Singha</h1>
        <nav>
            <a href="#about">About</a>
            <a href="#skills">Skills</a>
            <a href="#services">Services</a>
            <a href="#projects">Projects</a>
            <a href="#contact">Contact</a>
        </nav>
    </header>

    <!-- Hero Section -->
    <section class="hero" id="home">
        <h2>Aspiring AI & ML Engineer</h2>
        <p>B.Tech CSE (AI & ML) student passionate about Python, Machine Learning models, and solving real-world problems through AI.</p>
        <button onclick="document.getElementById('contact').scrollIntoView({ behavior: 'smooth' })">Contact Me</button>
    </section>

    <!-- About Section -->
    <section id="about">
        <h2>About Me</h2>
        <p>I am Nilay Singha, a B.Tech CSE student specializing in Artificial Intelligence and Machine Learning. Passionate about exploring ML algorithms, data analysis, and real-world problem solving through AI.</p>
        <p>Education: B.Tech CSE (AI & ML), Brainware University, Expected Graduation: 2027</p>
        <p>Academic Work: Completed coursework in Artificial Intelligence, Machine Learning, Data Structures, and Python Programming. Implemented ML algorithms such as Linear Regression, KNN, and Decision Trees as part of academic learning. Worked on mini-projects involving data preprocessing, model training, and evaluation.</p>
    </section>

    <!-- Skills Section -->
    <section id="skills">
        <h2>Skills</h2>
        <div class="skill-bar">
            <span>Python</span>
            <div><div style="width:90%"></div></div>
        </div>
        <div class="skill-bar">
            <span>Java</span>
            <div><div style="width:40%"></div></div>
        </div>
        <div class="skill-bar">
            <span>Data Structures & Algorithms</span>
            <div><div style="width:50%"></div></div>
        </div>
        <div class="skill-bar">
            <span>Machine Learning</span>
            <div><div style="width:70%"></div></div>
        </div>
        <div class="skill-bar">
            <span>HTML/CSS/JavaScript</span>
            <div><div style="width:60%"></div></div>
        </div>
        <div class="skill-bar">
            <span>Soft Skills</span>
            <div><div style="width:80%"></div></div>
        </div>
    </section>

    <!-- Services Section -->
    <section id="services">
        <h2>Services</h2>
        <div class="services-container">
            <div class="service-card">
                <h3>Machine Learning Models (Academic)</h3>
                <p>Building and training basic ML models such as Linear Regression, KNN, and Decision Trees using Python and scikit-learn.</p>
            </div>
            <div class="service-card">
                <h3>Academic Mini-Projects</h3>
                <p>Developing AI/ML-based mini projects for college assignments, including problem understanding, model implementation, and result evaluation.</p>
            </div>
            <div class="service-card">
                <h3>Frontend Web Development (Beginner)</h3>
                <p>Creating simple responsive websites using HTML, CSS, and basic JavaScript for personal and academic projects.</p>
            </div>
        </div>
    </section>

    <!-- Projects Section -->
    <section id="projects">
        <h2>Projects</h2>
        <div class="projects-container">
            <div class="project-card">
                <h3>Basic Web Portfolio Website</h3>
                <p>Developed a personal portfolio website using HTML, CSS, and JavaScript. Showcases projects, skills, and academic achievements.</p>
                <a href="https://github.com/z5qfrfgv45-del" target="_blank">View on GitHub</a>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section id="contact">
        <h2>Contact Me</h2>
        <p>Email: nilaysingha69@gmail.com</p>
        <p>Phone: 8250826384</p>
        <p>LinkedIn: <a href="http://linkedin.com/in/nilay-singha" target="_blank">linkedin.com/in/nilay-singha</a></p>
        <p>GitHub: <a href="https://github.com/z5qfrfgv45-del" target="_blank">github.com/z5qfrfgv45-del</a></p>

        <form>
            <input type="text" placeholder="Your Name" required>
            <input type="email" placeholder="Your Email" required>
            <textarea placeholder="Your Message" rows="5" required></textarea>
            <button type="submit">Send Message</button>
        </form>
    </section>

    <!-- Footer -->
    <footer>
        <p>&copy; 2025 Nilay Singha. All rights reserved.</p>
    </footer>

    <!-- JavaScript -->
    <script>
        // Skill bar animation
        window.addEventListener('load', () => {
            const skillDivs = document.querySelectorAll('.skill-bar div div');
            skillDivs.forEach((bar) => {
                const width = bar.style.width;
                bar.style.width = '0';
                setTimeout(() => {
                    bar.style.width = width;
                    bar.style.transition = 'width 2s';
                }, 300);
            });
        });
    </script>
</body>
</html>