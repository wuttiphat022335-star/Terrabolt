<!DOCTYPE html>
<html lang="th">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Portfolio | วุฒิภัทร อินตะนัย</title>

    <style>
        /* ========================================
           ตั้งค่าพื้นฐานของเว็บไซต์
        ======================================== */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            scroll-behavior: smooth;
        }

        :root {
            /* สีหลัก มหาวิทยาลัยเกษตรศาสตร์ (เขียวใบไม้) */
            --primary: #006633;
            --dark-primary: #004723;
            --light-primary: #EAF5EE;
            --border-accent: #A5D6B7;
            --black: #151515;
            --white: #FFFFFF;
            --gray: #666666;
        }

        body {
            font-family: Arial, "Tahoma", sans-serif;
            background: var(--white);
            color: #222;
            line-height: 1.6;
        }

        /* ========================================
           Header / Navigation
        ======================================== */
        header {
            position: sticky;
            top: 0;
            z-index: 1000;
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 12px 8%;
            background: rgba(255, 255, 255, 0.97);
            box-shadow: 0 2px 12px rgba(0, 0, 0, 0.10);
        }

        /* โลโก้ + ชื่อเว็บไซต์ */
        .logo {
            display: flex;
            align-items: center;
            gap: 12px;
            font-size: 24px;
            font-weight: bold;
            color: var(--primary);
        }

        /* ช่องวงกลมสำหรับโลโก้ มก. ด้านบน Header */
        .logo-box {
            width: 58px;
            height: 58px;
            border-radius: 50%;
            background: var(--light-primary);
            border: 2px solid var(--border-accent);
            display: flex;
            justify-content: center;
            align-items: center;
            overflow: hidden;
            box-shadow: 0 2px 8px rgba(0, 102, 51, 0.15);
        }

        .logo-box img {
            width: 100%;
            height: 100%;
            object-fit: contain;
            padding: 4px;
        }

        /* Navigation */
        nav ul {
            display: flex;
            gap: 30px;
            list-style: none;
        }

        nav a {
            text-decoration: none;
            color: var(--black);
            font-weight: bold;
            transition: 0.3s;
        }

        nav a:hover {
            color: var(--primary);
        }

        /* ========================================
           Hero Section
        ======================================== */
        .hero {
            min-height: 90vh;
            display: flex;
            justify-content: center;
            align-items: center;
            text-align: center;
            padding: 50px 8%;
            background: linear-gradient(135deg, #ffffff 50%, var(--light-primary) 50%);
        }

        .hero-content {
            max-width: 850px;
        }

        .hero-logo {
            width: 150px;
            height: auto;
            object-fit: contain;
            margin-bottom: 20px;
            filter: drop-shadow(0 5px 12px rgba(0, 102, 51, 0.2));
        }

        .hero h1 {
            font-size: 55px;
            color: var(--black);
            margin-bottom: 15px;
        }

        .hero h2 {
            font-size: 28px;
            margin-bottom: 20px;
        }

        .hero h2 span {
            color: var(--primary);
        }

        .hero p {
            font-size: 18px;
            color: var(--gray);
            margin-bottom: 30px;
        }

        /* ========================================
           ปุ่ม
        ======================================== */
        .btn {
            display: inline-block;
            padding: 13px 30px;
            background: var(--primary);
            color: white;
            border-radius: 30px;
            text-decoration: none;
            font-weight: bold;
            transition: 0.3s;
        }

        .btn:hover {
            background: var(--dark-primary);
            transform: translateY(-3px);
        }

        /* ========================================
           Section ทั่วไป
        ======================================== */
        section {
            padding: 90px 8%;
        }

        .section-title {
            text-align: center;
            margin-bottom: 50px;
        }

        .section-title h2 {
            font-size: 36px;
            color: var(--black);
        }

        .section-title p {
            color: var(--gray);
            margin-top: 8px;
        }

        /* ========================================
           About Section
        ======================================== */
        .about {
            max-width: 1000px;
            margin: auto;
            display: grid;
            grid-template-columns: 1fr 2fr;
            gap: 50px;
            align-items: center;
        }

        .profile-box {
            width: 250px;
            height: 250px;
            margin: auto;
            border-radius: 50%;
            background: var(--light-primary);
            border: 8px solid var(--border-accent);
            box-shadow: 0 8px 25px rgba(0, 102, 51, 0.15);
            overflow: hidden;
        }

        .profile-box img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }

        .about-text h3 {
            font-size: 28px;
            color: var(--primary);
            margin-bottom: 15px;
        }

        .about-text p {
            color: var(--gray);
            margin-bottom: 20px;
        }

        /* ========================================
           Skills
        ======================================== */
        .skills {
            display: flex;
            flex-wrap: wrap;
            gap: 10px;
        }

        .skill {
            padding: 7px 15px;
            background: var(--light-primary);
            color: var(--dark-primary);
            border: 1px solid var(--border-accent);
            border-radius: 20px;
            font-size: 14px;
            font-weight: bold;
        }

        /* ========================================
           Projects Section
        ======================================== */
        .projects {
            background: var(--light-primary);
        }

        .project-container {
            max-width: 1100px;
            margin: auto;
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 25px;
        }

        .project-card {
            background: white;
            border-radius: 15px;
            box-shadow: 0 5px 20px rgba(0, 0, 0, 0.08);
            border-top: 4px solid var(--primary);
            transition: 0.3s;
            overflow: hidden;
            display: flex;
            flex-direction: column;
        }

        .project-card:hover {
            transform: translateY(-8px);
            box-shadow: 0 12px 30px rgba(0, 102, 51, 0.15);
        }

        /* กรอบใส่รูปผลงาน */
        .project-img {
            width: 100%;
            height: 180px;
            background: #f5f5f5;
            overflow: hidden;
        }

        .project-img img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: 0.3s;
        }

        .project-card:hover .project-img img {
            transform: scale(1.05);
        }

        /* ส่วนเนื้อหาภายในการ์ด */
        .project-info {
            padding: 25px;
            display: flex;
            flex-direction: column;
            flex-grow: 1;
        }

        .project-icon {
            width: 50px;
            height: 50px;
            display: flex;
            justify-content: center;
            align-items: center;
            margin-bottom: 15px;
            border-radius: 12px;
            background: var(--light-primary);
            color: var(--primary);
            font-size: 22px;
        }

        .project-card h3 {
            color: var(--black);
            margin-bottom: 10px;
        }

        .project-card p {
            color: var(--gray);
            margin-bottom: 20px;
            font-size: 14px;
            flex-grow: 1;
        }

        .project-link {
            color: var(--primary);
            text-decoration: none;
            font-weight: bold;
            transition: 0.3s;
        }

        .project-link:hover {
            color: var(--dark-primary);
        }

        /* ========================================
           Contact Section
        ======================================== */
        .contact {
            text-align: center;
        }

        .contact-box {
            max-width: 700px;
            margin: auto;
            padding: 40px;
            background: var(--light-primary);
            border-radius: 20px;
            border: 1px solid var(--border-accent);
            box-shadow: 0 5px 20px rgba(0, 0, 0, 0.05);
        }

        .contact-box p {
            margin: 15px 0;
            font-size: 18px;
        }

        .contact-box a {
            color: var(--primary);
            text-decoration: none;
            font-weight: bold;
        }

        .contact-box a:hover {
            color: var(--dark-primary);
        }

        /* ========================================
           Footer
        ======================================== */
        footer {
            padding: 25px;
            text-align: center;
            background: var(--black);
            color: white;
        }

        footer span {
            color: #4DB87A;
        }

        /* ========================================
           Responsive สำหรับมือถือ
        ======================================== */
        @media (max-width: 768px) {
            header {
                flex-direction: column;
                gap: 10px;
                padding: 12px 5%;
            }

            .logo {
                font-size: 20px;
            }

            .logo-box {
                width: 50px;
                height: 50px;
            }

            nav ul {
                gap: 15px;
                font-size: 14px;
            }

            .hero {
                min-height: 85vh;
                padding: 40px 5%;
            }

            .hero-logo {
                width: 120px;
            }

            .hero h1 {
                font-size: 40px;
            }

            .hero h2 {
                font-size: 22px;
            }

            .hero p {
                font-size: 16px;
            }

            .about {
                grid-template-columns: 1fr;
                text-align: center;
            }

            .skills {
                justify-content: center;
            }

            .project-container {
                grid-template-columns: 1fr;
            }

            .profile-box {
                width: 200px;
                height: 200px;
            }
        }
    </style>
</head>

<body>

    <!-- Header -->
    <header>
        <div class="logo">
            <div class="logo-box">
                <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/9/97/KU_SubLogo.png/600px-KU_SubLogo.png" alt="ตราประจำมหาวิทยาลัยเกษตรศาสตร์">
            </div>
            <span>My Portfolio</span>
        </div>

        <nav>
            <ul>
                <li><a href="#home">Home</a></li>
                <li><a href="#about">About</a></li>
                <li><a href="#projects">Projects</a></li>
                <li><a href="#contact">Contact</a></li>
            </ul>
        </nav>
    </header>

    <main>

        <!-- Hero Section -->
        <section id="home" class="hero">
            <div class="hero-content">
                <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/9/97/KU_SubLogo.png/600px-KU_SubLogo.png" 
                     alt="ตราประจำมหาวิทยาลัยเกษตรศาสตร์" 
                     class="hero-logo">

                <h1>Portfolio 👋</h1>
                <h2>ผมชื่อ <span>วุฒิภัทร อินตะนัย</span></h2>
                <p>
                    คณะวิศวกรรมศาสตร์ สาขาวิศวกรรมเครื่องกล / แมคคาทรอนิกส์<br>
                    มหาวิทยาลัยเกษตรศาสตร์ วิทยาเขตบางเขน
                </p>
                <a href="#projects" class="btn">ดูผลงานของฉัน</a>
            </div>
        </section>

        <!-- About Section -->
        <section id="about">
            <div class="section-title">
                <h2>About Me</h2>
                <p>มาทำความรู้จักกับผมกัน</p>
            </div>

            <div class="about">
                <div class="profile-box">
                    <img src="https://lh3.googleusercontent.com/d/104wUAm3vcR89OvNfZCadx2bL-iKPvJRz=s1000" alt="รูปโปรไฟล์ วุฒิภัทร" onerror="this.src='https://via.placeholder.com/250?text=Profile'">
                </div>

                <div class="about-text">
                    <h3>เกี่ยวกับฉัน</h3>
                    <p>
                        ผมเป็นนักเรียนระดับมัธยมศึกษาตอนปลายจากโรงเรียนธัญรัตน์ ที่สนใจด้านเทคโนโลยีและการพัฒนาโปรแกรม
                        ชอบเรียนรู้สิ่งใหม่ ๆ และนำความรู้ที่ได้มาสร้างเป็นผลงานและโครงงานต่าง ๆ
                    </p>
                    <p>
                        เป้าหมายของผมคือ การพัฒนาทักษะและนำความรู้ไปต่อยอดในการศึกษาระดับมหาวิทยาลัย
                        รวมถึงการสร้างนวัตกรรมที่สามารถนำไปใช้ได้จริงและนำมาใช้ในการประกอบอาชีพ
                    </p>

                    <div class="skills">
                        <span class="skill">HTML</span>
                        <span class="skill">CSS</span>
                        <span class="skill">JavaScript</span>
                        <span class="skill">Python</span>
                        <span class="skill">IoT</span>
                        <span class="skill">Arduino</span>
                    </div>
                </div>
            </div>
        </section>

        <!-- Projects Section -->
        <section id="projects" class="projects">
            <div class="section-title">
                <h2>My Projects</h2>
                <p>ผลงานและโครงงานที่ผมเคยทำ</p>
            </div>

            <div class="project-container">
                
                <!-- Project 1 -->
                <article class="project-card">
                    <div class="project-img">
                        <img src="https://lh3.googleusercontent.com/d/1CutGBjBLD2H5DSKK4lCgt4b5j5rGfU1y=s1000" alt="KidBright Onstage 2026" onerror="this.src='https://via.placeholder.com/400x250?text=Project+1'">
                    </div>
                    <div class="project-info">
                        <div class="project-icon">💻</div>
                        <h3>KidBright Onstage 2026</h3>
                        <p>ทีมของผมได้เข้ารอบ 10 ทีมสุดท้าย (ระดับประเทศ) ผมรับหน้าที่ทางด้านหุ่นยนต์ครับ</p>
                        <a href="https://drive.google.com/file/d/1CutGBjBLD2H5DSKK4lCgt4b5j5rGfU1y/view?usp=sharing" target="_blank" class="project-link">ดูรายละเอียด →</a>
                    </div>
                </article>

                <!-- Project 2 -->
                <article class="project-card">
                    <div class="project-img">
                        <img src="https://lh3.googleusercontent.com/d/1YAShPzSgTAx9DjCh7k1bD_DA8LD_MR7T=s1000" alt="DEPA Coding Thailand" onerror="this.src='https://via.placeholder.com/400x250?text=Project+2'">
                    </div>
                    <div class="project-info">
                        <div class="project-icon">🤖</div>
                        <h3>DEPA Coding Thailand</h3>
                        <p>โครงงาน Internet of Things ที่ใช้เซนเซอร์ในการเก็บข้อมูล และนำข้อมูลมาแสดงผล</p>
                        <a href="https://drive.google.com/file/d/1YAShPzSgTAx9DjCh7k1bD_DA8LD_MR7T/view?usp=sharing" target="_blank" class="project-link">ดูรายละเอียด →</a>
                    </div>
                </article>

                <!-- Project 3 -->
                <article class="project-card">
                    <div class="project-img">
                        <img src="./project3.jpg" alt="Programming Project" onerror="this.src='https://via.placeholder.com/400x250?text=Project+3'">
                    </div>
                    <div class="project-info">
                        <div class="project-icon">⚙️</div>
                        <h3>Programming Project</h3>
                        <p>โครงงานเขียนโปรแกรมที่พัฒนาขึ้นเพื่อฝึกทักษะ การแก้ไขปัญหาและการเขียนโค้ด</p>
                        <a href="#" class="project-link">ดูรายละเอียด →</a>
                    </div>
                </article>

            </div>
        </section>

        <!-- Contact Section -->
        <section id="contact" class="contact">
            <div class="section-title">
                <h2>Contact Me</h2>
                <p>สามารถติดต่อผมได้ผ่านช่องทางเหล่านี้</p>
            </div>

            <div class="contact-box">
                <p>📧 Email : <a href="mailto:your@email.com">your@email.com</a></p>
                <p>📱 Instagram : <a href="#">@yourinstagram</a></p>
                <p>💻 GitHub : <a href="#">github.com/yourusername</a></p>
            </div>
        </section>

    </main>

    <!-- Footer -->
    <footer>
        <p>© 2026 My Portfolio | <span>วุฒิภัทร อินตะนัย</span></p>
    </footer>

</body>

</html>
