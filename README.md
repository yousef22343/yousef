<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>القارئ يوسف سيد</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        :root {
            --primary-color: #2e8b57; /* Sea Green */
            --secondary-color: #d4af37; /* Golden */
            --text-color: #333;
            --bg-color: #f9f7f2;
            --card-bg: #ffffff;
            --pattern-bg: rgba(46, 139, 87, 0.05);
            --shadow: 0 4px 10px rgba(0, 0, 0, 0.1), 0 0 15px rgba(0,0,0,0.05); /* Enhanced shadow */
            --transition: all 0.3s ease;
        }

        [data-theme="dark"] {
            --text-color: #f9f7f2;
            --bg-color: #1a1a1a;
            --card-bg: #2d2d2d;
            --pattern-bg: rgba(212, 175, 55, 0.05);
            --shadow: 0 4px 10px rgba(0, 0, 0, 0.3), 0 0 15px rgba(0,0,0,0.15); /* Dark theme shadow */
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            color: var(--text-color);
            background-color: var(--bg-color);
            transition: var(--transition);
            line-height: 1.6;
            overflow-x: hidden;
            direction: rtl; /* Ensure RTL for the whole body */
        }

        .container {
            width: 90%;
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 15px;
        }

        /* Header Styles */
        header {
            background-color: var(--card-bg);
            box-shadow: var(--shadow);
            position: fixed;
            width: 100%;
            top: 0;
            z-index: 1000;
            transition: var(--transition);
        }

        .header-container {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 15px 0;
        }

        .logo {
            display: flex;
            align-items: center;
            font-size: 1.5rem;
            font-weight: bold;
            color: var(--primary-color);
        }

        .logo i {
            margin-right: 10px; /* Adjusted for RTL */
            color: var(--secondary-color);
        }

        nav ul {
            display: flex;
            list-style: none;
        }

        nav ul li {
            margin-left: 25px; /* Adjusted for RTL */
            margin-right: 0;
        }

        nav ul li:last-child {
            margin-left: 0;
        }

        nav ul li a {
            text-decoration: none;
            color: var(--text-color);
            font-weight: 500;
            transition: var(--transition);
            position: relative;
        }

        nav ul li a:hover {
            color: var(--primary-color);
        }

        nav ul li a::after {
            content: '';
            position: absolute;
            bottom: -5px;
            left: 0; /* Adjusted for RTL */
            width: 0;
            height: 2px;
            background-color: var(--secondary-color);
            transition: var(--transition);
        }

        nav ul li a:hover::after {
            width: 100%;
        }

        .theme-toggle {
            background: none;
            border: none;
            color: var(--text-color);
            font-size: 1.2rem;
            cursor: pointer;
            transition: var(--transition);
        }

        .theme-toggle:hover {
            color: var(--primary-color);
        }

        /* Mobile Menu */
        .mobile-menu-btn {
            display: none;
            background: none;
            border: none;
            color: var(--text-color);
            font-size: 1.5rem;
            cursor: pointer;
        }

        /* Hero Section */
        .hero {
            height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            text-align: center;
            background-color: var(--pattern-bg);
            /* More dynamic background gradient */
            background-image: radial-gradient(circle at center, rgba(46, 139, 87, 0.1) 0%, transparent 70%);
            background-size: 150% 150%;
            animation: pulseBackground 10s infinite alternate ease-in-out;
            position: relative;
            overflow: hidden;
            padding-top: 80px; /* To prevent content from being hidden by fixed header */
        }

        .hero::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: radial-gradient(circle at center, transparent 0%, var(--bg-color) 100%);
            z-index: 1;
            opacity: 0.8;
        }

        .hero-content {
            position: relative;
            z-index: 2;
            animation: fadeIn 1.5s ease;
        }

        .profile-img {
            width: 280px; /* Larger */
            height: 280px; /* Larger */
            border-radius: 50%;
            object-fit: cover;
            border: 8px solid var(--secondary-color); /* Thicker border */
            outline: 8px solid var(--primary-color); /* Added an outline for more emphasis */
            outline-offset: 10px; /* Space between border and outline */
            box-shadow: 0 0 30px rgba(212, 175, 55, 0.5), 0 0 50px rgba(46, 139, 87, 0.3); /* Enhanced shadow */
            margin-bottom: 30px; /* More space below image */
            transition: transform 0.4s ease, box-shadow 0.4s ease, outline-offset 0.4s ease;
        }

        .profile-img:hover {
            transform: scale(1.05) rotate(1deg);
            box-shadow: 0 0 40px rgba(212, 175, 55, 0.7), 0 0 60px rgba(46, 139, 87, 0.4);
            outline-offset: 12px;
        }

        .hero h1 {
            font-size: 3.5rem; /* Larger font size */
            margin-bottom: 20px;
            color: var(--primary-color);
            font-weight: bold;
            text-shadow: 2px 2px 5px rgba(0, 0, 0, 0.15);
        }

        .hero p {
            font-size: 1.4rem; /* Larger font size */
            color: var(--text-color);
            max-width: 700px;
            margin: 0 auto;
        }

        /* Section Styles */
        section {
            padding: 100px 0; /* More padding */
        }

        .section-title {
            text-align: center;
            margin-bottom: 60px; /* More margin */
            position: relative;
            font-size: 2.8rem; /* Larger font size */
            color: var(--primary-color);
        }

        .section-title::after {
            content: '';
            position: absolute;
            bottom: -15px; /* Adjust position */
            right: 50%;
            transform: translateX(50%);
            width: 120px; /* Wider line */
            height: 5px; /* Thicker line */
            background-color: var(--secondary-color);
            border-radius: 2px;
        }

        /* Audio Section */
        .audio-section {
            background-color: var(--pattern-bg);
        }

        .audio-container {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
            gap: 30px;
        }

        .audio-card {
            background-color: var(--card-bg);
            border-radius: 15px; /* More rounded */
            padding: 25px; /* More padding */
            box-shadow: var(--shadow);
            transition: var(--transition);
        }

        .audio-card:hover {
            transform: translateY(-10px) scale(1.02); /* More pronounced hover effect */
            box-shadow: 0 15px 30px rgba(0, 0, 0, 0.2), 0 0 20px rgba(0,0,0,0.1); /* Stronger shadow on hover */
        }

        .audio-title {
            font-size: 1.4rem;
            margin-bottom: 20px;
            color: var(--primary-color);
            text-align: center;
            font-weight: 600;
        }

        .custom-audio-player {
            width: 100%;
            display: flex;
            align-items: center;
            background-color: var(--bg-color);
            border-radius: 40px; /* More rounded */
            padding: 12px 18px; /* More padding */
            box-shadow: inset 0 0 8px rgba(0, 0, 0, 0.15); /* Stronger inset shadow */
        }

        .play-btn {
            background-color: var(--primary-color);
            color: white;
            border: none;
            width: 50px; /* Larger button */
            height: 50px; /* Larger button */
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            cursor: pointer;
            margin-left: 18px; /* Adjusted for RTL */
            transition: var(--transition);
            font-size: 1.2rem;
            flex-shrink: 0; /* Prevent shrinking */
        }

        .play-btn:hover {
            background-color: var(--secondary-color);
            transform: scale(1.1);
            box-shadow: 0 5px 15px rgba(0,0,0,0.2);
        }

        .progress-container {
            flex-grow: 1;
            height: 8px; /* Thicker progress bar */
            background-color: #ddd;
            border-radius: 5px;
            margin: 0 12px;
            cursor: pointer;
            position: relative;
        }

        .progress {
            height: 100%;
            background-color: var(--primary-color);
            border-radius: 5px;
            width: 0%;
            transition: width 0.1s linear; /* Smooth progress update */
        }

        .time {
            color: var(--text-color);
            font-size: 1rem;
            min-width: 95px;
            text-align: center;
            flex-shrink: 0; /* Prevent shrinking */
        }
        
        /* About Section */
        .about-section {
            background-color: var(--pattern-bg);
        }

        .about-content {
            display: flex;
            align-items: center;
            gap: 50px;
            flex-wrap: wrap; /* Allow wrapping on smaller screens */
            justify-content: center;
        }

        .about-img {
            flex: 1;
            max-width: 450px; /* Slightly larger image in about */
            min-width: 300px; /* Ensure it doesn't get too small */
            border-radius: 15px; /* More rounded corners */
            overflow: hidden;
            box-shadow: var(--shadow);
            border: 4px solid var(--secondary-color); /* Added border */
            transition: transform 0.3s ease, box-shadow 0.3s ease;
        }

        .about-img img {
            width: 100%;
            height: auto;
            display: block;
            object-fit: cover;
            border-radius: 12px; /* Slightly less rounded than container */
        }

        .about-img:hover {
            transform: scale(1.02);
            box-shadow: 0 8px 20px rgba(0, 0, 0, 0.2);
        }

        .about-text {
            flex: 2;
            max-width: 600px;
        }

        .about-text p {
            margin-bottom: 20px;
            font-size: 1.2rem; /* Slightly larger font */
            line-height: 1.8;
            color: var(--text-color);
        }

        /* Contact Section */
        .contact-container {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 50px;
        }

        .contact-form {
            background-color: var(--card-bg);
            padding: 35px; /* More padding */
            border-radius: 15px; /* More rounded */
            box-shadow: var(--shadow);
            transition: var(--transition);
        }
        .contact-form:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 25px rgba(0,0,0,0.15), 0 0 15px rgba(0,0,0,0.08);
        }

        .form-group {
            margin-bottom: 25px; /* More space */
        }

        .form-group label {
            display: block;
            margin-bottom: 10px; /* More space */
            color: var(--primary-color);
            font-weight: 600; /* Bolder label */
            font-size: 1.1rem;
        }

        .form-group input,
        .form-group textarea {
            width: 100%;
            padding: 14px; /* More padding */
            border: 1px solid #ddd;
            border-radius: 8px; /* More rounded inputs */
            background-color: var(--bg-color);
            color: var(--text-color);
            font-family: inherit;
            font-size: 1rem;
            transition: var(--transition);
        }

        .form-group input:focus,
        .form-group textarea:focus {
            outline: none;
            border-color: var(--primary-color);
            box-shadow: 0 0 0 4px rgba(46, 139, 87, 0.25); /* Stronger focus shadow */
        }

        .submit-btn {
            background-color: var(--primary-color);
            color: white;
            border: none;
            padding: 14px 40px; /* More padding */
            border-radius: 8px; /* More rounded button */
            cursor: pointer;
            font-size: 1.1rem;
            font-weight: 600;
            transition: var(--transition);
        }

        .submit-btn:hover {
            background-color: var(--secondary-color);
            transform: translateY(-3px) scale(1.02);
            box-shadow: 0 8px 20px rgba(0, 0, 0, 0.2);
        }

        .contact-info {
            display: flex;
            flex-direction: column;
            justify-content: center;
        }

        .contact-info h3 {
            font-size: 2rem;
            color: var(--primary-color);
            margin-bottom: 25px;
        }

        .contact-info p {
            margin-bottom: 15px;
            font-size: 1.15rem;
            color: var(--text-color);
        }

        .contact-info p i {
            margin-left: 12px; /* Adjusted for RTL */
            color: var(--secondary-color);
            font-size: 1.25rem;
        }

        .social-links {
            display: flex;
            gap: 20px; /* More space between icons */
            margin-top: 30px;
            justify-content: flex-start; /* Align left in RTL */
        }

        .social-link {
            width: 60px; /* Larger icons */
            height: 60px; /* Larger icons */
            border-radius: 50%;
            background-color: var(--primary-color);
            color: white;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.6rem; /* Larger icon font */
            transition: var(--transition);
            text-decoration: none;
            box-shadow: 0 4px 10px rgba(0,0,0,0.15);
        }

        .social-link:hover {
            background-color: var(--secondary-color);
            transform: translateY(-7px) scale(1.15) rotate(5deg); /* More dynamic hover */
            box-shadow: 0 12px 25px rgba(0, 0, 0, 0.25), 0 0 15px rgba(0,0,0,0.1);
        }

        /* Footer */
        footer {
            background-color: var(--card-bg);
            padding: 30px 0;
            text-align: center;
            box-shadow: 0 -4px 6px rgba(0, 0, 0, 0.1);
        }

        footer p {
            color: var(--text-color);
            font-size: 1rem;
            margin-bottom: 5px;
        }
        footer p:last-child {
            margin-bottom: 0;
            font-size: 0.9rem;
            color: #888; /* Slightly lighter color for developer info */
        }

        /* Animations */
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(30px); } /* More pronounced fade in */
            to { opacity: 1; transform: translateY(0); }
        }
        @keyframes pulseBackground {
            0% { background-size: 150% 150%; background-position: center center; }
            50% { background-size: 160% 160%; background-position: center center; }
            100% { background-size: 150% 150%; background-position: center center; }
        }


        .fade-in {
            opacity: 0;
            transform: translateY(30px); /* More pronounced initial transform */
            transition: opacity 0.8s ease, transform 0.8s ease; /* Slower, smoother transition */
        }

        .fade-in.visible {
            opacity: 1;
            transform: translateY(0);
        }

        /* Responsive Styles */
        @media (max-width: 992px) {
            .about-content {
                flex-direction: column;
                text-align: center;
            }

            .about-img {
                margin-bottom: 40px;
            }

            .contact-container {
                grid-template-columns: 1fr;
            }

            .contact-info {
                text-align: center;
                margin-top: 50px;
            }
            .social-links {
                justify-content: center; /* Center social links on smaller screens */
            }
        }

        @media (max-width: 768px) {
            nav ul {
                display: none;
            }

            .mobile-menu-btn {
                display: block;
            }

            .hero h1 {
                font-size: 2.8rem;
            }

            .hero p {
                font-size: 1.2rem;
            }

            .profile-img {
                width: 220px;
                height: 220px;
                outline-offset: 8px;
            }

            .section-title {
                font-size: 2.2rem;
            }
            section {
                padding: 80px 0;
            }
        }

        @media (max-width: 576px) {
            .header-container {
                flex-direction: column;
                gap: 15px;
            }

            .logo {
                font-size: 1.4rem;
            }

            .hero h1 {
                font-size: 2.2rem;
            }

            .hero p {
                font-size: 1rem;
            }

            .audio-container {
                grid-template-columns: 1fr;
            }

            .contact-form, .contact-info {
                padding: 25px;
            }
        }
    </style>
</head>
<body>
    <!-- Header -->
    <header>
        <div class="container header-container">
            <div class="logo">
                <i class="fas fa-mosque"></i>
                <span>القارئ يوسف سيد</span>
            </div>
            <nav>
                <ul>
                    <li><a href="#home">الرئيسية</a></li>
                    <li><a href="#recitations">التلاوات</a></li>
                    <li><a href="#about">عني</a></li>
                    <li><a href="#contact">تواصل معي</a></li>
                </ul>
            </nav>
            <div>
                <button class="theme-toggle" id="theme-toggle">
                    <i class="fas fa-moon"></i>
                </button>
                <button class="mobile-menu-btn">
                    <i class="fas fa-bars"></i>
                </button>
            </div>
        </div>
    </header>

    <!-- Hero Section -->
    <section id="home" class="hero">
        <div class="hero-content">
            <img src="https://drive.google.com/uc?id=1jCquCBsfBaYZxoDxpPJV9Sk0WEdNQ1AL&export=view" alt="يوسف سيد" class="profile-img">
            <h1>القارئ يوسف سيد</h1>
            <p>تلاوات عطرة لآيات القرآن الكريم بصوت يلامس القلوب.</p>
        </div>
    </section>

    <!-- Audio Section -->
    <section id="recitations" class="audio-section">
        <div class="container">
            <h2 class="section-title fade-in">الاستماع للتلاوات</h2>
            <div class="audio-container">
                <div class="audio-card fade-in">
                    <h3 class="audio-title">سورة الفاتحة</h3>
                    <div class="custom-audio-player">
                        <button class="play-btn" data-src="https://www.dropbox.com/scl/fi/8pnt7dk0lektbibhfkk9b/--2.wav?rlkey=a0qd86l17pjk701nd6ev2rg7w&st=aq8wtlyq&dl=0">
                            <i class="fas fa-play"></i>
                        </button>
                        <div class="progress-container">
                            <div class="progress"></div>
                        </div>
                        <div class="time">0:00 / 0:00</div>
                    </div>
                </div>
                <div class="audio-card fade-in">
                    <h3 class="audio-title">سورة البقرة (مقتطف)</h3>
                    <div class="custom-audio-player">
                        <button class="play-btn" data-src="https://www.dropbox.com/scl/fi/53f65irv8jtf133ua9exf/--2.wav?rlkey=ulfe041m1es4ia5vy24fcxtaq&st=42y4v9zp&dl=0">
                            <i class="fas fa-play"></i>
                        </button>
                        <div class="progress-container">
                            <div class="progress"></div>
                        </div>
                        <div class="time">0:00 / 0:00</div>
                    </div>
                </div>
                <div class="audio-card fade-in">
                    <h3 class="audio-title">تلاوة جديدة</h3>
                    <div class="custom-audio-player">
                        <button class="play-btn" data-src="https://drive.google.com/uc?id=1DOgcrc6googkya2CkQc6wYQwVJfYS1_1&export=download">
                            <i class="fas fa-play"></i>
                        </button>
                        <div class="progress-container">
                            <div class="progress"></div>
                        </div>
                        <div class="time">0:00 / 0:00</div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- About Section -->
    <section id="about" class="about-section">
        <div class="container">
            <h2 class="section-title fade-in">عن القارئ</h2>
            <div class="about-content fade-in">
                <div class="about-img">
                    <img src="https://drive.google.com/uc?id=1jCquCBsfBaYZxoDxpPJV9Sk0WEdNQ1AL&export=view" alt="يوسف سيد">
                </div>
                <div class="about-text">
                    <p>هو شاب مصري.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section id="contact" class="contact-section">
        <div class="container">
            <h2 class="section-title fade-in">تواصل معي</h2>
            <div class="contact-container">
                <div class="contact-form fade-in">
                    <form id="contact-form">
                        <div class="form-group">
                            <label for="name">الاسم</label>
                            <input type="text" id="name" name="name" required>
                        </div>
                        <div class="form-group">
                            <label for="email">البريد الإلكتروني</label>
                            <input type="email" id="email" name="email" required>
                        </div>
                        <div class="form-group">
                            <label for="message">الرسالة</label>
                            <textarea id="message" name="message" rows="5" required></textarea>
                        </div>
                        <button type="submit" class="submit-btn">إرسال</button>
                    </form>
                </div>
                <div class="contact-info fade-in">
                    <h3>معلومات التواصل</h3>
                    <p>يمكنك التواصل معي عبر البريد الإلكتروني أو متابعة قناتي على يوتيوب.</p>
                    <p><i class="fas fa-envelope"></i> 12345yousef00@gmail.com</p>
                    <div class="social-links">
                        <a href="https://www.youtube.com/channel/UCAfGGB26hZMi8EoXGD5r5RQ" class="social-link" target="_blank" title="قناة يوسف سيد على يوتيوب"><i class="fab fa-youtube"></i></a>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <div class="container">
            <p>جميع الحقوق محفوظة © 2023 - القارئ يوسف سيد</p>
            <p>تطوير بواسطة: يوسف سيد - 12345yousef00@gmail.com</p>
        </div>
    </footer>

    <script>
        // Theme Toggle
        const themeToggle = document.getElementById('theme-toggle');
        const body = document.body;
        const themeIcon = themeToggle.querySelector('i');
        
        // Check for saved theme preference or default to light
        const currentTheme = localStorage.getItem('theme') || 'light';
        if (currentTheme === 'dark') {
            body.setAttribute('data-theme', 'dark');
            themeIcon.classList.replace('fa-moon', 'fa-sun');
        }
        
        themeToggle.addEventListener('click', () => {
            if (body.getAttribute('data-theme') === 'dark') {
                body.removeAttribute('data-theme');
                themeIcon.classList.replace('fa-sun', 'fa-moon');
                localStorage.setItem('theme', 'light');
            } else {
                body.setAttribute('data-theme', 'dark');
                themeIcon.classList.replace('fa-moon', 'fa-sun');
                localStorage.setItem('theme', 'dark');
            }
        });
        
        // Smooth Scrolling
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                const target = document.querySelector(this.getAttribute('href'));
                if (target) {
                    window.scrollTo({
                        top: target.offsetTop - 80, // Adjust for fixed header height
                        behavior: 'smooth'
                    });
                }
            });
        });
        
        // Fade In Animation on Scroll
        const fadeElements = document.querySelectorAll('.fade-in');
        
        const fadeInOnScroll = () => {
            fadeElements.forEach(element => {
                const elementTop = element.getBoundingClientRect().top;
                const elementVisible = 150;
                
                if (elementTop < window.innerHeight - elementVisible) {
                    element.classList.add('visible');
                } else {
                    // Optional: remove visible class if scrolled up, for repeat animations
                    // element.classList.remove('visible'); 
                }
            });
        };
        
        window.addEventListener('scroll', fadeInOnScroll);
        fadeInOnScroll(); // Run once on page load
        
        // Audio Player Functionality
        const audioPlayers = document.querySelectorAll('.custom-audio-player');
        let currentAudio = null;
        let currentPlayBtn = null;
        
        audioPlayers.forEach(player => {
            const playBtn = player.querySelector('.play-btn');
            const progressBar = player.querySelector('.progress');
            const timeDisplay = player.querySelector('.time');
            const progressContainer = player.querySelector('.progress-container');
            const audioSrc = playBtn.getAttribute('data-src');
            
            // Create audio element
            const audio = new Audio();
            audio.src = audioSrc;
            
            // Play/Pause functionality
            playBtn.addEventListener('click', () => {
                const icon = playBtn.querySelector('i');
                
                if (currentAudio && currentAudio !== audio) {
                    currentAudio.pause();
                    if (currentPlayBtn) {
                        currentPlayBtn.querySelector('i').classList.replace('fa-pause', 'fa-play');
                        currentPlayBtn.classList.remove('playing');
                    }
                }
                
                if (audio.paused) {
                    audio.play();
                    icon.classList.replace('fa-play', 'fa-pause');
                    playBtn.classList.add('playing');
                    currentAudio = audio;
                    currentPlayBtn = playBtn;
                } else {
                    audio.pause();
                    icon.classList.replace('fa-pause', 'fa-play');
                    playBtn.classList.remove('playing');
                    currentAudio = null;
                    currentPlayBtn = null;
                }
            });
            
            // Update progress bar and time display
            audio.addEventListener('timeupdate', () => {
                if (isNaN(audio.duration)) return; // Avoid NaN errors
                
                const progress = (audio.currentTime / audio.duration) * 100;
                progressBar.style.width = ${progress}%;
                
                const currentMinutes = Math.floor(audio.currentTime / 60);
                const currentSeconds = Math.floor(audio.currentTime % 60);
                const durationMinutes = Math.floor(audio.duration / 60) || 0;
                const durationSeconds = Math.floor(audio.duration % 60) || 0;
                
                timeDisplay.textContent = ${currentMinutes}:${currentSeconds < 10 ? '0' : ''}${currentSeconds} / ${durationMinutes}:${durationSeconds < 10 ? '0' : ''}${durationSeconds};
            });

            // Set initial duration when metadata is loaded
            audio.addEventListener('loadedmetadata', () => {
                if (isNaN(audio.duration)) return;
                const durationMinutes = Math.floor(audio.duration / 60) || 0;
                const durationSeconds = Math.floor(audio.duration % 60) || 0;
                timeDisplay.textContent = 0:00 / ${durationMinutes}:${durationSeconds < 10 ? '0' : ''}${durationSeconds};
            });
            
            // Seek functionality
            progressContainer.addEventListener('click', (e) => {
                if (isNaN(audio.duration)) return;
                const width = progressContainer.clientWidth;
                const clickX = e.offsetX;
                const duration = audio.duration;
                audio.currentTime = (clickX / width) * duration;
            });
            
            // Reset when audio ends
            audio.addEventListener('ended', () => {
                const icon = playBtn.querySelector('i');
                icon.classList.replace('fa-pause', 'fa-play');
                playBtn.classList.remove('playing');
                progressBar.style.width = '0%';
                timeDisplay.textContent = '0:00 / 0:00';
                currentAudio = null;
                currentPlayBtn = null;
            });
        });
        
        // Contact Form
        const contactForm = document.getElementById('contact-form');
        contactForm.addEventListener('submit', (e) => {
            e.preventDefault();
            
            // Get form values
            const name = document.getElementById('name').value;
            const email = document.getElementById('email').value;
            const message = document.getElementById('message').value;
            
            // Here you would normally send the form data to a server
            // For this example, we'll just show a success message
            const successMessage = document.createElement('div');
            successMessage.style.backgroundColor = 'var(--primary-color)';
            successMessage.style.color = 'white';
            successMessage.style.padding = '15px';
            successMessage.style.borderRadius = '5px';
            successMessage.style.marginTop = '20px';
            successMessage.style.textAlign = 'center';
            successMessage.textContent = 'تم إرسال رسالتك بنجاح! سنتواصل معك قريباً.';
            
            contactForm.appendChild(successMessage);
            contactForm.reset();
            
            // Remove success message after 5 seconds
            setTimeout(() => {
                successMessage.remove();
            }, 5000);
        });
    </script>
</body>
</html>
