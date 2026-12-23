from pathlib import Path

# ==========================================
# 1. EDIT YOUR PORTFOLIO DATA HERE (PYTHON)
# ==========================================
PROFILE = {
    "name": "A. S. Akash",
    "role": "VLSI Design Engineer | TCAD Device Modeling & ML-Assisted EDA",
    "status": "M.Tech VLSI Design • Class of 2027",
    "location": "Kollam / Amritapuri, Kerala, India",
    "bio": (
        "Postgraduate researcher at Amrita School of Engineering, Amritapuri with a B.Tech "
        "in Electronics & Communication Engineering. Focused on RTL Design, Static Timing "
        "Analysis (STA), semiconductor device simulation, and machine learning surrogate "
        "models for 22nm FinFET nodes."
    ),
    "email": "your.email@example.com",  # Replace with your real email
    "github": "https://github.com/asakashplr",
    "linkedin": "https://linkedin.com/in/YOUR_LINKEDIN_ID",  # Replace with your LinkedIn
    "finfet_app": "https://finfet-gate-leakage-amrita-vlsi.streamlit.app",
}

PROJECTS = [
    {
        "meta": "M.Tech Thesis • Live Web App",
        "title": "AI-Based 22nm FinFET Gate Leakage Predictor",
        "desc": (
            "Built an interactive ML prediction platform trained on Synopsys TCAD datasets "
            "to estimate 22nm FinFET gate leakage current across 8 device & operating "
            "parameters (Tox, Vgs, Lgate, Hfin, Wfin, Na, Temp, Nfin). Benchmarked Linear "
            "Regression, Decision Tree, Random Forest, Gradient Boosting, XGBoost, and "
            "MATLAB-calibrated ANN models."
        ),
        "tags": ["Synopsys TCAD", "MATLAB ANN", "Python", "scikit-learn", "Streamlit"],
        "link": "https://finfet-gate-leakage-amrita-vlsi.streamlit.app",
        "link_text": "Launch Live Tool ↗",
    },
    {
        "meta": "M.Tech Sem 4 Research • Ongoing",
        "title": "ML Surrogate Modeling for FinFET Self-Heating",
        "desc": (
            "Designing a machine learning surrogate modeling and multi-objective optimization "
            "framework to predict and mitigate electro-thermal self-heating effects in scaled "
            "FinFET devices, accelerating thermal reliability analysis over conventional TCAD runs."
        ),
        "tags": ["Electro-Thermal", "FinFET", "Surrogate ML", "Optimization"],
        "link": "",
        "link_text": "In Progress • Amrita VLSI Lab",
    },
    {
        "meta": "Academic Mini-Project",
        "title": "Digital Control System for Alcohol Detection & Engine Locking",
        "desc": (
            "Designed a digital logic and embedded control safety architecture that monitors "
            "driver alcohol levels and activates an automated vehicle ignition interlock to "
            "prevent unsafe operation."
        ),
        "tags": ["Digital Logic", "Embedded Control", "Hardware Safety"],
        "link": "",
        "link_text": "",
    },
]

SKILLS = {
    "vlsi": {
        "label": "VLSI & RTL",
        "items": [
            "Verilog & SystemVerilog",
            "RTL Design & FSMs",
            "Static Timing Analysis (STA)",
            "Slew Derating",
            "Design for Testability (DFT)",
            "CMOS Circuit Design",
            "Semiconductor Device Modeling",
        ],
    },
    "eda": {
        "label": "EDA & Simulation",
        "items": [
            "Synopsys Sentaurus TCAD",
            "Cadence Virtuoso",
            "Xilinx Vivado",
            "SEMulator3D",
            "MATLAB",
            "Tcl Scripting",
        ],
    },
    "ml": {
        "label": "Python & ML",
        "items": [
            "Python",
            "scikit-learn & XGBoost",
            "pandas, NumPy & Plotly",
            "Streamlit",
            "LaTeX (Overleaf)",
            "Git & GitHub",
        ],
    },
}

EDUCATION = [
    {
        "degree": "M.Tech in VLSI Design",
        "year": "2025 – 2027",
        "school": "Amrita School of Engineering, Amrita Vishwa Vidyapeetham, Amritapuri, Kerala",
    },
    {
        "degree": "B.Tech in Electronics & Communication Engineering",
        "year": "Completed 2025",
        "school": "Focus on Digital Logic Design, Semiconductor Physics, VLSI Fundamentals, and Signal Processing",
    },
]

CERTIFICATIONS = [
    ("IISc CeNSE", "SEMulator3D Semiconductor Process Modeling"),
    ("NIELIT Calicut", "VLSI for Beginners Certification"),
    ("NPTEL", "Core Engineering & Technical Domain Courses"),
    ("Infosys Springboard", "Design Thinking, Generative AI & Embedded Systems Workshops"),
]


# ==========================================
# 2. HTML GENERATOR FUNCTIONS
# ==========================================
def render_projects(projects):
    cards = []
    for p in projects:
        tags_html = "".join(f'<span class="tag">{t}</span>' for t in p["tags"])
        if p["link"]:
            footer_html = f'<a href="{p["link"]}" target="_blank" class="card-link">{p["link_text"]}</a>'
        elif p["link_text"]:
            footer_html = f'<span class="card-link muted">{p["link_text"]}</span>'
        else:
            footer_html = ""

        cards.append(f"""
        <article class="card">
          <div>
            <div class="card-meta">{p["meta"]}</div>
            <h3>{p["title"]}</h3>
            <p>{p["desc"]}</p>
            <div class="tags">{tags_html}</div>
          </div>
          {footer_html}
        </article>""")
    return "\n".join(cards)


def render_skills(skills):
    items_html = []
    for cat_key, cat_data in skills.items():
        for skill in cat_data["items"]:
            items_html.append(
                f'<div class="skill-item" data-cat="{cat_key}">{skill} '
                f'<span class="skill-cat">{cat_data["label"]}</span></div>'
            )
    return "\n".join(items_html)


def render_education(education):
    return "\n".join(
        f"""
        <div class="edu-card">
          <div class="edu-header">
            <h3>{e["degree"]}</h3>
            <span class="edu-year">{e["year"]}</span>
          </div>
          <p class="muted-text">{e["school"]}</p>
        </div>"""
        for e in education
    )


def render_certs(certs):
    return "\n".join(f"<li><strong>{org}</strong>{title}</li>" for org, title in certs)


def build_html():
    return f"""<!DOCTYPE html>
<html lang="en" data-theme="dark">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>{PROFILE["name"]} | VLSI Design Portfolio</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=JetBrains+Mono:wght@400;500;600&display=swap" rel="stylesheet">
  <style>
    :root {{
      --bg: #070b14; --bg-secondary: #0f172a; --card: #111827; --text: #f8fafc;
      --text-muted: #94a3b8; --accent: #38bdf8; --accent-glow: rgba(56, 189, 248, 0.18);
      --accent-dark: #0284c7; --border: #1e293b; --badge-bg: rgba(56, 189, 248, 0.1);
      --nav-bg: rgba(7, 11, 20, 0.85);
    }}
    [data-theme="light"] {{
      --bg: #f8fafc; --bg-secondary: #f1f5f9; --card: #ffffff; --text: #0f172a;
      --text-muted: #475569; --accent: #0284c7; --accent-glow: rgba(2, 132, 199, 0.12);
      --accent-dark: #0369a1; --border: #e2e8f0; --badge-bg: rgba(2, 132, 199, 0.1);
      --nav-bg: rgba(248, 250, 252, 0.85);
    }}
    * {{ margin: 0; padding: 0; box-sizing: border-box; scroll-behavior: smooth; }}
    body {{ font-family: 'Inter', sans-serif; background: var(--bg); color: var(--text); line-height: 1.6; transition: 0.25s; }}
    .bg-grid {{ background-image: linear-gradient(to right, var(--border) 1px, transparent 1px), linear-gradient(to bottom, var(--border) 1px, transparent 1px); background-size: 48px 48px; }}
    .container {{ max-width: 1100px; margin: 0 auto; padding: 0 1.5rem; }}
    nav {{ position: sticky; top: 0; z-index: 100; background: var(--nav-bg); backdrop-filter: blur(12px); border-bottom: 1px solid var(--border); }}
    .nav-inner {{ display: flex; justify-content: space-between; align-items: center; height: 68px; }}
    .logo {{ font-family: 'JetBrains Mono', monospace; font-weight: 700; font-size: 1.15rem; color: var(--text); text-decoration: none; }}
    .logo span {{ color: var(--accent); }}
    .nav-links {{ display: flex; align-items: center; gap: 1.75rem; }}
    .nav-links a {{ color: var(--text-muted); text-decoration: none; font-size: 0.92rem; font-weight: 500; }}
    .nav-links a:hover {{ color: var(--accent); }}
    .theme-btn {{ background: var(--card); border: 1px solid var(--border); color: var(--text); padding: 0.45rem 0.75rem; border-radius: 8px; cursor: pointer; font-weight: 600; }}
    .hero {{ padding: 5.5rem 0 4.5rem; border-bottom: 1px solid var(--border); }}
    .status-pill {{ display: inline-flex; align-items: center; gap: 0.5rem; background: var(--badge-bg); color: var(--accent); border: 1px solid var(--accent-glow); padding: 0.35rem 0.9rem; border-radius: 999px; font-family: 'JetBrains Mono', monospace; font-size: 0.8rem; font-weight: 600; margin-bottom: 1.25rem; }}
    .dot {{ width: 8px; height: 8px; border-radius: 50%; background: #22c55e; box-shadow: 0 0 8px #22c55e; }}
    .hero h1 {{ font-size: clamp(2.4rem, 5vw, 3.6rem); font-weight: 800; margin-bottom: 0.75rem; }}
    .hero-subtitle {{ font-size: clamp(1.1rem, 2.2vw, 1.35rem); color: var(--accent); font-weight: 600; margin-bottom: 1.25rem; }}
    .hero p {{ max-width: 720px; color: var(--text-muted); font-size: 1.05rem; margin-bottom: 2rem; }}
    .btn-group {{ display: flex; flex-wrap: wrap; gap: 0.85rem; }}
    .btn {{ display: inline-flex; align-items: center; gap: 0.5rem; padding: 0.72rem 1.35rem; border-radius: 10px; font-weight: 600; font-size: 0.95rem; text-decoration: none; cursor: pointer; transition: 0.2s; }}
    .btn-primary {{ background: var(--accent-dark); color: #fff; border: 1px solid transparent; }}
    .btn-primary:hover {{ background: var(--accent); color: #070b14; transform: translateY(-2px); }}
    .btn-outline {{ background: var(--card); color: var(--text); border: 1px solid var(--border); }}
    .btn-outline:hover {{ border-color: var(--accent); color: var(--accent); transform: translateY(-2px); }}
    section {{ padding: 4.5rem 0; }}
    .section-title {{ font-size: 1.75rem; font-weight: 800; margin-bottom: 0.5rem; display: flex; align-items: center; gap: 0.75rem; }}
    .section-title::before {{ content: ""; width: 5px; height: 28px; background: var(--accent); border-radius: 4px; }}
    .section-desc {{ color: var(--text-muted); margin-bottom: 2.25rem; }}
    .grid-2 {{ display: grid; grid-template-columns: repeat(auto-fit, minmax(320px, 1fr)); gap: 1.5rem; }}
    .card {{ background: var(--card); border: 1px solid var(--border); border-radius: 16px; padding: 1.75rem; display: flex; flex-direction: column; justify-content: space-between; transition: 0.2s; }}
    .card:hover {{ transform: translateY(-4px); border-color: var(--accent); }}
    .card-meta {{ font-family: 'JetBrains Mono', monospace; font-size: 0.78rem; color: var(--accent); text-transform: uppercase; margin-bottom: 0.5rem; }}
    .card h3 {{ font-size: 1.25rem; margin-bottom: 0.75rem; }}
    .card p {{ color: var(--text-muted); font-size: 0.94rem; margin-bottom: 1.25rem; }}
    .tags {{ display: flex; flex-wrap: wrap; gap: 0.45rem; margin-bottom: 1.25rem; }}
    .tag {{ background: var(--badge-bg); color: var(--accent); border: 1px solid var(--accent-glow); padding: 0.25rem 0.65rem; border-radius: 999px; font-size: 0.78rem; font-family: 'JetBrains Mono', monospace; }}
    .card-link {{ color: var(--accent); text-decoration: none; font-weight: 600; font-size: 0.92rem; }}
    .card-link.muted {{ color: var(--text-muted); }}
    .filter-bar {{ display: flex; flex-wrap: wrap; gap: 0.6rem; margin-bottom: 1.75rem; }}
    .filter-btn {{ background: var(--card); color: var(--text-muted); border: 1px solid var(--border); padding: 0.5rem 1rem; border-radius: 999px; font-weight: 600; cursor: pointer; }}
    .filter-btn.active, .filter-btn:hover {{ background: var(--accent-dark); color: #fff; border-color: var(--accent-dark); }}
    .skills-grid {{ display: grid; grid-template-columns: repeat(auto-fill, minmax(185px, 1fr)); gap: 0.9rem; }}
    .skill-item {{ background: var(--card); border: 1px solid var(--border); border-radius: 12px; padding: 0.95rem 1.1rem; font-weight: 600; font-size: 0.92rem; display: flex; flex-direction: column; gap: 0.25rem; }}
    .skill-cat {{ font-family: 'JetBrains Mono', monospace; font-size: 0.72rem; color: var(--text-muted); }}
    .hidden {{ display: none !important; }}
    .timeline {{ display: grid; gap: 1.25rem; }}
    .edu-card {{ background: var(--card); border: 1px solid var(--border); border-left: 4px solid var(--accent); border-radius: 12px; padding: 1.4rem 1.6rem; }}
    .edu-header {{ display: flex; justify-content: space-between; flex-wrap: wrap; gap: 0.5rem; margin-bottom: 0.35rem; }}
    .edu-year {{ font-family: 'JetBrains Mono', monospace; font-size: 0.84rem; color: var(--accent); font-weight: 600; }}
    .muted-text {{ color: var(--text-muted); }}
    .cert-list {{ list-style: none; display: grid; grid-template-columns: repeat(auto-fit, minmax(260px, 1fr)); gap: 1rem; margin-top: 1.5rem; }}
    .cert-list li {{ background: var(--card); border: 1px solid var(--border); border-radius: 12px; padding: 1.1rem 1.25rem; font-size: 0.92rem; }}
    .cert-list strong {{ display: block; color: var(--accent); margin-bottom: 0.2rem; }}
    .contact-box {{ background: linear-gradient(135deg, var(--card), var(--bg-secondary)); border: 1px solid var(--border); border-radius: 18px; padding: 2.5rem; display: flex; flex-wrap: wrap; justify-content: space-between; align-items: center; gap: 1.5rem; }}
    footer {{ border-top: 1px solid var(--border); padding: 2rem 0; text-align: center; color: var(--text-muted); font-size: 0.88rem; }}
    @media (max-width: 680px) {{ .nav-links a {{ display: none; }} }}
  </style>
</head>
<body>
  <nav>
    <div class="container nav-inner">
      <a href="#" class="logo">A.S.<span>Akash</span></a>
      <div class="nav-links">
        <a href="#projects">Projects</a>
        <a href="#skills">Skills</a>
        <a href="#education">Education</a>
        <a href="#contact">Contact</a>
        <button class="theme-btn" id="themeToggle">☀️ Light</button>
      </div>
    </div>
  </nav>

  <header class="hero bg-grid">
    <div class="container">
      <div class="status-pill"><span class="dot"></span>{PROFILE["status"]}</div>
      <h1>{PROFILE["name"]}</h1>
      <div class="hero-subtitle">{PROFILE["role"]}</div>
      <p>{PROFILE["bio"]}</p>
      <div class="btn-group">
        <a href="{PROFILE["finfet_app"]}" target="_blank" class="btn btn-primary">🚀 Live FinFET ML App</a>
        <a href="{PROFILE["github"]}" target="_blank" class="btn btn-outline">💻 GitHub</a>
        <a href="{PROFILE["linkedin"]}" target="_blank" class="btn btn-outline">🔗 LinkedIn</a>
        <a href="#contact" class="btn btn-outline">📬 Contact Me</a>
      </div>
    </div>
  </header>

  <main class="container">
    <section id="projects">
      <h2 class="section-title">Featured Projects</h2>
      <p class="section-desc">Research and engineering work spanning TCAD device modeling, ML surrogate prediction, and digital hardware systems.</p>
      <div class="grid-2">{render_projects(PROJECTS)}</div>
    </section>

    <section id="skills">
      <h2 class="section-title">Technical Skills &amp; EDA Stack</h2>
      <p class="section-desc">Filter by domain to explore my VLSI design, simulation, and software capabilities.</p>
      <div class="filter-bar">
        <button class="filter-btn active" data-filter="all">All</button>
        <button class="filter-btn" data-filter="vlsi">VLSI &amp; RTL</button>
        <button class="filter-btn" data-filter="eda">EDA &amp; Simulation</button>
        <button class="filter-btn" data-filter="ml">Python &amp; ML</button>
      </div>
      <div class="skills-grid">{render_skills(SKILLS)}</div>
    </section>

    <section id="education">
      <h2 class="section-title">Education &amp; Certifications</h2>
      <p class="section-desc">Academic background and specialized semiconductor training.</p>
      <div class="timeline">{render_education(EDUCATION)}</div>
      <ul class="cert-list">{render_certs(CERTIFICATIONS)}</ul>
    </section>

    <section id="contact">
      <div class="contact-box">
        <div>
          <h2 style="font-size: 1.65rem; margin-bottom: 0.4rem;">Let's Connect</h2>
          <p class="muted-text" style="max-width: 520px;">
            Open to VLSI Design, RTL/Verification, STA, TCAD Device Modeling internships, full-time roles, and research collaborations.
          </p>
          <p style="margin-top: 0.75rem; font-family: 'JetBrains Mono', monospace; font-size: 0.88rem; color: var(--accent);">
            📍 {PROFILE["location"]}
          </p>
        </div>
        <div class="btn-group">
          <a href="mailto:{PROFILE["email"]}" class="btn btn-primary">📧 Email Me</a>
          <button class="btn btn-outline" id="copyEmailBtn" data-email="{PROFILE["email"]}">📋 Copy Email</button>
        </div>
      </div>
    </section>
  </main>

  <footer>
    <div class="container">© <span id="year"></span> {PROFILE["name"]} • Generated with Python</div>
  </footer>

  <script>
    document.getElementById('year').textContent = new Date().getFullYear();
    const themeToggle = document.getElementById('themeToggle');
    themeToggle.addEventListener('click', () => {{
      const isDark = document.documentElement.getAttribute('data-theme') === 'dark';
      document.documentElement.setAttribute('data-theme', isDark ? 'light' : 'dark');
      themeToggle.textContent = isDark ? '🌙 Dark' : '☀️ Light';
    }});
    document.querySelectorAll('.filter-btn').forEach(btn => {{
      btn.addEventListener('click', () => {{
        document.querySelectorAll('.filter-btn').forEach(b => b.classList.remove('active'));
        btn.classList.add('active');
        const filter = btn.getAttribute('data-filter');
        document.querySelectorAll('.skill-item').forEach(item => {{
          item.classList.toggle('hidden', filter !== 'all' && item.getAttribute('data-cat') !== filter);
        }});
      }});
    }});
    const copyBtn = document.getElementById('copyEmailBtn');
    copyBtn.addEventListener('click', () => {{
      navigator.clipboard.writeText(copyBtn.getAttribute('data-email')).then(() => {{
        copyBtn.textContent = '✅ Copied!';
        setTimeout(() => {{ copyBtn.textContent = '📋 Copy Email'; }}, 2000);
      }});
    }});
  </script>
</body>
</html>"""


if __name__ == "__main__":
    output_file = Path("index.html")
    output_file.write_text(build_html(), encoding="utf-8")
    print(f"✅ Successfully generated {output_file.resolve()}")
