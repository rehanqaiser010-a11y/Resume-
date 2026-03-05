<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>
<title>ResumeAI — Build Your Dream Resume</title>
<link href="https://fonts.googleapis.com/css2?family=Sora:wght@300;400;500;600;700;800&family=DM+Mono:wght@400;500&display=swap" rel="stylesheet"/>
<style>
  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

  :root {
    --bg: #f5f6fa;
    --card: #ffffff;
    --navy: #0f1c3f;
    --blue: #2563eb;
    --blue-light: #eff4ff;
    --accent: #10b981;
    --accent-light: #ecfdf5;
    --text: #1e293b;
    --muted: #64748b;
    --border: #e2e8f0;
    --shadow: 0 4px 24px rgba(15,28,63,0.08);
    --shadow-lg: 0 12px 48px rgba(15,28,63,0.14);
    --radius: 16px;
  }

  body {
    font-family: 'Sora', sans-serif;
    background: var(--bg);
    color: var(--text);
    min-height: 100vh;
  }

  /* NAV */
  nav {
    background: var(--card);
    border-bottom: 1px solid var(--border);
    padding: 0 2rem;
    height: 64px;
    display: flex;
    align-items: center;
    justify-content: space-between;
    position: sticky;
    top: 0;
    z-index: 100;
  }
  .logo {
    display: flex;
    align-items: center;
    gap: 10px;
    font-size: 1.2rem;
    font-weight: 800;
    color: var(--navy);
  }
  .logo-icon {
    width: 36px; height: 36px;
    background: linear-gradient(135deg, var(--blue), #7c3aed);
    border-radius: 10px;
    display: flex; align-items: center; justify-content: center;
    color: white; font-size: 1rem;
  }
  .badge {
    font-size: 0.68rem;
    font-weight: 600;
    background: var(--accent-light);
    color: var(--accent);
    border: 1px solid #a7f3d0;
    border-radius: 999px;
    padding: 2px 10px;
    letter-spacing: 0.04em;
  }

  /* HERO */
  .hero {
    text-align: center;
    padding: 64px 1rem 48px;
  }
  .hero-tag {
    display: inline-flex;
    align-items: center;
    gap: 6px;
    background: var(--blue-light);
    color: var(--blue);
    border: 1px solid #bfdbfe;
    border-radius: 999px;
    font-size: 0.78rem;
    font-weight: 600;
    padding: 5px 14px;
    margin-bottom: 20px;
  }
  .hero h1 {
    font-size: clamp(2rem, 5vw, 3.2rem);
    font-weight: 800;
    color: var(--navy);
    line-height: 1.15;
    max-width: 700px;
    margin: 0 auto 16px;
  }
  .hero h1 span {
    background: linear-gradient(135deg, var(--blue), #7c3aed);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
  }
  .hero p {
    color: var(--muted);
    font-size: 1.05rem;
    max-width: 520px;
    margin: 0 auto;
    font-weight: 400;
  }

  /* MAIN LAYOUT */
  .main {
    max-width: 1100px;
    margin: 0 auto;
    padding: 0 1.5rem 80px;
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 28px;
  }
  @media (max-width: 768px) {
    .main { grid-template-columns: 1fr; }
  }

  /* CARDS */
  .card {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: var(--radius);
    box-shadow: var(--shadow);
    padding: 28px;
  }
  .card-title {
    font-size: 0.8rem;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 0.08em;
    color: var(--muted);
    margin-bottom: 20px;
    display: flex;
    align-items: center;
    gap: 8px;
  }
  .card-title span {
    width: 24px; height: 24px;
    border-radius: 7px;
    display: flex; align-items: center; justify-content: center;
    font-size: 0.85rem;
  }
  .icon-blue { background: var(--blue-light); }
  .icon-green { background: var(--accent-light); }
  .icon-purple { background: #f3f0ff; }

  /* FORM */
  .form-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 14px; }
  .form-full { grid-column: 1 / -1; }

  label {
    display: block;
    font-size: 0.8rem;
    font-weight: 600;
    color: var(--text);
    margin-bottom: 6px;
  }
  input, textarea, select {
    width: 100%;
    padding: 10px 14px;
    border: 1.5px solid var(--border);
    border-radius: 10px;
    font-family: 'Sora', sans-serif;
    font-size: 0.88rem;
    color: var(--text);
    background: var(--bg);
    transition: border-color 0.2s, box-shadow 0.2s;
    outline: none;
  }
  input:focus, textarea:focus, select:focus {
    border-color: var(--blue);
    box-shadow: 0 0 0 3px rgba(37,99,235,0.1);
    background: #fff;
  }
  textarea { resize: vertical; min-height: 80px; line-height: 1.5; }

  /* TONE PILLS */
  .tone-row {
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
    margin-top: 4px;
  }
  .tone-pill {
    padding: 6px 14px;
    border-radius: 999px;
    border: 1.5px solid var(--border);
    font-size: 0.78rem;
    font-weight: 600;
    cursor: pointer;
    transition: all 0.15s;
    background: var(--bg);
    color: var(--muted);
  }
  .tone-pill:hover { border-color: var(--blue); color: var(--blue); }
  .tone-pill.active {
    background: var(--blue);
    color: white;
    border-color: var(--blue);
  }

  /* GENERATE BTN */
  .btn-generate {
    width: 100%;
    padding: 14px;
    background: linear-gradient(135deg, var(--blue), #7c3aed);
    color: white;
    font-family: 'Sora', sans-serif;
    font-size: 1rem;
    font-weight: 700;
    border: none;
    border-radius: 12px;
    cursor: pointer;
    margin-top: 20px;
    transition: transform 0.15s, box-shadow 0.15s;
    box-shadow: 0 4px 20px rgba(37,99,235,0.3);
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 8px;
  }
  .btn-generate:hover:not(:disabled) {
    transform: translateY(-2px);
    box-shadow: 0 8px 30px rgba(37,99,235,0.4);
  }
  .btn-generate:disabled { opacity: 0.6; cursor: not-allowed; transform: none; }

  /* OUTPUT */
  .output-area {
    grid-column: 1 / -1;
  }
  .output-box {
    background: var(--bg);
    border: 1.5px solid var(--border);
    border-radius: 12px;
    padding: 24px;
    font-family: 'DM Mono', monospace;
    font-size: 0.82rem;
    line-height: 1.8;
    color: var(--text);
    min-height: 200px;
    white-space: pre-wrap;
    word-break: break-word;
    position: relative;
  }
  .output-placeholder {
    color: var(--muted);
    font-family: 'Sora', sans-serif;
    font-size: 0.9rem;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    gap: 10px;
    min-height: 180px;
    text-align: center;
  }
  .output-placeholder .big-icon { font-size: 2.5rem; opacity: 0.3; }

  /* ACTION BUTTONS */
  .action-row {
    display: flex;
    gap: 10px;
    margin-top: 14px;
    flex-wrap: wrap;
  }
  .btn-action {
    padding: 8px 18px;
    border-radius: 9px;
    border: 1.5px solid var(--border);
    background: var(--card);
    font-family: 'Sora', sans-serif;
    font-size: 0.82rem;
    font-weight: 600;
    cursor: pointer;
    color: var(--text);
    transition: all 0.15s;
    display: flex;
    align-items: center;
    gap: 6px;
  }
  .btn-action:hover { border-color: var(--blue); color: var(--blue); background: var(--blue-light); }
  .btn-action.green { border-color: var(--accent); color: var(--accent); background: var(--accent-light); }
  .btn-action.green:hover { background: #d1fae5; }

  /* LOADING */
  @keyframes pulse-dot {
    0%, 80%, 100% { transform: scale(0.6); opacity: 0.4; }
    40% { transform: scale(1); opacity: 1; }
  }
  .loading-dots {
    display: flex;
    gap: 6px;
    align-items: center;
    justify-content: center;
    padding: 30px 0;
  }
  .loading-dots span {
    width: 9px; height: 9px;
    background: var(--blue);
    border-radius: 50%;
    animation: pulse-dot 1.4s ease-in-out infinite;
  }
  .loading-dots span:nth-child(2) { animation-delay: 0.2s; }
  .loading-dots span:nth-child(3) { animation-delay: 0.4s; }

  /* TIPS */
  .tips-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 14px;
    grid-column: 1 / -1;
  }
  @media (max-width: 600px) { .tips-grid { grid-template-columns: 1fr; } }
  .tip-card {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 12px;
    padding: 16px 18px;
    font-size: 0.82rem;
  }
  .tip-icon { font-size: 1.3rem; margin-bottom: 8px; }
  .tip-title { font-weight: 700; color: var(--navy); margin-bottom: 4px; }
  .tip-desc { color: var(--muted); line-height: 1.5; }

  /* STREAMING CURSOR */
  @keyframes blink { 0%,100%{opacity:1} 50%{opacity:0} }
  .cursor { display: inline-block; width: 2px; height: 1em; background: var(--blue); animation: blink 0.8s infinite; vertical-align: middle; margin-left: 2px; }

  /* DIVIDER */
  .section-divider {
    grid-column: 1 / -1;
    display: flex;
    align-items: center;
    gap: 12px;
    color: var(--muted);
    font-size: 0.78rem;
    font-weight: 600;
    text-transform: uppercase;
    letter-spacing: 0.06em;
  }
  .section-divider::before, .section-divider::after {
    content: ''; flex: 1; height: 1px; background: var(--border);
  }

  /* TOAST */
  .toast {
    position: fixed;
    bottom: 24px;
    right: 24px;
    background: var(--navy);
    color: white;
    padding: 12px 20px;
    border-radius: 10px;
    font-size: 0.85rem;
    font-weight: 600;
    box-shadow: var(--shadow-lg);
    transform: translateY(80px);
    opacity: 0;
    transition: all 0.3s cubic-bezier(0.34,1.56,0.64,1);
    z-index: 999;
  }
  .toast.show { transform: translateY(0); opacity: 1; }

  /* WORD COUNT */
  .word-count {
    font-size: 0.75rem;
    color: var(--muted);
    text-align: right;
    margin-top: 6px;
    font-family: 'DM Mono', monospace;
  }

  /* SECTION TAG */
  .section-tag {
    display: inline-flex;
    align-items: center;
    gap: 5px;
    font-size: 0.72rem;
    font-weight: 700;
    padding: 3px 10px;
    border-radius: 999px;
    margin-bottom: 12px;
  }
  .tag-blue { background: var(--blue-light); color: var(--blue); }
</style>
</head>
<body>

<nav>
  <div class="logo">
    <div class="logo-icon">📄</div>
    ResumeAI
  </div>
  <span class="badge">✦ AI Powered</span>
</nav>

<div class="hero">
  <div class="hero-tag">✦ Free AI Resume Writer</div>
  <h1>Build a <span>Job-Winning</span> Resume in Seconds</h1>
  <p>Fill in your details, pick a tone, and let AI craft a professional resume that gets you hired.</p>
</div>

<div class="main">

  <!-- PERSONAL INFO -->
  <div class="card">
    <div class="card-title">
      <span class="icon-blue">👤</span> Personal Information
    </div>
    <div class="form-grid">
      <div>
        <label>Full Name *</label>
        <input id="name" type="text" placeholder="e.g. Ahmed Khan" />
      </div>
      <div>
        <label>Job Title / Role *</label>
        <input id="role" type="text" placeholder="e.g. Software Engineer" />
      </div>
      <div>
        <label>Email</label>
        <input id="email" type="email" placeholder="ahmed@email.com" />
      </div>
      <div>
        <label>Phone</label>
        <input id="phone" type="text" placeholder="+92 300 1234567" />
      </div>
      <div class="form-full">
        <label>Location</label>
        <input id="location" type="text" placeholder="e.g. Lahore, Pakistan" />
      </div>
      <div class="form-full">
        <label>LinkedIn / Portfolio URL</label>
        <input id="linkedin" type="text" placeholder="linkedin.com/in/yourname" />
      </div>
    </div>
  </div>

  <!-- EXPERIENCE & SKILLS -->
  <div class="card">
    <div class="card-title">
      <span class="icon-purple">💼</span> Experience & Skills
    </div>
    <div class="form-grid">
      <div class="form-full">
        <label>Work Experience *</label>
        <textarea id="experience" placeholder="e.g. Worked at XYZ company as a developer for 2 years. Built web apps using React and Node.js. Led a team of 3 developers..."></textarea>
      </div>
      <div class="form-full">
        <label>Education</label>
        <input id="education" type="text" placeholder="e.g. BSc Computer Science, FAST NUCES, 2022" />
      </div>
      <div class="form-full">
        <label>Key Skills *</label>
        <input id="skills" type="text" placeholder="e.g. React, Python, SQL, Leadership, Communication" />
      </div>
      <div class="form-full">
        <label>Achievements / Projects</label>
        <textarea id="achievements" placeholder="e.g. Built an app with 10k+ downloads. Won hackathon. Reduced server costs by 40%..."></textarea>
      </div>
    </div>
  </div>

  <!-- SETTINGS -->
  <div class="card" style="grid-column: 1 / -1;">
    <div class="card-title">
      <span class="icon-green">⚙️</span> Resume Settings
    </div>
    <div class="form-grid">
      <div>
        <label>Target Job / Industry</label>
        <input id="targetJob" type="text" placeholder="e.g. Frontend Developer at a Startup" />
      </div>
      <div>
        <label>Experience Level</label>
        <select id="level">
          <option value="fresher">Fresher / No Experience</option>
          <option value="junior">Junior (1-2 years)</option>
          <option value="mid" selected>Mid-Level (3-5 years)</option>
          <option value="senior">Senior (6+ years)</option>
        </select>
      </div>
      <div class="form-full">
        <label>Resume Tone</label>
        <div class="tone-row" id="toneRow">
          <div class="tone-pill active" data-tone="professional">🎩 Professional</div>
          <div class="tone-pill" data-tone="confident">💪 Confident</div>
          <div class="tone-pill" data-tone="creative">🎨 Creative</div>
          <div class="tone-pill" data-tone="concise">⚡ Concise</div>
          <div class="tone-pill" data-tone="storytelling">📖 Storytelling</div>
        </div>
      </div>
    </div>

    <button class="btn-generate" id="generateBtn" onclick="generateResume()">
      ✨ Generate My Resume
    </button>
  </div>

  <!-- OUTPUT -->
  <div class="card output-area">
    <div class="card-title">
      <span class="icon-green">📝</span> Your AI-Generated Resume
    </div>

    <div class="output-box" id="outputBox">
      <div class="output-placeholder" id="placeholder">
        <div class="big-icon">📄</div>
        <div>
          <strong>Your resume will appear here</strong><br/>
          <span style="color:var(--muted);font-size:0.82rem">Fill in the form above and click Generate</span>
        </div>
      </div>
    </div>
    <div class="word-count" id="wordCount" style="display:none"></div>

    <div class="action-row" id="actionRow" style="display:none">
      <button class="btn-action green" onclick="copyResume()">📋 Copy Resume</button>
      <button class="btn-action" onclick="downloadResume()">⬇️ Download .txt</button>
      <button class="btn-action" onclick="generateResume()">🔄 Regenerate</button>
    </div>
  </div>

  <!-- DIVIDER -->
  <div class="section-divider">Pro Tips</div>

  <!-- TIPS -->
  <div class="tips-grid">
    <div class="tip-card">
      <div class="tip-icon">🎯</div>
      <div class="tip-title">Be Specific</div>
      <div class="tip-desc">Add numbers to your achievements — "increased sales by 30%" beats "improved sales".</div>
    </div>
    <div class="tip-card">
      <div class="tip-icon">🔑</div>
      <div class="tip-title">Use Keywords</div>
      <div class="tip-desc">Copy keywords from the job description and match them in your skills section.</div>
    </div>
    <div class="tip-card">
      <div class="tip-icon">⚡</div>
      <div class="tip-title">Keep it 1 Page</div>
      <div class="tip-desc">For under 10 years experience, one page is always better. Recruiters spend 7 seconds.</div>
    </div>
  </div>

</div>

<div class="toast" id="toast"></div>

<script>
  // Tone selection
  document.querySelectorAll('.tone-pill').forEach(pill => {
    pill.addEventListener('click', () => {
      document.querySelectorAll('.tone-pill').forEach(p => p.classList.remove('active'));
      pill.classList.add('active');
    });
  });

  function getSelectedTone() {
    const active = document.querySelector('.tone-pill.active');
    return active ? active.dataset.tone : 'professional';
  }

  function showToast(msg) {
    const t = document.getElementById('toast');
    t.textContent = msg;
    t.classList.add('show');
    setTimeout(() => t.classList.remove('show'), 2500);
  }

  async function generateResume() {
    const name = document.getElementById('name').value.trim();
    const role = document.getElementById('role').value.trim();
    const experience = document.getElementById('experience').value.trim();
    const skills = document.getElementById('skills').value.trim();

    if (!name || !role || !experience || !skills) {
      showToast('⚠️ Please fill Name, Role, Experience & Skills');
      return;
    }

    const email = document.getElementById('email').value.trim();
    const phone = document.getElementById('phone').value.trim();
    const location = document.getElementById('location').value.trim();
    const linkedin = document.getElementById('linkedin').value.trim();
    const education = document.getElementById('education').value.trim();
    const achievements = document.getElementById('achievements').value.trim();
    const targetJob = document.getElementById('targetJob').value.trim();
    const level = document.getElementById('level').value;
    const tone = getSelectedTone();

    const btn = document.getElementById('generateBtn');
    btn.disabled = true;
    btn.innerHTML = '⏳ Generating...';

    const outputBox = document.getElementById('outputBox');
    const placeholder = document.getElementById('placeholder');
    const actionRow = document.getElementById('actionRow');
    const wordCount = document.getElementById('wordCount');

    placeholder.style.display = 'none';
    outputBox.innerHTML = `<div class="loading-dots"><span></span><span></span><span></span></div><div style="text-align:center;color:var(--muted);font-size:0.82rem;padding-bottom:12px;">AI is crafting your resume...</div>`;
    actionRow.style.display = 'none';
    wordCount.style.display = 'none';

    const systemPrompt = `You are an elite professional resume writer with 20+ years of experience helping candidates land jobs at top companies worldwide. You write resumes that are:
- ATS (Applicant Tracking System) optimized
- Quantified with real impact where possible
- Action-verb driven
- Tailored to the candidate's level and industry

TONE GUIDE:
- professional: Formal, polished, corporate-ready
- confident: Bold, assertive, achievement-focused  
- creative: Engaging, personality-driven, memorable
- concise: Tight, punchy, every word earns its place
- storytelling: Narrative flow, shows growth journey

OUTPUT FORMAT:
Return a clean, plain-text resume with these sections:
[FULL NAME]
[Contact Info]

PROFESSIONAL SUMMARY
[2-3 sentences]

WORK EXPERIENCE
[Role | Company | Duration]
• Achievement bullet 1
• Achievement bullet 2

EDUCATION
[Details]

SKILLS
[Organized skill groups]

ACHIEVEMENTS / PROJECTS (if provided)
[Key highlights]

Do NOT use markdown, asterisks, or special formatting. Use plain text only. Make it look like a real resume document.`;

    const userPrompt = `Write a ${tone} resume for the following person:

NAME: ${name}
ROLE APPLYING FOR: ${role}
${email ? `EMAIL: ${email}` : ''}
${phone ? `PHONE: ${phone}` : ''}
${location ? `LOCATION: ${location}` : ''}
${linkedin ? `LINKEDIN: ${linkedin}` : ''}
EXPERIENCE LEVEL: ${level}
${targetJob ? `TARGET JOB: ${targetJob}` : ''}

WORK EXPERIENCE:
${experience}

${education ? `EDUCATION:\n${education}` : ''}

KEY SKILLS:
${skills}

${achievements ? `ACHIEVEMENTS / PROJECTS:\n${achievements}` : ''}

Write a complete, professional resume in ${tone} tone. Make it impressive and job-winning. Use plain text format.`;

    try {
      const response = await fetch("https://api.anthropic.com/v1/messages", {
        method: "POST",
        headers: { "Content-Type": "application/json", "x-api-key": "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", "anthropic-version": "2023-06-01", "anthropic-dangerous-direct-browser-access": "true" },
        body: JS
