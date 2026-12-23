# asakashplr.github.io
<!DOCTYPE html>
<html lang="en" data-theme="dark">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>A. S. Akash | VLSI Design & Semiconductor Portfolio</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=JetBrains+Mono:wght@400;500;600&display=swap" rel="stylesheet">
  <style>
    :root {
      --bg: #070b14;
      --bg-secondary: #0f172a;
      --card: #111827;
      --card-hover: #162033;
      --text: #f8fafc;
      --text-muted: #94a3b8;
      --accent: #38bdf8;
      --accent-glow: rgba(56, 189, 248, 0.18);
      --accent-dark: #0284c7;
      --border: #1e293b;
      --badge-bg: rgba(56, 189, 248, 0.1);
      --nav-bg: rgba(7, 11, 20, 0.82);
    }

    [data-theme="light"] {
      --bg: #f8fafc;
      --bg-secondary: #f1f5f9;
      --card: #ffffff;
      --card-hover: #f8fafc;
      --text: #0f172a;
      --text-muted: #475569;
      --accent: #0284c7;
      --accent-glow: rgba(2, 132, 199, 0.12);
      --accent-dark: #0369a1;
      --border: #e2e8f0;
      --badge-bg: rgba(2, 132, 199, 0.1);
      --nav-bg: rgba(248, 250, 252, 0.85);
    }

    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      scroll-behavior: smooth;
    }

    body {
      font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
      background-color: var(--bg);
      color: var(--text);
      line-height: 1.6;
      transition: background-color 0.25s ease, color 0.25s ease;
    }

    /* Subtle Chip Grid Background */
    .bg-grid {
      background-image:
        linear-gradient(to right, var(--border) 1px, transparent 1px),
        linear-gradient(to bottom, var(--border) 1px, transparent 1px);
      background-size: 48px 48px;
      background-position: center top;
    }

    .container {
      max-width: 1100px;
      margin: 0 auto;
      padding: 0 1.5rem;
    }

    /* Navbar */
    nav {
      position: sticky;
      top: 0;
      z-index: 100;
      background: var(--nav-bg);
      backdrop-filter: blur(12px);
      border-bottom: 1px solid var(--border);
    }

    .nav-inner {
      display: flex;
      justify-content: space-between;
      align-items: center;
      height: 68px;
    }

    .logo {
      font-family: 'JetBrains Mono', monospace;
      font-weight: 700;
      font-size: 1.15rem;
      color: var(--text);
      text-decoration: none;
      letter-spacing: -0.5px;
    }

    .logo span {
      color: var(--accent);
    }

    .nav-links {
      display: flex;
      align-items: center;
      gap: 1.75rem;
    }

    .nav-links a {
      color: var(--text-muted);
      text-decoration: none;
      font-size: 0.92rem;
      font-weight: 500;
      transition: color 0.2s;
    }

    .nav-links a:hover {
      color: var(--accent);
    }

    .theme-btn {
      background: var(--card);
      border: 1px solid var(--border);
      color: var(--text);
      padding: 0.45rem 0.75rem;
      border-radius: 8px;
      cursor: pointer;
      font-size: 0.85rem;
      font-weight: 600;
      transition: all 0.2s;
    }

    .theme-btn:hover {
      border-color: var(--accent);
    }

    /* Hero Section */
    .hero {
      padding: 5.5rem 0 4.5rem;
      border-bottom: 1px solid var(--border);
    }

    .status-pill {
      display: inline-flex;
      align-items: center;
      gap: 0.5rem;
      background: var(--badge-bg);
      color: var(--accent);
      border: 1px solid var(--accent-glow);
      padding: 0.35rem 0.9rem;
      border-radius: 999px;
      font-family: 'JetBrains Mono', monospace;
      font-size: 0.8rem;
      font-weight: 600;
      margin-bottom: 1.25rem;
    }

    .dot {
      width: 8px;
      height: 8px;
      border-radius: 50%;
      background: #22c55e;
      box-shadow: 0 0 8px #22c55e;
    }

    .hero h1 {
      font-size: clamp(2.4rem, 5vw, 3.6rem);
      font-weight: 800;
      line-height: 1.12;
      letter-spacing: -1px;
      margin-bottom: 0.75rem;
    }

    .hero-subtitle {
      font-size: clamp(1.1rem, 2.2vw, 1.35rem);
      color: var(--accent);
      font-weight: 600;
      margin-bottom: 1.25rem;
    }

    .hero p {
      max-width: 720px;
      color: var(--text-muted);
      font-size: 1.05rem;
      margin-bottom: 2rem;
    }

    .btn-group {
      display: flex;
      flex-wrap: wrap;
      gap: 0.85rem;
    }

    .btn {
      display: inline-flex;
      align-items: center;
      gap: 0.5rem;
      padding: 0.72rem 1.35rem;
      border-radius: 10px;
      font-weight: 600;
      font-size: 0.95rem;
      text-decoration: none;
      transition: all 0.2s ease;
      cursor: pointer;
    }

    .btn-primary {
      background: var(--accent-dark);
      color: #ffffff;
      border: 1px solid transparent;
    }

    .btn-primary:hover {
      background: var(--accent);
      color: #070b14;
      transform: translateY(-2px);
    }

    .btn-outline {
      background: var(--card);
      color: var(--text);
      border: 1px solid var(--border);
    }

    .btn-outline:hover {
      border-color: var(--accent);
      color: var(--accent);
      transform: translateY(-2px);
    }

    /* Sections */
    section {
      padding: 4.5rem 0;
    }

    .section-title {
      font-size: 1.75rem;
      font-weight: 800;
      margin-bottom: 0.5rem;
      display: flex;
      align-items: center;
      gap: 0.75rem;
    }

    .section-title::before {
      content: "";
      width: 5px;
      height: 28px;
      background: var(--accent);
      border-radius: 4px;
    }

    .section-desc {
      color: var(--text-muted);
      margin-bottom: 2.25rem;
      font-size: 0.98rem;
    }

    /* Projects Grid */
    .grid-2 {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
      gap: 1.5rem;
    }

    .card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 16px;
      padding: 1.75rem;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      transition: transform 0.2s ease, border-color 0.2s ease, box-shadow 0.2s ease;
    }

    .card:hover {
      transform: translateY(-4px);
      border-color: var(--accent);
      box-shadow: 0 12px 30px -12px var(--accent-glow);
    }

    .card-meta {
      font-family: 'JetBrains Mono', monospace;
      font-size: 0.78rem;
      color: var(--accent);
      text-transform: uppercase;
      letter-spacing: 0.5px;
      margin-bottom: 0.5rem;
    }

    .card h3 {
      font-size: 1.25rem;
      margin-bottom: 0.75rem;
      line-height: 1.35;
    }

    .card p {
      color: var(--text-muted);
      font-size: 0.94rem;
      margin-bottom: 1.25rem;
    }

    .tags {
      display: flex;
      flex-wrap: wrap;
      gap: 0.45rem;
      margin-bottom: 1.25rem;
    }

    .tag {
      background: var(--badge-bg);
      color: var(--accent);
      border: 1px solid var(--accent-glow);
      padding: 0.25rem 0.65rem;
      border-radius: 999px;
      font-size: 0.78rem;
      font-weight: 600;
      font-family: 'JetBrains Mono', monospace;
    }

    .card-link {
      color: var(--accent);
      text-decoration: none;
      font-weight: 600;
      font-size: 0.92rem;
      display: inline-flex;
      align-items: center;
      gap: 0.35rem;
    }

    .card-link:hover {
      text-decoration: underline;
    }

    /* Filterable Skills */
    .filter-bar {
      display: flex;
      flex-wrap: wrap;
      gap: 0.6rem;
      margin-bottom: 1.75rem;
    }

    .filter-btn {
      background: var(--card);
      color: var(--text-muted);
      border: 1px solid var(--border);
      padding: 0.5rem 1rem;
      border-radius: 999px;
      font-size: 0.88rem;
      font-weight: 600;
      cursor: pointer;
      transition: all 0.2s;
    }

    .filter-btn.active,
    .filter-btn:hover {
      background: var(--accent-dark);
      color: #ffffff;
      border-color: var(--accent-dark);
    }

    .skills-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(185px, 1fr));
      gap: 0.9rem;
    }

    .skill-item {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 0.95rem 1.1rem;
      font-weight: 600;
      font-size: 0.92rem;
      display: flex;
      flex-direction: column;
      gap: 0.25rem;
      transition: border-color 0.2s, transform 0.2s;
    }

    .skill-item:hover {
      border-color: var(--accent);
      transform: translateY(-2px);
    }

    .skill-cat {
      font-family: 'JetBrains Mono', monospace;
      font-size: 0.72rem;
      color: var(--text-muted);
      font-weight: 500;
    }

    .hidden {
      display: none !important;
    }

    /* Education & Certs */
    .timeline {
      display: grid;
      gap: 1.25rem;
    }

    .edu-card {
      background: var(--card);
      border: 1px solid var(--border);
      border-left: 4px solid var(--accent);
      border-radius: 12px;
      padding: 1.4rem 1.6rem;
    }

    .edu-header {
      display: flex;
      justify-content: space-between;
      flex-wrap: wrap;
      gap: 0.5rem;
      margin-bottom: 0.35rem;
    }

    .edu-year {
      font-family: 'JetBrains Mono', monospace;
      font-size: 0.84rem;
      color: var(--accent);
      font-weight: 600;
    }

    .cert-list {
      list-style: none;
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
      gap: 1rem;
      margin-top: 1.5rem;
    }

    .cert-list li {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 1.1rem 1.25rem;
      font-size: 0.92rem;
    }

    .cert-list strong {
      display: block;
      color: var(--accent);
      margin-bottom: 0.2rem;
    }

    /* Contact */
    .contact-box {
      background: linear-gradient(135deg, var(--card) 0%, var(--bg-secondary) 100%);
      border: 1px solid var(--border);
      border-radius: 18px;
      padding: 2.5rem;
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 1.5rem;
    }

    footer {
      border-top: 1px solid var(--border);
      padding: 2rem 0;
      text-align: center;
      color: var(--text-muted);
      font-size: 0.88rem;
    }

    @media (max-width: 680px) {
      .nav-links a {
        display: none;
      }
      .hero {
        padding: 3.5rem 0 3rem;
      }
      .contact-box {
        padding: 1.75rem;
      }
    }
  </style>
</head>
<body>

  <!-- Navigation -->
  <nav>
    <div class="container nav-inner">
      <a href="#" class="logo">A.S.<span>Akash</span></a>
      <div class="nav-links">
        <a href="#projects">Projects</a>
        <a href="#skills">Skills</a>
        <a href="#education">Education</a>
        <a href="#contact">Contact</a>
        <button class="theme-btn" id="themeToggle" aria-label="Toggle Theme">☀️ Light</button>
      </div>
    </div>
  </nav>

  <!-- Hero Section -->
  <header class="hero bg-grid">
    <div class="container">
      <div class="status-pill">
        <span class="dot"></span>
        M.Tech VLSI Design • Class of 2027
      </div>
      <h1>A. S. Akash</h1>
      <div class="hero-subtitle">VLSI Design Engineer | TCAD Device Modeling &amp; ML-Assisted EDA</div>
      <p>
        Postgraduate researcher at Amrita School of Engineering, Amritapuri with a B.Tech in Electronics &amp; Communication Engineering.
        Focused on RTL Design, Static Timing Analysis (STA), semiconductor device simulation, and machine learning surrogate models for 22nm FinFET nodes.
      </p>
      <div class="btn-group">
        <a href="https://finfet-gate-leakage-amrita-vlsi.streamlit.app" target="_blank" class="btn btn-primary">
          🚀 Live FinFET ML App
        </a>
        <!-- UPDATE YOUR LINKS BELOW -->
        <a href="https://github.com/YOUR_GITHUB_USERNAME" target="_blank" class="btn btn-outline">
          💻 GitHub
        </a>
        <a href="https://linkedin.com/in/YOUR_LINKEDIN_ID" target="_blank" class="btn btn-outline">
          🔗 LinkedIn
        </a>
        <a href="#contact" class="btn btn-outline">
          📬 Contact Me
        </a>
      </div>
    </div>
  </header>

  <main class="container">

    <!-- Projects Section -->
    <section id="projects">
      <h2 class="section-title">Featured Projects</h2>
      <p class="section-desc">Research and engineering work spanning TCAD device modeling, ML surrogate prediction, and digital hardware systems.</p>

      <div class="grid-2">
        <!-- Project 1 -->
        <article class="card">
          <div>
            <div class="card-meta">M.Tech Thesis • Live Web App</div>
            <h3>AI-Based 22nm FinFET Gate Leakage Predictor</h3>
            <p>
              Built an interactive ML prediction platform trained on Synopsys TCAD datasets to estimate 22nm FinFET gate leakage current across 8 device &amp; operating parameters (T<sub>ox</sub>, V<sub>gs</sub>, L<sub>gate</sub>, H<sub>fin</sub>, W<sub>fin</sub>, N<sub>a</sub>, Temp, N<sub>fin</sub>). Benchmarked Linear Regression, Decision Tree, Random Forest, Gradient Boosting, XGBoost, and MATLAB-calibrated ANN models.
            </p>
            <div class="tags">
              <span class="tag">Synopsys TCAD</span>
              <span class="tag">MATLAB ANN</span>
              <span class="tag">Python</span>
              <span class="tag">scikit-learn</span>
              <span class="tag">Streamlit</span>
            </div>
          </div>
          <a href="https://finfet-gate-leakage-amrita-vlsi.streamlit.app" target="_blank" class="card-link">
            Launch Live Tool ↗
          </a>
        </article>

        <!-- Project 2 -->
        <article class="card">
          <div>
            <div class="card-meta">M.Tech Sem 4 Research • Ongoing</div>
            <h3>ML Surrogate Modeling for FinFET Self-Heating</h3>
            <p>
              Designing a machine learning surrogate modeling and multi-objective optimization framework to predict and mitigate electro-thermal self-heating effects in scaled FinFET devices, accelerating thermal reliability analysis over conventional TCAD runs.
            </p>
            <div class="tags">
              <span class="tag">Electro-Thermal</span>
              <span class="tag">FinFET</span>
              <span class="tag">Surrogate ML</span>
              <span class="tag">Optimization</span>
            </div>
          </div>
          <span class="card-link" style="color: var(--text-muted); cursor: default;">
            In Progress • Amrita VLSI Lab
          </span>
        </article>

        <!-- Project 3 -->
        <article class="card">
          <div>
            <div class="card-meta">Academic Mini-Project</div>
            <h3>Digital Control System for Alcohol Detection &amp; Engine Locking</h3>
            <p>
              Designed a digital logic and embedded control safety architecture that monitors driver alcohol levels and activates an automated vehicle ignition interlock to prevent unsafe operation.
            </p>
            <div class="tags">
              <span class="tag">Digital Logic</span>
              <span class="tag">Embedded Control</span>
              <span class="tag">Hardware Safety</span>
            </div>
          </div>
        </article>
      </div>
    </section>

    <!-- Skills Section -->
    <section id="skills">
      <h2 class="section-title">Technical Skills &amp; EDA Stack</h2>
      <p class="section-desc">Filter by domain to explore my VLSI design, simulation, and software capabilities.</p>

      <div class="filter-bar">
        <button class="filter-btn active" data-filter="all">All</button>
        <button class="filter-btn" data-filter="vlsi">VLSI &amp; RTL</button>
        <button class="filter-btn" data-filter="eda">EDA &amp; Simulation</button>
        <button class="filter-btn" data-filter="ml">Python &amp; ML</button>
      </div>

      <div class="skills-grid" id="skillsGrid">
        <!-- VLSI -->
        <div class="skill-item" data-cat="vlsi">Verilog &amp; SystemVerilog <span class="skill-cat">VLSI &amp; RTL</span></div>
        <div class="skill-item" data-cat="vlsi">RTL Design &amp; FSMs <span class="skill-cat">VLSI &amp; RTL</span></div>
        <div class="skill-item" data-cat="vlsi">Static Timing Analysis (STA) <span class="skill-cat">VLSI &amp; RTL</span></div>
        <div class="skill-item" data-cat="vlsi">Slew Derating <span class="skill-cat">VLSI &amp; RTL</span></div>
        <div class="skill-item" data-cat="vlsi">Design for Testability (DFT) <span class="skill-cat">VLSI &amp; RTL</span></div>
        <div class="skill-item" data-cat="vlsi">CMOS Circuit Design <span class="skill-cat">VLSI &amp; RTL</span></div>
        <div class="skill-item" data-cat="vlsi">Semiconductor Device Modeling <span class="skill-cat">VLSI &amp; RTL</span></div>

        <!-- EDA -->
        <div class="skill-item" data-cat="eda">Synopsys Sentaurus TCAD <span class="skill-cat">EDA &amp; Simulation</span></div>
        <div class="skill-item" data-cat="eda">Cadence Virtuoso <span class="skill-cat">EDA &amp; Simulation</span></div>
        <div class="skill-item" data-cat="eda">Xilinx Vivado <span class="skill-cat">EDA &amp; Simulation</span></div>
        <div class="skill-item" data-cat="eda">SEMulator3D <span class="skill-cat">EDA &amp; Simulation</span></div>
        <div class="skill-item" data-cat="eda">MATLAB <span class="skill-cat">EDA &amp; Simulation</span></div>
        <div class="skill-item" data-cat="eda">Tcl Scripting <span class="skill-cat">EDA &amp; Simulation</span></div>

        <!-- Python & ML -->
        <div class="skill-item" data-cat="ml">Python <span class="skill-cat">Python &amp; ML</span></div>
        <div class="skill-item" data-cat="ml">scikit-learn &amp; XGBoost <span class="skill-cat">Python &amp; ML</span></div>
        <div class="skill-item" data-cat="ml">pandas, NumPy &amp; Plotly <span class="skill-cat">Python &amp; ML</span></div>
        <div class="skill-item" data-cat="ml">Streamlit <span class="skill-cat">Python &amp; ML</span></div>
        <div class="skill-item" data-cat="ml">LaTeX (Overleaf) <span class="skill-cat">Documentation</span></div>
        <div class="skill-item" data-cat="ml">Git &amp; GitHub <span class="skill-cat">Tools</span></div>
      </div>
    </section>

    <!-- Education & Certifications -->
    <section id="education">
      <h2 class="section-title">Education &amp; Certifications</h2>
      <p class="section-desc">Academic background and specialized semiconductor training.</p>

      <div class="timeline">
        <div class="edu-card">
          <div class="edu-header">
            <h3>M.Tech in VLSI Design</h3>
            <span class="edu-year">2025 – 2027</span>
          </div>
          <p style="color: var(--text-muted);">Amrita School of Engineering, Amrita Vishwa Vidyapeetham, Amritapuri, Kerala</p>
        </div>

        <div class="edu-card">
          <div class="edu-header">
            <h3>B.Tech in Electronics &amp; Communication Engineering</h3>
            <span class="edu-year">Completed 2025</span>
          </div>
          <p style="color: var(--text-muted);">Focus on Digital Logic Design, Semiconductor Physics, VLSI Fundamentals, and Signal Processing</p>
        </div>
      </div>

      <ul class="cert-list">
        <li>
          <strong>IISc CeNSE</strong>
          SEMulator3D Semiconductor Process Modeling
        </li>
        <li>
          <strong>NIELIT Calicut</strong>
          VLSI for Beginners Certification
        </li>
        <li>
          <strong>NPTEL</strong>
          Core Engineering &amp; Technical Domain Courses
        </li>
        <li>
          <strong>Infosys Springboard</strong>
          Design Thinking, Generative AI &amp; Embedded Systems Workshops
        </li>
      </ul>
    </section>

    <!-- Contact Section -->
    <section id="contact">
      <div class="contact-box">
        <div>
          <h2 style="font-size: 1.65rem; margin-bottom: 0.4rem;">Let's Connect</h2>
          <p style="color: var(--text-muted); max-width: 520px;">
            Open to VLSI Design, RTL/Verification, STA, TCAD Device Modeling internships, full-time roles, and research collaborations.
          </p>
          <p style="margin-top: 0.75rem; font-family: 'JetBrains Mono', monospace; font-size: 0.88rem; color: var(--accent);">
            📍 Kollam / Amritapuri, Kerala, India
          </p>
        </div>
        <div class="btn-group">
          <!-- REPLACE your.email@example.com WITH YOUR REAL EMAIL -->
          <a href="mailto:your.email@example.com" class="btn btn-primary">📧 Email Me</a>
          <button class="btn btn-outline" id="copyEmailBtn" data-email="your.email@example.com">📋 Copy Email</button>
        </div>
      </div>
    </section>

  </main>

  <footer>
    <div class="container">
      © <span id="year"></span> A. S. Akash • Built with HTML, CSS &amp; JavaScript
    </div>
  </footer>

  <script>
    // Dynamic Year
    document.getElementById('year').textContent = new Date().getFullYear();

    // Theme Toggle
    const themeToggle = document.getElementById('themeToggle');
    const htmlEl = document.documentElement;
    themeToggle.addEventListener('click', () => {
      const isDark = htmlEl.getAttribute('data-theme') === 'dark';
      htmlEl.setAttribute('data-theme', isDark ? 'light' : 'dark');
      themeToggle.textContent = isDark ? '🌙 Dark' : '☀️ Light';
    });

    // Skills Filter
    const filterBtns = document.querySelectorAll('.filter-btn');
    const skillItems = document.querySelectorAll('.skill-item');
    filterBtns.forEach(btn => {
      btn.addEventListener('click', () => {
        filterBtns.forEach(b => b.classList.remove('active'));
        btn.classList.add('active');
        const filter = btn.getAttribute('data-filter');
        skillItems.forEach(item => {
          if (filter === 'all' || item.getAttribute('data-cat') === filter) {
            item.classList.remove('hidden');
          } else {
            item.classList.add('hidden');
          }
        });
      });
    });

    // Copy Email Button
    const copyBtn = document.getElementById('copyEmailBtn');
    copyBtn.addEventListener('click', () => {
      const email = copyBtn.getAttribute('data-email');
      navigator.clipboard.writeText(email).then(() => {
        const original = copyBtn.textContent;
        copyBtn.textContent = '✅ Copied!';
        setTimeout(() => { copyBtn.textContent = original; }, 2000);
      });
    });
  </script>
</body>
</html>
