<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Internship Portal</title>

  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>

  <style>
    /* 🔹 Custom Scrollbar */
    ::-webkit-scrollbar {
      width: 8px;
    }
    ::-webkit-scrollbar-thumb {
      background: #3b82f6;
      border-radius: 8px;
    }

    /* 🔹 Smooth Sidebar Animation */
    #sidebar {
      transition: transform 0.3s ease-in-out;
    }

    /* 🔹 Dark Mode Support */
    body.dark {
      background-color: #0f172a;
      color: #e2e8f0;
    }
    body.dark .bg-white {
      background-color: #1e293b;
      color: #e2e8f0;
    }
    body.dark .bg-blue-700 {
      background-color: #2563eb;
    }
    body.dark .bg-yellow-400 {
      background-color: #facc15;
      color: #111827;
    }
  </style>
</head>

<body class="bg-gray-100 font-sans">

  <!-- ✅ Navbar -->
  <nav class="bg-blue-700 text-white px-6 py-4 flex justify-between items-center sticky top-0 z-50 shadow">
    <div class="flex items-center gap-2">
      <button id="menu-btn" class="md:hidden text-2xl focus:outline-none">
        ☰
      </button>
      <h1 class="text-xl font-bold">Internship Portal</h1>
    </div>
    <button id="theme-toggle" class="px-3 py-1 bg-white text-blue-700 rounded-md text-sm font-semibold hover:bg-blue-100">
      🌙 Dark
    </button>
  </nav>

  <!-- ✅ Sidebar -->
  <aside id="sidebar" class="fixed top-0 left-0 w-64 h-full bg-blue-800 text-white p-5 transform -translate-x-full md:translate-x-0 z-40">
    <h2 class="text-2xl font-semibold mb-6">📂 Menu</h2>
    <ul class="space-y-4">
      <li><a href="#" class="block hover:text-yellow-300">🏠 Dashboard</a></li>
      <li><a href="#" class="block hover:text-yellow-300">💼 Internships</a></li>
      <li><a href="#" class="block hover:text-yellow-300">📑 Applications</a></li>
      <li><a href="#" class="block hover:text-yellow-300">📬 Contact</a></li>
    </ul>
  </aside>

  <!-- ✅ Main Content -->
  <main class="md:ml-64 p-6 transition-all">
    <section class="max-w-4xl mx-auto bg-white rounded-2xl p-8 shadow-lg">
      <h2 class="text-3xl font-bold mb-4 text-blue-800">🚀 Internship Opportunities</h2>
      <p class="text-gray-700 mb-6 leading-relaxed dark:text-gray-300">
        Explore top internships designed to boost your career in tech.  
        Use the sidebar to explore categories and track your applications.
      </p>

      <div class="space-y-5">
        <div class="border p-5 rounded-xl shadow-sm hover:shadow-md transition">
          <h3 class="font-semibold text-xl mb-2">🌐 Web Development Intern</h3>
          <p>Gain hands-on experience with HTML, CSS, JavaScript, and Node.js.</p>
        </div>
        <div class="border p-5 rounded-xl shadow-sm hover:shadow-md transition">
          <h3 class="font-semibold text-xl mb-2">🤖 AI & ML Research Intern</h3>
          <p>Work on exciting machine learning models and AI applications.</p>
        </div>
        <div class="border p-5 rounded-xl shadow-sm hover:shadow-md transition">
          <h3 class="font-semibold text-xl mb-2">📱 Mobile App Developer Intern</h3>
          <p>Build cross-platform mobile apps using React Native or Flutter.</p>
        </div>
      </div>
    </section>
  </main>

  <!-- ✅ Sticky Apply Banner -->
  <div class="fixed bottom-0 left-0 w-full bg-yellow-400 text-black text-center p-4 font-semibold shadow-lg">
    Ready to start your career? 
    <a href="#" class="bg-blue-700 text-white px-4 py-2 rounded-full ml-2 hover:bg-blue-800 transition">
      Apply Now
    </a>
  </div>

  <!-- ✅ JavaScript -->
  <script>
    const menuBtn = document.getElementById('menu-btn');
    const sidebar = document.getElementById('sidebar');
    const themeToggle = document.getElementById('theme-toggle');
    const body = document.body;

    // Toggle Sidebar (Mobile)
    menuBtn.addEventListener('click', () => {
      sidebar.classList.toggle('-translate-x-full');
    });

    // Toggle Dark Mode
    themeToggle.addEventListener('click', () => {
      body.classList.toggle('dark');
      themeToggle.textContent = body.classList.contains('dark') ? '☀️ Light' : '🌙 Dark';
    });
  </script>
</body>
</html>
