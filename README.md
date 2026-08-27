<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Brain and Mind Academy | Class 10 CBSE: Triangles - Exercise 6.3 & Similarity Criteria</title>
  
  <!-- MathJax Configuration for Proper Mathematical Equation Typesetting -->
  <script>
    window.MathJax = {
      tex: {
        inlineMath: [['\\(', '\\)'], ['$', '$']],
        displayMath: [['\\[', '\\]'], ['$$', '$$']],
        processEscapes: true
      },
      options: {
        skipHtmlTags: ['script', 'noscript', 'style', 'textarea', 'pre', 'code']
      },
      startup: {
        pageReady: () => {
          return MathJax.startup.defaultPageReady();
        }
      }
    };
  </script>
  <script type="text/javascript" id="MathJax-script" async
    src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-mml-chtml.js">
  </script>

  <style>
    :root {
      --primary-blue: #1e3a8a;
      --primary-dark: #0f172a;
      --accent-gold: #d97706;
      --accent-gold-light: #fef3c7;
      --correct-green: #059669;
      --correct-green-light: #d1fae5;
      --incorrect-red: #dc2626;
      --incorrect-red-light: #fee2e2;
      --skipped-amber: #f59e0b;
      --skipped-amber-light: #fffbeb;
      --unvisited-gray: #94a3b8;
      --unvisited-light: #f1f5f9;
      --bg-slate: #f8fafc;
      --card-white: #ffffff;
      --text-main: #1e293b;
      --text-muted: #64748b;
      --border-color: #e2e8f0;
      --radius-sm: 6px;
      --radius-md: 10px;
      --radius-lg: 16px;
      --shadow-sm: 0 1px 3px rgba(0,0,0,0.08);
      --shadow-md: 0 4px 6px -1px rgba(0,0,0,0.1), 0 2px 4px -2px rgba(0,0,0,0.06);
      --shadow-lg: 0 10px 15px -3px rgba(0,0,0,0.1), 0 4px 6px -4px rgba(0,0,0,0.05);
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      font-family: 'Segoe UI', -apple-system, BlinkMacSystemFont, Roboto, sans-serif;
      background-color: var(--bg-slate);
      color: var(--text-main);
      line-height: 1.6;
      min-height: 100vh;
      display: flex;
      flex-direction: column;
    }

    /* Header */
    header {
      background: linear-gradient(135deg, var(--primary-dark) 0%, var(--primary-blue) 100%);
      color: #ffffff; padding: 1rem 1.5rem; box-shadow: var(--shadow-md); position: sticky; top: 0; z-index: 100;
    }
    .header-container {
      max-width: 1440px; margin: 0 auto; display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 1rem;
    }
    .brand-group { display: flex; align-items: center; gap: 12px; }
    .brand-logo {
      width: 42px; height: 42px; background: linear-gradient(135deg, #fbbf24, #d97706);
      border-radius: 10px; display: flex; align-items: center; justify-content: center; font-weight: 800; color: #fff; font-size: 1.25rem;
    }
    .brand-title h1 { font-size: 1.15rem; font-weight: 700; }
    .brand-title p { font-size: 0.8rem; color: #93c5fd; }
    .user-actions { display: flex; align-items: center; gap: 10px; flex-wrap: wrap; }
    .user-badge {
      background: rgba(255, 255, 255, 0.12); border: 1px solid rgba(255, 255, 255, 0.2);
      padding: 6px 12px; border-radius: 20px; font-size: 0.85rem; color: #f1f5f9; display: flex; align-items: center; gap: 6px;
    }
    .btn-icon {
      background: rgba(255, 255, 255, 0.15); border: none; color: #ffffff; padding: 8px 12px; border-radius: var(--radius-sm); cursor: pointer; font-size: 0.85rem; font-weight: 600;
    }
    .btn-icon:hover { background: rgba(255, 255, 255, 0.25); }

    main { max-width: 1440px; width: 100%; margin: 1.5rem auto; padding: 0 1rem; flex: 1; }
    .view-section { display: none; }
    .view-section.active { display: block; animation: fadeIn 0.25s ease-in-out; }
    @keyframes fadeIn { from { opacity: 0; transform: translateY(6px); } to { opacity: 1; transform: translateY(0); } }

    /* Login Screen */
    .card-center { max-width: 540px; margin: 3.5rem auto; background: var(--card-white); border-radius: var(--radius-lg); padding: 2.5rem; box-shadow: var(--shadow-lg); border: 1px solid var(--border-color); text-align: center; }
    .login-icon { width: 64px; height: 64px; background: #eff6ff; color: var(--primary-blue); border-radius: 50%; display: flex; align-items: center; justify-content: center; margin: 0 auto 1.25rem auto; font-size: 2rem; }
    .form-group { text-align: left; margin-bottom: 1.25rem; }
    .form-group label { display: block; font-size: 0.85rem; font-weight: 600; margin-bottom: 6px; }
    .form-control { width: 100%; padding: 12px; border: 1.5px solid var(--border-color); border-radius: var(--radius-sm); font-size: 1rem; outline: none; }
    .form-control:focus { border-color: var(--primary-blue); box-shadow: 0 0 0 3px rgba(30, 58, 138, 0.15); }
    .btn-primary { width: 100%; background: linear-gradient(135deg, var(--primary-blue), #2563eb); color: #ffffff; border: none; padding: 13px; font-weight: 700; font-size: 1rem; border-radius: var(--radius-sm); cursor: pointer; box-shadow: 0 4px 6px rgba(37, 99, 235, 0.25); }
    .btn-primary:hover { box-shadow: 0 6px 12px rgba(37, 99, 235, 0.35); transform: translateY(-1px); }

    /* Reading Notes Layout */
    .notes-card { max-width: 960px; margin: 1.5rem auto; background: var(--card-white); border-radius: var(--radius-lg); padding: 2.5rem; border: 1px solid var(--border-color); box-shadow: var(--shadow-lg); }
    .notes-header { border-bottom: 2px solid var(--border-color); padding-bottom: 1.25rem; margin-bottom: 1.5rem; }
    .notes-header h2 { color: var(--primary-dark); font-size: 1.6rem; }
    .notes-body h3 { color: var(--primary-blue); margin: 1.5rem 0 0.5rem 0; font-size: 1.2rem; }
    .notes-body p, .notes-body ul { color: var(--text-main); font-size: 1rem; line-height: 1.8; margin-bottom: 1rem; }
    .notes-body ul { padding-left: 1.5rem; }
    .formula-callout { background: #f8fafc; border-left: 4px solid var(--primary-blue); padding: 14px 18px; border-radius: var(--radius-sm); margin: 12px 0; font-size: 1.05rem; }
    .warning-callout { background: #fef2f2; border-left: 4px solid var(--incorrect-red); padding: 14px 18px; border-radius: var(--radius-sm); margin: 12px 0; font-size: 0.98rem; color: #991b1b; }
    .notes-confirm-box { background: #f0fdf4; border: 1.5px solid #86efac; border-radius: var(--radius-md); padding: 1.5rem; display: flex; align-items: center; justify-content: space-between; flex-wrap: wrap; gap: 1rem; margin-top: 2rem; }

    /* Learning Workspace Grid */
    .learning-grid-layout { display: grid; grid-template-columns: 1fr 380px; gap: 1.5rem; align-items: start; }
    @media (max-width: 1080px) { .learning-grid-layout { grid-template-columns: 1fr; } }
    
    .problem-card { background: var(--card-white); border-radius: var(--radius-lg); padding: 2rem; box-shadow: var(--shadow-md); border: 1px solid var(--border-color); }
    .problem-header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 1.25rem; padding-bottom: 0.75rem; border-bottom: 1px solid var(--border-color); }
    .p-tag { font-size: 1.15rem; font-weight: 800; color: var(--primary-blue); }
    .status-badge { font-size: 0.8rem; font-weight: 700; padding: 4px 10px; border-radius: 12px; text-transform: uppercase; }
    .badge-unvisited { background: var(--unvisited-light); color: var(--unvisited-gray); }
    .badge-progress { background: #dbeafe; color: #1e40af; }
    .badge-complete { background: var(--correct-green-light); color: var(--correct-green); }
    .badge-skipped { background: var(--skipped-amber-light); color: var(--skipped-amber); }

    .problem-context { font-size: 1.15rem; font-weight: 500; margin-bottom: 1.25rem; background: #f8fafc; border-left: 4px solid var(--accent-gold); padding: 16px 20px; border-radius: var(--radius-sm); line-height: 2.2; }

    /* Geometric Diagram Card */
    .diagram-container {
      display: flex;
      justify-content: center;
      align-items: center;
      background: #ffffff;
      border: 1.5px solid var(--border-color);
      border-radius: var(--radius-md);
      padding: 1rem;
      margin: 1rem 0 1.5rem 0;
      box-shadow: inset 0 0 8px rgba(0,0,0,0.02);
    }
    .diagram-svg {
      max-width: 380px;
      width: 100%;
      height: auto;
    }

    /* Progressive Multi-Step Fill-in Cards (Next step hidden until previous solved) */
    .steps-container { display: flex; flex-direction: column; gap: 1.25rem; }
    .step-card { border: 2px solid var(--border-color); border-radius: var(--radius-md); padding: 1.25rem 1.5rem; background: #ffffff; transition: all 0.25s ease-in-out; animation: slideDown 0.3s ease-out; }
    @keyframes slideDown {
      from { opacity: 0; transform: translateY(-8px); }
      to { opacity: 1; transform: translateY(0); }
    }
    .step-card.active { border-color: #3b82f6; box-shadow: 0 4px 12px rgba(59, 130, 246, 0.12); }
    .step-card.completed { border-color: var(--correct-green); background: #fcfdfc; }
    
    .step-header-bar { display: flex; justify-content: space-between; align-items: center; margin-bottom: 0.75rem; }
    .step-title-text { font-weight: 700; font-size: 1rem; color: var(--primary-dark); }
    .step-status-indicator { font-size: 0.8rem; font-weight: 700; padding: 2px 8px; border-radius: 6px; }
    .step-card.completed .step-status-indicator { background: var(--correct-green-light); color: var(--correct-green); }
    .step-card.active .step-status-indicator { background: #dbeafe; color: #1e40af; }

    .step-prompt { font-size: 1.05rem; font-weight: 500; margin-bottom: 1rem; color: var(--text-main); line-height: 2.4; }

    /* Step Inputs */
    .step-input {
      display: inline-block; width: 160px; padding: 6px 10px; font-size: 1.05rem; font-weight: 700; font-family: 'Segoe UI', monospace;
      text-align: center; color: var(--primary-blue); background: #ffffff; border: 2px solid #94a3b8; border-radius: var(--radius-sm); outline: none; margin: 0 4px; vertical-align: middle;
    }
    .step-input:focus { border-color: #2563eb; box-shadow: 0 0 0 3px rgba(37, 99, 235, 0.2); }
    .step-input.input-correct { border-color: var(--correct-green) !important; background: var(--correct-green-light) !important; color: #065f46 !important; }
    .step-input.input-incorrect { border-color: var(--incorrect-red) !important; background: var(--incorrect-red-light) !important; color: #991b1b !important; }

    .step-controls { display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 10px; margin-top: 0.75rem; padding-top: 0.75rem; border-top: 1px dashed var(--border-color); }
    .step-feedback-msg { font-size: 0.88rem; font-weight: 600; }
    .step-feedback-msg.correct { color: #166534; }
    .step-feedback-msg.incorrect { color: #b91c1c; }

    /* Tools Panel */
    .tools-panel {
      background: #f8fafc; border: 1.5px solid var(--border-color); border-radius: var(--radius-md); padding: 1rem; margin-bottom: 1.25rem;
    }
    .tool-tab-header {
      display: flex; gap: 8px; border-bottom: 1.5px solid var(--border-color); padding-bottom: 8px; margin-bottom: 12px;
    }
    .tool-tab-btn {
      background: none; border: none; font-size: 0.85rem; font-weight: 700; color: var(--text-muted); cursor: pointer; padding: 4px 8px; border-radius: 4px;
    }
    .tool-tab-btn.active {
      color: var(--primary-blue); background: #e0e7ff;
    }
    .math-pad-grid {
      display: grid; grid-template-columns: repeat(6, 1fr); gap: 6px;
    }
    .math-pad-btn {
      background: #ffffff; border: 1px solid #cbd5e1; padding: 8px 4px; border-radius: var(--radius-sm); font-weight: 700; font-size: 0.95rem; cursor: pointer; text-align: center;
    }
    .math-pad-btn:hover { background: var(--primary-blue); color: #ffffff; border-color: var(--primary-blue); }

    /* Calculator View */
    .calc-box {
      background: #ffffff; border: 1px solid var(--border-color); border-radius: var(--radius-sm); padding: 10px;
    }
    .calc-screen {
      width: 100%; background: #0f172a; color: #38bdf8; font-family: monospace; font-size: 1.1rem; padding: 10px; border-radius: 4px; text-align: right; margin-bottom: 8px; overflow-x: auto;
    }
    .calc-grid {
      display: grid; grid-template-columns: repeat(4, 1fr); gap: 6px;
    }
    .calc-btn {
      background: #f1f5f9; border: 1px solid #cbd5e1; padding: 8px; border-radius: 4px; font-weight: 700; font-size: 0.9rem; cursor: pointer; text-align: center;
    }
    .calc-btn:hover { background: #e2e8f0; }
    .calc-btn.op { background: #dbeafe; color: #1e40af; }
    .calc-btn.eq { background: #059669; color: #fff; }

    /* Palette Sidebar */
    .palette-card { background: var(--card-white); border-radius: var(--radius-lg); padding: 1.25rem; border: 1px solid var(--border-color); position: sticky; top: 90px; box-shadow: var(--shadow-md); }
    .palette-grid { display: grid; grid-template-columns: repeat(6, 1fr); gap: 6px; margin: 1rem 0; max-height: 280px; overflow-y: auto; padding-right: 4px; }
    .palette-btn { aspect-ratio: 1; border-radius: var(--radius-sm); border: 1.5px solid var(--border-color); background: var(--unvisited-light); color: var(--text-muted); font-weight: 700; cursor: pointer; display: flex; align-items: center; justify-content: center; transition: all 0.15s ease; font-size: 0.85rem; }
    .palette-btn.active { border: 2.5px solid #2563eb !important; background: #dbeafe !important; color: var(--primary-blue) !important; }
    .palette-btn.completed { background: var(--correct-green) !important; color: #ffffff !important; border-color: var(--correct-green) !important; }
    .palette-btn.progress { background: #93c5fd !important; border-color: #3b82f6 !important; color: #0f172a !important; }
    .palette-btn.skipped { background: var(--skipped-amber) !important; color: #ffffff !important; border-color: var(--skipped-amber) !important; }
    .palette-legend { border-top: 1px solid var(--border-color); padding-top: 0.75rem; display: grid; grid-template-columns: 1fr 1fr; gap: 6px; font-size: 0.75rem; }
    .legend-item { display: flex; align-items: center; gap: 4px; color: var(--text-muted); }
    .legend-color { width: 10px; height: 10px; border-radius: 2px; }

    .problem-action-bar { display: flex; justify-content: space-between; align-items: center; padding-top: 1.25rem; border-top: 1px solid var(--border-color); margin-top: 1.5rem; flex-wrap: wrap; gap: 10px; }
    .btn { padding: 9px 16px; border-radius: var(--radius-sm); font-weight: 700; font-size: 0.92rem; cursor: pointer; border: none; display: inline-flex; align-items: center; gap: 6px; transition: all 0.2s ease; }
    .btn-step-check { background: var(--primary-blue); color: #ffffff; }
    .btn-step-check:hover:not(:disabled) { background: #1d4ed8; }
    .btn-step-back { background: #f1f5f9; color: var(--text-main); border: 1px solid var(--border-color); }
    .btn-secondary { background: #e2e8f0; color: var(--text-main); }
    .btn-skip { background: #ffffff; color: var(--skipped-amber); border: 1.5px solid var(--skipped-amber); }
    .btn:disabled { opacity: 0.5; cursor: not-allowed; }

    /* Results Review Sheet */
    .score-hero-card { background: linear-gradient(135deg, var(--primary-dark) 0%, var(--primary-blue) 100%); color: #ffffff; border-radius: var(--radius-lg); padding: 2.5rem 2rem; text-align: center; margin-bottom: 2rem; box-shadow: var(--shadow-lg); }
    .score-circle { width: 115px; height: 115px; border-radius: 50%; background: rgba(255,255,255,0.1); border: 4px solid var(--accent-gold); display: flex; flex-direction: column; align-items: center; justify-content: center; margin: 0 auto 1rem auto; }
    .stats-row { display: grid; grid-template-columns: repeat(auto-fit, minmax(120px, 1fr)); gap: 1rem; max-width: 600px; margin: 1.5rem auto 0 auto; }
    .stat-pill { background: rgba(255,255,255,0.1); padding: 10px; border-radius: var(--radius-md); }
    .review-card { background: #ffffff; border: 1px solid var(--border-color); border-radius: var(--radius-md); padding: 1.5rem; margin-bottom: 1rem; box-shadow: var(--shadow-sm); line-height: 2.2; }

    .modal-overlay { display: none; position: fixed; inset: 0; background: rgba(15,23,42,0.65); backdrop-filter: blur(3px); z-index: 999; align-items: center; justify-content: center; padding: 1rem; }
    .modal-overlay.active { display: flex; }
    .modal-box { background: #ffffff; max-width: 480px; width: 100%; border-radius: var(--radius-lg); padding: 2rem; text-align: center; }
  </style>
</head>
<body>

  <!-- Header -->
  <header>
    <div class="header-container">
      <div class="brand-group">
        <div class="brand-logo">&sim;</div>
        <div class="brand-title">
          <h1>Brain and Mind Academy</h1>
          <p>Class 10 CBSE Mathematics • Chapter 6: Triangles (Exercise 6.3 & Similarity Criteria)</p>
        </div>
      </div>
      <div class="user-actions" id="headerActions" style="display: none;">
        <button class="btn-icon" id="revisitNotesBtn">📖 Theory Notes</button>
        <div class="user-badge"><span id="userEmailSpan">student@academy.com</span></div>
        <button class="btn-icon" id="soundToggleBtn"><span id="soundIcon">🔊</span></button>
        <button class="btn-icon" id="switchUserBtn">Logout</button>
      </div>
    </div>
  </header>

  <main>
    
    <!-- 1. Authentication Portal -->
    <section id="loginView" class="view-section active">
      <div class="card-center">
        <div class="login-icon">📐</div>
        <h2>Class 10 Triangles: Exercise 6.3 Practice Sheet</h2>
        <p>Master the Criteria for Similarity of Triangles (AAA, AA, SSS, SAS), all 16 exercise questions, and core textbook examples with interactive step-by-step proofs.</p>
        <form id="loginForm">
          <div class="form-group">
            <label for="studentEmail">Student Verification Email ID</label>
            <input type="email" id="studentEmail" class="form-control" placeholder="student@academy.com" required autocomplete="email" />
          </div>
          <button type="submit" class="btn-primary">Start Learning Session →</button>
        </form>
      </div>
    </section>

    <!-- 2. Reading Notes on Criteria for Similarity of Triangles -->
    <section id="notesView" class="view-section">
      <div class="notes-card">
        <div class="notes-header">
          <span style="display:inline-block; padding: 4px 10px; background: var(--accent-gold-light); color: var(--accent-gold); font-weight: 700; font-size: 0.75rem; border-radius: 12px; text-transform: uppercase; margin-bottom: 6px;">Class 10 NCERT Chapter 6 • Section 6.4</span>
          <h2>Criteria for Similarity of Triangles — Master Notes</h2>
          <p style="color: var(--text-muted); font-size: 0.95rem;">Review the fundamental criteria (AAA, AA, SSS, and SAS) for determining whether two triangles are similar before starting the worksheet.</p>
        </div>

        <div class="notes-body">
          <h3>1. Definition of Similar Triangles</h3>
          <p>Two triangles \( \triangle ABC \) and \( \triangle DEF \) are said to be <strong>similar</strong> (\( \triangle ABC \sim \triangle DEF \)) if and only if:</p>
          <ul>
            <li>Their corresponding angles are equal: \( \angle A = \angle D \), \( \angle B = \angle E \), and \( \angle C = \angle F \).</li>
            <li>Their corresponding sides are proportional: \( \frac{AB}{DE} = \frac{BC}{EF} = \frac{AC}{DF} \).</li>
          </ul>

          <h3>2. AAA Similarity Criterion (Theorem 6.3) & AA Corollary</h3>
          <div class="formula-callout">
            <strong>Theorem 6.3 (AAA Criterion):</strong> If in two triangles, corresponding angles are equal, then their corresponding sides are in the same ratio and hence the two triangles are similar.
          </div>
          <div class="formula-callout">
            <strong>AA Similarity Criterion (Corollary):</strong> If two angles of one triangle are respectively equal to two angles of another triangle, then the two triangles are similar (since the third angle must also be equal by the Angle Sum Property).
          </div>

          <h3>3. SSS Similarity Criterion (Theorem 6.4)</h3>
          <div class="formula-callout">
            <strong>Theorem 6.4 (SSS Criterion):</strong> If in two triangles, sides of one triangle are proportional to (i.e., in the same ratio of) the sides of the other triangle, then their corresponding angles are equal and hence the two triangles are similar.
          </div>

          <h3>4. SAS Similarity Criterion (Theorem 6.5)</h3>
          <div class="formula-callout">
            <strong>Theorem 6.5 (SAS Criterion):</strong> If one angle of a triangle is equal to one angle of the other triangle and the sides <em>including</em> these angles are proportional, then the two triangles are similar.
          </div>
          <div class="warning-callout">
            <strong>⚠️ Crucial Caution for SAS:</strong> The proportional sides <strong>must include</strong> the equal angle. If the angle is not between the two given sides (e.g., ASS), similarity cannot be established!
          </div>

          <h3>5. Order of Vertices (Symbolic Notation)</h3>
          <p>Writing similarity statements requires strict correspondence. If \( \angle A = \angle Q \), \( \angle B = \angle P \), and \( \angle C = \angle R \), you must write \( \triangle ABC \sim \triangle QPR \), <em>not</em> \( \triangle PQR \).</p>
        </div>

        <div class="notes-confirm-box">
          <div>
            <strong>Ready to apply the similarity criteria step-by-step?</strong>
            <p style="font-size: 0.9rem; color: #166534; margin-top:2px;">Confirm that you have reviewed the criteria and are ready to solve the Exercise 6.3 and Example problems.</p>
          </div>
          <button class="btn btn-primary" id="confirmNotesReadBtn" style="width: auto; padding: 12px 24px;">
            Yes, I have read the notes & I'm ready! →
          </button>
        </div>
      </div>
    </section>

    <!-- 3. Dynamic Guided Learning Workspace -->
    <section id="sheetView" class="view-section">
      <div class="learning-grid-layout">
        
        <!-- Left Side: Active Problem & Step Sequence -->
        <div class="problem-card">
          <div class="problem-header">
            <div class="p-tag" id="pNumberDisplay">Problem 1 of 18</div>
            <div class="status-badge badge-unvisited" id="pStatusBadge">Unvisited</div>
          </div>
          
          <div class="problem-context" id="pContextDisplay"></div>

          <!-- Diagram Display Container -->
          <div id="diagramDisplayContainer" class="diagram-container" style="display:none;"></div>

          <!-- On-Screen Math Input Pad & Built-in Calculator Widget -->
          <div class="tools-panel">
            <div class="tool-tab-header">
              <button class="tool-tab-btn active" id="tabPadBtn" onclick="switchToolTab('pad')">⌨️ Math Symbol Pad</button>
              <button class="tool-tab-btn" id="tabCalcBtn" onclick="switchToolTab('calc')">🧮 Interactive Scientific Calculator</button>
            </div>
            
            <!-- Virtual Math Pad -->
            <div id="mathPadView">
              <div class="math-pad-grid">
                <button class="math-pad-btn" onclick="insertSymbol('/')">/</button>
                <button class="math-pad-btn" onclick="insertSymbol('2')">x²</button>
                <button class="math-pad-btn" onclick="insertSymbol('x')">x</button>
                <button class="math-pad-btn" onclick="insertSymbol('√')">√</button>
                <button class="math-pad-btn" onclick="insertSymbol('-')">-</button>
                <button class="math-pad-btn" onclick="insertSymbol('+')">+</button>
                <button class="math-pad-btn" onclick="insertSymbol('(')">(</button>
                <button class="math-pad-btn" onclick="insertSymbol(')')">)</button>
                <button class="math-pad-btn" onclick="insertSymbol('AA')">AA</button>
                <button class="math-pad-btn" onclick="insertSymbol('SAS')">SAS</button>
                <button class="math-pad-btn" onclick="insertSymbol('SSS')">SSS</button>
                <button class="math-pad-btn" style="background:#fef2f2; color:#dc2626;" onclick="clearActiveField()">Clear</button>
              </div>
            </div>

            <!-- Built-in Calculator -->
            <div id="calcView" style="display:none;">
              <div class="calc-box">
                <div class="calc-screen" id="calcScreen">0</div>
                <div class="calc-grid">
                  <button class="calc-btn" onclick="calcAppend('(')">(</button>
                  <button class="calc-btn" onclick="calcAppend(')')">)</button>
                  <button class="calc-btn" onclick="calcClear()">C</button>
                  <button class="calc-btn op" onclick="calcAppend('/')">/</button>
                  <button class="calc-btn" onclick="calcAppend('7')">7</button>
                  <button class="calc-btn" onclick="calcAppend('8')">8</button>
                  <button class="calc-btn" onclick="calcAppend('9')">9</button>
                  <button class="calc-btn op" onclick="calcAppend('*')">*</button>
                  <button class="calc-btn" onclick="calcAppend('4')">4</button>
                  <button class="calc-btn" onclick="calcAppend('5')">5</button>
                  <button class="calc-btn" onclick="calcAppend('6')">6</button>
                  <button class="calc-btn op" onclick="calcAppend('-')">-</button>
                  <button class="calc-btn" onclick="calcAppend('1')">1</button>
                  <button class="calc-btn" onclick="calcAppend('2')">2</button>
                  <button class="calc-btn" onclick="calcAppend('3')">3</button>
                  <button class="calc-btn op" onclick="calcAppend('+')">+</button>
                  <button class="calc-btn" onclick="calcAppend('0')">0</button>
                  <button class="calc-btn" onclick="calcAppend('.')">.</button>
                  <button class="calc-btn op" onclick="calcSqrt()">√</button>
                  <button class="calc-btn eq" onclick="calcEval()">=</button>
                </div>
                <div style="margin-top:6px; display:flex; justify-content:flex-end;">
                  <button class="btn btn-secondary" style="font-size:0.8rem; padding:4px 8px;" onclick="calcInsertToField()">↳ Insert Result into Input</button>
                </div>
              </div>
            </div>
          </div>

          <!-- Progressive Step Stack -->
          <div class="steps-container" id="stepsListContainer"></div>

          <!-- Problem Navigation Bar -->
          <div class="problem-action-bar">
            <div style="display: flex; gap: 8px;">
              <button class="btn btn-secondary" id="prevProblemBtn">← Prev Problem</button>
              <button class="btn btn-secondary" id="nextProblemBtn">Next Problem →</button>
            </div>
            <button class="btn btn-skip" id="skipProblemBtn">Skip Problem</button>
          </div>
        </div>

        <!-- Right Side: Sidebar Navigation Palette -->
        <aside class="palette-card">
          <div style="display:flex; justify-content:space-between; align-items:center;">
            <strong style="color:var(--primary-dark); font-size:1.02rem;">18-Problem Index</strong>
            <span style="font-size:0.85rem; color:var(--accent-gold); font-weight:700;" id="completionRateText">0/18 Solved</span>
          </div>
          <div class="palette-grid" id="paletteGridContainer"></div>
          <div class="palette-legend">
            <div class="legend-item"><div class="legend-color" style="background: var(--correct-green);"></div> Completed</div>
            <div class="legend-item"><div class="legend-color" style="background: #93c5fd;"></div> Working</div>
            <div class="legend-item"><div class="legend-color" style="background: var(--skipped-amber);"></div> Skipped</div>
            <div class="legend-item"><div class="legend-color" style="background: var(--unvisited-light); border:1px solid var(--border-color);"></div> Empty</div>
          </div>
          <button class="btn btn-primary" id="finishAssessmentBtn" style="margin-top: 1.25rem; width: 100%;">Finish & View All Solutions</button>
        </aside>

      </div>
    </section>

    <!-- 4. Final Review & Score Dashboard -->
    <section id="reviewView" class="view-section">
      <div class="score-hero-card">
        <span class="topic-pill" style="background:rgba(255,255,255,0.15); color:#fcd34d;">Assessment Report</span>
        <h2 style="margin: 0.5rem 0; font-size: 1.7rem;">Class 10 Triangles (Exercise 6.3 & Examples) Mastery Report</h2>
        <div class="score-circle">
          <div id="finalScoreVal" style="font-size:2rem; font-weight:800;">0</div>
          <div style="font-size:0.8rem; color:#93c5fd;">out of 18</div>
        </div>
        <p id="performanceFeedbackDesc" style="color: #cbd5e1; font-size:0.95rem; max-width:520px; margin:0 auto;"></p>
        <div class="stats-row">
          <div class="stat-pill"><div style="font-size:0.75rem; color:#cbd5e1;">Accuracy</div><div id="accuracyStat" style="font-size:1.2rem; font-weight:700;">0%</div></div>
          <div class="stat-pill"><div style="font-size:0.75rem; color:#cbd5e1;">Solved</div><div id="correctCountStat" style="font-size:1.2rem; font-weight:700; color:#4ade80;">0</div></div>
          <div class="stat-pill"><div style="font-size:0.75rem; color:#cbd5e1;">Skipped</div><div id="skippedCountStat" style="font-size:1.2rem; font-weight:700; color:#fbbf24;">0</div></div>
        </div>
        <div style="margin-top: 1.5rem; display:flex; justify-content:center; gap:10px;">
          <button class="btn" style="background: rgba(255,255,255,0.2); color:#fff;" id="retakeQuizBtn">↺ Retake Practice Sheet</button>
          <button class="btn" style="background:#fff; color:var(--primary-dark);" onclick="window.print()">🖨️ Print Solutions</button>
        </div>
      </div>
      <h3 style="color: var(--primary-dark); margin-bottom:1rem;">Complete Step-by-Step Mathematical Solutions (18 Problems)</h3>
      <div id="reviewListContainer"></div>
    </section>

  </main>

  <!-- Submit Modal -->
  <div class="modal-overlay" id="confirmModal">
    <div class="modal-box">
      <h3 style="color:var(--primary-dark); margin-bottom:0.5rem;">Submit Worksheet?</h3>
      <p style="color:var(--text-muted); font-size:0.92rem; margin-bottom:1.25rem;">Are you ready to submit your answers and see the step-by-step solution breakdown?</p>
      <div style="display:flex; justify-content:center; gap:10px;">
        <button class="btn btn-secondary" id="cancelModalBtn">Continue Solving</button>
        <button class="btn btn-primary" id="confirmSubmitModalBtn" style="width:auto;">Submit Now</button>
      </div>
    </div>
  </div>

  <script>
    /* ==========================================================================
       SVG GEOMETRIC DIAGRAMS FOR EXERCISE 6.3 & EXAMPLES
       ========================================================================== */
    const DIAGRAM_PRESETS = {
      // Ex 6.3 Q2 (Intersecting lines with angles)
      ex6_3_q2: `
        <svg class="diagram-svg" viewBox="0 0 340 180" xmlns="http://www.w3.org/2000/svg">
          <line x1="40" y1="40" x2="300" y2="40" stroke="#0f172a" stroke-width="2"/>
          <line x1="40" y1="140" x2="300" y2="140" stroke="#0f172a" stroke-width="2"/>
          <text x="35" y="32" font-size="14" font-weight="700">D</text>
          <text x="295" y="32" font-size="14" font-weight="700">C</text>
          <text x="35" y="160" font-size="14" font-weight="700">A</text>
          <text x="295" y="160" font-size="14" font-weight="700">B</text>
          
          <line x1="50" y1="40" x2="290" y2="140" stroke="#2563eb" stroke-width="2"/>
          <line x1="280" y1="40" x2="60" y2="140" stroke="#2563eb" stroke-width="2"/>
          <circle cx="170" cy="90" r="3" fill="#d97706"/>
          <text x="175" y="85" font-size="13" font-weight="700" fill="#d97706">O</text>
          
          <text x="80" y="58" font-size="12" font-weight="700" fill="#059669">70&deg;</text>
          <text x="210" y="88" font-size="12" font-weight="700" fill="#dc2626">125&deg;</text>
        </svg>
      `,
      // Ex 6.3 Q4 (Triangle QR/QS = QT/PR)
      ex6_3_q4: `
        <svg class="diagram-svg" viewBox="0 0 320 200" xmlns="http://www.w3.org/2000/svg">
          <polygon points="160,20 40,175 280,175" fill="#f8fafc" stroke="#0f172a" stroke-width="2.5"/>
          <text x="160" y="14" font-size="14" font-weight="700">T</text>
          <text x="22" y="185" font-size="14" font-weight="700">Q</text>
          <text x="286" y="185" font-size="14" font-weight="700">R</text>
          
          <line x1="100" y1="98" x2="180" y2="175" stroke="#2563eb" stroke-width="2"/>
          <line x1="100" y1="98" x2="280" y2="175" stroke="#94a3b8" stroke-width="1.5" stroke-dasharray="3"/>
          <line x1="40" y1="175" x2="160" y2="20" stroke="#0f172a" stroke-width="1.5"/>
          <text x="84" y="96" font-size="13" font-weight="700" fill="#2563eb">P</text>
          <text x="176" y="194" font-size="13" font-weight="700" fill="#2563eb">S</text>
          
          <text x="60" y="165" font-size="12" font-weight="700" fill="#dc2626">&angle;1</text>
          <text x="245" y="165" font-size="12" font-weight="700" fill="#dc2626">&angle;2</text>
        </svg>
      `,
      // Ex 6.3 Q7 (Altitudes AD and CE in triangle ABC)
      ex6_3_q7: `
        <svg class="diagram-svg" viewBox="0 0 320 200" xmlns="http://www.w3.org/2000/svg">
          <polygon points="160,20 40,175 280,175" fill="#f8fafc" stroke="#0f172a" stroke-width="2.5"/>
          <text x="160" y="14" font-size="14" font-weight="700">A</text>
          <text x="22" y="185" font-size="14" font-weight="700">B</text>
          <text x="286" y="185" font-size="14" font-weight="700">C</text>
          
          <!-- Altitude AD -->
          <line x1="160" y1="20" x2="160" y2="175" stroke="#dc2626" stroke-width="2"/>
          <rect x="160" y="165" width="10" height="10" fill="none" stroke="#dc2626" stroke-width="1.5"/>
          <text x="164" y="195" font-size="13" font-weight="700" fill="#dc2626">D</text>
          
          <!-- Altitude CE -->
          <line x1="280" y1="175" x2="95" y2="105" stroke="#2563eb" stroke-width="2"/>
          <text x="75" y="105" font-size="13" font-weight="700" fill="#2563eb">E</text>
          
          <circle cx="160" cy="138" r="3.5" fill="#d97706"/>
          <text x="168" y="136" font-size="13" font-weight="700" fill="#d97706">P</text>
        </svg>
      `,
      // Ex 6.3 Q9 (Right Triangles ABC and AMP)
      ex6_3_q9: `
        <svg class="diagram-svg" viewBox="0 0 340 190" xmlns="http://www.w3.org/2000/svg">
          <polygon points="40,160 220,160 220,40" fill="#eff6ff" stroke="#0f172a" stroke-width="2"/>
          <line x1="40" y1="160" x2="300" y2="40" stroke="#0f172a" stroke-width="2"/>
          <line x1="220" y1="160" x2="300" y2="40" stroke="#0f172a" stroke-width="2"/>
          <line x1="300" y1="40" x2="160" y2="105" stroke="#dc2626" stroke-width="2"/>
          
          <text x="25" y="168" font-size="14" font-weight="700">A</text>
          <text x="228" y="172" font-size="14" font-weight="700">B</text>
          <text x="216" y="32" font-size="14" font-weight="700">C</text>
          <text x="306" y="36" font-size="14" font-weight="700">P</text>
          <text x="146" y="100" font-size="14" font-weight="700" fill="#dc2626">M</text>
          
          <!-- Right angle markers -->
          <rect x="210" y="150" width="10" height="10" fill="none" stroke="#0f172a"/>
        </svg>
      `,
      // Ex 6.3 Q15 / Example 7 (Pole/Shadow Projection)
      shadow_diagram: `
        <svg class="diagram-svg" viewBox="0 0 340 180" xmlns="http://www.w3.org/2000/svg">
          <!-- Ground -->
          <line x1="20" y1="150" x2="320" y2="150" stroke="#475569" stroke-width="2.5"/>
          
          <!-- Vertical Pole (6m, 4m shadow) -->
          <line x1="60" y1="150" x2="60" y2="60" stroke="#059669" stroke-width="4"/>
          <line x1="60" y1="60" x2="120" y2="150" stroke="#059669" stroke-width="2" stroke-dasharray="4"/>
          <text x="45" y="105" font-size="12" font-weight="700" fill="#059669">6 m</text>
          <text x="80" y="168" font-size="12" font-weight="700" fill="#059669">4 m</text>
          
          <!-- Tower (Height h, 28m shadow) -->
          <line x1="180" y1="150" x2="180" y2="20" stroke="#2563eb" stroke-width="5"/>
          <line x1="180" y1="20" x2="310" y2="150" stroke="#2563eb" stroke-width="2" stroke-dasharray="4"/>
          <text x="160" y="80" font-size="13" font-weight="700" fill="#2563eb">h = ?</text>
          <text x="235" y="168" font-size="12" font-weight="700" fill="#2563eb">28 m</text>
        </svg>
      `,
      // Example 4 (Bow-Tie PQ || RS)
      bowtie_pq_rs: `
        <svg class="diagram-svg" viewBox="0 0 320 180" xmlns="http://www.w3.org/2000/svg">
          <line x1="50" y1="30" x2="270" y2="30" stroke="#2563eb" stroke-width="2.5"/>
          <line x1="50" y1="150" x2="270" y2="150" stroke="#2563eb" stroke-width="2.5"/>
          <text x="35" y="34" font-size="14" font-weight="700" fill="#2563eb">P</text>
          <text x="278" y="34" font-size="14" font-weight="700" fill="#2563eb">Q</text>
          <text x="35" y="156" font-size="14" font-weight="700" fill="#2563eb">S</text>
          <text x="278" y="156" font-size="14" font-weight="700" fill="#2563eb">R</text>
          
          <line x1="50" y1="30" x2="270" y2="150" stroke="#0f172a" stroke-width="2"/>
          <line x1="270" y1="30" x2="50" y2="150" stroke="#0f172a" stroke-width="2"/>
          <circle cx="160" cy="90" r="3.5" fill="#d97706"/>
          <text x="168" y="90" font-size="13" font-weight="700" fill="#d97706">O</text>
        </svg>
      `,
      // Example 5 (Triangle ABC and PQR)
      example5_triangles: `
        <svg class="diagram-svg" viewBox="0 0 340 180" xmlns="http://www.w3.org/2000/svg">
          <!-- Triangle ABC -->
          <polygon points="50,140 110,40 150,140" fill="#eff6ff" stroke="#2563eb" stroke-width="2"/>
          <text x="35" y="148" font-size="13" font-weight="700">A (80&deg;)</text>
          <text x="105" y="30" font-size="13" font-weight="700">B (60&deg;)</text>
          <text x="156" y="148" font-size="13" font-weight="700">C</text>
          <text x="65" y="80" font-size="11" fill="#1e40af">3.8</text>
          <text x="135" y="80" font-size="11" fill="#1e40af">6</text>
          <text x="95" y="156" font-size="11" fill="#1e40af">3&radic;3</text>
          
          <!-- Triangle PQR -->
          <polygon points="210,140 290,40 330,140" fill="#fef3c7" stroke="#d97706" stroke-width="2"/>
          <text x="195" y="148" font-size="13" font-weight="700">R</text>
          <text x="285" y="30" font-size="13" font-weight="700">Q</text>
          <text x="336" y="148" font-size="13" font-weight="700">P = ?</text>
          <text x="235" y="80" font-size="11" fill="#b45309">7.6</text>
          <text x="315" y="80" font-size="11" fill="#b45309">12</text>
          <text x="255" y="156" font-size="11" fill="#b45309">6&radic;3</text>
        </svg>
      `
    };

    /* ==========================================================================
       COMPLETE 18-PROBLEM DATASET: EX 6.3 & EXAMPLES 4, 5, 6, 7, 8
       ========================================================================== */
    const PROBLEMS_DATA = [
      // 1. Example 4 (NCERT)
      {
        id: 1,
        title: "Proving Similarity in Bow-Tie Figure (Example 4)",
        context: "In the given figure, \\( PQ \\parallel RS \\). Prove that \\( \\triangle POQ \\sim \\triangle SOR \\).",
        diagramSVG: DIAGRAM_PRESETS.bowtie_pq_rs,
        steps: [
          {
            title: "Step 1: Identify Alternate Interior Angles",
            prompt: "Since \\( PQ \\parallel RS \\), alternate interior angle \\( \\angle P = \\angle \\) <input class='step-input' style='width:60px;' data-ans='S'> and \\( \\angle Q = \\angle \\) <input class='step-input' style='width:60px;' data-ans='R'>",
            explanation: "\\( \\angle P = \\angle S \\) and \\( \\angle Q = \\angle R \\) because they are alternate interior angles."
          },
          {
            title: "Step 2: State the Similarity Criterion",
            prompt: "Also, \\( \\angle POQ = \\angle SOR \\) (vertically opposite angles). Therefore, \\( \\triangle POQ \\sim \\triangle SOR \\) by <input class='step-input' style='width:80px;' data-ans='AAA' data-alt='AA'> similarity criterion.",
            explanation: "By AAA (or AA) similarity criterion, \\( \\triangle POQ \\sim \\triangle SOR \\)."
          }
        ]
      },
      // 2. Example 5 (NCERT)
      {
        id: 2,
        title: "Finding Unknown Angle via SSS Similarity (Example 5)",
        context: "Observe the two triangles in the figure below. Find \\( \\angle P \\).",
        diagramSVG: DIAGRAM_PRESETS.example5_triangles,
        steps: [
          {
            title: "Step 1: Compare the Ratio of Corresponding Sides",
            prompt: "\\( \\frac{AB}{RQ} = \\frac{3.8}{7.6} = \\frac{1}{2} \\), \\( \\frac{BC}{QP} = \\frac{6}{12} = \\frac{1}{2} \\), and \\( \\frac{CA}{PR} = \\frac{3\\sqrt{3}}{6\\sqrt{3}} = \\) <input class='step-input' style='width:60px;' data-ans='1/2' data-alt='0.5'>",
            explanation: "All three corresponding side ratios equal \\( \\frac{1}{2} \\), so \\( \\triangle ABC \\sim \\triangle RQP \\) by SSS similarity."
          },
          {
            title: "Step 2: Calculate Angle C and Angle P",
            prompt: "In \\( \\triangle ABC \\), \\( \\angle C = 180^\\circ - (80^\\circ + 60^\\circ) = \\) <input class='step-input' style='width:60px;' data-ans='40' data-alt='40°'>\\( ^\\circ \\).<br>Since corresponding angles are equal, \\( \\angle P = \\angle C = \\) <input class='step-input' style='width:60px;' data-ans='40' data-alt='40°'>\\( ^\\circ \\).",
            explanation: "\\( \\angle C = 40^\\circ \\implies \\angle P = 40^\\circ \\)."
          }
        ]
      },
      // 3. Example 6 (NCERT)
      {
        id: 3,
        title: "Product of Segments to Angle Equality (Example 6)",
        context: "In a figure where diagonals intersect at \\( O \\), given \\( OA \\cdot OB = OC \\cdot OD \\). Show that \\( \\angle A = \\angle C \\) and \\( \\angle B = \\angle D \\).",
        steps: [
          {
            title: "Step 1: Form Side Ratios and Vertical Angles",
            prompt: "Rewrite given as \\( \\frac{OA}{OC} = \\frac{OD}{\\text{blank}} \\) where blank is <input class='step-input' style='width:60px;' data-ans='OB'> ...(1).<br>Also, vertically opposite angles \\( \\angle AOD = \\angle \\) <input class='step-input' style='width:70px;' data-ans='COB' data-alt='BOC'>.",
            explanation: "\\( \\frac{OA}{OC} = \\frac{OD}{OB} \\) and \\( \\angle AOD = \\angle COB \\)."
          },
          {
            title: "Step 2: Conclude Similarity and Corresponding Angles",
            prompt: "\\( \\triangle AOD \\sim \\triangle COB \\) by <input class='step-input' style='width:70px;' data-ans='SAS'> similarity criterion, which proves \\( \\angle A = \\angle C \\) and \\( \\angle D = \\angle B \\).",
            explanation: "By SAS similarity criterion, \\( \\triangle AOD \\sim \\triangle COB \\implies \\angle A = \\angle C \\) and \\( \\angle B = \\angle D \\)."
          }
        ]
      },
      // 4. Example 7 (NCERT - Girl Walking from Lamp-post)
      {
        id: 4,
        title: "Walking Away from Lamp-Post (Example 7)",
        context: "A girl of height 90 cm is walking away from the base of a lamp-post at 1.2 m/s. If the lamp is 3.6 m above the ground, find the length of her shadow after 4 seconds.",
        diagramSVG: DIAGRAM_PRESETS.shadow_diagram,
        steps: [
          {
            title: "Step 1: Distance Walked in 4 Seconds",
            prompt: "Distance \\( BD = \\text{Speed} \\times \\text{Time} = 1.2 \\times 4 = \\) <input class='step-input' style='width:70px;' data-ans='4.8' data-alt='4.8 m'> m",
            explanation: "Distance walked \\( BD = 4.8\\text{ m} \\)."
          },
          {
            title: "Step 2: Set up Similar Triangle Proportions (AB / CD = BE / DE)",
            prompt: "Let shadow length \\( DE = x \\) m. Height of girl \\( = 0.9\\text{ m} \\).<br>\\( \\frac{3.6}{0.9} = \\frac{4.8 + x}{x} \\implies 4 = \\frac{4.8 + x}{x} \\implies 4x = 4.8 + x \\implies 3x = 4.8 \\implies x = \\) <input class='step-input' style='width:70px;' data-ans='1.6' data-alt='1.6 m'> m",
            explanation: "\\( 3x = 4.8 \\implies x = 1.6\\text{ m} \\)."
          }
        ]
      },
      // 5. Ex 6.3 Q1
      {
        id: 5,
        title: "Identifying Similarity Criteria (Exercise 6.3 Q1)",
        context: "Determine the similarity criterion for given pairs of triangles.",
        steps: [
          {
            title: "Step 1: Triangle Pair with Angles (60°, 80°, 40°)",
            prompt: "If \\( \\triangle ABC \\) and \\( \\triangle PQR \\) have corresponding angles \\( 60^\\circ, 80^\\circ, 40^\\circ \\), they are similar by <input class='step-input' style='width:80px;' data-ans='AAA' data-alt='AA'> criterion.",
            explanation: "Triangles with all equal angles are similar by AAA criterion."
          },
          {
            title: "Step 2: Triangle Pair with Sides (2, 3, 2.5) and (6, 4, 5)",
            prompt: "Since \\( \\frac{2}{4} = \\frac{3}{6} = \\frac{2.5}{5} = \\frac{1}{2} \\), the triangles are similar by <input class='step-input' style='width:80px;' data-ans='SSS'> criterion.",
            explanation: "Since all 3 pairs of corresponding sides are in the same ratio \\( 1/2 \\), they are similar by SSS."
          }
        ]
      },
      // 6. Ex 6.3 Q2
      {
        id: 6,
        title: "Angle Calculations in Similar Triangles (Exercise 6.3 Q2)",
        context: "In the figure, \\( \\triangle ODC \\sim \\triangle OBA \\), \\( \\angle BOC = 125^\\circ \\), and \\( \\angle CDO = 70^\\circ \\).",
        diagramSVG: DIAGRAM_PRESETS.ex6_3_q2,
        steps: [
          {
            title: "Step 1: Find Angle DOC & Angle DCO",
            prompt: "Linear pair: \\( \\angle DOC = 180^\\circ - 125^\\circ = \\) <input class='step-input' style='width:60px;' data-ans='55' data-alt='55°'>\\( ^\\circ \\).<br>Angle sum in \\( \\triangle DOC \\): \\( \\angle DCO = 180^\\circ - (70^\\circ + 55^\\circ) = \\) <input class='step-input' style='width:60px;' data-ans='55' data-alt='55°'>\\( ^\\circ \\).",
            explanation: "\\( \\angle DOC = 55^\\circ \\) and \\( \\angle DCO = 55^\\circ \\)."
          },
          {
            title: "Step 2: Find Angle OAB",
            prompt: "Since \\( \\triangle ODC \\sim \\triangle OBA \\), \\( \\angle OAB = \\angle DCO = \\) <input class='step-input' style='width:60px;' data-ans='55' data-alt='55°'>\\( ^\\circ \\).",
            explanation: "Corresponding angles of similar triangles are equal: \\( \\angle OAB = 55^\\circ \\)."
          }
        ]
      },
      // 7. Ex 6.3 Q3
      {
        id: 7,
        title: "Trapezium Diagonals via Similarity (Exercise 6.3 Q3)",
        context: "Diagonals \\( AC \\) and \\( BD \\) of trapezium \\( ABCD \\) with \\( AB \\parallel DC \\) intersect at \\( O \\). Using similarity, show \\( \\frac{OA}{OC} = \\frac{OB}{OD} \\).",
        steps: [
          {
            title: "Step 1: Prove Triangle OAB ~ Triangle OCD",
            prompt: "In \\( \\triangle OAB \\) and \\( \\triangle OCD \\), alternate angles \\( \\angle OAB = \\angle OCD \\) and \\( \\angle OBA = \\angle ODC \\). Therefore, \\( \\triangle OAB \\sim \\triangle OCD \\) by <input class='step-input' style='width:70px;' data-ans='AA' data-alt='AAA'> similarity.",
            explanation: "By AA similarity, \\( \\triangle OAB \\sim \\triangle OCD \\)."
          },
          {
            title: "Step 2: Conclude Side Ratio",
            prompt: "Since corresponding sides are proportional, \\( \\frac{OA}{OC} = \\) <input class='step-input' style='width:90px;' data-ans='OB/OD'>",
            explanation: "\\( \\frac{OA}{OC} = \\frac{OB}{OD} \\)."
          }
        ]
      },
      // 8. Ex 6.3 Q4
      {
        id: 8,
        title: "Proving Triangle PQS ~ Triangle TQR (Exercise 6.3 Q4)",
        context: "In the figure, \\( \\frac{QR}{QS} = \\frac{QT}{PR} \\) and \\( \\angle 1 = \\angle 2 \\). Show that \\( \\triangle PQS \\sim \\triangle TQR \\).",
        diagramSVG: DIAGRAM_PRESETS.ex6_3_q4,
        steps: [
          {
            title: "Step 1: Use Angle 1 = Angle 2 in Triangle PQR",
            prompt: "In \\( \\triangle PQR \\), since \\( \\angle 1 = \\angle 2 \\), side \\( PR = \\) <input class='step-input' style='width:60px;' data-ans='PQ' data-alt='QP'>.",
            explanation: "Sides opposite to equal angles are equal: \\( PR = PQ \\)."
          },
          {
            title: "Step 2: Substitute and Apply SAS",
            prompt: "Substitute \\( PR = PQ \\) into given ratio: \\( \\frac{QR}{QS} = \\frac{QT}{PQ} \\implies \\frac{PQ}{QT} = \\frac{QS}{QR} \\).<br>With common angle \\( \\angle Q = \\angle Q \\), \\( \\triangle PQS \\sim \\triangle TQR \\) by <input class='step-input' style='width:70px;' data-ans='SAS'> criterion.",
            explanation: "By SAS similarity criterion, \\( \\triangle PQS \\sim \\triangle TQR \\)."
          }
        ]
      },
      // 9. Ex 6.3 Q5
      {
        id: 9,
        title: "Points on Triangle Sides (Exercise 6.3 Q5)",
        context: "\\( S \\) and \\( T \\) are points on sides \\( PR \\) and \\( QR \\) of \\( \\triangle PQR \\) such that \\( \\angle P = \\angle RTS \\). Show that \\( \\triangle RPQ \\sim \\triangle RTS \\).",
        steps: [
          {
            title: "Step 1: Compare Angles in Triangle RPQ and Triangle RTS",
            prompt: "Given \\( \\angle P = \\angle RTS \\) and the common angle is \\( \\angle \\) <input class='step-input' style='width:50px;' data-ans='R'>.",
            explanation: "\\( \\angle R = \\angle R \\) (common) and \\( \\angle P = \\angle RTS \\) (given)."
          },
          {
            title: "Step 2: State Criterion",
            prompt: "Therefore, \\( \\triangle RPQ \\sim \\triangle RTS \\) by <input class='step-input' style='width:70px;' data-ans='AA' data-alt='AAA'> similarity criterion.",
            explanation: "By AA criterion, \\( \\triangle RPQ \\sim \\triangle RTS \\)."
          }
        ]
      },
      // 10. Ex 6.3 Q6
      {
        id: 10,
        title: "Congruence to Similarity Deduction (Exercise 6.3 Q6)",
        context: "If \\( \\triangle ABE \\cong \\triangle ACD \\), show that \\( \\triangle ADE \\sim \\triangle ABC \\).",
        steps: [
          {
            title: "Step 1: Use CPCT to Form Proportions",
            prompt: "By CPCT, \\( AB = AC \\) and \\( AD = AE \\). Dividing gives \\( \\frac{AD}{AB} = \\frac{\\text{blank}}{AC} \\) where blank is <input class='step-input' style='width:60px;' data-ans='AE'>.",
            explanation: "\\( \\frac{AD}{AB} = \\frac{AE}{AC} \\)."
          },
          {
            title: "Step 2: Apply SAS with Common Angle A",
            prompt: "In \\( \\triangle ADE \\) and \\( \\triangle ABC \\), \\( \\frac{AD}{AB} = \\frac{AE}{AC} \\) and \\( \\angle A = \\angle A \\). Thus, \\( \\triangle ADE \\sim \\triangle ABC \\) by <input class='step-input' style='width:70px;' data-ans='SAS'> similarity.",
            explanation: "By SAS similarity criterion, \\( \\triangle ADE \\sim \\triangle ABC \\)."
          }
        ]
      },
      // 11. Ex 6.3 Q7
      {
        id: 11,
        title: "Altitudes in Triangle ABC (Exercise 6.3 Q7)",
        context: "Altitudes \\( AD \\) and \\( CE \\) of \\( \\triangle ABC \\) intersect at \\( P \\). Prove that \\( \\triangle AEP \\sim \\triangle CDP \\).",
        diagramSVG: DIAGRAM_PRESETS.ex6_3_q7,
        steps: [
          {
            title: "Step 1: Identify Right Angles and Vertically Opposite Angles",
            prompt: "\\( \\angle AEP = \\angle CDP = 90^\\circ \\) and \\( \\angle APE = \\angle \\) <input class='step-input' style='width:70px;' data-ans='CPD' data-alt='DPC'> (vertically opposite).",
            explanation: "\\( \\angle AEP = \\angle CDP = 90^\\circ \\) and \\( \\angle APE = \\angle CPD \\)."
          },
          {
            title: "Step 2: Conclude Similarity",
            prompt: "\\( \\triangle AEP \\sim \\triangle CDP \\) by <input class='step-input' style='width:70px;' data-ans='AA' data-alt='AAA'> similarity criterion.",
            explanation: "By AA criterion, \\( \\triangle AEP \\sim \\triangle CDP \\)."
          }
        ]
      },
      // 12. Ex 6.3 Q8
      {
        id: 12,
        title: "Parallelogram Extension Similarity (Exercise 6.3 Q8)",
        context: "\\( E \\) is a point on side \\( AD \\) produced of parallelogram \\( ABCD \\) and \\( BE \\) intersects \\( CD \\) at \\( F \\). Show that \\( \\triangle ABE \\sim \\triangle CFB \\).",
        steps: [
          {
            title: "Step 1: Opposite Angles of Parallelogram & Alternate Angles",
            prompt: "\\( \\angle A = \\angle C \\) (opposite angles of parallelogram).<br>Since \\( AE \\parallel BC \\), alternate interior angle \\( \\angle AEB = \\angle \\) <input class='step-input' style='width:70px;' data-ans='CBF' data-alt='FBC'>.",
            explanation: "\\( \\angle A = \\angle C \\) and \\( \\angle AEB = \\angle CBF \\)."
          },
          {
            title: "Step 2: Conclude Similarity",
            prompt: "Therefore, \\( \\triangle ABE \\sim \\triangle CFB \\) by <input class='step-input' style='width:70px;' data-ans='AA' data-alt='AAA'> similarity.",
            explanation: "By AA similarity criterion, \\( \\triangle ABE \\sim \\triangle CFB \\)."
          }
        ]
      },
      // 13. Ex 6.3 Q9
      {
        id: 13,
        title: "Right Triangles ABC and AMP (Exercise 6.3 Q9)",
        context: "\\( \\triangle ABC \\) and \\( \\triangle AMP \\) are two right triangles, right angled at \\( B \\) and \\( M \\) respectively.",
        diagramSVG: DIAGRAM_PRESETS.ex6_3_q9,
        steps: [
          {
            title: "Step 1: Prove Triangle ABC ~ Triangle AMP",
            prompt: "\\( \\angle ABC = \\angle AMP = 90^\\circ \\) and \\( \\angle A = \\angle A \\) (common). Therefore, \\( \\triangle ABC \\sim \\triangle AMP \\) by <input class='step-input' style='width:70px;' data-ans='AA' data-alt='AAA'> criterion.",
            explanation: "By AA similarity, \\( \\triangle ABC \\sim \\triangle AMP \\)."
          },
          {
            title: "Step 2: Side Proportions Ratio",
            prompt: "Since corresponding sides are proportional: \\( \\frac{CA}{PA} = \\) <input class='step-input' style='width:90px;' data-ans='BC/MP'>",
            explanation: "\\( \\frac{CA}{PA} = \\frac{BC}{MP} \\)."
          }
        ]
      },
      // 14. Ex 6.3 Q11
      {
        id: 14,
        title: "Isosceles Triangle with Perpendiculars (Exercise 6.3 Q11)",
        context: "In isosceles \\( \\triangle ABC \\) with \\( AB = AC \\), \\( AD \\perp BC \\) and \\( EF \\perp AC \\). Prove that \\( \\triangle ABD \\sim \\triangle ECF \\).",
        steps: [
          {
            title: "Step 1: Equal Base Angles in Isosceles Triangle",
            prompt: "Since \\( AB = AC \\), base angle \\( \\angle B = \\angle \\) <input class='step-input' style='width:50px;' data-ans='C'>.",
            explanation: "Angles opposite to equal sides are equal: \\( \\angle B = \\angle C \\)."
          },
          {
            title: "Step 2: Apply AA Similarity with 90° Angles",
            prompt: "\\( \\angle ADB = \\angle EFC = 90^\\circ \\) and \\( \\angle B = \\angle C \\). Thus, \\( \\triangle ABD \\sim \\triangle ECF \\) by <input class='step-input' style='width:70px;' data-ans='AA' data-alt='AAA'> similarity.",
            explanation: "By AA similarity, \\( \\triangle ABD \\sim \\triangle ECF \\)."
          }
        ]
      },
      // 15. Ex 6.3 Q13
      {
        id: 15,
        title: "Quadratic Side Relation CA² = CB · CD (Exercise 6.3 Q13)",
        context: "\\( D \\) is a point on side \\( BC \\) of \\( \\triangle ABC \\) such that \\( \\angle ADC = \\angle BAC \\). Show that \\( CA^2 = CB \\cdot CD \\).",
        steps: [
          {
            title: "Step 1: Prove Triangle ABC ~ Triangle DAC",
            prompt: "In \\( \\triangle ABC \\) and \\( \\triangle DAC \\), \\( \\angle BAC = \\angle ADC \\) and common angle is \\( \\angle \\) <input class='step-input' style='width:50px;' data-ans='C'>. Thus \\( \\triangle ABC \\sim \\triangle DAC \\) by AA.",
            explanation: "\\( \\angle C = \\angle C \\) and \\( \\angle BAC = \\angle ADC \\implies \\triangle ABC \\sim \\triangle DAC \\)."
          },
          {
            title: "Step 2: Cross Multiply Corresponding Sides Ratio",
            prompt: "\\( \\frac{CA}{CD} = \\frac{CB}{CA} \\implies CA \\times CA = CB \\times CD \\implies CA^2 = \\) <input class='step-input' data-ans='CB*CD' data-alt='CB.CD'>",
            explanation: "\\( \\frac{CA}{CD} = \\frac{CB}{CA} \\implies CA^2 = CB \\cdot CD \\)."
          }
        ]
      },
      // 16. Ex 6.3 Q15 (Shadow Height Calculation)
      {
        id: 16,
        title: "Pole and Tower Shadow Height Problem (Exercise 6.3 Q15)",
        context: "A vertical pole of length 6 m casts a shadow 4 m long on the ground, and at the same time a tower casts a shadow 28 m long. Find the height of the tower.",
        diagramSVG: DIAGRAM_PRESETS.shadow_diagram,
        steps: [
          {
            title: "Step 1: Set up Similarity Proportion (Sun's Elevation is Same)",
            prompt: "\\( \\frac{\\text{Height of Tower}}{\\text{Height of Pole}} = \\frac{\\text{Shadow of Tower}}{\\text{Shadow of Pole}} \\implies \\frac{h}{6} = \\frac{28}{\\text{blank}} \\) where blank is <input class='step-input' style='width:50px;' data-ans='4'>",
            explanation: "\\( \\frac{h}{6} = \\frac{28}{4} \\)."
          },
          {
            title: "Step 2: Calculate Tower Height h",
            prompt: "\\( \\frac{h}{6} = 7 \\implies h = 7 \\times 6 = \\) <input class='step-input' style='width:70px;' data-ans='42' data-alt='42 m'> m",
            explanation: "\\( h = 42\\text{ m} \\)."
          }
        ]
      },
      // 17. Ex 6.3 Q16 (Medians Ratio)
      {
        id: 17,
        title: "Medians Ratio in Similar Triangles (Exercise 6.3 Q16)",
        context: "If \\( AD \\) and \\( PM \\) are medians of \\( \\triangle ABC \\) and \\( \\triangle PQR \\) respectively, where \\( \\triangle ABC \\sim \\triangle PQR \\), prove that \\( \\frac{AB}{PQ} = \\frac{AD}{PM} \\).",
        steps: [
          {
            title: "Step 1: Relate Half-Sides BD and QM",
            prompt: "Since \\( \\frac{AB}{PQ} = \\frac{BC}{QR} \\) and \\( D, M \\) are midpoints: \\( \\frac{BC}{QR} = \\frac{2BD}{2QM} = \\) <input class='step-input' style='width:90px;' data-ans='BD/QM'>",
            explanation: "\\( \\frac{BC}{QR} = \\frac{BD}{QM} \\)."
          },
          {
            title: "Step 2: Prove Triangle ABD ~ Triangle PQM by SAS",
            prompt: "In \\( \\triangle ABD \\) and \\( \\triangle PQM \\), \\( \\frac{AB}{PQ} = \\frac{BD}{QM} \\) and \\( \\angle B = \\angle Q \\). Therefore, \\( \\triangle ABD \\sim \\triangle PQM \\implies \\frac{AB}{PQ} = \\) <input class='step-input' style='width:90px;' data-ans='AD/PM'>",
            explanation: "By SAS similarity, \\( \\triangle ABD \\sim \\triangle PQM \\implies \\frac{AB}{PQ} = \\frac{AD}{PM} \\)."
          }
        ]
      },
      // 18. Example 8
      {
        id: 18,
        title: "Medians CM and RN of Similar Triangles (Example 8)",
        context: "\\( CM \\) and \\( RN \\) are medians of \\( \\triangle ABC \\) and \\( \\triangle PQR \\) respectively. If \\( \\triangle ABC \\sim \\triangle PQR \\), prove that \\( \\triangle AMC \\sim \\triangle PNR \\).",
        steps: [
          {
            title: "Step 1: Ratio of Halved Sides AM and PN",
            prompt: "\\( \\frac{CA}{RP} = \\frac{AB}{PQ} = \\frac{2AM}{2PN} = \\frac{AM}{\\text{blank}} \\) where blank is <input class='step-input' style='width:60px;' data-ans='PN'>",
            explanation: "\\( \\frac{CA}{RP} = \\frac{AM}{PN} \\)."
          },
          {
            title: "Step 2: SAS Similarity Criterion",
            prompt: "In \\( \\triangle AMC \\) and \\( \\triangle PNR \\), \\( \\frac{CA}{RP} = \\frac{AM}{PN} \\) and \\( \\angle A = \\angle P \\). Thus, \\( \\triangle AMC \\sim \\triangle PNR \\) by <input class='step-input' style='width:70px;' data-ans='SAS'> criterion.",
            explanation: "By SAS similarity, \\( \\triangle AMC \\sim \\triangle PNR \\)."
          }
        ]
      }
    ];

    /* ==========================================================================
       SYNTHESIZED AUDIO ENGINE (WEB AUDIO API - ZERO EXTERNAL ASSETS)
       ========================================================================== */
    let audioCtx = null;
    let soundEnabled = true;

    function getAudioContext() {
      if (!audioCtx) audioCtx = new (window.AudioContext || window.webkitAudioContext)();
      if (audioCtx.state === 'suspended') audioCtx.resume();
      return audioCtx;
    }

    function playSound(type) {
      if (!soundEnabled) return;
      try {
        const ctx = getAudioContext();
        const now = ctx.currentTime;
        const osc = ctx.createOscillator();
        const gain = ctx.createGain();

        if (type === 'correct') {
          osc.type = 'sine'; osc.frequency.setValueAtTime(880, now); gain.gain.setValueAtTime(0.2, now); gain.gain.exponentialRampToValueAtTime(0.001, now + 0.4);
        } else if (type === 'incorrect') {
          osc.type = 'sawtooth'; osc.frequency.setValueAtTime(140, now); gain.gain.setValueAtTime(0.25, now); gain.gain.exponentialRampToValueAtTime(0.001, now + 0.35);
        } else {
          osc.type = 'sine'; osc.frequency.setValueAtTime(440, now); osc.frequency.exponentialRampToValueAtTime(680, now + 0.1); gain.gain.setValueAtTime(0.12, now); gain.gain.exponentialRampToValueAtTime(0.001, now + 0.12);
        }
        osc.connect(gain); gain.connect(ctx.destination); osc.start(now); osc.stop(now + 0.4);
      } catch (e) {}
    }

    /* ==========================================================================
       STATE & LOCALSTORAGE PERSISTENCE
       ========================================================================== */
    const STORAGE_KEY = "bma_cbse10_triangles_ex6_3_master";
    let activeInputElement = null;

    let state = {
      currentEmail: null,
      notesRead: false,
      currentProblemIdx: 0,
      isCompleted: false,
      problems: {}
    };

    function saveState() {
      if (!state.currentEmail) return;
      localStorage.setItem(`${STORAGE_KEY}_${state.currentEmail.trim().toLowerCase()}`, JSON.stringify(state));
      localStorage.setItem(`${STORAGE_KEY}_last_active`, state.currentEmail);
    }

    function loadState(email) {
      const data = localStorage.getItem(`${STORAGE_KEY}_${email.trim().toLowerCase()}`);
      if (data) {
        try { state = { ...state, ...JSON.parse(data), currentEmail: email }; } catch(e) {}
      } else {
        state = { currentEmail: email, notesRead: false, currentProblemIdx: 0, isCompleted: false, problems: {} };
      }
    }

    function getProblemState(idx) {
      if (!state.problems[idx]) {
        state.problems[idx] = { completedSteps: [], inputs: {}, isSolved: false, isSkipped: false };
      }
      return state.problems[idx];
    }

    function cleanString(s) {
      return (s || "").toString().trim().toLowerCase().replace(/\s+/g, '').replace(/−/g, '-').replace(/°/g, '');
    }

    function testInputMatching(userStr, targetStr, altStr) {
      const u = cleanString(userStr);
      const t = cleanString(targetStr);
      const a = cleanString(altStr);
      if (u === t || (altStr && u === a)) return true;
      if (u.includes('/') || t.includes('/')) {
        const d = (f) => f.split('/').length === 2 ? parseFloat(f.split('/')[0]) / parseFloat(f.split('/')[1]) : parseFloat(f);
        return Math.abs(d(u) - d(t)) < 0.01;
      }
      return false;
    }

    function triggerMathTypeset() {
      if (window.MathJax && window.MathJax.typesetPromise) {
        window.MathJax.typesetPromise().catch((err) => console.warn('MathJax error:', err));
      }
    }

    /* ==========================================================================
       VIRTUAL KEYBOARD & BUILT-IN CALCULATOR HELPERS
       ========================================================================== */
    window.trackActiveField = function(element) { activeInputElement = element; };
    window.insertSymbol = function(sym) {
      if (!activeInputElement) return;
      const start = activeInputElement.selectionStart || 0;
      const end = activeInputElement.selectionEnd || 0;
      const val = activeInputElement.value;
      activeInputElement.value = val.substring(0, start) + sym + val.substring(end);
      activeInputElement.focus();
      activeInputElement.dispatchEvent(new Event('input', { bubbles: true }));
    };
    window.clearActiveField = function() {
      if (!activeInputElement) return;
      activeInputElement.value = '';
      activeInputElement.dispatchEvent(new Event('input', { bubbles: true }));
      activeInputElement.focus();
    };

    window.switchToolTab = function(tab) {
      document.getElementById('tabPadBtn').classList.toggle('active', tab === 'pad');
      document.getElementById('tabCalcBtn').classList.toggle('active', tab === 'calc');
      document.getElementById('mathPadView').style.display = tab === 'pad' ? 'block' : 'none';
      document.getElementById('calcView').style.display = tab === 'calc' ? 'block' : 'none';
    };

    let calcExpression = "";
    window.calcAppend = function(val) {
      calcExpression += val;
      document.getElementById('calcScreen').textContent = calcExpression || "0";
    };
    window.calcClear = function() {
      calcExpression = "";
      document.getElementById('calcScreen').textContent = "0";
    };
    window.calcSqrt = function() {
      try {
        const res = Math.sqrt(eval(calcExpression || "0"));
        calcExpression = String(res);
        document.getElementById('calcScreen').textContent = calcExpression;
      } catch(e) { document.getElementById('calcScreen').textContent = "Error"; }
    };
    window.calcEval = function() {
      try {
        const res = eval(calcExpression || "0");
        calcExpression = String(res);
        document.getElementById('calcScreen').textContent = calcExpression;
      } catch(e) { document.getElementById('calcScreen').textContent = "Error"; }
    };
    window.calcInsertToField = function() {
      if (!activeInputElement || !calcExpression) return;
      insertSymbol(calcExpression);
    };

    /* ==========================================================================
       ROUTER & VIEW SWITCHING CONTROLS
       ========================================================================== */
    const loginForm = document.getElementById('loginForm');
    const studentEmailInput = document.getElementById('studentEmail');

    loginForm.addEventListener('submit', (e) => {
      e.preventDefault();
      const email = studentEmailInput.value.trim();
      if (!email) return;
      loadState(email);
      if (state.isCompleted) {
        renderReviewScreen();
        showView('review');
      } else if (!state.notesRead) {
        showView('notes');
        triggerMathTypeset();
      } else {
        renderProblem(state.currentProblemIdx);
        showView('sheet');
      }
    });

    document.getElementById('confirmNotesReadBtn').addEventListener('click', () => {
      state.notesRead = true;
      saveState();
      renderProblem(state.currentProblemIdx);
      showView('sheet');
    });

    document.getElementById('revisitNotesBtn').addEventListener('click', () => {
      showView('notes');
      triggerMathTypeset();
    });

    document.getElementById('switchUserBtn').addEventListener('click', () => {
      saveState();
      state.currentEmail = null;
      showView('login');
    });

    document.getElementById('soundToggleBtn').addEventListener('click', () => {
      soundEnabled = !soundEnabled;
      document.getElementById('soundIcon').textContent = soundEnabled ? '🔊' : '🔇';
    });

    function showView(v) {
      document.querySelectorAll('.view-section').forEach(el => el.classList.remove('active'));
      document.getElementById(`${v}View`).classList.add('active');
      document.getElementById('headerActions').style.display = state.currentEmail ? 'flex' : 'none';
      if (state.currentEmail) document.getElementById('userEmailSpan').textContent = state.currentEmail;
    }

    /* ==========================================================================
       PROGRESSIVE STEP-BY-STEP RENDERER (Hides Next Step Until Previous Is Solved)
       ========================================================================== */
    function renderProblem(idx) {
      if (idx < 0 || idx >= PROBLEMS_DATA.length) return;
      state.currentProblemIdx = idx;
      const prob = PROBLEMS_DATA[idx];
      const pState = getProblemState(idx);

      document.getElementById('pNumberDisplay').textContent = `Problem ${idx + 1} of ${PROBLEMS_DATA.length}: ${prob.title}`;
      document.getElementById('pContextDisplay').innerHTML = prob.context;

      // Handle geometric diagram SVG
      const diagramBox = document.getElementById('diagramDisplayContainer');
      if (prob.diagramSVG) {
        diagramBox.style.display = 'flex';
        diagramBox.innerHTML = prob.diagramSVG;
      } else {
        diagramBox.style.display = 'none';
        diagramBox.innerHTML = '';
      }

      const badge = document.getElementById('pStatusBadge');
      if (pState.isSolved) { badge.className = 'status-badge badge-complete'; badge.textContent = 'Completed'; }
      else if (pState.isSkipped) { badge.className = 'status-badge badge-skipped'; badge.textContent = 'Skipped'; }
      else if (pState.completedSteps.length > 0) { badge.className = 'status-badge badge-progress'; badge.textContent = 'In Progress'; }
      else { badge.className = 'status-badge badge-unvisited'; badge.textContent = 'Unvisited'; }

      const container = document.getElementById('stepsListContainer');
      container.innerHTML = '';

      // Reveal only completed steps plus the current active step
      const completedCount = pState.completedSteps.length;
      const maxStepToRender = pState.isSolved ? prob.steps.length - 1 : Math.min(completedCount, prob.steps.length - 1);

      for (let sIdx = 0; sIdx <= maxStepToRender; sIdx++) {
        const step = prob.steps[sIdx];
        const isDone = pState.completedSteps.includes(sIdx);
        const isActive = !isDone;

        const card = document.createElement('div');
        card.id = `step-card-${idx}-${sIdx}`;
        card.className = `step-card ${isDone ? 'completed' : 'active'}`;

        card.innerHTML = `
          <div class="step-header-bar">
            <div class="step-title-text">${step.title}</div>
            <span class="step-status-indicator">${isDone ? '✓ Completed' : 'Active Step'}</span>
          </div>
          <div class="step-prompt">${step.prompt}</div>
          <div class="step-controls">
            <div>
              ${sIdx > 0 ? `<button class="btn btn-step-back" onclick="focusStepCard(${idx}, ${sIdx-1})">← Back to Step ${sIdx}</button>` : ''}
            </div>
            <div style="display:flex; align-items:center; gap:8px;">
              <span class="step-feedback-msg" id="step-msg-${idx}-${sIdx}"></span>
              ${!isDone ? `
                <button class="btn btn-step-check" id="btn-verify-${idx}-${sIdx}" onclick="verifyStepAnswers(${idx}, ${sIdx})">
                  ${sIdx === prob.steps.length - 1 ? 'Verify & Finish Problem ✓' : 'Verify & Reveal Next Step →'}
                </button>
              ` : '<span style="color:var(--correct-green); font-weight:700;">✓ Step Verified</span>'}
            </div>
          </div>
        `;
        container.appendChild(card);

        card.querySelectorAll('.step-input').forEach((inp, iIdx) => {
          const inputKey = `p${idx}_s${sIdx}_i${iIdx}`;
          inp.setAttribute('onfocus', 'trackActiveField(this)');
          if (pState.inputs[inputKey] !== undefined) inp.value = pState.inputs[inputKey];
          if (isDone) {
            inp.disabled = true;
            inp.classList.add('input-correct');
          } else {
            inp.disabled = false;
            inp.addEventListener('input', (e) => {
              pState.inputs[inputKey] = e.target.value;
              saveState();
            });
            inp.addEventListener('keypress', (e) => {
              if (e.key === 'Enter') verifyStepAnswers(idx, sIdx);
            });
          }
        });
      }

      document.getElementById('prevProblemBtn').disabled = idx === 0;
      document.getElementById('nextProblemBtn').disabled = idx === PROBLEMS_DATA.length - 1;
      renderPaletteGrid();
      saveState();
      triggerMathTypeset();
    }

    window.verifyStepAnswers = function(pIdx, sIdx) {
      const prob = PROBLEMS_DATA[pIdx];
      const pState = getProblemState(pIdx);
      const card = document.getElementById(`step-card-${pIdx}-${sIdx}`);
      const inputs = card.querySelectorAll('.step-input');
      let ok = true;

      inputs.forEach((inp, iIdx) => {
        const ans = inp.getAttribute('data-ans') || '';
        const alt = inp.getAttribute('data-alt') || '';
        const inputKey = `p${pIdx}_s${sIdx}_i${iIdx}`;
        pState.inputs[inputKey] = inp.value;
        if (testInputMatching(inp.value, ans, alt)) {
          inp.classList.remove('input-incorrect');
          inp.classList.add('input-correct');
        } else {
          inp.classList.remove('input-correct');
          inp.classList.add('input-incorrect');
          ok = false;
        }
      });

      const msg = document.getElementById(`step-msg-${pIdx}-${sIdx}`);
      if (ok) {
        playSound('correct');
        if (!pState.completedSteps.includes(sIdx)) pState.completedSteps.push(sIdx);
        pState.isSkipped = false;
        msg.className = "step-feedback-msg correct";
        msg.textContent = "✓ Correct Step Verification!";

        if (pState.completedSteps.length === prob.steps.length) {
          pState.isSolved = true;
          saveState();
          setTimeout(() => renderProblem(pIdx), 400);
        } else {
          saveState();
          setTimeout(() => {
            renderProblem(pIdx);
            focusStepCard(pIdx, sIdx + 1);
          }, 350);
        }
      } else {
        playSound('incorrect');
        msg.className = "step-feedback-msg incorrect";
        msg.textContent = "✗ Verification mismatch in red box.";
      }
    };

    window.focusStepCard = function(pIdx, sIdx) {
      const target = document.getElementById(`step-card-${pIdx}-${sIdx}`);
      if (target) {
        target.scrollIntoView({ behavior: 'smooth', block: 'center' });
        const field = target.querySelector('.step-input');
        if (field && !field.disabled) field.focus();
      }
    };

    document.getElementById('skipProblemBtn').addEventListener('click', () => {
      playSound('skip');
      const pState = getProblemState(state.currentProblemIdx);
      pState.isSkipped = true;
      saveState();
      if (state.currentProblemIdx < PROBLEMS_DATA.length - 1) renderProblem(state.currentProblemIdx + 1);
      else renderProblem(state.currentProblemIdx);
    });

    document.getElementById('prevProblemBtn').addEventListener('click', () => {
      if (state.currentProblemIdx > 0) renderProblem(state.currentProblemIdx - 1);
    });

    document.getElementById('nextProblemBtn').addEventListener('click', () => {
      if (state.currentProblemIdx < PROBLEMS_DATA.length - 1) renderProblem(state.currentProblemIdx + 1);
    });

    function renderPaletteGrid() {
      const grid = document.getElementById('paletteGridContainer');
      grid.innerHTML = '';
      let done = 0;

      PROBLEMS_DATA.forEach((p, idx) => {
        const btn = document.createElement('button');
        btn.className = 'palette-btn';
        btn.textContent = idx + 1;
        const ps = state.problems[idx];
        if (ps) {
          if (ps.isSolved) { btn.classList.add('completed'); done++; }
          else if (ps.isSkipped) btn.classList.add('skipped');
          else if (ps.completedSteps.length > 0) btn.classList.add('progress');
        }
        if (idx === state.currentProblemIdx) btn.classList.add('active');
        btn.addEventListener('click', () => renderProblem(idx));
        grid.appendChild(btn);
      });
      document.getElementById('completionRateText').textContent = `${done}/${PROBLEMS_DATA.length} Solved`;
    }

    const confirmModal = document.getElementById('confirmModal');
    document.getElementById('finishAssessmentBtn').addEventListener('click', () => confirmModal.classList.add('active'));
    document.getElementById('cancelModalBtn').addEventListener('click', () => confirmModal.classList.remove('active'));
    document.getElementById('confirmSubmitModalBtn').addEventListener('click', () => {
      confirmModal.classList.remove('active');
      state.isCompleted = true;
      saveState();
      renderReviewScreen();
      showView('review');
    });

    function renderReviewScreen() {
      let solved = 0, skipped = 0;
      PROBLEMS_DATA.forEach((p, idx) => {
        const ps = state.problems[idx];
        if (ps && ps.isSolved) solved++;
        else if (ps && ps.isSkipped) skipped++;
      });
      const total = PROBLEMS_DATA.length;
      document.getElementById('finalScoreVal').textContent = solved;
      document.getElementById('accuracyStat').textContent = `${Math.round((solved/total)*100)}%`;
      document.getElementById('correctCountStat').textContent = solved;
      document.getElementById('skippedCountStat').textContent = skipped;

      const desc = document.getElementById('performanceFeedbackDesc');
      desc.textContent = solved === total ? "Outstanding mastery! You solved all 18 Triangles (Exercise 6.3 & Examples) problems." : "Review the complete step rationales below to polish your geometric proof skills.";

      const reviewContainer = document.getElementById('reviewListContainer');
      reviewContainer.innerHTML = '';
      PROBLEMS_DATA.forEach((prob, idx) => {
        const card = document.createElement('div');
        card.className = 'review-card';
        let stepsHTML = prob.steps.map(st => `
          <div style="margin-top:10px; padding:12px; background:#f8fafc; border-left:3px solid #059669; border-radius:4px;">
            <strong style="color:var(--primary-blue); font-size:0.95rem;">${st.title}</strong>
            <p style="margin-top:4px; font-size:0.95rem; color:#334155;">${st.explanation}</p>
          </div>
        `).join('');
        card.innerHTML = `
          <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:0.5rem;">
            <strong style="color:var(--primary-dark); font-size:1.1rem;">Problem ${idx+1}: ${prob.title}</strong>
            <span class="status-badge ${state.problems[idx]?.isSolved ? 'badge-complete' : 'badge-skipped'}">
              ${state.problems[idx]?.isSolved ? 'Solved' : 'Skipped/Incomplete'}
            </span>
          </div>
          <div style="font-size:1.05rem; margin-bottom:0.5rem;">${prob.context}</div>
          ${prob.diagramSVG ? `<div style="max-width:320px; margin:10px auto;">${prob.diagramSVG}</div>` : ''}
          ${stepsHTML}
        `;
        reviewContainer.appendChild(card);
      });
      triggerMathTypeset();
    }

    document.getElementById('retakeQuizBtn').addEventListener('click', () => {
      if (confirm("Reset current worksheet parameters and restart?")) {
        state.problems = {};
        state.currentProblemIdx = 0;
        state.isCompleted = false;
        saveState();
        renderProblem(0);
        showView('sheet');
      }
    });

    window.addEventListener('DOMContentLoaded', () => {
      const last = localStorage.getItem(`${STORAGE_KEY}_last_active`);
      if (last) studentEmailInput.value = last;
      triggerMathTypeset();
    });
  </script>
</body>
</html>
