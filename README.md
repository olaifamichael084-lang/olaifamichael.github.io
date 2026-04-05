<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mike Olaifa | Data Portfolio</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        /* Premium Serif Font (Braganza style alternative) */
        @import url('https://fonts.googleapis.com/css2?family=Libre+Baskerville:wght@400;700&family=Source+Sans+3:wght@300;400;700;900&display=swap');
        
        body {
            font-family: 'Source Sans 3', sans-serif;
            background-color: #ffffff;
            scroll-behavior: smooth;
        }

        .braganza-font {
            font-family: 'Libre Baskerville', serif;
            letter-spacing: -0.02em;
        }

        .hero-section {
            background-color: #111111;
            min-height: 85vh;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            padding: 4rem 2rem;
        }

        .project-title {
            letter-spacing: 0.15em;
            text-transform: uppercase;
            font-weight: 900;
        }

        .contact-label {
            color: #1a1a1a;
            font-weight: 900;
            letter-spacing: 0.1em;
            text-transform: uppercase;
        }

        .contact-row {
            border-bottom: 1px solid #eeeeee;
            padding: 2.5rem 0;
        }

        .contact-row:last-child {
            border-bottom: none;
        }

        .capability-card {
            border-left: 4px solid #1a1a1a;
            padding-left: 1.5rem;
            transition: all 0.3s ease;
        }

        .capability-card:hover {
            border-left-color: #444;
            background-color: #f9f9f9;
        }

        /* Profile Image Styling - Half Crop */
        .profile-container {
            width: 240px;
            height: 240px;
            flex-shrink: 0;
            border-radius: 12px;
            overflow: hidden;
            border: 2px solid #333;
            box-shadow: 0 20px 25px -5px rgba(0, 0, 0, 0.4);
            background-color: #222;
        }

        .profile-container img {
            width: 100%;
            height: 100%;
            /* Forces top-aligned crop for a professional look */
            object-fit: cover;
            object-position: top; 
        }

        /* Video Container for Responsive Aspect Ratio */
        .video-container {
            position: relative;
            padding-bottom: 56.25%; /* 16:9 Aspect Ratio */
            height: 0;
            overflow: hidden;
            max-width: 100%;
            border-radius: 8px;
            background: #000;
        }

        .video-container iframe {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            border: 0;
        }

        @media (max-width: 768px) {
            .profile-container {
                width: 180px;
                height: 180px;
                margin-bottom: 2rem;
            }
            .hero-section {
                text-align: center;
                flex-direction: column;
            }
        }
    </style>
</head>
<body class="text-slate-900">

    <!-- Hero Section -->
    <header class="hero-section">
        <div class="max-w-6xl w-full flex flex-col md:flex-row items-center gap-12 lg:gap-24">
            
            <div class="profile-container">
                <img src="images/768248d5-8f87-4761-ae13-860a81fd0f0b.jpg" alt="Mike Olaifa">
            </div>

            <div class="flex-1 text-left">
                <h1 class="text-5xl md:text-8xl font-bold mb-6 braganza-font leading-tight">
                    Mike Olaifa <br> Portfolio
                </h1>
                <p class="text-lg md:text-xl text-slate-400 max-w-xl leading-relaxed italic mb-10">
                    Data Analyst specialized in SQL, Python, and Power BI. Dedicated to uncovering the stories hidden within complex datasets.
                </p>
                <div class="flex flex-wrap gap-4">
                    <a href="#capabilities" class="border-2 border-white px-8 py-3 text-sm font-bold uppercase tracking-widest hover:bg-white hover:text-black transition">About Me</a>
                    <a href="#video-projects" class="bg-white text-black px-8 py-3 text-sm font-bold uppercase tracking-widest hover:bg-slate-200 transition">Video Demos</a>
                </div>
            </div>
        </div>
    </header>

    <!-- Navigation -->
    <nav id="main-content" class="flex justify-between items-center px-8 py-6 border-b border-slate-100 sticky top-0 bg-white z-50">
        <div class="text-xs font-black tracking-widest uppercase border-r pr-6 border-slate-200">
            Portfolio
        </div>
        <div class="flex gap-6 text-xl text-slate-400">
            <a href="https://www.linkedin.com/in/olaifamichael" target="_blank" class="hover:text-slate-900 transition"><i class="fa-brands fa-linkedin"></i></a>
            <a href="https://github.com/olaifamichael084-lang" target="_blank" class="hover:text-slate-900 transition"><i class="fa-brands fa-github"></i></a>
        </div>
    </nav>

    <!-- Video Showcase Example Section -->
    <section id="video-projects" class="max-w-6xl mx-auto px-6 py-24 border-b border-slate-100">
        <h2 class="text-3xl font-black project-title mb-12 text-slate-800 text-center">Video Walkthroughs</h2>
        
        <div class="grid grid-cols-1 lg:grid-cols-2 gap-16 items-center">
            <!-- Method 1: Embedded Video -->
            <div>
                <div class="video-container shadow-xl">
                    <!-- Replace the ID after /embed/ with your actual YouTube video ID -->
                    <iframe src="https://www.youtube.com/embed/dQw4w9WgXcQ" allowfullscreen></iframe>
                </div>
            </div>

            <!-- Method 2: Project Description with External Link -->
            <div class="text-left">
                <h3 class="text-2xl font-bold mb-4 braganza-font">SQL Data Cleaning Walkthrough</h3>
                <p class="text-slate-600 mb-8 leading-relaxed">
                    In this video, I explain the logic behind standardizing raw housing data. I walk through how to handle null values, split addresses using SUBSTRING, and remove duplicate entries using Row Numbers in SQL Server.
                </p>
                <div class="flex flex-wrap gap-4">
                    <a href="https://www.youtube.com/watch?v=dQw4w9WgXcQ" target="_blank" class="bg-red-600 text-white px-6 py-3 rounded text-sm font-bold uppercase tracking-widest hover:bg-red-700 transition flex items-center gap-2">
                        <i class="fa-brands fa-youtube text-lg"></i> Watch on YouTube
                    </a>
                    <a href="https://github.com/olaifamichael084-lang" target="_blank" class="border border-slate-300 px-6 py-3 rounded text-sm font-bold uppercase tracking-widest hover:bg-slate-50 transition">
                        View SQL Script
                    </a>
                </div>
            </div>
        </div>
    </section>

    <!-- Capabilities Section -->
    <section id="capabilities" class="max-w-6xl mx-auto px-6 py-24">
        <div class="grid grid-cols-1 md:grid-cols-3 gap-16">
            <div class="md:col-span-1">
                <h2 class="text-3xl font-black project-title mb-6 text-slate-800">Expertise & <br> Capabilities</h2>
                <p class="text-slate-500 italic">"Data is just a set of numbers until you give it a voice."</p>
            </div>
            <div class="md:col-span-2 space-y-12">
                <div class="capability-card">
                    <h3 class="text-xl font-black uppercase tracking-widest mb-3">SQL Server Mastery</h3>
                    <p class="text-slate-600 leading-relaxed">
                        My approach to SQL goes beyond simple queries. I specialize in <strong>Data Transformation</strong> and <strong>Optimization</strong>. Whether it's cleaning messy raw data, utilizing CTEs for complex logic, or performing deep exploratory analysis, I ensure the foundation of every project is robust and structured.
                    </p>
                </div>
                <div class="capability-card">
                    <h3 class="text-xl font-black uppercase tracking-widest mb-3">Interactive Power BI</h3>
                    <p class="text-slate-600 leading-relaxed">
                        I believe in interactive storytelling. Using <strong>Power BI</strong>, I build dynamic dashboards that allow stakeholders to drill down into the "why" behind the numbers. From complex DAX measures to intuitive UI design, I create tools that drive real-world business decisions.
                    </p>
                </div>
                <div class="capability-card">
                    <h3 class="text-xl font-black uppercase tracking-widest mb-3">Advanced Excel Analysis</h3>
                    <p class="text-slate-600 leading-relaxed">
                        The Swiss Army knife of data. I leverage <strong>Advanced Excel</strong> for quick modeling, pivot table analysis, and automation. My capability in Excel ensures that I can provide rapid value and flexible reporting solutions for any business environment.
                    </p>
                </div>
            </div>
        </div>
    </section>

    <!-- Projects Placeholder -->
    <section class="py-32 text-center px-6 bg-slate-900 text-white">
        <div class="max-w-4xl mx-auto">
            <h2 class="text-3xl md:text-5xl font-black mb-6 project-title leading-tight text-white opacity-80">
                More Projects <br> Coming Soon
            </h2>
            <p class="text-slate-400 max-w-xl mx-auto leading-relaxed italic text-lg">
                I am currently building and documenting new data analysis projects. Check back soon for the first uploads.
            </p>
            <div class="mt-12">
                <i class="fa-solid fa-hammer text-4xl text-slate-500 animate-pulse"></i>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section id="contact" class="bg-slate-50 py-24">
        <div class="max-w-4xl mx-auto px-6">
            <div class="grid grid-cols-1 md:grid-cols-3 contact-row items-center">
                <div class="contact-label text-slate-400">Address</div>
                <div class="md:col-span-2 text-slate-600 font-medium">Lagos, Nigeria</div>
            </div>
            <div class="grid grid-cols-1 md:grid-cols-3 contact-row items-center">
                <div class="contact-label text-slate-400">Phone</div>
                <div class="md:col-span-2 text-slate-600 font-medium">090910884156</div>
            </div>
            <div class="grid grid-cols-1 md:grid-cols-3 contact-row items-center">
                <div class="contact-label text-slate-400">Email</div>
                <div class="md:col-span-2 text-slate-600 font-medium">
                    <a href="mailto:olaifamichael084@gmail.com" class="border-b border-dotted border-slate-400 hover:text-slate-900">olaifamichael084@gmail.com</a>
                </div>
            </div>
            <div class="flex justify-center gap-4 mt-16">
                <a href="https://www.linkedin.com/in/olaifamichael" target="_blank" class="w-12 h-12 flex items-center justify-center rounded-full border border-slate-200 text-slate-400 hover:border-slate-900 hover:text-slate-900 transition"><i class="fa-brands fa-linkedin-in"></i></a>
                <a href="https://github.com/olaifamichael084-lang" target="_blank" class="w-12 h-12 flex items-center justify-center rounded-full border border-slate-200 text-slate-400 hover:border-slate-900 hover:text-slate-900 transition"><i class="fa-brands fa-github"></i></a>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer class="py-12 text-center text-xs text-slate-400 uppercase tracking-widest bg-slate-50 border-t border-slate-200">
        &copy; Mike Olaifa. All rights reserved. <br>
        <a href="https://olaifamichael084-lang.github.io" target="_blank" class="mt-2 inline-block hover:text-slate-900 transition italic">Live at olaifamichael084-lang.github.io</a>
    </footer>

</body>
</html>
