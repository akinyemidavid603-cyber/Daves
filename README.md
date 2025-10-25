portfolio/
├─ index.html
├─ tailwind.css
└─ images/
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Akinyemi David Goodluck - Portfolio</title>

    <!-- Load Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    <link rel="icon" href="https://placehold.co/32x32/10b981/ffffff?text=AD" type="image/png">

    <style>
        :root {
            --primary-color: #10b981;
        }
        body {
            font-family: 'Inter', sans-serif;
            background-color: #f8fafc;
        }
        .text-gradient {
            background-image: linear-gradient(to right, #10b981, #3b82f6);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }
        html {
            scroll-behavior: smooth;
        }
    </style>

    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        'primary-green': '#10b981',
                        'secondary-blue': '#3b82f6',
                        'primary-indigo': '#4f46e5',
                        'secondary-purple': '#a855f7',
                    }
                }
            }
        }
    </script>
</head>

<body class="min-h-screen antialiased">

    <!-- Header -->
    <header class="bg-white shadow-md sticky top-0 z-10">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex justify-between items-center h-16">
                <a href="#" class="flex items-center space-x-2">
                    <span class="text-xl font-bold text-gray-900">
                        <span class="text-primary-green">A.D.</span> Portfolio
                    </span>
                </a>

                <nav class="hidden md:flex space-x-8">
                    <a href="#about" class="text-gray-600 hover:text-primary-green font-medium">About Me</a>
                    <a href="#projects" class="text-gray-600 hover:text-primary-green font-medium">Projects</a>
                    <a href="#contact" class="text-gray-600 hover:text-primary-green font-medium">Contact</a>
                </nav>

                <div class="hidden md:block">
                    <button onclick="window.location='#contact'" class="px-4 py-2 bg-primary-green text-white font-semibold rounded-full shadow-lg hover:bg-emerald-600 transition transform hover:scale-105">
                        Send a Message
                    </button>
                </div>

                <button id="mobile-menu-btn" class="md:hidden text-gray-600 hover:text-primary-green p-2 rounded-md">
                    <svg class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16m-7 6h7"/>
                    </svg>
                </button>
            </div>
        </div>
    </header>

    <!-- Mobile Menu -->
    <div id="mobile-menu" class="hidden md:hidden bg-white shadow-lg border-t border-gray-100 absolute w-full z-0">
        <nav class="px-2 pt-2 pb-4 space-y-1 sm:px-3">
            <a href="#about" class="block px-3 py-2 rounded-md text-base font-medium text-gray-700 hover:bg-gray-50">About Me</a>
            <a href="#projects" class="block px-3 py-2 rounded-md text-base font-medium text-gray-700 hover:bg-gray-50">Projects</a>
            <a href="#contact" class="block px-3 py-2 rounded-md text-base font-medium text-gray-700 hover:bg-gray-50">Contact</a>
            <button onclick="window.location='#contact'" class="w-full mt-2 px-3 py-2 bg-primary-green text-white font-semibold rounded-md hover:bg-emerald-600">Send a Message</button>
        </nav>
    </div>

    <!-- Hero -->
    <section class="py-16 sm:py-24 text-center bg-gray-50">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
            <img src="https://placehold.co/120x120/10b981/ffffff?text=AD" alt="Profile photo of Akinyemi David Goodluck" class="w-32 h-32 rounded-full mx-auto object-cover border-4 border-white shadow-lg mb-6">
            
            <h1 class="text-4xl sm:text-6xl font-extrabold tracking-tight text-gray-900 leading-tight mb-4">
                Hi, I'm <span class="text-gradient">Akinyemi David Goodluck</span>
            </h1>

            <p class="mt-4 text-xl text-gray-600 max-w-2xl mx-auto">
                A passionate <span class="font-semibold text-primary-green">Computer Operator & Scientist</span> who loves <span class="text-secondary-blue font-semibold">graphics, editing, and creative design</span>.
            </p>

            <div class="mt-10 flex flex-col sm:flex-row justify-center space-y-4 sm:space-y-0 sm:space-x-4">
                <button onclick="window.location='#projects'" class="w-full sm:w-auto px-8 py-3 bg-primary-green text-white font-bold text-lg rounded-xl shadow-2xl hover:bg-emerald-600 transform hover:scale-105">View My Projects</button>
                <a href="#contact" class="w-full sm:w-auto px-8 py-3 text-primary-green border-2 border-primary-green font-bold text-lg rounded-xl hover:bg-green-50 transform hover:scale-105">Get in Touch</a>
            </div>
        </div>
    </section>

    <!-- About -->
    <section id="about" class="py-16 sm:py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <h2 class="text-3xl font-extrabold text-gray-900 text-center mb-4">About Me</h2>
            <p class="text-xl text-gray-600 text-center max-w-3xl mx-auto mb-16">
                Who I am and what drives me forward in tech and creativity.
            </p>

            <div class="max-w-4xl mx-auto text-lg text-gray-700 space-y-6 p-6 bg-gray-50 rounded-2xl shadow-inner">
                <p>
                    I’m <strong>Akinyemi David Goodluck</strong> — a student and computer scientist with a deep passion for technology and design. I blend logic and creativity, bringing ideas to life through code, visuals, and clean execution.
                </p>
                <p>
                    My skills include <strong>Graphic Design</strong>, <strong>Video Editing</strong>, and <strong>General Computer Operations</strong>. Whether it’s refining visuals, building systems, or creating engaging content, I’m always improving and learning.
                </p>
                <p class="text-primary-green font-semibold">
                    “Creativity meets precision” — that’s my mantra. Every project I take on gets my full attention and a dash of innovation.
                </p>
            </div>
        </div>
    </section>

    <!-- Projects -->
    <section id="projects" class="py-16 sm:py-24 bg-gray-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <h2 class="text-3xl font-extrabold text-gray-900 text-center mb-4">Featured Works</h2>
            <p class="text-xl text-gray-600 text-center max-w-3xl mx-auto mb-16">
                A showcase of creativity, design, and technical skill.
            </p>

            <div class="grid grid-cols-1 gap-8 md:grid-cols-3">
                <!-- Project 1 -->
                <div class="bg-white p-6 rounded-2xl shadow-xl hover:shadow-2xl border border-gray-200 transform hover:-translate-y-1 cursor-pointer transition">
                    <img src="https://placehold.co/600x400/3b82f6/ffffff?text=Design+Portfolio" alt="Graphic Design Work" class="rounded-lg mb-4 w-full h-40 object-cover">
                    <h3 class="text-xl font-bold text-gray-900 mb-2">Creative Graphic Design</h3>
                    <p class="text-gray-500 mb-3 text-sm">Logos, posters, and social media visuals — designed with precision and creativity.</p>
                    <span class="inline-block bg-primary-green text-white text-xs font-semibold px-3 py-1 rounded-full">Design</span>
                    <span class="inline-block bg-gray-200 text-gray-700 text-xs font-semibold px-3 py-1 rounded-full">Photoshop</span>
                </div>

                <!-- Project 2 -->
                <div class="bg-white p-6 rounded-2xl shadow-xl hover:shadow-2xl border border-gray-200 transform hover:-translate-y-1 cursor-pointer transition">
                    <img src="https://placehold.co/600x400/10b981/ffffff?text=Video+Editing" alt="Video Editing Project" class="rounded-lg mb-4 w-full h-40 object-cover">
                    <h3 class="text-xl font-bold text-gray-900 mb-2">Video Editing Magic</h3>
                    <p class="text-gray-500 mb-3 text-sm">Transforming raw clips into compelling stories with style and rhythm.</p>
                    <span class="inline-block bg-secondary-blue text-white text-xs font-semibold px-3 py-1 rounded-full">Editing</span>
                    <span class="inline-block bg-gray-200 text-gray-700 text-xs font-semibold px-3 py-1 rounded-full">Premiere Pro</span>
                </div>

                <!-- Project 3 -->
                <div class="bg-white p-6 rounded-2xl shadow-xl hover:shadow-2xl border border-gray-200 transform hover:-translate-y-1 cursor-pointer transition">
                    <img src="https://placehold.co/600x400/f97316/ffffff?text=Computer+Projects" alt="Computer Work" class="rounded-lg mb-4 w-full h-40 object-cover">
                    <h3 class="text-xl font-bold text-gray-900 mb-2">System Operations & Maintenance</h3>
                    <p class="text-gray-500 mb-3 text-sm">Optimizing and maintaining computer systems with technical accuracy.</p>
                    <span class="inline-block bg-orange-500 text-white text-xs font-semibold px-3 py-1 rounded-full">Tech</span>
                    <span class="inline-block bg-gray-200 text-gray-700 text-xs font-semibold px-3 py-1 rounded-full">Systems</span>
                </div>
            </div>
        </div>
    </section>

    <!-- Contact -->
    <section id="contact" class="bg-primary-green py-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
            <h2 class="text-4xl font-extrabold text-white mb-4">Let’s Connect!</h2>
            <p class="text-xl text-green-100 max-w-3xl mx-auto mb-8">
                Got a project, idea, or opportunity? Let’s talk and make it happen!
            </p>
            <div class="mt-8 flex flex-col sm:flex-row justify-center space-y-4 sm:space-y-0 sm:space-x-6">
                <a href="mailto:akinyemidavid603@gmail.com" class="px-8 py-3 bg-white text-primary-green font-bold text-lg rounded-xl shadow-2xl hover:bg-gray-100 transition transform hover:scale-105 inline-flex items-center justify-center">
                    📧 Email Me
                </a>
                <a href="https://wa.me/qr/QM4AHXY7DAWJF1" target="_blank" class="px-8 py-3 bg-white text-primary-green font-bold text-lg rounded-xl shadow-2xl hover:bg-gray-100 transition transform hover:scale-105 inline-flex items-center justify-center">
                    💬 WhatsApp Chat
                </a>
                <a href="https://facebook.com/DavidAkinyemi" target="_blank" class="px-8 py-3 bg-white text-primary-green font-bold text-lg rounded-xl shadow-2xl hover:bg-gray-100 transition transform hover:scale-105 inline-flex items-center justify-center">
                    🌐 Facebook
                </a>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer class="bg-gray-800 text-white py-12">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
            <p class="text-gray-400 text-sm mb-4">
                &copy; 2025 Akinyemi David Goodluck. Built with passion and Tailwind CSS.
            </p>
            <p class="text-gray-500 text-xs">"Creativity with discipline — technology with purpose."</p>
        </div>
    </footer>

    <script>
        document.getElementById('mobile-menu-btn').addEventListener('click', function() {
            const menu = document.getElementById('mobile-menu');
            menu.classList.toggle('hidden');
        });
    </script>
</body>
</html>
