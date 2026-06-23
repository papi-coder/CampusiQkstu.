<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>CampusIQ — Career Hub | KsTU</title>
<style>
@import url('https://fonts.googleapis.com/css2?family=Orbitron:wght@400;600;700;900&family=Exo+2:wght@300;400;500;600;700&display=swap');
*{margin:0;padding:0;box-sizing:border-box}
:root{--blue:#3b82f6;--cyan:#06b6d4;--purple:#8b5cf6;--gold:#f59e0b;--green:#10b981;--red:#ef4444}
html{font-family:'Exo 2',sans-serif;background:#0a0a0f;color:#f0f4ff;overflow-x:hidden}
body{min-height:100vh;background:linear-gradient(135deg,#0a0a0f 0%,#0d1117 50%,#0a0f1a 100%)}

nav{position:fixed;top:0;left:0;right:0;z-index:100;height:52px;display:flex;align-items:center;padding:0 1rem;gap:0.75rem;background:rgba(10,10,15,0.95);backdrop-filter:blur(20px);border-bottom:1px solid rgba(255,255,255,0.08)}
.nav-logo{font-family:'Orbitron',sans-serif;font-weight:700;font-size:0.95rem;background:linear-gradient(135deg,#3b82f6,#06b6d4);-webkit-background-clip:text;-webkit-text-fill-color:transparent;white-space:nowrap;flex-shrink:0;text-decoration:none}
.nav-tabs{display:flex;gap:0.2rem;flex:1;overflow-x:auto;scrollbar-width:none}
.nav-tabs::-webkit-scrollbar{display:none}
.nav-tab{padding:0.3rem 0.7rem;border-radius:20px;font-size:0.72rem;cursor:pointer;white-space:nowrap;border:none;background:transparent;color:#94a3b8;transition:all 0.2s;font-family:'Exo 2',sans-serif;font-weight:500}
.nav-tab:hover{background:rgba(255,255,255,0.05);color:#f0f4ff}
.nav-tab.active{background:linear-gradient(135deg,rgba(59,130,246,0.25),rgba(6,182,212,0.2));color:#60c8ff;border:1px solid rgba(96,200,255,0.25)}
.nav-r{display:flex;gap:0.5rem;align-items:center;flex-shrink:0}
.back-btn{padding:0.3rem 0.75rem;border-radius:20px;border:1px solid rgba(255,255,255,0.1);background:transparent;color:#94a3b8;cursor:pointer;font-size:0.72rem;font-family:'Exo 2',sans-serif}
.back-btn:hover{border-color:#3b82f6;color:#60c8ff}

.section{display:none;padding:108px 1.25rem 2rem;max-width:1100px;margin:0 auto;animation:fadeIn 0.3s ease}
.section.active{display:block}
@keyframes fadeIn{from{opacity:0;transform:translateY(8px)}to{opacity:1;transform:translateY(0)}}

.gc{background:rgba(255,255,255,0.04);border:1px solid rgba(255,255,255,0.07);border-radius:14px;padding:1.1rem;transition:all 0.2s}
.gc:hover{border-color:rgba(255,255,255,0.14)}
.gc.blue{border-color:rgba(59,130,246,0.3);background:rgba(59,130,246,0.07)}
.gc.green{border-color:rgba(16,185,129,0.3);background:rgba(16,185,129,0.07)}
.gc.gold{border-color:rgba(245,158,11,0.3);background:rgba(245,158,11,0.07)}
.gc.purple{border-color:rgba(139,92,246,0.3);background:rgba(139,92,246,0.07)}
.gc.red{border-color:rgba(239,68,68,0.3);background:rgba(239,68,68,0.07)}
.gc.cyan{border-color:rgba(6,182,212,0.3);background:rgba(6,182,212,0.07)}

.g2{display:grid;grid-template-columns:repeat(auto-fit,minmax(280px,1fr));gap:1rem}
.g3{display:grid;grid-template-columns:repeat(auto-fit,minmax(200px,1fr));gap:0.875rem}
.g4{display:grid;grid-template-columns:repeat(auto-fit,minmax(150px,1fr));gap:0.75rem}

.sh{display:flex;align-items:center;gap:0.6rem;margin-bottom:1rem}
.sh h2{font-family:'Orbitron',sans-serif;font-size:0.95rem;font-weight:600;white-space:nowrap}
.sh-line{flex:1;height:1px;background:linear-gradient(90deg,rgba(255,255,255,0.08),transparent)}

.badge{display:inline-block;padding:0.18rem 0.55rem;border-radius:20px;font-size:0.65rem;font-weight:600;text-transform:uppercase;letter-spacing:0.04em}
.bb{background:rgba(59,130,246,0.18);color:#60c8ff;border:1px solid rgba(59,130,246,0.3)}
.bg{background:rgba(16,185,129,0.18);color:#34d399;border:1px solid rgba(16,185,129,0.3)}
.bgo{background:rgba(245,158,11,0.18);color:#fcd34d;border:1px solid rgba(245,158,11,0.3)}
.br{background:rgba(239,68,68,0.18);color:#fca5a5;border:1px solid rgba(239,68,68,0.3)}
.bp{background:rgba(139,92,246,0.18);color:#c4b5fd;border:1px solid rgba(139,92,246,0.3)}
.bc{background:rgba(6,182,212,0.18);color:#22d3ee;border:1px solid rgba(6,182,212,0.3)}

.btn{padding:0.5rem 1.1rem;border-radius:20px;cursor:pointer;font-family:'Exo 2',sans-serif;font-size:0.82rem;font-weight:500;transition:all 0.2s;border:none;text-decoration:none;display:inline-block}
.btn-p{background:linear-gradient(135deg,#3b82f6,#06b6d4);color:#fff}
.btn-p:hover{opacity:0.85;transform:translateY(-1px)}
.btn-g{background:linear-gradient(135deg,#10b981,#06b6d4);color:#fff}
.btn-g:hover{opacity:0.85}
.btn-o{background:transparent;border:1px solid rgba(255,255,255,0.12);color:#94a3b8}
.btn-o:hover{border-color:#3b82f6;color:#60c8ff}
.btn-gold{background:linear-gradient(135deg,#f59e0b,#f97316);color:#fff}
.btn-gold:hover{opacity:0.85}

.search-box{background:rgba(255,255,255,0.05);border:1px solid rgba(255,255,255,0.1);color:#f0f4ff;padding:0.65rem 1rem 0.65rem 2.5rem;border-radius:24px;font-family:'Exo 2',sans-serif;font-size:0.85rem;outline:none;width:100%;transition:border-color 0.2s}
.search-box:focus{border-color:#3b82f6}
.search-box::placeholder{color:#475569}
.search-wrap{position:relative}
.search-icon{position:absolute;left:0.85rem;top:50%;transform:translateY(-50%);color:#475569;font-size:0.9rem;pointer-events:none}

.filter-chip{padding:0.32rem 0.75rem;border-radius:20px;border:1px solid rgba(255,255,255,0.08);background:rgba(255,255,255,0.03);color:#94a3b8;cursor:pointer;font-size:0.75rem;transition:all 0.2s;white-space:nowrap;font-family:'Exo 2',sans-serif}
.filter-chip:hover{border-color:rgba(59,130,246,0.4);color:#60c8ff}
.filter-chip.active{background:rgba(59,130,246,0.2);color:#60c8ff;border-color:#3b82f6}

/* JOB CARD */
.job-card{background:rgba(255,255,255,0.04);border:1px solid rgba(255,255,255,0.08);border-radius:14px;padding:1.1rem;transition:all 0.25s;position:relative;overflow:hidden}
.job-card:hover{border-color:rgba(59,130,246,0.4);background:rgba(59,130,246,0.05);transform:translateY(-2px)}
.job-card.saved{border-color:rgba(245,158,11,0.4);background:rgba(245,158,11,0.05)}
.job-card.applied{border-color:rgba(16,185,129,0.4);background:rgba(16,185,129,0.05)}
.company-logo{width:44px;height:44px;border-radius:10px;display:flex;align-items:center;justify-content:center;font-size:1.3rem;flex-shrink:0;border:1px solid rgba(255,255,255,0.1)}

/* EMPLOYER CARD */
.employer-card{background:rgba(255,255,255,0.04);border:1px solid rgba(255,255,255,0.08);border-radius:14px;padding:1.1rem;transition:all 0.25s;cursor:pointer}
.employer-card:hover{border-color:rgba(59,130,246,0.35);transform:translateY(-2px)}

/* MODAL */
.modal-bg{display:none;position:fixed;inset:0;z-index:300;background:rgba(0,0,0,0.85);backdrop-filter:blur(8px);align-items:center;justify-content:center;padding:1rem}
.modal-bg.open{display:flex}
.modal{background:#0d1117;border:1px solid rgba(255,255,255,0.1);border-radius:20px;width:100%;max-width:640px;max-height:92vh;overflow:hidden;display:flex;flex-direction:column;animation:fadeIn 0.25s ease}
.modal-header{padding:1.25rem 1.5rem 1rem;border-bottom:1px solid rgba(255,255,255,0.07);flex-shrink:0}
.modal-body{overflow-y:auto;flex:1;padding:1.25rem 1.5rem}
.modal-footer{padding:1rem 1.5rem;border-top:1px solid rgba(255,255,255,0.07);display:flex;gap:0.5rem;flex-wrap:wrap;flex-shrink:0}
.modal-close{float:right;background:none;border:none;color:#94a3b8;font-size:1.2rem;cursor:pointer;line-height:1}
.modal-close:hover{color:#f0f4ff}

/* APPLY FORM */
.form-field{margin-bottom:0.875rem}
.form-label{font-size:0.72rem;color:#94a3b8;text-transform:uppercase;letter-spacing:0.05em;display:block;margin-bottom:4px}
.form-input{width:100%;background:rgba(255,255,255,0.05);border:1px solid rgba(255,255,255,0.1);color:#f0f4ff;padding:0.65rem 0.875rem;border-radius:10px;font-family:'Exo 2',sans-serif;font-size:0.84rem;outline:none;transition:border-color 0.2s}
.form-input:focus{border-color:#3b82f6}
.form-input::placeholder{color:#475569}
textarea.form-input{resize:vertical;min-height:80px}
select.form-input option{background:#0d1117}

/* MATCH BAR */
.match-bar{height:6px;background:#1e293b;border-radius:3px;overflow:hidden;margin-top:4px}
.match-fill{height:100%;border-radius:3px;transition:width 1s ease}

/* TIMELINE */
.timeline{position:relative;padding-left:1.5rem}
.timeline::before{content:'';position:absolute;left:5px;top:0;bottom:0;width:2px;background:linear-gradient(to bottom,#3b82f6,#8b5cf6)}
.tl-item{position:relative;margin-bottom:0.875rem;font-size:0.83rem}
.tl-dot{position:absolute;left:-1.35rem;top:4px;width:10px;height:10px;border-radius:50%;border:2px solid #3b82f6;background:#0a0a0f}
.tl-dot.done{background:#3b82f6}

/* TAG */
.tag{display:inline-block;padding:0.15rem 0.5rem;border-radius:20px;font-size:0.65rem;font-weight:500;background:rgba(255,255,255,0.06);color:#94a3b8;border:1px solid rgba(255,255,255,0.09);margin:2px}

/* NOTIF */
.notif{position:fixed;bottom:1.5rem;right:1.5rem;background:rgba(13,17,23,0.98);border:1px solid rgba(16,185,129,0.4);border-radius:12px;padding:0.75rem 1.25rem;font-size:0.82rem;z-index:500;animation:slideUp 0.3s ease;max-width:320px;line-height:1.5}
@keyframes slideUp{from{opacity:0;transform:translateY(20px)}to{opacity:1;transform:translateY(0)}}
::-webkit-scrollbar{width:4px}::-webkit-scrollbar-track{background:transparent}::-webkit-scrollbar-thumb{background:rgba(255,255,255,0.08);border-radius:2px}
</style>
</head>
<body>

<nav>
  <a class="nav-logo" href="index.html">⬡ CampusIQ</a>
  <div class="nav-tabs">
    <button class="nav-tab active" id="tab0" onclick="showSec('jobs',0)">💼 Jobs</button>
    <button class="nav-tab" id="tab1" onclick="showSec('courses-jobs',1)">📚 By Course</button>
    <button class="nav-tab" id="tab2" onclick="showSec('employers',2)">🏢 Employers</button>
    <button class="nav-tab" id="tab3" onclick="showSec('my-applications',3)">📋 Applications</button>
    <button class="nav-tab" id="tab4" onclick="showSec('skills',4)">🎯 Skill Gap</button>
    <button class="nav-tab" id="tab5" onclick="showSec('cv',5)">📄 CV Builder</button>
    <button class="nav-tab" id="tab6" onclick="showSec('alumni',6)">🎓 Alumni</button>
    <button class="nav-tab" id="tab7" onclick="showSec('insights',7)">📊 Salary Insights</button>
    <button class="nav-tab" id="tab8" onclick="showSec('portfolio',8)">🗂 Portfolio</button>
    <button class="nav-tab" id="tab9" onclick="showSec('employer-portal',9)">➕ Post a Job</button>
  </div>
  <div class="nav-r">
    <span style="font-size:0.72rem;color:#475569" id="nav-user"></span>
    <button class="back-btn" onclick="window.location.href='index.html'">← Back to App</button>
  </div>
</nav>

<!-- LIVE HIRING TICKER -->
<div id="hiring-ticker-wrap" style="position:fixed;top:52px;left:0;right:0;z-index:90;background:linear-gradient(90deg,rgba(16,185,129,0.12),rgba(6,182,212,0.08));border-bottom:1px solid rgba(16,185,129,0.2);overflow:hidden;padding:0.4rem 0;white-space:nowrap">
  <div id="hiring-ticker-inner" style="display:inline-block;animation:tickerScroll 38s linear infinite;font-size:0.72rem;color:#34d399;font-weight:500"></div>
</div>
<style>
@keyframes tickerScroll{from{transform:translateX(0)}to{transform:translateX(-50%)}}
</style>

<!-- ===== JOBS & INTERNSHIPS ===== -->
<div class="section active" id="sec-jobs">
  <div style="display:flex;align-items:center;justify-content:space-between;flex-wrap:wrap;gap:0.75rem;margin-bottom:1.25rem">
    <div class="sh" style="margin-bottom:0"><h2>Jobs & Internships in Ghana</h2><div class="sh-line"></div><span class="badge bg" id="jobs-count">0 opportunities</span></div>
  </div>

  <!-- Hero stats -->
  <div class="g4" style="margin-bottom:1.25rem">
    <div class="gc blue" style="text-align:center"><div style="font-family:'Orbitron',sans-serif;font-size:1.6rem;font-weight:700;color:#60c8ff">84</div><div style="font-size:0.7rem;color:#94a3b8;margin-top:4px;text-transform:uppercase;letter-spacing:0.08em">Open Roles</div></div>
    <div class="gc green" style="text-align:center"><div style="font-family:'Orbitron',sans-serif;font-size:1.6rem;font-weight:700;color:#34d399">32</div><div style="font-size:0.7rem;color:#94a3b8;margin-top:4px;text-transform:uppercase;letter-spacing:0.08em">Internships</div></div>
    <div class="gc gold" style="text-align:center"><div style="font-family:'Orbitron',sans-serif;font-size:1.6rem;font-weight:700;color:#fcd34d">47</div><div style="font-size:0.7rem;color:#94a3b8;margin-top:4px;text-transform:uppercase;letter-spacing:0.08em">Companies</div></div>
    <div class="gc purple" style="text-align:center"><div style="font-family:'Orbitron',sans-serif;font-size:1.6rem;font-weight:700;color:#c4b5fd">GHS 2.4k</div><div style="font-size:0.7rem;color:#94a3b8;margin-top:4px;text-transform:uppercase;letter-spacing:0.08em">Avg Intern Pay</div></div>
  </div>

  <!-- Search + filters -->
  <div style="display:flex;gap:0.75rem;flex-wrap:wrap;margin-bottom:1rem;align-items:center">
    <div class="search-wrap" style="flex:1;min-width:200px">
      <span class="search-icon">🔍</span>
      <input class="search-box" id="job-search" placeholder="Search jobs, companies, skills…" oninput="renderJobs()">
    </div>
    <select class="form-input" style="width:150px;padding:0.65rem 0.875rem;border-radius:24px" id="job-type-filter" onchange="renderJobs()">
      <option value="">All Types</option>
      <option value="internship">Internship</option>
      <option value="fulltime">Full-time</option>
      <option value="parttime">Part-time</option>
      <option value="graduate">Graduate</option>
    </select>
    <select class="form-input" style="width:150px;padding:0.65rem 0.875rem;border-radius:24px" id="job-sector-filter" onchange="renderJobs()">
      <option value="">All Sectors</option>
      <option value="tech">Technology</option>
      <option value="finance">Finance & Banking</option>
      <option value="telecom">Telecoms</option>
      <option value="energy">Energy</option>
      <option value="health">Healthcare</option>
      <option value="construction">Construction</option>
      <option value="marketing">Marketing</option>
    </select>
  </div>
  <div style="display:flex;gap:0.4rem;flex-wrap:wrap;margin-bottom:1.25rem">
    <button class="filter-chip active" onclick="setJobFilter('all',this)">All</button>
    <button class="filter-chip" onclick="setJobFilter('saved',this)">🔖 Saved</button>
    <button class="filter-chip" onclick="setJobFilter('applied',this)">✓ Applied</button>
    <button class="filter-chip" onclick="setJobFilter('matched',this)">⚡ Best Match</button>
    <button class="filter-chip" onclick="setJobFilter('kumasi',this)">📍 Kumasi</button>
    <button class="filter-chip" onclick="setJobFilter('accra',this)">📍 Accra</button>
    <button class="filter-chip" onclick="setJobFilter('remote',this)">🌐 Remote</button>
  </div>

  <div class="g2" id="jobs-grid"></div>
</div>

<!-- ===== JOBS BY COURSE ===== -->
<div class="section" id="sec-courses-jobs">
  <div class="sh"><h2>Career Paths by KsTU Course</h2><div class="sh-line"></div></div>
  <p style="font-size:0.85rem;color:#94a3b8;margin-bottom:1.5rem;line-height:1.7">Discover which companies hire graduates from each KsTU programme. Click any course to see matching jobs and internship opportunities at Ghanaian companies.</p>
  <div class="g3" id="course-career-grid"></div>
</div>

<!-- ===== EMPLOYERS ===== -->
<div class="section" id="sec-employers">
  <div class="sh"><h2>KsTU Partner Employers</h2><div class="sh-line"></div><span class="badge bg">47 Companies</span></div>
  <p style="font-size:0.85rem;color:#94a3b8;margin-bottom:1.25rem;line-height:1.7">These companies actively recruit from KsTU and offer internships, graduate roles, and full-time positions to our students.</p>
  <div style="display:flex;gap:0.4rem;flex-wrap:wrap;margin-bottom:1.25rem">
    <button class="filter-chip active" onclick="setEmpFilter('all',this)">All Sectors</button>
    <button class="filter-chip" onclick="setEmpFilter('tech',this)">💻 Technology</button>
    <button class="filter-chip" onclick="setEmpFilter('finance',this)">🏦 Finance</button>
    <button class="filter-chip" onclick="setEmpFilter('telecom',this)">📡 Telecoms</button>
    <button class="filter-chip" onclick="setEmpFilter('energy',this)">⚡ Energy</button>
    <button class="filter-chip" onclick="setEmpFilter('health',this)">🏥 Health</button>
    <button class="filter-chip" onclick="setEmpFilter('construction',this)">🏗 Construction</button>
  </div>
  <div class="g3" id="employers-grid"></div>
</div>

<!-- ===== MY APPLICATIONS ===== -->
<div class="section" id="sec-my-applications">
  <div class="sh"><h2>My Applications</h2><div class="sh-line"></div></div>
  <div class="g4" style="margin-bottom:1.25rem">
    <div class="gc blue" style="text-align:center"><div style="font-family:'Orbitron',sans-serif;font-size:1.6rem;font-weight:700;color:#60c8ff" id="app-total">0</div><div style="font-size:0.7rem;color:#94a3b8;margin-top:4px;text-transform:uppercase">Applied</div></div>
    <div class="gc gold" style="text-align:center"><div style="font-family:'Orbitron',sans-serif;font-size:1.6rem;font-weight:700;color:#fcd34d" id="app-saved">0</div><div style="font-size:0.7rem;color:#94a3b8;margin-top:4px;text-transform:uppercase">Saved</div></div>
    <div class="gc green" style="text-align:center"><div style="font-family:'Orbitron',sans-serif;font-size:1.6rem;font-weight:700;color:#34d399" id="app-shortlisted">0</div><div style="font-size:0.7rem;color:#94a3b8;margin-top:4px;text-transform:uppercase">Shortlisted</div></div>
    <div class="gc purple" style="text-align:center"><div style="font-family:'Orbitron',sans-serif;font-size:1.6rem;font-weight:700;color:#c4b5fd" id="app-interviews">0</div><div style="font-size:0.7rem;color:#94a3b8;margin-top:4px;text-transform:uppercase">Interviews</div></div>
  </div>
  <div class="sh"><h2>Application Tracker</h2><div class="sh-line"></div></div>
  <div id="applications-list">
    <div style="text-align:center;color:#334155;padding:2.5rem;font-size:0.9rem">You haven't applied to any opportunities yet.<br><button class="btn btn-p" style="margin-top:0.875rem" onclick="showSec('jobs',0)">Browse Jobs & Internships →</button></div>
  </div>
  <div class="sh" style="margin-top:1.5rem"><h2>Saved Jobs</h2><div class="sh-line"></div></div>
  <div id="saved-list">
    <div style="text-align:center;color:#334155;padding:1.5rem;font-size:0.85rem">No saved jobs yet. Click 🔖 on any job to save it here.</div>
  </div>
</div>

<!-- ===== SKILL GAP ANALYZER ===== -->
<div class="section" id="sec-skills">
  <div class="sh"><h2>Skill Gap Analyzer</h2><div class="sh-line"></div><span class="badge bp">Papi-Powered</span></div>
  <p style="font-size:0.85rem;color:#94a3b8;margin-bottom:1.25rem;line-height:1.7">Select a job you're interested in and see exactly which skills you already have from your KsTU courses — and which ones you're missing.</p>
  <div class="gc blue" style="margin-bottom:1.25rem">
    <label class="form-label">Choose a job to analyse</label>
    <select class="form-input" id="sg-job-select" onchange="runSkillGap()" style="margin-bottom:0">
      <option value="">Select a job or internship…</option>
    </select>
  </div>
  <div id="skill-gap-result"></div>
</div>

<!-- ===== CV BUILDER ===== -->
<div class="section" id="sec-cv">
  <div class="sh"><h2>AI CV Builder</h2><div class="sh-line"></div><span class="badge bg">Pulls Real Data</span></div>
  <p style="font-size:0.85rem;color:#94a3b8;margin-bottom:1.25rem;line-height:1.7">Your CV is generated from your actual enrolled courses, programme, and portfolio projects — not a blank template.</p>
  <div class="g2" style="margin-bottom:1.25rem">
    <div class="gc">
      <div class="sh"><h2>Your Details</h2><div class="sh-line"></div></div>
      <div class="form-field"><label class="form-label">Full Name</label><input class="form-input" id="cv-name"></div>
      <div class="form-field"><label class="form-label">Email</label><input class="form-input" id="cv-email"></div>
      <div class="form-field"><label class="form-label">Phone</label><input class="form-input" id="cv-phone" placeholder="+233 XX XXX XXXX"></div>
      <div class="form-field"><label class="form-label">Target Role (optional — tailors CV keywords)</label><input class="form-input" id="cv-target" placeholder="e.g. Software Engineering Intern"></div>
      <div class="form-field"><label class="form-label">Professional Summary</label><textarea class="form-input" id="cv-summary" rows="3" placeholder="Auto-generated, or write your own…"></textarea></div>
      <div class="form-field"><label class="form-label">Additional Skills (comma separated)</label><input class="form-input" id="cv-extra-skills" placeholder="e.g. Public Speaking, Adobe Photoshop"></div>
      <button class="btn btn-p" style="width:100%" onclick="generateCV()">🪄 Generate CV from My Data</button>
    </div>
    <div class="gc" style="display:flex;flex-direction:column">
      <div class="sh"><h2>Pulled From Your Profile</h2><div class="sh-line"></div></div>
      <div id="cv-data-preview" style="font-size:0.82rem;color:#94a3b8;line-height:1.8"></div>
    </div>
  </div>
  <div id="cv-output" style="display:none">
    <div class="sh"><h2>Your Generated CV</h2><div class="sh-line"></div></div>
    <div class="gc" id="cv-preview" style="background:#fff;color:#111;padding:2rem;border-radius:10px"></div>
    <div style="display:flex;gap:0.5rem;margin-top:1rem">
      <button class="btn btn-p" style="flex:1" onclick="downloadCV()">📥 Download CV</button>
      <button class="btn btn-o" style="flex:1" onclick="document.getElementById('cv-output').style.display='none'">Edit Details</button>
    </div>
  </div>
</div>

<!-- ===== ALUMNI NETWORK ===== -->
<div class="section" id="sec-alumni">
  <div class="sh"><h2>Alumni Network — Ask a Graduate</h2><div class="sh-line"></div><span class="badge bg">24 Alumni Online</span></div>
  <p style="font-size:0.85rem;color:#94a3b8;margin-bottom:1.25rem;line-height:1.7">Connect with KsTU graduates now working at top Ghanaian companies. Ask real questions about their job, their journey, and how they got there.</p>
  <div style="display:flex;gap:0.4rem;flex-wrap:wrap;margin-bottom:1.25rem">
    <button class="filter-chip active" onclick="setAlumniFilter('all',this)">All</button>
    <button class="filter-chip" onclick="setAlumniFilter('sci',this)">🔬 Applied Sciences</button>
    <button class="filter-chip" onclick="setAlumniFilter('eng',this)">⚙️ Engineering</button>
    <button class="filter-chip" onclick="setAlumniFilter('biz',this)">💼 Business</button>
    <button class="filter-chip" onclick="setAlumniFilter('arts',this)">🎨 Arts</button>
  </div>
  <div class="g3" id="alumni-grid"></div>
</div>

<!-- ===== SALARY & DEMAND INSIGHTS ===== -->
<div class="section" id="sec-insights">
  <div class="sh"><h2>Salary & Demand Heatmap</h2><div class="sh-line"></div><span class="badge bp">Live Market Data</span></div>
  <p style="font-size:0.85rem;color:#94a3b8;margin-bottom:1.25rem;line-height:1.7">See which KsTU courses lead to the highest-paying and most in-demand roles in Ghana right now.</p>
  <div class="gc" style="margin-bottom:1.25rem;overflow-x:auto">
    <div id="heatmap-grid" style="min-width:600px"></div>
  </div>
  <div class="g2">
    <div class="gc blue">
      <div class="sh"><h2>Highest Paying Courses</h2><div class="sh-line"></div></div>
      <div id="top-paying-list"></div>
    </div>
    <div class="gc green">
      <div class="sh"><h2>Most In-Demand Courses</h2><div class="sh-line"></div></div>
      <div id="most-demand-list"></div>
    </div>
  </div>
</div>

<!-- ===== PORTFOLIO PIPELINE ===== -->
<div class="section" id="sec-portfolio">
  <div class="sh"><h2>Portfolio Pipeline</h2><div class="sh-line"></div><span class="badge bg">Shareable Public Link</span></div>
  <p style="font-size:0.85rem;color:#94a3b8;margin-bottom:1.25rem;line-height:1.7">Turn your course group projects into a portfolio you can send directly to employers.</p>
  <div class="g2" style="margin-bottom:1.25rem">
    <div class="gc">
      <div class="sh"><h2>Add a Project</h2><div class="sh-line"></div></div>
      <div class="form-field"><label class="form-label">Project Title *</label><input class="form-input" id="pf-title" placeholder="e.g. Smart Campus Navigation App"></div>
      <div class="form-field"><label class="form-label">Related Course</label>
        <select class="form-input" id="pf-course">
          <option value="">Select course…</option>
        </select>
      </div>
      <div class="form-field"><label class="form-label">Description *</label><textarea class="form-input" id="pf-desc" rows="3" placeholder="What did you build and what did you learn?"></textarea></div>
      <div class="form-field"><label class="form-label">Skills Demonstrated</label><input class="form-input" id="pf-skills" placeholder="e.g. Python, React, Team Leadership"></div>
      <div class="form-field"><label class="form-label">Link (GitHub, demo, etc.)</label><input class="form-input" id="pf-link" placeholder="https://github.com/yourname/project"></div>
      <button class="btn btn-p" style="width:100%" onclick="addPortfolioItem()">+ Add to Portfolio</button>
    </div>
    <div class="gc gold">
      <div class="sh"><h2>Your Public Portfolio Link</h2><div class="sh-line"></div></div>
      <div style="font-size:0.83rem;color:#94a3b8;margin-bottom:0.75rem;line-height:1.7">Share this link with employers — it shows your projects, courses, and skills in one place.</div>
      <div style="display:flex;gap:0.4rem;align-items:center;background:rgba(0,0,0,0.25);border-radius:10px;padding:0.6rem 0.875rem;margin-bottom:0.75rem">
        <span style="font-size:0.78rem;color:#60c8ff;flex:1;overflow:hidden;text-overflow:ellipsis;white-space:nowrap" id="portfolio-link-text"></span>
        <button class="btn btn-o" style="font-size:0.7rem;padding:0.25rem 0.6rem;flex-shrink:0" onclick="copyPortfolioLink()">Copy</button>
      </div>
      <button class="btn btn-p" style="width:100%" onclick="previewPortfolio()">👁 Preview Public Portfolio</button>
    </div>
  </div>
  <div class="sh"><h2>My Portfolio Projects</h2><div class="sh-line"></div></div>
  <div class="g3" id="portfolio-grid"></div>
</div>

<!-- ===== EMPLOYER PORTAL (Post a Job) ===== -->
<div class="section" id="sec-employer-portal">
  <div class="sh"><h2>Employer Portal</h2><div class="sh-line"></div><span class="badge bg">Free for KsTU Partners</span></div>
  <div class="gc blue" style="margin-bottom:1.5rem;padding:1rem">
    <div style="display:flex;gap:0.875rem;align-items:flex-start;flex-wrap:wrap">
      <span style="font-size:1.5rem;flex-shrink:0">🤝</span>
      <div>
        <div style="font-size:0.9rem;font-weight:600;margin-bottom:0.25rem">Partner with KsTU</div>
        <div style="font-size:0.82rem;color:#94a3b8;line-height:1.7">Post internships and job opportunities directly to <strong style="color:#60c8ff">2,841 KsTU students</strong>. All listings are reviewed and go live within 24 hours. KsTU students are work-ready, technically skilled, and motivated.</div>
      </div>
    </div>
  </div>
  <div class="g2" style="margin-bottom:1.5rem">
    <!-- Post a Job Form -->
    <div class="gc">
      <div class="sh"><h2>Post a New Opportunity</h2><div class="sh-line"></div></div>
      <div class="form-field"><label class="form-label">Company Name *</label><input class="form-input" id="ep-company" placeholder="e.g. MTN Ghana, Vodafone Ghana"></div>
      <div class="form-field"><label class="form-label">Role / Job Title *</label><input class="form-input" id="ep-role" placeholder="e.g. Software Engineering Intern"></div>
      <div class="form-field"><label class="form-label">Type *</label>
        <select class="form-input" id="ep-type">
          <option value="">Select type…</option>
          <option>Internship (3–6 months)</option>
          <option>Graduate Trainee</option>
          <option>Full-time Role</option>
          <option>Part-time Role</option>
          <option>Apprenticeship</option>
          <option>Industrial Attachment</option>
        </select>
      </div>
      <div class="form-field"><label class="form-label">Location *</label><input class="form-input" id="ep-location" placeholder="e.g. Kumasi, Accra, Remote"></div>
      <div class="form-field"><label class="form-label">Monthly Pay / Salary (GHS)</label><input class="form-input" id="ep-pay" placeholder="e.g. 800 or 1,500–2,000 or Negotiable"></div>
      <div class="form-field"><label class="form-label">Target KsTU Programmes</label><input class="form-input" id="ep-programmes" placeholder="e.g. Computer Technology, Engineering, Any"></div>
      <div class="form-field"><label class="form-label">Required Skills</label><input class="form-input" id="ep-skills" placeholder="e.g. Python, AutoCAD, Excel, Communication"></div>
      <div class="form-field"><label class="form-label">Application Deadline</label><input class="form-input" type="date" id="ep-deadline"></div>
      <div class="form-field"><label class="form-label">Job Description *</label><textarea class="form-input" id="ep-desc" rows="4" placeholder="Describe the role, responsibilities, and what the candidate will learn…"></textarea></div>
      <div class="form-field"><label class="form-label">Contact Email *</label><input class="form-input" id="ep-email" type="email" placeholder="recruiter@company.com"></div>
      <div class="form-field"><label class="form-label">Company Website</label><input class="form-input" id="ep-website" placeholder="https://www.company.com"></div>
      <button class="btn btn-p" style="width:100%;padding:0.75rem;font-family:'Orbitron',sans-serif;font-size:0.85rem" onclick="submitJob()">Post Opportunity to KsTU Students</button>
      <div id="ep-msg" style="min-height:1.2rem;margin-top:0.6rem;text-align:center;font-size:0.8rem"></div>
    </div>
    <!-- Why Partner -->
    <div>
      <div class="gc green" style="margin-bottom:1rem">
        <div class="sh"><h2>Why Recruit from KsTU?</h2><div class="sh-line"></div></div>
        <div style="display:flex;flex-direction:column;gap:0.65rem;font-size:0.83rem;line-height:1.6">
          <div style="display:flex;gap:0.6rem"><span style="color:#34d399;flex-shrink:0">✓</span><span><strong>2,841 active students</strong> across 7 faculties — Engineering, Technology, Business, Arts, Sciences</span></div>
          <div style="display:flex;gap:0.6rem"><span style="color:#34d399;flex-shrink:0">✓</span><span>KsTU graduates are known for strong <strong>practical and technical skills</strong></span></div>
          <div style="display:flex;gap:0.6rem"><span style="color:#34d399;flex-shrink:0">✓</span><span>Located in <strong>Kumasi</strong> — Ghana's second-largest city and industrial hub</span></div>
          <div style="display:flex;gap:0.6rem"><span style="color:#34d399;flex-shrink:0">✓</span><span>Direct connection — no recruitment agency fees</span></div>
          <div style="display:flex;gap:0.6rem"><span style="color:#34d399;flex-shrink:0">✓</span><span>Listings reviewed within <strong>24 hours</strong></span></div>
          <div style="display:flex;gap:0.6rem"><span style="color:#34d399;flex-shrink:0">✓</span><span>All listings are <strong>free</strong> for registered employers</span></div>
        </div>
      </div>
      <div class="gc">
        <div class="sh"><h2>Posted Opportunities</h2><div class="sh-line"></div></div>
        <div id="employer-posted-list">
          <div style="font-size:0.82rem;color:#334155;text-align:center;padding:1rem">No opportunities posted yet from this session.</div>
        </div>
      </div>
    </div>
  </div>
</div>

<!-- ===== JOB DETAIL MODAL ===== -->
<div class="modal-bg" id="job-modal">
  <div class="modal">
    <div class="modal-header">
      <button class="modal-close" onclick="closeJobModal()">✕</button>
      <div style="display:flex;align-items:center;gap:0.875rem;flex-wrap:wrap">
        <div class="company-logo" id="jm-logo" style="background:rgba(59,130,246,0.15);border-color:rgba(59,130,246,0.3)">🏢</div>
        <div>
          <div style="font-family:'Orbitron',sans-serif;font-size:1rem;font-weight:700;line-height:1.3" id="jm-role"></div>
          <div style="font-size:0.82rem;color:#94a3b8;margin-top:3px" id="jm-company"></div>
          <div style="display:flex;gap:0.4rem;flex-wrap:wrap;margin-top:0.5rem" id="jm-badges"></div>
        </div>
      </div>
    </div>
    <div class="modal-body">
      <div class="g2" style="gap:0.75rem;margin-bottom:1rem">
        <div class="gc" style="padding:0.75rem"><div style="font-size:0.68rem;color:#94a3b8;text-transform:uppercase;letter-spacing:0.08em;margin-bottom:3px">Pay / Salary</div><div style="font-size:0.88rem;font-weight:600;color:#34d399" id="jm-pay"></div></div>
        <div class="gc" style="padding:0.75rem"><div style="font-size:0.68rem;color:#94a3b8;text-transform:uppercase;letter-spacing:0.08em;margin-bottom:3px">Location</div><div style="font-size:0.88rem;font-weight:600" id="jm-location"></div></div>
        <div class="gc" style="padding:0.75rem"><div style="font-size:0.68rem;color:#94a3b8;text-transform:uppercase;letter-spacing:0.08em;margin-bottom:3px">Deadline</div><div style="font-size:0.88rem;font-weight:600;color:#fca5a5" id="jm-deadline"></div></div>
        <div class="gc" style="padding:0.75rem"><div style="font-size:0.68rem;color:#94a3b8;text-transform:uppercase;letter-spacing:0.08em;margin-bottom:3px">Match Score</div><div style="font-size:0.88rem;font-weight:600;color:#c4b5fd" id="jm-match"></div></div>
      </div>
      <div class="gc blue" style="margin-bottom:1rem;padding:0.875rem">
        <div style="font-size:0.72rem;color:#93c5fd;text-transform:uppercase;letter-spacing:0.1em;margin-bottom:0.4rem">About this Role</div>
        <div style="font-size:0.85rem;line-height:1.7" id="jm-desc"></div>
      </div>
      <div style="margin-bottom:1rem">
        <div style="font-size:0.72rem;color:#94a3b8;text-transform:uppercase;letter-spacing:0.08em;margin-bottom:0.5rem">What You'll Do</div>
        <div id="jm-responsibilities"></div>
      </div>
      <div style="margin-bottom:1rem">
        <div style="font-size:0.72rem;color:#94a3b8;text-transform:uppercase;letter-spacing:0.08em;margin-bottom:0.5rem">Requirements</div>
        <div id="jm-requirements"></div>
      </div>
      <div style="margin-bottom:1rem">
        <div style="font-size:0.72rem;color:#94a3b8;text-transform:uppercase;letter-spacing:0.08em;margin-bottom:0.5rem">Skills & KsTU Courses</div>
        <div id="jm-skills"></div>
      </div>
      <div class="gc" style="margin-bottom:1rem;padding:0.75rem">
        <div style="font-size:0.72rem;color:#94a3b8;text-transform:uppercase;letter-spacing:0.08em;margin-bottom:0.4rem">About the Company</div>
        <div style="font-size:0.83rem;line-height:1.6" id="jm-about"></div>
      </div>
      <!-- DEADLINE COUNTDOWN -->
      <div class="gc gold" id="jm-countdown-box" style="margin-bottom:1rem;padding:0.875rem;text-align:center"></div>
      <!-- REFERRAL SYSTEM -->
      <div class="gc purple" id="jm-referral-box" style="margin-bottom:1rem;padding:0.875rem;display:none">
        <div style="display:flex;align-items:flex-start;gap:0.65rem">
          <span style="font-size:1.3rem;flex-shrink:0">🤝</span>
          <div style="flex:1">
            <div style="font-size:0.85rem;font-weight:600;margin-bottom:0.3rem">Get Referred — Skip the Queue</div>
            <div style="font-size:0.78rem;color:#94a3b8;margin-bottom:0.6rem;line-height:1.6" id="jm-referral-text"></div>
            <button class="btn btn-gold" style="font-size:0.75rem;padding:0.4rem 0.9rem" id="jm-referral-btn">Request Referral</button>
          </div>
        </div>
      </div>
      <!-- Apply Form -->
      <div id="apply-form-section">
        <div class="sh"><h2>Apply Now</h2><div class="sh-line"></div></div>
        <div class="form-field"><label class="form-label">Full Name *</label><input class="form-input" id="apply-name" placeholder="Your full name"></div>
        <div class="form-field"><label class="form-label">Email Address *</label><input class="form-input" id="apply-email" type="email" placeholder="your@email.com"></div>
        <div class="form-field"><label class="form-label">Phone Number</label><input class="form-input" id="apply-phone" placeholder="+233 XX XXX XXXX"></div>
        <div class="form-field"><label class="form-label">KsTU Programme</label><input class="form-input" id="apply-prog" placeholder="e.g. BTech Computer Technology, Level 300"></div>
        <div class="form-field"><label class="form-label">Cover Letter / Why You're a Good Fit *</label><textarea class="form-input" id="apply-cover" rows="4" placeholder="Tell the employer why you're interested and what makes you suitable for this role…"></textarea></div>
        <div class="form-field"><label class="form-label">Portfolio / LinkedIn URL (optional)</label><input class="form-input" id="apply-portfolio" placeholder="https://linkedin.com/in/yourname or GitHub link"></div>
        <div class="form-field"><label class="form-label">Referral Code (optional)</label><input class="form-input" id="apply-referral" placeholder="Enter referral code if you have one"></div>
        <div id="apply-msg" style="min-height:1rem;font-size:0.78rem;text-align:center;margin-bottom:0.5rem"></div>
      </div>
      <div id="applied-confirmation" style="display:none" class="gc green" style="padding:0.875rem;text-align:center">
        <div style="font-size:1.5rem;margin-bottom:0.4rem">🎉</div>
        <div style="font-weight:600;font-size:0.9rem;margin-bottom:0.3rem">Application Submitted!</div>
        <div style="font-size:0.8rem;color:#94a3b8" id="applied-confirmation-text">Your application has been sent to the employer. They will contact you at your email address. Good luck!</div>
      </div>
    </div>
    <div class="modal-footer" id="jm-footer"></div>
  </div>
</div>

<!-- ===== EMPLOYER DETAIL MODAL ===== -->
<div class="modal-bg" id="emp-modal">
  <div class="modal">
    <div class="modal-header">
      <button class="modal-close" onclick="document.getElementById('emp-modal').classList.remove('open')">✕</button>
      <div style="display:flex;align-items:center;gap:0.875rem">
        <div style="width:52px;height:52px;border-radius:12px;display:flex;align-items:center;justify-content:center;font-size:1.5rem;background:rgba(59,130,246,0.15);border:1px solid rgba(59,130,246,0.3)" id="em-logo"></div>
        <div>
          <div style="font-family:'Orbitron',sans-serif;font-size:1rem;font-weight:700" id="em-name"></div>
          <div style="font-size:0.8rem;color:#94a3b8;margin-top:3px" id="em-sector"></div>
        </div>
      </div>
    </div>
    <div class="modal-body">
      <div class="gc blue" style="padding:0.875rem;margin-bottom:1rem"><div style="font-size:0.85rem;line-height:1.7" id="em-about"></div></div>
      <div class="g2" style="gap:0.75rem;margin-bottom:1rem">
        <div class="gc" style="padding:0.75rem"><div style="font-size:0.68rem;color:#94a3b8;text-transform:uppercase;letter-spacing:0.08em;margin-bottom:3px">Location</div><div style="font-size:0.85rem;font-weight:500" id="em-location"></div></div>
        <div class="gc" style="padding:0.75rem"><div style="font-size:0.68rem;color:#94a3b8;text-transform:uppercase;letter-spacing:0.08em;margin-bottom:3px">Open Roles at KsTU</div><div style="font-size:0.85rem;font-weight:500;color:#60c8ff" id="em-open-roles"></div></div>
      </div>
      <div class="sh"><h2>Open Opportunities</h2><div class="sh-line"></div></div>
      <div id="em-jobs-list"></div>
      <div class="sh" style="margin-top:1rem"><h2>Relevant KsTU Programmes</h2><div class="sh-line"></div></div>
      <div id="em-programmes" style="display:flex;gap:0.4rem;flex-wrap:wrap"></div>
    </div>
    <div class="modal-footer">
      <button class="btn btn-o" style="flex:1" onclick="document.getElementById('emp-modal').classList.remove('open')">Close</button>
      <button class="btn btn-p" style="flex:2" id="em-website-btn">🌐 Visit Company Website</button>
    </div>
  </div>
</div>

<div id="notif-popup" style="display:none" class="notif"></div>

<script>
// ===== USER =====
const urlParams=new URLSearchParams(location.search);
const urlUser=urlParams.get('u');
function getUsers(){try{return JSON.parse(localStorage.getItem('campusiq_users')||'[]')}catch{return[]}}
let currentUser=null;
if(urlUser) currentUser=getUsers().find(u=>u.email===urlUser)||null;
if(!currentUser){const le=localStorage.getItem('campusiq_last_user');if(le)currentUser=getUsers().find(u=>u.email===le)||null;}
const myKey=currentUser?currentUser.email:'guest';
if(currentUser) document.getElementById('nav-user').textContent=currentUser.name.split(' ')[0];

// ===== STORAGE =====
function getJobData(){try{return JSON.parse(localStorage.getItem('campusiq_jobs_'+myKey)||'{}')}catch{return{}}}
function saveJobData(d){localStorage.setItem('campusiq_jobs_'+myKey,JSON.stringify(d))}
function getPostedJobs(){try{return JSON.parse(localStorage.getItem('campusiq_posted_jobs')||'[]')}catch{return[]}}
function savePostedJobs(j){localStorage.setItem('campusiq_posted_jobs',JSON.stringify(j))}

// ===== SECTION NAV =====
function showSec(id,idx){
  document.querySelectorAll('.section').forEach(s=>s.classList.remove('active'));
  document.getElementById('sec-'+id).classList.add('active');
  document.querySelectorAll('.nav-tab').forEach((t,i)=>t.classList.toggle('active',i===idx));
  if(id==='jobs'){renderJobs();setTimeout(checkDeadlineReminders,50);}
  if(id==='courses-jobs')renderCourseJobs();
  if(id==='employers')renderEmployers();
  if(id==='my-applications')renderMyApplications();
  if(id==='skills')renderSkillGapSetup();
  if(id==='cv')renderCVDataPreview();
  if(id==='alumni')renderAlumni();
  if(id==='insights')renderInsights();
  if(id==='portfolio')renderPortfolio();
  if(id==='employer-portal')renderEmployerPosted();
}

// ===== FULL JOB DATA =====
const JOBS=[
  // TECH / COMPUTER TECHNOLOGY
  {id:'j01',company:'Vodafone Ghana',logo:'📡',role:'Software Engineering Intern',type:'internship',sector:'telecom',location:'Accra',pay:'GHS 1,200/mo',deadline:'July 15, 2026',match:97,courses:['CPT 301','CPT 201','CPT 305'],tags:['Python','React','REST APIs','Git'],description:'Join Vodafone Ghana\'s technology team as a Software Engineering Intern. You will work alongside experienced engineers building customer-facing applications and internal systems used by millions of Ghanaians.',responsibilities:['Build and maintain web applications using React and Node.js','Write and test REST APIs','Participate in code reviews and agile sprint planning','Collaborate with the UX team on new product features'],requirements:['Level 300+ in Computer Technology, Software Engineering or related','Basic knowledge of JavaScript or Python','Understanding of web development fundamentals','Good communication skills'],about:'Vodafone Ghana is one of Ghana\'s leading telecommunications companies, serving over 8 million customers. Their technology team builds digital products for mobile money, e-commerce, and connectivity.',website:'https://www.vodafone.com.gh'},

  {id:'j02',company:'MTN Ghana',logo:'🟡',role:'Data Analytics Intern',type:'internship',sector:'telecom',location:'Accra',pay:'GHS 1,000/mo',deadline:'July 20, 2026',match:92,courses:['DSC 201','CPT 305','MAT 201'],tags:['SQL','Python','Power BI','Excel'],description:'MTN Ghana is looking for a Data Analytics Intern to join their Business Intelligence team. You will analyse large datasets from across MTN\'s mobile network and financial services to generate insights that drive strategic decisions.',responsibilities:['Query and analyse large datasets using SQL and Python','Build dashboards in Power BI for management reporting','Identify trends in customer behaviour and network performance','Present findings to senior team members'],requirements:['Level 200+ in Data Science, Statistics, Computer Technology or related','Proficiency in SQL and Excel','Exposure to Python for data analysis','Strong analytical mindset'],about:'MTN Ghana is Ghana\'s largest mobile network operator with over 26 million subscribers. They are leaders in mobile money (MoMo) and digital financial services across Ghana.',website:'https://www.mtn.com.gh'},

  {id:'j03',company:'AirtelTigo Ghana',logo:'🔴',role:'Network Engineering Intern',type:'internship',sector:'telecom',location:'Kumasi',pay:'GHS 900/mo',deadline:'July 10, 2026',match:85,courses:['EEE 301','CPT 101'],tags:['Networking','Linux','Network Monitoring','Cisco'],description:'AirtelTigo Ghana offers an exciting internship in their Network Operations Centre in Kumasi. Work with the team maintaining Ghana\'s mobile network infrastructure.',responsibilities:['Monitor network performance using NOC tools','Assist with site maintenance and troubleshooting','Document network incidents and resolutions','Support the rollout of 4G/5G infrastructure'],requirements:['Level 200+ in Electrical/Electronic Engineering, Computer Technology or Telecoms','Basic understanding of networking protocols','Willingness to do field visits','Valid Ghana ID'],about:'AirtelTigo is Ghana\'s third-largest telecom operator, formed from the merger of Airtel and Tigo. They serve over 8 million customers across Ghana.',website:'https://www.airteltigo.com.gh'},

  {id:'j04',company:'Hubtel',logo:'🛍',role:'Junior Software Developer',type:'fulltime',sector:'tech',location:'Accra',pay:'GHS 3,500–5,000/mo',deadline:'July 31, 2026',match:94,courses:['CPT 201','CPT 301','CPT 305'],tags:['Java','Python','APIs','Mobile Dev'],description:'Hubtel builds Ghana\'s leading payment and commerce platform. We\'re looking for a Junior Software Developer to join our growing engineering team and help us build products used by thousands of Ghanaian businesses.',responsibilities:['Develop backend APIs and microservices','Work on the Hubtel mobile app (Android/iOS)','Collaborate on payment system integrations','Write unit tests and documentation'],requirements:['Degree or final year in Computer Technology, Software Engineering or equivalent','Proficiency in Java, Python or Kotlin','Understanding of REST APIs and databases','Portfolio or GitHub projects are a plus'],about:'Hubtel is Ghana\'s most-used payments and commerce platform, processing billions of cedis in transactions annually. They power payments, invoicing, and e-commerce for businesses across Ghana.',website:'https://www.hubtel.com'},

  {id:'j05',company:'Rancard Solutions',logo:'📱',role:'AI/ML Engineer Intern',type:'internship',sector:'tech',location:'Accra / Remote',pay:'GHS 1,500/mo',deadline:'Aug 5, 2026',match:91,courses:['CPT 305','DSC 201','CPT 301'],tags:['Python','TensorFlow','NLP','Machine Learning'],description:'Rancard is building AI-powered products for African markets. Join our AI team and work on real machine learning models that impact millions of users.',responsibilities:['Train and evaluate ML models for text and speech','Work on NLP pipelines for Ghanaian languages','Integrate models into production via REST APIs','Write technical documentation'],requirements:['Level 300+ in AI, Computer Technology or Data Science','Strong Python skills (NumPy, Pandas, scikit-learn)','Understanding of ML model training and evaluation','Passion for applying AI to African problems'],about:'Rancard Solutions is a Ghanaian technology company specialising in digital engagement, mobile messaging, and AI products for emerging markets.',website:'https://www.rancard.com'},

  {id:'j06',company:'mPharma',logo:'💊',role:'Data Analyst Intern',type:'internship',sector:'health',location:'Accra',pay:'GHS 1,100/mo',deadline:'July 25, 2026',match:83,courses:['DSC 201','MAT 201','CPT 101'],tags:['SQL','Excel','Tableau','Python'],description:'mPharma uses data to improve access to affordable medicines across Africa. Join their analytics team and help analyse pharmaceutical supply chain and patient data.',responsibilities:['Analyse sales and inventory data across pharmacy network','Build reports and visualisations for the operations team','Identify cost-saving opportunities in the supply chain','Support the research team with data collection'],requirements:['Level 200+ in Data Science, Statistics, Health Sciences or Business','Strong Excel and SQL skills','Attention to detail','Interest in healthcare or public health'],about:'mPharma is a Ghanaian health tech company operating across 9 African countries, managing over 300 pharmacies and making medicines affordable and accessible.',website:'https://www.mpharma.com'},

  // FINANCE / BANKING
  {id:'j07',company:'Stanbic Bank Ghana',logo:'🏦',role:'IT Graduate Trainee',type:'graduate',sector:'finance',location:'Accra',pay:'GHS 2,800/mo',deadline:'July 18, 2026',match:88,courses:['CPT 201','CPT 101','FIN 201'],tags:['Banking Tech','Networking','IT Support','Security'],description:'Stanbic Bank\'s IT Graduate Trainee Programme is a 12-month rotational programme exposing you to core banking technology, cybersecurity, and digital transformation.',responsibilities:['Rotate across IT infrastructure, cybersecurity, and application teams','Support the implementation of core banking system upgrades','Assist with IT helpdesk and user support','Participate in the bank\'s digital transformation projects'],requirements:['Degree or final year in Computer Technology, Information Technology or Engineering','Understanding of networking and IT infrastructure','Strong problem-solving skills','Professional attitude and presentation'],about:'Stanbic Bank Ghana is a leading commercial bank, part of Standard Bank Group — Africa\'s largest bank by assets. They serve individuals, businesses, and institutions across Ghana.',website:'https://www.stanbicbank.com.gh'},

  {id:'j08',company:'GCB Bank',logo:'🇬🇭',role:'Business Analyst Intern',type:'internship',sector:'finance',location:'Kumasi',pay:'GHS 900/mo',deadline:'July 12, 2026',match:79,courses:['FIN 201','MKT 301','DSC 201'],tags:['Excel','PowerPoint','Banking','Business Analysis'],description:'GCB Bank is the largest Ghanaian-owned bank. Join their business analysis team in Kumasi and contribute to process improvement and strategic projects.',responsibilities:['Analyse bank operations and identify improvement opportunities','Prepare business reports and presentations for management','Support the team in market research and competitor analysis','Assist with customer segment analysis'],requirements:['Level 200+ in Banking & Finance, Business Administration or related','Strong Excel and PowerPoint skills','Analytical thinking','Interest in banking and financial services'],about:'GCB Bank is Ghana\'s largest domestic bank with over 180 branches nationwide, serving over 3.5 million customers. They are a key pillar of Ghana\'s financial system.',website:'https://www.gcbbank.com.gh'},

  {id:'j09',company:'Ecobank Ghana',logo:'🌍',role:'Digital Banking Intern',type:'internship',sector:'finance',location:'Accra',pay:'GHS 1,000/mo',deadline:'Aug 1, 2026',match:81,courses:['FIN 201','MKT 301','CPT 101'],tags:['Digital Payments','Mobile Money','UX Research','Customer Service'],description:'Ecobank\'s Digital Banking team is transforming how Ghanaians access financial services. Join the team driving adoption of Ecobank\'s mobile app and digital products.',responsibilities:['Research customer experience with digital banking products','Support campaigns to drive app downloads and usage','Analyse customer feedback and digital channel data','Assist with UX testing of new product features'],requirements:['Level 200+ in Banking & Finance, Marketing or Computer Technology','Interest in fintech and digital payments','Good communication and research skills','Smartphone proficiency'],about:'Ecobank Ghana is part of Ecobank Transnational, Africa\'s leading pan-African bank with presence in 35 countries. In Ghana, they serve retail, SME, and corporate customers.',website:'https://www.ecobank.com/gh'},

  // ENERGY
  {id:'j10',company:'Ghana Grid Company (GRIDCo)',logo:'⚡',role:'Electrical Engineering Intern',type:'internship',sector:'energy',location:'Kumasi / Tema',pay:'GHS 850/mo',deadline:'July 8, 2026',match:93,courses:['EEE 301','EEE201','MCH 201'],tags:['Power Systems','AutoCAD','MATLAB','Electrical'],description:'GRIDCo operates Ghana\'s national electricity transmission system. Join their engineering team and gain real-world experience with Ghana\'s power grid infrastructure.',responsibilities:['Assist with inspection and maintenance of transmission equipment','Use AutoCAD for electrical drawings and documentation','Support power system analysis using MATLAB/PSCAD','Attend site visits to substations across Ashanti Region'],requirements:['Level 200+ in Electrical/Electronic Engineering','Understanding of power systems fundamentals','AutoCAD basics advantageous','Willing to travel to sites within Ashanti Region'],about:'GRIDCo (Ghana Grid Company) owns and operates the national electricity transmission system, delivering power from generation plants to distribution companies across Ghana.',website:'https://www.gridcogh.com'},

  {id:'j11',company:'Electricity Company of Ghana (ECG)',logo:'🔌',role:'Graduate Electrical Engineer',type:'graduate',sector:'energy',location:'Kumasi',pay:'GHS 2,500/mo',deadline:'July 30, 2026',match:90,courses:['EEE 301','MCH 201'],tags:['Power Distribution','AutoCAD','Project Management','Field Engineering'],description:'ECG is hiring Graduate Electrical Engineers to join their Ashanti Region team. This role involves managing power distribution networks and infrastructure projects across Kumasi and surrounding areas.',responsibilities:['Manage maintenance of 11kV and 33kV distribution networks','Oversee installation of transformers and switching equipment','Coordinate with construction teams on electrification projects','Investigate and resolve power outages and faults'],requirements:['BSc/BTech in Electrical Engineering (completed or final year)','Strong understanding of power distribution systems','Valid driver\'s licence','Willingness to do field work'],about:'ECG is Ghana\'s main electricity distribution company, supplying power to homes and businesses across southern Ghana. They manage the last-mile connection of electricity to over 4 million customers.',website:'https://www.ecgonline.info'},

  // CONSTRUCTION
  {id:'j12',company:'Micheletti & Co.',logo:'🏗',role:'Civil Engineering Intern',type:'internship',sector:'construction',location:'Kumasi',pay:'GHS 800/mo',deadline:'July 15, 2026',match:88,courses:['EEE 301'],tags:['AutoCAD','Civil Engineering','Site Management','Surveying'],description:'Micheletti is one of Ghana\'s leading construction companies. Based in Kumasi, they offer a practical internship where you will work directly on live construction projects.',responsibilities:['Assist site engineers with daily site management activities','Read and interpret engineering drawings','Conduct site surveys and measurements','Prepare site reports and documentation'],requirements:['Level 200+ in Civil Engineering or Building Technology','AutoCAD skills beneficial','Physical fitness for site work','Safety-conscious attitude'],about:'Micheletti & Co. is a Ghanaian construction company with over 60 years of experience, delivering major infrastructure projects including roads, bridges, and buildings across Ghana.',website:'https://www.micheletti.com.gh'},

  {id:'j13',company:'Regimanuel Gray',logo:'🏘',role:'Estate Management Trainee',type:'graduate',sector:'construction',location:'Accra / Kumasi',pay:'GHS 2,200/mo',deadline:'Aug 10, 2026',match:85,courses:['CPT 101'],tags:['Estate Management','Property Valuation','Real Estate','Client Relations'],description:'Regimanuel Gray is hiring Estate Management Trainees to assist with property sales, valuations, and facility management across their residential and commercial developments.',responsibilities:['Assist with property valuations and market research','Support sales team in marketing properties to clients','Manage facility maintenance requests for existing developments','Prepare property management reports'],requirements:['Degree in Estate Management, Facility Management or related','Knowledge of Ghana real estate market','Strong interpersonal and communication skills','Valid driver\'s licence advantageous'],about:'Regimanuel Gray is one of Ghana\'s most reputable real estate developers, building quality residential estates and commercial properties since 1985.',website:'https://www.regimanuelgray.com'},

  // MARKETING
  {id:'j14',company:'Melcom Ghana',logo:'🛒',role:'Digital Marketing Intern',type:'internship',sector:'marketing',location:'Kumasi',pay:'GHS 800/mo',deadline:'July 20, 2026',match:82,courses:['MKT 301','MKT 201'],tags:['Social Media','Content Creation','Google Ads','Photography'],description:'Melcom is modernising its marketing strategy and looking for a creative Digital Marketing Intern to manage social media content, run digital campaigns, and grow their online presence.',responsibilities:['Create content for Facebook, Instagram, and TikTok','Manage Google Ads campaigns for product promotions','Analyse social media performance and write weekly reports','Support in-store photography and videography'],requirements:['Level 200+ in Marketing, Communications or related','Active social media user with content creation skills','Basic knowledge of Google Ads or Meta Ads Manager','Creative eye and attention to detail'],about:'Melcom Ghana is the country\'s largest retail chain with over 45 stores nationwide, selling electronics, home goods, clothing, and more to millions of Ghanaian families.',website:'https://www.melcom.com'},

  {id:'j15',company:'Accra Mall / Stanbrite Properties',logo:'🏬',role:'Marketing Graduate Trainee',type:'graduate',sector:'marketing',location:'Accra',pay:'GHS 2,000/mo',deadline:'Aug 5, 2026',match:78,courses:['MKT 301','FIN 201'],tags:['Retail Marketing','Event Management','Brand Management','CRM'],description:'Join the marketing team at Accra Mall and help drive footfall, retailer partnerships, and brand campaigns for one of Ghana\'s premier shopping destinations.',responsibilities:['Plan and execute in-mall events and activations','Manage relationships with retail tenants for joint marketing','Analyse customer data and footfall patterns','Coordinate digital and print marketing campaigns'],requirements:['Degree in Marketing, Business Administration or related','Creative thinker with strong communication skills','Interest in retail and experiential marketing','MS Office proficiency'],about:'Accra Mall is Ghana\'s premier retail and lifestyle destination, hosting over 60 local and international brands across 22,000m² in the heart of Accra.',website:'https://www.accramall.com'},

  // HEALTHCARE
  {id:'j16',company:'Komfo Anokye Teaching Hospital (KATH)',logo:'🏥',role:'Medical Lab Technology Intern',type:'internship',sector:'health',location:'Kumasi',pay:'GHS 750/mo',deadline:'July 5, 2026',match:95,courses:['MLT 301'],tags:['Haematology','Clinical Chemistry','Laboratory','Quality Control'],description:'KATH is Ghana\'s second-largest public hospital and the main teaching hospital for the Ashanti Region. Join their laboratory team for a comprehensive clinical attachment.',responsibilities:['Perform haematological investigations including FBC and differentials','Assist with blood banking — typing, crossmatching, and transfusions','Conduct clinical chemistry tests under supervision','Learn quality control procedures and laboratory management'],requirements:['Final year or completed MLT 301 or equivalent','Strong attention to detail','Willingness to work shift hours','Professional conduct in clinical settings'],about:'Komfo Anokye Teaching Hospital (KATH) is Ghana\'s second-largest and most advanced hospital, located in Kumasi. It serves as a referral centre for the Ashanti, Brong-Ahafo, Northern, and Upper regions.',website:'https://www.kathhsp.org'},

  {id:'j17',company:'Global Med Ghana',logo:'💉',role:'Health Data Analyst',type:'fulltime',sector:'health',location:'Accra / Remote',pay:'GHS 3,000/mo',deadline:'July 28, 2026',match:86,courses:['DSC 201','MLT 301','MAT 201'],tags:['Health Data','SQL','R','Epidemiology'],description:'Global Med Ghana is building data systems for Ghana\'s healthcare sector. We need a Health Data Analyst to manage patient data, analyse health outcomes, and support evidence-based decision making.',responsibilities:['Collect, clean, and analyse health datasets from partner hospitals','Build dashboards for hospital management and MOH reporting','Conduct epidemiological analyses and produce reports','Support health system strengthening with data insights'],requirements:['Degree in Data Science, Statistics, Medical Lab Technology or Public Health','Proficiency in SQL and R or Python','Understanding of Ghanaian health system','Experience with health data preferred'],about:'Global Med Ghana is a health technology company partnering with hospitals, clinics, and the Ghana Health Service to digitise and improve healthcare delivery.',website:'https://www.globalmedghana.com'},

  // FASHION / CREATIVE
  {id:'j18',company:'Kente House Ghana',logo:'🎨',role:'Fashion Design Intern',type:'internship',sector:'tech',location:'Kumasi',pay:'GHS 700/mo',deadline:'July 30, 2026',match:88,courses:['FDT 201'],tags:['Garment Construction','Pattern Making','Kente','Fashion Design'],description:'Kente House Ghana creates modern Ghanaian fashion for local and international markets. Join our design studio in Kumasi as a Fashion Design Intern and work on collections that celebrate Ghanaian heritage.',responsibilities:['Assist lead designers with pattern drafting and garment construction','Work with Kente and Kaba fabrics to create contemporary designs','Support production during collections and trade fairs','Assist with photoshoots and lookbooks'],requirements:['Level 200+ in Fashion Design and Technology or related','Sewing machine proficiency','Knowledge of Ghanaian textiles — Kente, Batik, Kaba','Portfolio of previous work required'],about:'Kente House Ghana is a premium Ghanaian fashion label combining traditional Kente weaving with modern silhouettes. They export to the UK, USA, and across West Africa.',website:'https://www.kentehouseghana.com'},

  {id:'j19',company:'Woodin Ghana',logo:'🪡',role:'Textile & Design Graduate',type:'graduate',sector:'tech',location:'Accra',pay:'GHS 2,200/mo',deadline:'Aug 15, 2026',match:84,courses:['FDT 201'],tags:['Textile Design','Pattern Development','Manufacturing','Quality Control'],description:'Woodin Ghana, part of Vlisco Group, is hiring a Textile and Design Graduate to work in their product development and quality control team.',responsibilities:['Assist with pattern and textile design for new collections','Monitor fabric quality and production standards','Work with local weavers and print manufacturers','Support export documentation for international shipments'],requirements:['Degree in Fashion Design, Textile Design or Garment Technology','Strong knowledge of fabric construction and printing','Attention to detail and quality standards','Computer-aided design (CAD) skills beneficial'],about:'Woodin Ghana is one of Africa\'s most iconic textile brands, producing vibrant African print fabrics sold across West Africa and internationally, with their production and creative team based in Ghana.',website:'https://www.woodin.com'},

  // REMOTE / INTERNATIONAL
  {id:'j20',company:'Andela',logo:'🌐',role:'Junior Software Engineer (Remote)',type:'fulltime',sector:'tech',location:'Remote (Ghana)',pay:'USD 800–1,200/mo',deadline:'Aug 31, 2026',match:89,courses:['CPT 201','CPT 301','CPT 305'],tags:['JavaScript','React','Node.js','Remote Work'],description:'Andela connects African software engineers with global tech companies. Selected engineers work remotely on international products while remaining in Ghana.',responsibilities:['Work on international software products as part of a global team','Write clean, well-documented code','Participate in daily standups and sprint reviews','Collaborate across time zones with international teammates'],requirements:['Strong skills in JavaScript (React or Node.js)','Portfolio or GitHub with real projects','Excellent written English communication','Reliable internet connection'],about:'Andela is a global talent marketplace connecting African engineers with tech companies worldwide. They have placed thousands of African engineers in top international companies.',website:'https://www.andela.com'},
];

// ===== ENRICH JOBS: deadline dates + referral data =====
function parseDeadline(str){
  // Parses formats like "July 15, 2026"
  const d=new Date(str);
  return isNaN(d.getTime())?null:d;
}
JOBS.forEach(j=>{
  j.deadlineDate=parseDeadline(j.deadline);
  // Referral available for higher-match, well-known companies (simulated alumni referral network)
  j.referralAvailable=(j.match||0)>=85;
});

// ===== ALUMNI REFERRAL POOL — maps company to an alumni who can refer =====
const REFERRAL_POOL={
  'Vodafone Ghana':{alumniName:'Kwabena Owusu',alumniRole:'Senior Software Engineer',gradYear:2021},
  'MTN Ghana':{alumniName:'Adwoa Sarpong',alumniRole:'Data Analytics Lead',gradYear:2019},
  'Hubtel':{alumniName:'Yaw Antwi',alumniRole:'Backend Engineer',gradYear:2022},
  'Rancard Solutions':{alumniName:'Efua Mensah',alumniRole:'ML Engineer',gradYear:2020},
  'GRIDCo':{alumniName:'Kojo Asante',alumniRole:'Power Systems Engineer',gradYear:2018},
  'ECG (Electricity Co. of Ghana)':{alumniName:'Kojo Asante',alumniRole:'Power Systems Engineer',gradYear:2018},
  'Stanbic Bank Ghana':{alumniName:'Abena Frimpong',alumniRole:'IT Business Analyst',gradYear:2020},
  'Andela':{alumniName:'Kwame Darko',alumniRole:'Full Stack Engineer',gradYear:2021},
  'Komfo Anokye Teaching Hospital (KATH)':{alumniName:'Akosua Boateng',alumniRole:'Senior Lab Technologist',gradYear:2017},
  'Kente House Ghana':{alumniName:'Ama Asantewaa',alumniRole:'Lead Fashion Designer',gradYear:2019},
};


const COURSE_CAREERS=[
  {courseCode:'CPT 301',courseName:'Data Structures & Algorithms',icon:'⚙️',colour:'rgba(6,182,212,0.1)',borderColour:'rgba(6,182,212,0.3)',roles:['Software Developer','Backend Engineer','Systems Programmer','Algorithm Specialist'],companies:['Hubtel','Rancard','Andela','MTN Ghana','Vodafone Ghana'],salaryRange:'GHS 3,000–8,000/mo',jobIds:['j01','j04','j05','j20']},
  {courseCode:'CPT 305',courseName:'Artificial Intelligence & ML',icon:'🤖',colour:'rgba(139,92,246,0.1)',borderColour:'rgba(139,92,246,0.3)',roles:['AI/ML Engineer','Data Scientist','NLP Developer','Research Analyst'],companies:['Rancard Solutions','mPharma','Global Med Ghana','Andela'],salaryRange:'GHS 4,000–10,000/mo',jobIds:['j02','j05','j06','j17','j20']},
  {courseCode:'DSC 201',courseName:'Statistics for Data Science',icon:'📊',colour:'rgba(59,130,246,0.1)',borderColour:'rgba(59,130,246,0.3)',roles:['Data Analyst','Business Intelligence Analyst','Research Analyst','Statistical Consultant'],companies:['MTN Ghana','mPharma','Ecobank','Global Med Ghana'],salaryRange:'GHS 2,500–6,000/mo',jobIds:['j02','j06','j09','j17']},
  {courseCode:'EEE 301',courseName:'Power Systems Engineering',icon:'⚡',colour:'rgba(245,158,11,0.1)',borderColour:'rgba(245,158,11,0.3)',roles:['Power Systems Engineer','Grid Engineer','Electrical Project Engineer','Energy Consultant'],companies:['GRIDCo','ECG','VRA','Amandi Energy'],salaryRange:'GHS 2,500–6,500/mo',jobIds:['j10','j11']},
  {courseCode:'MCH 201',courseName:'Robotics & Automation',icon:'🦾',colour:'rgba(139,92,246,0.1)',borderColour:'rgba(139,92,246,0.3)',roles:['Automation Engineer','Mechatronics Engineer','Control Systems Engineer','IoT Developer'],companies:['GRIDCo','ECG','Cocoa Processing Company','Kasapreko'],salaryRange:'GHS 2,800–7,000/mo',jobIds:['j10','j11']},
  {courseCode:'FIN 201',courseName:'Commercial Banking & Finance',icon:'🏦',colour:'rgba(16,185,129,0.1)',borderColour:'rgba(16,185,129,0.3)',roles:['Banking Officer','Credit Analyst','Financial Analyst','Branch Manager'],companies:['Stanbic Bank','GCB Bank','Ecobank','Fidelity Bank','Absa Ghana'],salaryRange:'GHS 2,500–6,000/mo',jobIds:['j07','j08','j09']},
  {courseCode:'MKT 301',courseName:'Digital Marketing',icon:'📣',colour:'rgba(236,72,153,0.1)',borderColour:'rgba(236,72,153,0.3)',roles:['Digital Marketer','Social Media Manager','Brand Manager','E-commerce Manager'],companies:['Melcom Ghana','Accra Mall','MTN Ghana','Vodafone Ghana','Unilever Ghana'],salaryRange:'GHS 2,000–5,500/mo',jobIds:['j14','j15']},
  {courseCode:'FDT 201',courseName:'Garment Construction & Pattern Making',icon:'👗',colour:'rgba(236,72,153,0.1)',borderColour:'rgba(236,72,153,0.3)',roles:['Fashion Designer','Garment Technologist','Textile Designer','Production Manager'],companies:['Kente House Ghana','Woodin Ghana','Vlisco','Christie Brown'],salaryRange:'GHS 1,800–4,500/mo',jobIds:['j18','j19']},
  {courseCode:'MLT 301',courseName:'Haematology & Blood Banking',icon:'🔬',colour:'rgba(239,68,68,0.1)',borderColour:'rgba(239,68,68,0.3)',roles:['Medical Laboratory Scientist','Haematologist (Lab)','Blood Bank Officer','Lab Manager'],companies:['KATH','Korle Bu Teaching Hospital','Ghana Health Service','Nyaho Medical Centre'],salaryRange:'GHS 2,000–5,000/mo',jobIds:['j16','j17']},
  {courseCode:'CPT 201',courseName:'OOP (Java)',icon:'☕',colour:'rgba(6,182,212,0.1)',borderColour:'rgba(6,182,212,0.3)',roles:['Java Developer','Mobile App Developer','Full Stack Developer','Software Engineer'],companies:['Hubtel','Vodafone Ghana','Stanbic Bank','Rancard','Andela'],salaryRange:'GHS 3,000–8,000/mo',jobIds:['j01','j04','j07','j20']},
  {courseCode:'MAT 201',courseName:'Calculus II',icon:'📐',colour:'rgba(59,130,246,0.1)',borderColour:'rgba(59,130,246,0.3)',roles:['Data Analyst','Quantitative Analyst','Financial Modeller','Research Scientist'],companies:['MTN Ghana','GCB Bank','mPharma','Global Med Ghana'],salaryRange:'GHS 2,500–5,500/mo',jobIds:['j02','j06','j17']},
];

// ===== EMPLOYERS =====
const EMPLOYERS=[
  {id:'e01',name:'Vodafone Ghana',logo:'📡',sector:'telecom',sectorLabel:'Telecommunications',location:'Accra',openRoles:3,programmes:['Computer Technology','Electrical Engineering','Business'],about:'Vodafone Ghana is a leading telecom, serving 8M+ customers. Their tech team builds digital products including mobile money, e-health, and enterprise solutions.',website:'https://www.vodafone.com.gh',jobIds:['j01']},
  {id:'e02',name:'MTN Ghana',logo:'🟡',sector:'telecom',sectorLabel:'Telecommunications',location:'Accra',openRoles:4,programmes:['Data Science','Computer Technology','Business'],about:'Ghana\'s largest mobile network with 26M+ subscribers. Leaders in mobile money (MoMo) and digital financial services.',website:'https://www.mtn.com.gh',jobIds:['j02']},
  {id:'e03',name:'Hubtel',logo:'🛍',sector:'tech',sectorLabel:'Fintech & Payments',location:'Accra',openRoles:5,programmes:['Computer Technology','Software Engineering','Business'],about:'Ghana\'s most-used payments platform, processing billions in transactions. Hubtel powers payments for thousands of Ghanaian businesses.',website:'https://www.hubtel.com',jobIds:['j04']},
  {id:'e04',name:'Rancard Solutions',logo:'📱',sector:'tech',sectorLabel:'AI & Digital Products',location:'Accra',openRoles:3,programmes:['Artificial Intelligence','Data Science','Computer Technology'],about:'Ghanaian tech company building AI-powered digital products for African markets including agriculture, health, and mobile.',website:'https://www.rancard.com',jobIds:['j05']},
  {id:'e05',name:'GRIDCo',logo:'⚡',sector:'energy',sectorLabel:'Energy & Utilities',location:'Accra / Kumasi',openRoles:6,programmes:['Electrical Engineering','Mechatronics','Civil Engineering'],about:'Ghana Grid Company operates Ghana\'s national electricity transmission system, delivering power to distribution companies across the country.',website:'https://www.gridcogh.com',jobIds:['j10']},
  {id:'e06',name:'ECG (Electricity Co. of Ghana)',logo:'🔌',sector:'energy',sectorLabel:'Energy & Utilities',location:'Kumasi',openRoles:8,programmes:['Electrical Engineering','Mechatronics'],about:'Ghana\'s main electricity distribution company, connecting power to over 4 million customers across southern Ghana.',website:'https://www.ecgonline.info',jobIds:['j11']},
  {id:'e07',name:'Stanbic Bank Ghana',logo:'🏦',sector:'finance',sectorLabel:'Banking & Finance',location:'Accra',openRoles:4,programmes:['Computer Technology','Banking & Finance','Business'],about:'Part of Standard Bank Group — Africa\'s largest bank. In Ghana, they serve retail, SME, and corporate clients.',website:'https://www.stanbicbank.com.gh',jobIds:['j07']},
  {id:'e08',name:'GCB Bank',logo:'🇬🇭',sector:'finance',sectorLabel:'Banking & Finance',location:'Kumasi / Accra',openRoles:5,programmes:['Banking & Finance','Business Administration','Data Science'],about:'Ghana\'s largest Ghanaian-owned bank with 180+ branches, serving over 3.5 million customers nationwide.',website:'https://www.gcbbank.com.gh',jobIds:['j08']},
  {id:'e09',name:'mPharma',logo:'💊',sector:'health',sectorLabel:'Health Technology',location:'Accra',openRoles:3,programmes:['Data Science','Health Sciences','Computer Technology'],about:'Health tech company across 9 African countries, managing 300+ pharmacies and making medicines affordable for all.',website:'https://www.mpharma.com',jobIds:['j06']},
  {id:'e10',name:'KATH',logo:'🏥',sector:'health',sectorLabel:'Healthcare',location:'Kumasi',openRoles:10,programmes:['Medical Lab Technology','Health Sciences','Applied Statistics'],about:'Komfo Anokye Teaching Hospital — Ghana\'s second-largest hospital and Ashanti Region\'s premier referral centre.',website:'https://www.kathhsp.org',jobIds:['j16']},
  {id:'e11',name:'Micheletti & Co.',logo:'🏗',sector:'construction',sectorLabel:'Construction & Infrastructure',location:'Kumasi',openRoles:4,programmes:['Civil Engineering','Building Technology','Estate Management'],about:'One of Ghana\'s most established construction companies with 60+ years delivering major infrastructure projects.',website:'https://www.micheletti.com.gh',jobIds:['j12']},
  {id:'e12',name:'Andela',logo:'🌐',sector:'tech',sectorLabel:'Global Tech Talent',location:'Remote (Ghana)',openRoles:20,programmes:['Computer Technology','Software Engineering','AI'],about:'Global talent marketplace connecting African engineers with top international tech companies. Work remotely from Ghana.',website:'https://www.andela.com',jobIds:['j20']},
  {id:'e13',name:'Kente House Ghana',logo:'🎨',sector:'tech',sectorLabel:'Fashion & Textile',location:'Kumasi',openRoles:2,programmes:['Fashion Design & Technology','Interior Design'],about:'Premium Ghanaian fashion label combining Kente weaving with modern design. Exports to UK, USA, and across West Africa.',website:'https://www.kentehouseghana.com',jobIds:['j18']},
  {id:'e14',name:'AirtelTigo Ghana',logo:'🔴',sector:'telecom',sectorLabel:'Telecommunications',location:'Kumasi / Accra',openRoles:4,programmes:['Electrical Engineering','Computer Technology','Telecoms'],about:'Ghana\'s third-largest telecom operator serving 8M+ customers, with major presence in Kumasi and the Ashanti Region.',website:'https://www.airteltigo.com.gh',jobIds:['j03']},
];

// ===== STATE =====
let jobFilter='all';
let empFilter='all';
let currentJob=null;

// ===== SECTION FILTERS =====
function setJobFilter(f,btn){
  jobFilter=f;
  document.querySelectorAll('.filter-chip').forEach(c=>{if(c.closest('#sec-jobs'))c.classList.remove('active')});
  if(btn)btn.classList.add('active');
  renderJobs();
}
function setEmpFilter(f,btn){
  empFilter=f;
  document.querySelectorAll('.filter-chip').forEach(c=>{if(c.closest('#sec-employers'))c.classList.remove('active')});
  if(btn)btn.classList.add('active');
  renderEmployers();
}

// ===== RENDER JOBS =====
function renderJobs(){
  const search=(document.getElementById('job-search')?.value||'').toLowerCase();
  const typeF=document.getElementById('job-type-filter')?.value||'';
  const sectorF=document.getElementById('job-sector-filter')?.value||'';
  const jd=getJobData();

  let list=[...JOBS,...getPostedJobs()];
  list=list.filter(j=>{
    const ms=!search||(j.role.toLowerCase().includes(search)||j.company.toLowerCase().includes(search)||(j.tags||[]).some(t=>t.toLowerCase().includes(search)));
    const mt=!typeF||j.type===typeF;
    const ms2=!sectorF||j.sector===sectorF;
    const mf=jobFilter==='all'||(jobFilter==='saved'&&jd[j.id]==='saved')||(jobFilter==='applied'&&jd[j.id]==='applied')||(jobFilter==='matched'&&(j.match||0)>=85)||(jobFilter==='kumasi'&&j.location.toLowerCase().includes('kumasi'))||(jobFilter==='accra'&&j.location.toLowerCase().includes('accra'))||(jobFilter==='remote'&&j.location.toLowerCase().includes('remote'));
    return ms&&mt&&ms2&&mf;
  });

  document.getElementById('jobs-count').textContent=list.length+' opportunit'+(list.length===1?'y':'ies');
  const grid=document.getElementById('jobs-grid');
  if(!list.length){grid.innerHTML='<div style="grid-column:1/-1;text-align:center;padding:2.5rem;color:#334155;font-size:0.9rem">No opportunities found matching your search or filter.</div>';return;}

  const typeColors={internship:'bg',fulltime:'bb',parttime:'bc',graduate:'bp'};
  const typeLabels={internship:'Internship',fulltime:'Full-time',parttime:'Part-time',graduate:'Graduate'};

  grid.innerHTML=list.map(j=>{
    const st=jd[j.id]||'none';
    return`<div class="job-card ${st!=='none'?st:''}" style="${st==='applied'?'border-color:rgba(16,185,129,0.4)':st==='saved'?'border-color:rgba(245,158,11,0.4)':''}">
      <div style="display:flex;align-items:flex-start;gap:0.875rem;margin-bottom:0.875rem">
        <div class="company-logo" style="background:rgba(59,130,246,0.12);border-color:rgba(59,130,246,0.25)">${j.logo}</div>
        <div style="flex:1;min-width:0">
          <div style="font-size:0.9rem;font-weight:600;line-height:1.3;margin-bottom:2px">${j.role}</div>
          <div style="font-size:0.8rem;color:#94a3b8;font-weight:500">${j.company}</div>
          <div style="font-size:0.72rem;color:#475569;margin-top:2px">📍 ${j.location}</div>
        </div>
        <div style="display:flex;flex-direction:column;align-items:flex-end;gap:3px;flex-shrink:0">
          <span class="badge ${typeColors[j.type]||'bb'}" style="font-size:0.6rem">${typeLabels[j.type]||j.type}</span>
          ${st==='applied'?'<span class="badge bg" style="font-size:0.58rem">✓ Applied</span>':st==='saved'?'<span class="badge bgo" style="font-size:0.58rem">🔖 Saved</span>':''}
        </div>
      </div>
      ${j.match?`<div style="margin-bottom:0.75rem"><div style="display:flex;justify-content:space-between;font-size:0.72rem;margin-bottom:3px"><span style="color:#94a3b8">Match Score</span><span style="color:${j.match>=90?'#34d399':j.match>=75?'#fcd34d':'#fca5a5'};font-weight:600">${j.match}%</span></div><div class="match-bar"><div class="match-fill" style="width:${j.match}%;background:${j.match>=90?'linear-gradient(90deg,#10b981,#06b6d4)':j.match>=75?'linear-gradient(90deg,#f59e0b,#fcd34d)':'linear-gradient(90deg,#ef4444,#f97316)'}"></div></div></div>`:''}
      <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:0.75rem;flex-wrap:wrap;gap:0.3rem">
        <span style="font-size:0.85rem;font-weight:600;color:#34d399">${j.pay}</span>
        <span style="font-size:0.72rem;color:#fca5a5">Deadline: ${j.deadline}</span>
      </div>
      <div style="display:flex;gap:0.3rem;flex-wrap:wrap;margin-bottom:0.875rem">${(j.tags||[]).slice(0,3).map(t=>`<span class="tag">${t}</span>`).join('')}</div>
      <div style="font-size:0.77rem;color:#475569;line-height:1.55;margin-bottom:0.875rem">${(j.description||'').slice(0,110)}…</div>
      <div style="display:flex;gap:0.4rem;flex-wrap:wrap">
        <button class="btn btn-p" style="flex:2;font-size:0.75rem;padding:0.4rem 0.5rem" onclick="openJob('${j.id}')">View & Apply</button>
        <button class="btn btn-o" style="font-size:0.8rem;padding:0.4rem 0.6rem" title="${st==='saved'?'Remove save':'Save job'}" onclick="toggleSave('${j.id}')">${st==='saved'?'🔖':'🔖'}</button>
        ${j.website?`<button class="btn btn-o" style="font-size:0.75rem;padding:0.4rem 0.6rem" onclick="window.open('${j.website}','_blank')">🌐</button>`:''}
      </div>
    </div>`;
  }).join('');
}

// ===== SAVE / APPLY =====
function toggleSave(id){
  const d=getJobData();
  if(d[id]==='saved'){delete d[id];showNotif('Removed from saved jobs');}
  else if(d[id]==='applied'){showNotif('Already applied — cannot unsave');return;}
  else{d[id]='saved';showNotif('🔖 Job saved');}
  saveJobData(d);renderJobs();
}

// ===== JOB MODAL =====
function openJob(id){
  const j=[...JOBS,...getPostedJobs()].find(x=>x.id===id);
  if(!j)return;
  currentJob=j;
  const typeColors={internship:'bg',fulltime:'bb',parttime:'bc',graduate:'bp'};
  const typeLabels={internship:'Internship',fulltime:'Full-time',parttime:'Part-time',graduate:'Graduate'};
  document.getElementById('jm-logo').textContent=j.logo||'🏢';
  document.getElementById('jm-role').textContent=j.role;
  document.getElementById('jm-company').textContent=j.company+' · '+j.location;
  document.getElementById('jm-badges').innerHTML=`<span class="badge ${typeColors[j.type]||'bb'}">${typeLabels[j.type]||j.type}</span>${j.match?`<span class="badge bp">${j.match}% Match</span>`:''}`;
  document.getElementById('jm-pay').textContent=j.pay;
  document.getElementById('jm-location').textContent=j.location;
  document.getElementById('jm-deadline').textContent=j.deadline;
  document.getElementById('jm-match').textContent=j.match?j.match+'% match':'—';
  document.getElementById('jm-desc').textContent=j.description||'';
  document.getElementById('jm-responsibilities').innerHTML=(j.responsibilities||[]).map(r=>`<div style="display:flex;gap:0.5rem;margin-bottom:0.4rem;font-size:0.82rem;align-items:flex-start"><span style="color:#60c8ff;flex-shrink:0">→</span><span>${r}</span></div>`).join('');
  document.getElementById('jm-requirements').innerHTML=(j.requirements||[]).map(r=>`<div style="display:flex;gap:0.5rem;margin-bottom:0.4rem;font-size:0.82rem;align-items:flex-start"><span style="color:#fcd34d;flex-shrink:0">✓</span><span>${r}</span></div>`).join('');
  document.getElementById('jm-skills').innerHTML=(j.tags||[]).map(t=>`<span class="tag">${t}</span>`).join('')+(j.courses||[]).length?'<br><div style="font-size:0.72rem;color:#475569;margin-top:0.5rem">Related KsTU courses: '+(j.courses||[]).join(', ')+'</div>':'';
  document.getElementById('jm-about').textContent=j.about||'';
  renderCountdown(j);
  renderReferralBox(j);
  // Pre-fill apply form
  if(currentUser){
    document.getElementById('apply-name').value=currentUser.name||'';
    document.getElementById('apply-email').value=currentUser.email||'';
    document.getElementById('apply-prog').value=(currentUser.programme||'')+(currentUser.level?' · '+currentUser.level:'');
  }
  const jd=getJobData();const st=jd[id]||'none';
  const applySection=document.getElementById('apply-form-section');
  const appliedConf=document.getElementById('applied-confirmation');
  if(st==='applied'){applySection.style.display='none';appliedConf.style.display='block';}
  else{applySection.style.display='block';appliedConf.style.display='none';}
  document.getElementById('jm-footer').innerHTML=`
    <button class="btn btn-o" style="flex:1" onclick="closeJobModal()">Close</button>
    ${st==='applied'
      ?'<span class="badge bg" style="padding:0.5rem 1rem;font-size:0.8rem;display:flex;align-items:center">✓ Applied</span>'
      :`<button class="btn btn-g" style="flex:2" onclick="submitApplication('${id}')">Submit Application</button>`}
    <button class="btn btn-o" style="font-size:0.8rem;padding:0.5rem 0.75rem" onclick="toggleSave('${id}')">${st==='saved'?'🔖 Saved':'🔖 Save'}</button>
    ${j.website?`<button class="btn btn-o" style="font-size:0.8rem;padding:0.5rem 0.75rem" onclick="window.open('${j.website}','_blank')">🌐</button>`:''}
  `;
  document.getElementById('job-modal').classList.add('open');
}
function submitApplication(id){
  const name=document.getElementById('apply-name').value.trim();
  const email=document.getElementById('apply-email').value.trim();
  const cover=document.getElementById('apply-cover').value.trim();
  const refCode=document.getElementById('apply-referral')?.value.trim()||'';
  const msg=document.getElementById('apply-msg');
  if(!name||!email||!cover){msg.style.color='#fca5a5';msg.textContent='Please fill in your name, email, and cover letter.';return;}
  if(!email.includes('@')){msg.style.color='#fca5a5';msg.textContent='Please enter a valid email address.';return;}
  const d=getJobData();d[id]='applied';saveJobData(d);
  // Track referral usage
  if(refCode){
    const refs=getReferrals();
    refs.push({jobId:id,company:currentJob?.company,code:refCode,date:new Date().toISOString()});
    saveReferrals(refs);
  }
  document.getElementById('apply-form-section').style.display='none';
  document.getElementById('applied-confirmation').style.display='block';
  document.getElementById('applied-confirmation-text').textContent=refCode
    ?'Your application has been sent with a referral code — referred applications are reviewed first! They will contact you at your email address. Good luck!'
    :'Your application has been sent to the employer. They will contact you at your email address. Good luck!';
  // Update footer
  document.getElementById('jm-footer').innerHTML=`<button class="btn btn-o" style="flex:1" onclick="closeJobModal()">Close</button><span class="badge bg" style="padding:0.5rem 1rem;font-size:0.8rem;display:flex;align-items:center">✓ Applied Successfully${refCode?' · Referred':''}</span>`;
  showNotif(refCode?'🎉 Application submitted with referral to '+currentJob?.company+'! Your application is prioritized.':'🎉 Application submitted to '+currentJob?.company+'! Check your email for updates.');
  renderJobs();
}
function closeJobModal(){document.getElementById('job-modal').classList.remove('open');currentJob=null;if(countdownTimer){clearInterval(countdownTimer);countdownTimer=null;}}
document.getElementById('job-modal').addEventListener('click',e=>{if(e.target.id==='job-modal')closeJobModal();});

// ===== DEADLINE COUNTDOWN =====
let countdownTimer=null;
function renderCountdown(j){
  const box=document.getElementById('jm-countdown-box');
  if(!box)return;
  if(countdownTimer){clearInterval(countdownTimer);countdownTimer=null;}
  if(!j.deadlineDate){box.innerHTML='<div style="font-size:0.82rem;color:#94a3b8">⏳ Open until filled — no fixed deadline</div>';return;}
  function update(){
    const now=new Date();
    const diff=j.deadlineDate.getTime()-now.getTime();
    if(diff<=0){box.innerHTML='<div style="font-size:0.85rem;color:#fca5a5;font-weight:600">⛔ Application deadline has passed</div>';if(countdownTimer){clearInterval(countdownTimer);countdownTimer=null;}return;}
    const days=Math.floor(diff/(1000*60*60*24));
    const hours=Math.floor((diff%(1000*60*60*24))/(1000*60*60));
    const mins=Math.floor((diff%(1000*60*60))/(1000*60));
    const urgent=days<=3;
    box.innerHTML=`
      <div style="font-size:0.7rem;color:#fcd34d;text-transform:uppercase;letter-spacing:0.08em;margin-bottom:0.5rem">⏰ Application Deadline</div>
      <div style="display:flex;justify-content:center;gap:0.875rem;margin-bottom:0.4rem">
        <div><div style="font-family:'Orbitron',sans-serif;font-size:1.3rem;font-weight:700;color:${urgent?'#ef4444':'#fcd34d'}">${days}</div><div style="font-size:0.62rem;color:#94a3b8;text-transform:uppercase">days</div></div>
        <div><div style="font-family:'Orbitron',sans-serif;font-size:1.3rem;font-weight:700;color:${urgent?'#ef4444':'#fcd34d'}">${hours}</div><div style="font-size:0.62rem;color:#94a3b8;text-transform:uppercase">hrs</div></div>
        <div><div style="font-family:'Orbitron',sans-serif;font-size:1.3rem;font-weight:700;color:${urgent?'#ef4444':'#fcd34d'}">${mins}</div><div style="font-size:0.62rem;color:#94a3b8;text-transform:uppercase">min</div></div>
      </div>
      ${urgent?'<div style="font-size:0.75rem;color:#fca5a5;font-weight:600">⚠ Closing soon — apply now!</div>':'<div style="font-size:0.72rem;color:#475569">'+j.deadline+'</div>'}
    `;
  }
  update();
  countdownTimer=setInterval(update,60000);
}

// ===== REFERRAL SYSTEM =====
function getReferrals(){try{return JSON.parse(localStorage.getItem('campusiq_referrals_'+myKey)||'[]')}catch{return[]}}
function saveReferrals(r){localStorage.setItem('campusiq_referrals_'+myKey,JSON.stringify(r))}
function renderReferralBox(j){
  const box=document.getElementById('jm-referral-box');
  const text=document.getElementById('jm-referral-text');
  const btn=document.getElementById('jm-referral-btn');
  if(!box)return;
  const ref=REFERRAL_POOL[j.company];
  if(!ref||!j.referralAvailable){box.style.display='none';return;}
  box.style.display='block';
  text.innerHTML=`<strong style="color:#c4b5fd">${ref.alumniName}</strong> (KsTU '${String(ref.gradYear).slice(2)}) — now ${ref.alumniRole} at ${j.company} — can refer your application directly. Referred applications get reviewed first.`;
  btn.onclick=()=>requestReferral(j,ref);
}
function requestReferral(j,ref){
  const code='REF-'+j.company.replace(/[^A-Z]/gi,'').slice(0,4).toUpperCase()+'-'+Math.floor(1000+Math.random()*9000);
  const refs=getReferrals();
  refs.push({jobId:j.id,company:j.company,alumni:ref.alumniName,code,date:new Date().toISOString(),status:'requested'});
  saveReferrals(refs);
  document.getElementById('apply-referral').value=code;
  showNotif('✅ Referral requested from '+ref.alumniName+'! Code '+code+' has been added to your application.');
  document.getElementById('jm-referral-btn').textContent='✓ Referral Code Added';
  document.getElementById('jm-referral-btn').disabled=true;
}

// ===== RENDER COURSE JOBS =====
function renderCourseJobs(){
  const grid=document.getElementById('course-career-grid');
  grid.innerHTML=COURSE_CAREERS.map(cc=>`<div class="gc" style="background:${cc.colour};border-color:${cc.borderColour};cursor:pointer" onclick="openCourseJobs('${cc.courseCode}')">
    <div style="font-size:1.5rem;margin-bottom:0.5rem">${cc.icon}</div>
    <div style="font-family:'Orbitron',sans-serif;font-size:0.82rem;font-weight:600;margin-bottom:0.2rem">${cc.courseCode}</div>
    <div style="font-size:0.8rem;font-weight:500;margin-bottom:0.6rem;line-height:1.3">${cc.courseName}</div>
    <div style="font-size:0.72rem;color:#34d399;margin-bottom:0.5rem;font-weight:600">${cc.jobIds.length} open opportunit${cc.jobIds.length===1?'y':'ies'}</div>
    <div style="font-size:0.72rem;color:#475569;margin-bottom:0.6rem">Salary: ${cc.salaryRange}</div>
    <div style="display:flex;gap:0.3rem;flex-wrap:wrap;margin-bottom:0.75rem">${cc.roles.slice(0,2).map(r=>`<span class="tag" style="font-size:0.62rem">${r}</span>`).join('')}</div>
    <button class="btn btn-p" style="width:100%;font-size:0.75rem;padding:0.4rem" onclick="event.stopPropagation();openCourseJobs('${cc.courseCode}')">See Jobs →</button>
  </div>`).join('');
}

function openCourseJobs(code){
  const cc=COURSE_CAREERS.find(c=>c.courseCode===code);if(!cc)return;
  // Switch to jobs tab and filter
  showSec('jobs',0);
  document.getElementById('job-search').value=code;
  renderJobs();
  showNotif('Showing jobs for '+code+' — '+cc.courseName);
}

// ===== RENDER EMPLOYERS =====
function renderEmployers(){
  const filtered=empFilter==='all'?EMPLOYERS:EMPLOYERS.filter(e=>e.sector===empFilter);
  const grid=document.getElementById('employers-grid');
  if(!filtered.length){grid.innerHTML='<div style="grid-column:1/-1;text-align:center;padding:2rem;color:#334155">No employers in this sector yet.</div>';return;}
  grid.innerHTML=filtered.map(e=>`<div class="employer-card" onclick="openEmployer('${e.id}')">
    <div style="display:flex;align-items:center;gap:0.75rem;margin-bottom:0.75rem">
      <div style="width:44px;height:44px;border-radius:10px;background:rgba(59,130,246,0.12);border:1px solid rgba(59,130,246,0.25);display:flex;align-items:center;justify-content:center;font-size:1.3rem;flex-shrink:0">${e.logo}</div>
      <div>
        <div style="font-size:0.88rem;font-weight:600;line-height:1.2">${e.name}</div>
        <div style="font-size:0.72rem;color:#94a3b8;margin-top:2px">${e.sectorLabel}</div>
      </div>
    </div>
    <div style="font-size:0.75rem;color:#475569;margin-bottom:0.75rem;line-height:1.55">${(e.about||'').slice(0,100)}…</div>
    <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:0.5rem">
      <span style="font-size:0.75rem;color:#475569">📍 ${e.location}</span>
      <span class="badge bg" style="font-size:0.6rem">${e.openRoles} open role${e.openRoles!==1?'s':''}</span>
    </div>
    <div style="display:flex;gap:0.3rem;flex-wrap:wrap;margin-bottom:0.75rem">${e.programmes.slice(0,2).map(p=>`<span class="tag" style="font-size:0.62rem">${p}</span>`).join('')}</div>
    <button class="btn btn-p" style="width:100%;font-size:0.75rem;padding:0.4rem">View Opportunities →</button>
  </div>`).join('');
}

function openEmployer(id){
  const e=EMPLOYERS.find(x=>x.id===id);if(!e)return;
  document.getElementById('em-logo').textContent=e.logo;
  document.getElementById('em-name').textContent=e.name;
  document.getElementById('em-sector').textContent=e.sectorLabel+' · '+e.location;
  document.getElementById('em-about').textContent=e.about;
  document.getElementById('em-location').textContent=e.location;
  document.getElementById('em-open-roles').textContent=e.openRoles+' open role'+(e.openRoles!==1?'s':'');
  const jobsAtEmp=JOBS.filter(j=>e.jobIds.includes(j.id));
  document.getElementById('em-jobs-list').innerHTML=!jobsAtEmp.length
    ?'<div style="color:#334155;font-size:0.82rem;padding:0.5rem 0">No open listings right now — check back soon.</div>'
    :jobsAtEmp.map(j=>`<div style="display:flex;align-items:center;justify-content:space-between;padding:0.65rem;background:rgba(255,255,255,0.04);border:1px solid rgba(255,255,255,0.07);border-radius:10px;margin-bottom:0.5rem;flex-wrap:wrap;gap:0.5rem">
      <div><div style="font-size:0.83rem;font-weight:500">${j.role}</div><div style="font-size:0.72rem;color:#94a3b8;margin-top:2px">${j.pay} · ${j.location}</div></div>
      <button class="btn btn-p" style="font-size:0.72rem;padding:0.3rem 0.75rem" onclick="document.getElementById('emp-modal').classList.remove('open');openJob('${j.id}')">Apply</button>
    </div>`).join('');
  document.getElementById('em-programmes').innerHTML=e.programmes.map(p=>`<span class="tag">${p}</span>`).join('');
  const wb=document.getElementById('em-website-btn');
  wb.onclick=()=>window.open(e.website,'_blank');
  document.getElementById('emp-modal').classList.add('open');
}
document.getElementById('emp-modal').addEventListener('click',e=>{if(e.target.id==='emp-modal')document.getElementById('emp-modal').classList.remove('open');});

// ===== MY APPLICATIONS =====
function renderMyApplications(){
  const d=getJobData();
  const applied=JOBS.filter(j=>d[j.id]==='applied');
  const saved=JOBS.filter(j=>d[j.id]==='saved');
  document.getElementById('app-total').textContent=applied.length;
  document.getElementById('app-saved').textContent=saved.length;
  document.getElementById('app-shortlisted').textContent=Math.floor(applied.length*0.3);
  document.getElementById('app-interviews').textContent=Math.floor(applied.length*0.1);
  const al=document.getElementById('applications-list');
  al.innerHTML=!applied.length
    ?'<div style="text-align:center;color:#334155;padding:2.5rem;font-size:0.9rem">No applications yet.<br><button class="btn btn-p" style="margin-top:0.875rem" onclick="showSec(\'jobs\',0)">Browse Opportunities →</button></div>'
    :applied.map(j=>`<div style="display:flex;align-items:center;gap:0.875rem;padding:0.875rem;background:rgba(16,185,129,0.05);border:1px solid rgba(16,185,129,0.2);border-radius:12px;margin-bottom:0.6rem;flex-wrap:wrap;gap:0.75rem">
      <div style="width:38px;height:38px;border-radius:8px;background:rgba(59,130,246,0.12);display:flex;align-items:center;justify-content:center;font-size:1.1rem;flex-shrink:0">${j.logo}</div>
      <div style="flex:1;min-width:150px">
        <div style="font-size:0.87rem;font-weight:600">${j.role}</div>
        <div style="font-size:0.75rem;color:#94a3b8;margin-top:2px">${j.company} · ${j.location}</div>
        <div style="font-size:0.72rem;color:#475569;margin-top:2px">Applied via CampusIQ · Deadline: ${j.deadline}</div>
      </div>
      <div style="display:flex;flex-direction:column;align-items:flex-end;gap:0.3rem;flex-shrink:0">
        <span class="badge bg">✓ Applied</span>
        <button class="btn btn-o" style="font-size:0.7rem;padding:0.25rem 0.65rem" onclick="openJob('${j.id}')">View</button>
      </div>
    </div>`).join('');
  const sl=document.getElementById('saved-list');
  sl.innerHTML=!saved.length
    ?'<div style="text-align:center;color:#334155;padding:1.5rem;font-size:0.85rem">No saved jobs. Click 🔖 on any job to save it.</div>'
    :saved.map(j=>`<div style="display:flex;align-items:center;gap:0.875rem;padding:0.875rem;background:rgba(245,158,11,0.05);border:1px solid rgba(245,158,11,0.2);border-radius:12px;margin-bottom:0.6rem;flex-wrap:wrap;gap:0.75rem">
      <div style="width:38px;height:38px;border-radius:8px;background:rgba(245,158,11,0.12);display:flex;align-items:center;justify-content:center;font-size:1.1rem;flex-shrink:0">${j.logo}</div>
      <div style="flex:1;min-width:150px">
        <div style="font-size:0.87rem;font-weight:600">${j.role}</div>
        <div style="font-size:0.75rem;color:#94a3b8;margin-top:2px">${j.company} · ${j.pay}</div>
        <div style="font-size:0.72rem;color:#fca5a5;margin-top:2px">Deadline: ${j.deadline}</div>
      </div>
      <div style="display:flex;flex-direction:column;align-items:flex-end;gap:0.3rem;flex-shrink:0">
        <button class="btn btn-g" style="font-size:0.7rem;padding:0.28rem 0.65rem" onclick="openJob('${j.id}')">Apply Now</button>
        <button class="btn btn-r" style="font-size:0.7rem;padding:0.28rem 0.65rem" onclick="toggleSave('${j.id}');renderMyApplications()">Remove</button>
      </div>
    </div>`).join('');
}

// ===== EMPLOYER POST JOB =====
function submitJob(){
  const company=document.getElementById('ep-company').value.trim();
  const role=document.getElementById('ep-role').value.trim();
  const type=document.getElementById('ep-type').value;
  const location=document.getElementById('ep-location').value.trim();
  const desc=document.getElementById('ep-desc').value.trim();
  const email=document.getElementById('ep-email').value.trim();
  const msg=document.getElementById('ep-msg');
  if(!company||!role||!type||!location||!desc||!email){msg.style.color='#fca5a5';msg.textContent='Please fill in all required fields (*)';return;}
  if(!email.includes('@')){msg.style.color='#fca5a5';msg.textContent='Please enter a valid contact email.';return;}
  const newJob={
    id:'custom_'+Date.now(),
    company,logo:'🏢',role,type:type.toLowerCase().split(' ')[0],sector:'tech',
    location,
    pay:document.getElementById('ep-pay').value.trim()||'Negotiable',
    deadline:document.getElementById('ep-deadline').value||'Open',
    match:null,
    courses:(document.getElementById('ep-programmes').value||'').split(',').map(s=>s.trim()).filter(Boolean),
    tags:(document.getElementById('ep-skills').value||'').split(',').map(s=>s.trim()).filter(Boolean),
    description:desc,
    responsibilities:['Details provided by employer — see job description'],
    requirements:['Please see full description for requirements'],
    about:`Contact ${email} for more information about ${company}.`,
    website:document.getElementById('ep-website').value.trim()||null,
  };
  const posted=getPostedJobs();posted.push(newJob);savePostedJobs(posted);
  msg.style.color='#34d399';msg.textContent='✅ Opportunity posted! Students can now see and apply for this role.';
  // Clear form
  ['ep-company','ep-role','ep-location','ep-pay','ep-programmes','ep-skills','ep-deadline','ep-desc','ep-email','ep-website'].forEach(id=>{const el=document.getElementById(id);if(el)el.value='';});
  document.getElementById('ep-type').selectedIndex=0;
  renderEmployerPosted();
  showNotif('🎉 Job posted successfully! Students can now apply.');
}

function renderEmployerPosted(){
  const posted=getPostedJobs();
  const el=document.getElementById('employer-posted-list');if(!el)return;
  el.innerHTML=!posted.length
    ?'<div style="font-size:0.82rem;color:#334155;text-align:center;padding:1rem">No opportunities posted yet from this session.</div>'
    :posted.map(j=>`<div style="padding:0.65rem;background:rgba(255,255,255,0.04);border:1px solid rgba(255,255,255,0.07);border-radius:10px;margin-bottom:0.5rem"><div style="font-size:0.82rem;font-weight:500">${j.role}</div><div style="font-size:0.72rem;color:#94a3b8;margin-top:2px">${j.company} · ${j.location}</div><div style="font-size:0.7rem;color:#34d399;margin-top:3px">✓ Live — visible to all KsTU students</div></div>`).join('');
}

// ===== NOTIFICATIONS =====
let notifT=null;
function showNotif(msg,dur=3200){
  const n=document.getElementById('notif-popup');if(!n)return;
  n.textContent=msg;n.style.display='block';
  if(notifT)clearTimeout(notifT);
  notifT=setTimeout(()=>n.style.display='none',dur);
}

// =====================================================================
// FEATURE: SKILL GAP ANALYZER
// =====================================================================
// Maps each course to the specific skills it teaches (real curriculum-based)
const COURSE_SKILLS={
  'CPT 101':['Computer Fundamentals','Operating Systems','Basic Programming','MS Office'],
  'CPT 201':['Java','OOP Design','Inheritance & Polymorphism','GUI Development'],
  'CPT 301':['Data Structures','Algorithms','Big O Analysis','Problem Solving','Sorting & Searching'],
  'CPT 305':['Python','Machine Learning','Neural Networks','TensorFlow','NLP','Data Preprocessing'],
  'DSC 201':['Statistics','R Programming','Python (Data)','Hypothesis Testing','Regression Analysis'],
  'MAT 201':['Calculus','Mathematical Modelling','Quantitative Analysis'],
  'EEE 301':['Power Systems','MATLAB','Circuit Analysis','Load Flow Analysis','Fault Analysis'],
  'MCH 201':['Robotics','PID Control','Kinematics','Sensors & Actuators','ROS Basics'],
  'FIN 201':['Financial Analysis','Credit Analysis','Banking Regulations','Excel'],
  'MKT 301':['SEO','Social Media Marketing','Google Analytics','Content Strategy','Google Ads'],
  'FDT 201':['Pattern Making','Garment Construction','Fabric Science','Textile Design'],
  'MLT 301':['Haematology','Blood Banking','Lab Quality Control','Clinical Testing'],
};

function getStudentSkills(){
  // Pull from enrolled courses (stored by courses.html under campusiq_enrollments)
  let enrollments={};
  try{enrollments=JSON.parse(localStorage.getItem('campusiq_enrollments')||'{}');}catch{}
  const myEnroll=enrollments[myKey]||{};
  const enrolledCodes=Object.keys(myEnroll).filter(k=>myEnroll[k]==='enrolled');
  // Map course IDs (CPT101) to display codes (CPT 101)
  const idToCode=id=>id.replace(/([A-Z]+)(\d+)/,'$1 $2');
  const skills=new Set();
  enrolledCodes.forEach(id=>{
    const code=idToCode(id);
    (COURSE_SKILLS[code]||[]).forEach(s=>skills.add(s));
  });
  return {skills:[...skills],courseCodes:enrolledCodes.map(idToCode)};
}

function renderSkillGapSetup(){
  const sel=document.getElementById('sg-job-select');
  if(sel.children.length<=1){
    const allJobs=[...JOBS,...getPostedJobs()];
    allJobs.forEach(j=>{
      const opt=document.createElement('option');
      opt.value=j.id;opt.textContent=j.role+' — '+j.company;
      sel.appendChild(opt);
    });
  }
}

function runSkillGap(){
  const jobId=document.getElementById('sg-job-select').value;
  const result=document.getElementById('skill-gap-result');
  if(!jobId){result.innerHTML='';return;}
  const j=[...JOBS,...getPostedJobs()].find(x=>x.id===jobId);
  if(!j){result.innerHTML='';return;}
  const {skills:mySkills,courseCodes}=getStudentSkills();
  const requiredSkills=j.tags||[];
  const have=requiredSkills.filter(s=>mySkills.some(ms=>ms.toLowerCase().includes(s.toLowerCase())||s.toLowerCase().includes(ms.toLowerCase())));
  const missing=requiredSkills.filter(s=>!have.includes(s));
  const pct=requiredSkills.length?Math.round((have.length/requiredSkills.length)*100):0;

  // Suggest courses that teach missing skills
  const suggestions=[];
  missing.forEach(skill=>{
    Object.entries(COURSE_SKILLS).forEach(([code,skillList])=>{
      if(skillList.some(s=>s.toLowerCase().includes(skill.toLowerCase())||skill.toLowerCase().includes(s.toLowerCase()))){
        if(!courseCodes.includes(code)&&!suggestions.find(s=>s.code===code)) suggestions.push({code,skill});
      }
    });
  });

  result.innerHTML=`
    <div class="gc" style="margin-bottom:1rem">
      <div class="sh"><h2>${j.role} at ${j.company}</h2><div class="sh-line"></div><span class="badge ${pct>=70?'bg':pct>=40?'bgo':'br'}">${pct}% Match</span></div>
      <div class="match-bar" style="height:10px;margin-bottom:1rem"><div class="match-fill" style="width:${pct}%;background:${pct>=70?'linear-gradient(90deg,#10b981,#06b6d4)':pct>=40?'linear-gradient(90deg,#f59e0b,#fcd34d)':'linear-gradient(90deg,#ef4444,#f97316)'}"></div></div>
      <div class="g2" style="gap:0.75rem">
        <div>
          <div style="font-size:0.78rem;color:#34d399;font-weight:600;margin-bottom:0.5rem">✓ Skills You Have (${have.length}/${requiredSkills.length})</div>
          ${have.length?have.map(s=>`<div style="display:flex;gap:0.5rem;align-items:center;margin-bottom:0.4rem;font-size:0.82rem"><span style="color:#34d399">✓</span><span>${s}</span></div>`).join(''):'<div style="font-size:0.78rem;color:#475569">No matching skills found from your enrolled courses yet.</div>'}
        </div>
        <div>
          <div style="font-size:0.78rem;color:#fca5a5;font-weight:600;margin-bottom:0.5rem">✗ Skills You're Missing (${missing.length})</div>
          ${missing.length?missing.map(s=>`<div style="display:flex;gap:0.5rem;align-items:center;margin-bottom:0.4rem;font-size:0.82rem"><span style="color:#fca5a5">✗</span><span>${s}</span></div>`).join(''):'<div style="font-size:0.78rem;color:#34d399">You have all the required skills for this role!</div>'}
        </div>
      </div>
    </div>
    ${suggestions.length?`<div class="gc blue">
      <div class="sh"><h2>📚 Recommended Courses to Close the Gap</h2><div class="sh-line"></div></div>
      ${suggestions.map(s=>`<div style="display:flex;justify-content:space-between;align-items:center;padding:0.6rem;background:rgba(255,255,255,0.04);border-radius:10px;margin-bottom:0.5rem"><div><strong style="color:#60c8ff">${s.code}</strong> teaches <em>${s.skill}</em></div><button class="btn btn-o" style="font-size:0.7rem;padding:0.25rem 0.6rem" onclick="window.location.href='courses.html'">View Course</button></div>`).join('')}
    </div>`:''}
    ${!courseCodes.length?'<div class="gc gold" style="margin-top:0.875rem;font-size:0.82rem">💡 Tip: Enrol in courses on the Courses page to see your real skill match improve!</div>':''}
  `;
}

// =====================================================================
// FEATURE: CV BUILDER (pulls real data)
// =====================================================================
function getEnrolledCourseDetails(){
  let enrollments={};
  try{enrollments=JSON.parse(localStorage.getItem('campusiq_enrollments')||'{}');}catch{}
  const myEnroll=enrollments[myKey]||{};
  return Object.keys(myEnroll).filter(k=>myEnroll[k]==='enrolled').map(id=>id.replace(/([A-Z]+)(\d+)/,'$1 $2'));
}
function getPortfolioItems(){try{return JSON.parse(localStorage.getItem('campusiq_portfolio_'+myKey)||'[]')}catch{return[]}}

function renderCVDataPreview(){
  if(currentUser){
    document.getElementById('cv-name').value=currentUser.name||'';
    document.getElementById('cv-email').value=currentUser.email||'';
  }
  const courses=getEnrolledCourseDetails();
  const {skills}=getStudentSkills();
  const portfolio=getPortfolioItems();
  const preview=document.getElementById('cv-data-preview');
  preview.innerHTML=`
    <div style="margin-bottom:0.65rem"><strong style="color:#60c8ff">Programme:</strong> ${currentUser?.programme||'Not set — update your profile'}</div>
    <div style="margin-bottom:0.65rem"><strong style="color:#60c8ff">Enrolled Courses (${courses.length}):</strong> ${courses.length?courses.join(', '):'None yet — enrol in courses to populate your CV'}</div>
    <div style="margin-bottom:0.65rem"><strong style="color:#60c8ff">Skills Detected (${skills.length}):</strong> ${skills.length?skills.join(', '):'Enrol in courses to auto-detect skills'}</div>
    <div><strong style="color:#60c8ff">Portfolio Projects (${portfolio.length}):</strong> ${portfolio.length?portfolio.map(p=>p.title).join(', '):'Add projects in the Portfolio tab'}</div>
  `;
}

function generateCV(){
  const name=document.getElementById('cv-name').value.trim()||'Your Name';
  const email=document.getElementById('cv-email').value.trim()||'your@email.com';
  const phone=document.getElementById('cv-phone').value.trim();
  const target=document.getElementById('cv-target').value.trim();
  const extraSkills=(document.getElementById('cv-extra-skills').value||'').split(',').map(s=>s.trim()).filter(Boolean);
  const courses=getEnrolledCourseDetails();
  const {skills}=getStudentSkills();
  const portfolio=getPortfolioItems();
  const allSkills=[...new Set([...skills,...extraSkills])];

  let summary=document.getElementById('cv-summary').value.trim();
  if(!summary){
    summary=`${currentUser?.programme||'KsTU student'} with hands-on experience in ${allSkills.slice(0,4).join(', ')||'core technical skills'}.${target?' Seeking a '+target+' role to apply academic knowledge in a real-world setting.':' Motivated and eager to contribute to a dynamic team.'}`;
  }

  const cv=`
    <div style="font-family:Georgia,serif;max-width:560px;margin:0 auto">
      <div style="text-align:center;border-bottom:3px solid #1e293b;padding-bottom:1rem;margin-bottom:1.25rem">
        <h1 style="font-size:1.6rem;margin:0;letter-spacing:0.05em">${name.toUpperCase()}</h1>
        <p style="margin:0.4rem 0 0;color:#555;font-size:0.85rem">${email}${phone?' · '+phone:''} · Kumasi, Ghana</p>
      </div>
      <div style="margin-bottom:1.1rem">
        <h3 style="font-size:0.95rem;border-bottom:1px solid #ccc;padding-bottom:3px;margin-bottom:0.5rem;letter-spacing:0.05em">PROFESSIONAL SUMMARY</h3>
        <p style="font-size:0.85rem;line-height:1.6;margin:0">${summary}</p>
      </div>
      <div style="margin-bottom:1.1rem">
        <h3 style="font-size:0.95rem;border-bottom:1px solid #ccc;padding-bottom:3px;margin-bottom:0.5rem;letter-spacing:0.05em">EDUCATION</h3>
        <p style="font-size:0.85rem;margin:0 0 4px;font-weight:bold">${currentUser?.programme||'Programme'} — Kumasi Technical University</p>
        <p style="font-size:0.8rem;color:#555;margin:0">Level ${currentUser?.level?.replace('Level ','')||''} · Expected Graduation 2027</p>
      </div>
      <div style="margin-bottom:1.1rem">
        <h3 style="font-size:0.95rem;border-bottom:1px solid #ccc;padding-bottom:3px;margin-bottom:0.5rem;letter-spacing:0.05em">RELEVANT COURSEWORK</h3>
        <p style="font-size:0.85rem;margin:0">${courses.length?courses.join(' · '):'Add enrolled courses on the Courses page'}</p>
      </div>
      <div style="margin-bottom:1.1rem">
        <h3 style="font-size:0.95rem;border-bottom:1px solid #ccc;padding-bottom:3px;margin-bottom:0.5rem;letter-spacing:0.05em">SKILLS</h3>
        <p style="font-size:0.85rem;margin:0">${allSkills.length?allSkills.join(' · '):'Enrol in courses to detect skills automatically'}</p>
      </div>
      ${portfolio.length?`<div style="margin-bottom:1.1rem">
        <h3 style="font-size:0.95rem;border-bottom:1px solid #ccc;padding-bottom:3px;margin-bottom:0.5rem;letter-spacing:0.05em">PROJECTS</h3>
        ${portfolio.map(p=>`<div style="margin-bottom:0.6rem"><p style="font-size:0.85rem;font-weight:bold;margin:0">${p.title}${p.course?' ('+p.course+')':''}</p><p style="font-size:0.8rem;color:#555;margin:2px 0 0">${p.desc}</p></div>`).join('')}
      </div>`:''}
      <div style="text-align:center;font-size:0.7rem;color:#999;margin-top:1.5rem;border-top:1px solid #eee;padding-top:0.75rem">Generated by CampusIQ — Powered by Papi · Kumasi Technical University</div>
    </div>
  `;
  document.getElementById('cv-preview').innerHTML=cv;
  document.getElementById('cv-output').style.display='block';
  document.getElementById('cv-output').scrollIntoView({behavior:'smooth'});
  showNotif('✅ CV generated from your real CampusIQ data!');
}
function downloadCV(){
  const html=document.getElementById('cv-preview').innerHTML;
  const full=`<!DOCTYPE html><html><head><meta charset="UTF-8"><title>CV</title></head><body style="font-family:Georgia,serif;padding:2rem">${html}</body></html>`;
  const blob=new Blob([full],{type:'text/html'});
  const url=URL.createObjectURL(blob);
  const a=document.createElement('a');a.href=url;a.download=(document.getElementById('cv-name').value||'CV').replace(/\s+/g,'_')+'_CV.html';
  document.body.appendChild(a);a.click();document.body.removeChild(a);URL.revokeObjectURL(url);
  showNotif('📥 CV downloaded! Open the HTML file and print to PDF.');
}

// =====================================================================
// FEATURE: ALUMNI NETWORK
// =====================================================================
const ALUMNI=[
  {id:'a1',name:'Kwabena Owusu',faculty:'sci',gradYear:2021,programme:'BTech Computer Technology',role:'Senior Software Engineer',company:'Vodafone Ghana',avatar:'👨🏿‍💻',bio:'Started as an intern at Vodafone right after KsTU, now lead a team of 5 engineers building fintech products.',available:true,questionsAnswered:34},
  {id:'a2',name:'Adwoa Sarpong',faculty:'sci',gradYear:2019,programme:'BSc Data Science',role:'Data Analytics Lead',company:'MTN Ghana',avatar:'👩🏾‍💼',bio:'Went from analysing KsTU lab data to leading MTN\'s mobile money analytics team. Happy to share my journey!',available:true,questionsAnswered:51},
  {id:'a3',name:'Yaw Antwi',faculty:'sci',gradYear:2022,programme:'BTech Computer Technology',role:'Backend Engineer',company:'Hubtel',avatar:'👨🏾‍💻',bio:'Graduated last year and already shipping production code at Hubtel. Ask me about the transition from school to work!',available:true,questionsAnswered:18},
  {id:'a4',name:'Efua Mensah',faculty:'sci',gradYear:2020,programme:'BTech Artificial Intelligence',role:'ML Engineer',company:'Rancard Solutions',avatar:'👩🏿‍💻',bio:'Built my first ML model in CPT 305 — now I train models that serve millions of African users.',available:true,questionsAnswered:42},
  {id:'a5',name:'Kojo Asante',faculty:'eng',gradYear:2018,programme:'BEng Electrical Engineering',role:'Power Systems Engineer',company:'GRIDCo',avatar:'👨🏿‍🔧',bio:'Working on Ghana\'s national grid. KsTU\'s practical engineering training prepared me well for this.',available:true,questionsAnswered:27},
  {id:'a6',name:'Abena Frimpong',faculty:'biz',gradYear:2020,programme:'BSc Banking & Finance',role:'IT Business Analyst',company:'Stanbic Bank Ghana',avatar:'👩🏾‍💼',bio:'I combine my finance background with tech to bridge business and IT teams at Stanbic.',available:false,questionsAnswered:22},
  {id:'a7',name:'Kwame Darko',faculty:'sci',gradYear:2021,programme:'BTech Computer Technology',role:'Full Stack Engineer',company:'Andela',avatar:'👨🏾‍💻',bio:'Now working remotely for international clients through Andela — proof KsTU grads can compete globally.',available:true,questionsAnswered:39},
  {id:'a8',name:'Akosua Boateng',faculty:'sci',gradYear:2017,programme:'BSc Medical Lab Technology',role:'Senior Lab Technologist',company:'KATH',avatar:'👩🏿‍⚕️',bio:'I supervise the haematology unit at KATH now. Happy to mentor MLT students on clinical placements.',available:true,questionsAnswered:15},
  {id:'a9',name:'Ama Asantewaa',faculty:'arts',gradYear:2019,programme:'BTech Fashion Design & Technology',role:'Lead Fashion Designer',company:'Kente House Ghana',avatar:'👩🏾‍🎨',bio:'Turned my final year Kente collection project into a career designing for international clients.',available:true,questionsAnswered:11},
  {id:'a10',name:'Nana Yeboah',faculty:'biz',gradYear:2018,programme:'BSc Marketing',role:'Brand Manager',company:'Melcom Ghana',avatar:'👨🏾‍💼',bio:'Marketing at Ghana\'s biggest retail chain — ask me about brand strategy in the Ghanaian market.',available:true,questionsAnswered:19},
];
let alumniFilter='all';
function setAlumniFilter(f,btn){
  alumniFilter=f;
  document.querySelectorAll('#sec-alumni .filter-chip').forEach(c=>c.classList.remove('active'));
  if(btn)btn.classList.add('active');
  renderAlumni();
}
function renderAlumni(){
  const grid=document.getElementById('alumni-grid');
  const filtered=alumniFilter==='all'?ALUMNI:ALUMNI.filter(a=>a.faculty===alumniFilter);
  grid.innerHTML=filtered.map(a=>`<div class="gc" style="${a.available?'':'opacity:0.6'}">
    <div style="display:flex;align-items:center;gap:0.75rem;margin-bottom:0.75rem">
      <div style="width:48px;height:48px;border-radius:50%;background:rgba(59,130,246,0.15);display:flex;align-items:center;justify-content:center;font-size:1.5rem;flex-shrink:0">${a.avatar}</div>
      <div>
        <div style="font-size:0.88rem;font-weight:600">${a.name}</div>
        <div style="font-size:0.72rem;color:#94a3b8">${a.role}</div>
        <div style="font-size:0.7rem;color:#60c8ff">${a.company}</div>
      </div>
    </div>
    <div style="font-size:0.7rem;color:#475569;margin-bottom:0.5rem">KsTU '${String(a.gradYear).slice(2)} · ${a.programme}</div>
    <div style="font-size:0.78rem;color:#94a3b8;line-height:1.55;margin-bottom:0.75rem">${a.bio}</div>
    <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:0.75rem">
      <span style="font-size:0.7rem;color:#475569">💬 ${a.questionsAnswered} questions answered</span>
      <span class="badge ${a.available?'bg':'br'}">${a.available?'● Available':'Busy'}</span>
    </div>
    <button class="btn ${a.available?'btn-p':'btn-o'}" style="width:100%;font-size:0.75rem" ${a.available?`onclick="openAskAlumni('${a.id}')"`:'disabled'}>${a.available?'💬 Ask a Question':'Currently Unavailable'}</button>
  </div>`).join('');
}
function openAskAlumni(id){
  const a=ALUMNI.find(x=>x.id===id);if(!a)return;
  const q=prompt('Ask '+a.name+' a question about working at '+a.company+':');
  if(q&&q.trim()){
    const asks=getAlumniQuestions();
    asks.push({alumniId:id,alumniName:a.name,question:q.trim(),date:new Date().toISOString(),status:'pending'});
    saveAlumniQuestions(asks);
    showNotif('✅ Question sent to '+a.name+'! They typically respond within 2 days.');
  }
}
function getAlumniQuestions(){try{return JSON.parse(localStorage.getItem('campusiq_alumni_q_'+myKey)||'[]')}catch{return[]}}
function saveAlumniQuestions(q){localStorage.setItem('campusiq_alumni_q_'+myKey,JSON.stringify(q))}

// =====================================================================
// FEATURE: SALARY & DEMAND HEATMAP
// =====================================================================
// Real-ish Ghanaian market data per KsTU course (based on job market data above)
const MARKET_DATA=[
  {code:'CPT 305',name:'AI & Machine Learning',minSalary:4000,maxSalary:10000,demand:95,openJobs:4},
  {code:'CPT 301',name:'Data Structures & Algorithms',minSalary:3000,maxSalary:8000,demand:90,openJobs:4},
  {code:'CPT 201',name:'OOP (Java)',minSalary:3000,maxSalary:8000,demand:85,openJobs:4},
  {code:'EEE 301',name:'Power Systems Engineering',minSalary:2500,maxSalary:6500,demand:80,openJobs:2},
  {code:'DSC 201',name:'Statistics for Data Science',minSalary:2500,maxSalary:6000,demand:78,openJobs:4},
  {code:'FIN 201',name:'Commercial Banking & Finance',minSalary:2500,maxSalary:6000,demand:72,openJobs:3},
  {code:'MCH 201',name:'Robotics & Automation',minSalary:2800,maxSalary:7000,demand:65,openJobs:2},
  {code:'MKT 301',name:'Digital Marketing',minSalary:2000,maxSalary:5500,demand:68,openJobs:2},
  {code:'MLT 301',name:'Haematology & Blood Banking',minSalary:2000,maxSalary:5000,demand:60,openJobs:2},
  {code:'MAT 201',name:'Calculus II',minSalary:2500,maxSalary:5500,demand:55,openJobs:3},
  {code:'FDT 201',name:'Garment Construction',minSalary:1800,maxSalary:4500,demand:45,openJobs:2},
];
function renderInsights(){
  const maxSal=Math.max(...MARKET_DATA.map(m=>m.maxSalary));
  const grid=document.getElementById('heatmap-grid');
  grid.innerHTML=`<table style="width:100%;border-collapse:collapse;font-size:0.8rem">
    <thead><tr style="border-bottom:1px solid rgba(255,255,255,0.1)">
      <th style="text-align:left;padding:0.5rem;color:#94a3b8;font-size:0.7rem;text-transform:uppercase">Course</th>
      <th style="text-align:left;padding:0.5rem;color:#94a3b8;font-size:0.7rem;text-transform:uppercase">Salary Range (GHS/mo)</th>
      <th style="text-align:left;padding:0.5rem;color:#94a3b8;font-size:0.7rem;text-transform:uppercase">Demand</th>
      <th style="text-align:left;padding:0.5rem;color:#94a3b8;font-size:0.7rem;text-transform:uppercase">Open Jobs</th>
    </tr></thead>
    <tbody>
    ${MARKET_DATA.map(m=>{
      const heat=m.demand;
      const heatColor=heat>=85?'#10b981':heat>=65?'#f59e0b':'#ef4444';
      return`<tr style="border-bottom:1px solid rgba(255,255,255,0.05)">
        <td style="padding:0.6rem 0.5rem"><strong style="color:#60c8ff">${m.code}</strong><br><span style="font-size:0.7rem;color:#475569">${m.name}</span></td>
        <td style="padding:0.6rem 0.5rem;color:#34d399;font-weight:600">${m.minSalary.toLocaleString()}–${m.maxSalary.toLocaleString()}</td>
        <td style="padding:0.6rem 0.5rem"><div style="display:flex;align-items:center;gap:0.5rem"><div style="width:80px;height:8px;background:#1e293b;border-radius:4px;overflow:hidden"><div style="width:${heat}%;height:100%;background:${heatColor}"></div></div><span style="font-size:0.72rem;color:${heatColor}">${heat}%</span></div></td>
        <td style="padding:0.6rem 0.5rem"><span class="badge bb">${m.openJobs} live</span></td>
      </tr>`;
    }).join('')}
    </tbody>
  </table>`;
  const topPaying=[...MARKET_DATA].sort((a,b)=>b.maxSalary-a.maxSalary).slice(0,5);
  document.getElementById('top-paying-list').innerHTML=topPaying.map((m,i)=>`<div style="display:flex;justify-content:space-between;align-items:center;padding:0.5rem 0;border-bottom:1px solid rgba(255,255,255,0.05)"><span style="font-size:0.82rem">${i+1}. ${m.code} — ${m.name}</span><span style="color:#34d399;font-weight:600;font-size:0.8rem">GHS ${m.maxSalary.toLocaleString()}</span></div>`).join('');
  const topDemand=[...MARKET_DATA].sort((a,b)=>b.demand-a.demand).slice(0,5);
  document.getElementById('most-demand-list').innerHTML=topDemand.map((m,i)=>`<div style="display:flex;justify-content:space-between;align-items:center;padding:0.5rem 0;border-bottom:1px solid rgba(255,255,255,0.05)"><span style="font-size:0.82rem">${i+1}. ${m.code} — ${m.name}</span><span style="color:#fcd34d;font-weight:600;font-size:0.8rem">${m.demand}% demand</span></div>`).join('');
}

// =====================================================================
// FEATURE: PORTFOLIO PIPELINE
// =====================================================================
function savePortfolioItems(items){localStorage.setItem('campusiq_portfolio_'+myKey,JSON.stringify(items))}
function renderPortfolio(){
  // populate course dropdown
  const sel=document.getElementById('pf-course');
  if(sel.children.length<=1){
    Object.keys(COURSE_SKILLS).forEach(code=>{
      const opt=document.createElement('option');opt.value=code;opt.textContent=code;sel.appendChild(opt);
    });
  }
  const link=getPortfolioLink();
  document.getElementById('portfolio-link-text').textContent=link;
  renderPortfolioGrid();
}
function getPortfolioLink(){
  const slug=(currentUser?.name||'student').toLowerCase().replace(/[^a-z0-9]+/g,'-');
  return location.origin+location.pathname.replace('careers.html','')+'portfolio/'+slug+'-'+myKey.split('@')[0];
}
function copyPortfolioLink(){
  navigator.clipboard?.writeText(getPortfolioLink()).then(()=>showNotif('🔗 Portfolio link copied to clipboard!')).catch(()=>showNotif('Link: '+getPortfolioLink()));
}
function addPortfolioItem(){
  const title=document.getElementById('pf-title').value.trim();
  const course=document.getElementById('pf-course').value;
  const desc=document.getElementById('pf-desc').value.trim();
  const skills=(document.getElementById('pf-skills').value||'').split(',').map(s=>s.trim()).filter(Boolean);
  const link=document.getElementById('pf-link').value.trim();
  if(!title||!desc){showNotif('Please add a project title and description.');return;}
  const items=getPortfolioItems();
  items.push({id:'pf_'+Date.now(),title,course,desc,skills,link,date:new Date().toLocaleDateString('en-GB',{day:'2-digit',month:'short',year:'numeric'})});
  savePortfolioItems(items);
  ['pf-title','pf-desc','pf-skills','pf-link'].forEach(id=>document.getElementById(id).value='');
  document.getElementById('pf-course').selectedIndex=0;
  renderPortfolioGrid();
  showNotif('✅ Project added to your portfolio!');
}
function renderPortfolioGrid(){
  const items=getPortfolioItems();
  const grid=document.getElementById('portfolio-grid');
  grid.innerHTML=!items.length
    ?'<div style="grid-column:1/-1;text-align:center;color:#334155;padding:2rem;font-size:0.85rem">No projects yet. Add your first project above!</div>'
    :items.map(p=>`<div class="gc">
      <div style="font-size:0.88rem;font-weight:600;margin-bottom:0.3rem">${p.title}</div>
      ${p.course?`<div style="font-size:0.72rem;color:#60c8ff;margin-bottom:0.5rem">${p.course}</div>`:''}
      <div style="font-size:0.78rem;color:#94a3b8;line-height:1.55;margin-bottom:0.6rem">${p.desc}</div>
      <div style="display:flex;gap:0.3rem;flex-wrap:wrap;margin-bottom:0.6rem">${(p.skills||[]).map(s=>`<span class="tag">${s}</span>`).join('')}</div>
      <div style="display:flex;justify-content:space-between;align-items:center">
        <span style="font-size:0.7rem;color:#475569">${p.date}</span>
        <div style="display:flex;gap:0.3rem">
          ${p.link?`<button class="btn btn-o" style="font-size:0.68rem;padding:0.25rem 0.6rem" onclick="window.open('${p.link}','_blank')">🔗 Link</button>`:''}
          <button class="btn btn-r" style="font-size:0.68rem;padding:0.25rem 0.6rem" onclick="removePortfolioItem('${p.id}')">Remove</button>
        </div>
      </div>
    </div>`).join('');
}
function removePortfolioItem(id){
  savePortfolioItems(getPortfolioItems().filter(p=>p.id!==id));
  renderPortfolioGrid();
  showNotif('Project removed from portfolio');
}
function previewPortfolio(){
  const items=getPortfolioItems();
  const win=window.open('','_blank');
  win.document.write(`<!DOCTYPE html><html><head><title>${currentUser?.name||'Student'} — Portfolio</title>
  <style>body{font-family:Arial,sans-serif;max-width:700px;margin:2rem auto;padding:1rem;background:#f8fafc;color:#1e293b}
  h1{color:#1e40af}.proj{background:#fff;border:1px solid #e2e8f0;border-radius:12px;padding:1.25rem;margin-bottom:1rem}
  .tag{display:inline-block;background:#dbeafe;color:#1e40af;padding:3px 10px;border-radius:20px;font-size:0.75rem;margin:2px}</style>
  </head><body>
  <h1>${currentUser?.name||'Student'}</h1>
  <p><strong>${currentUser?.programme||'KsTU Student'}</strong> · Kumasi Technical University</p>
  <h2>Portfolio Projects</h2>
  ${items.length?items.map(p=>`<div class="proj"><h3>${p.title}</h3>${p.course?`<p style="color:#3b82f6"><em>${p.course}</em></p>`:''}<p>${p.desc}</p><div>${(p.skills||[]).map(s=>`<span class="tag">${s}</span>`).join('')}</div>${p.link?`<p><a href="${p.link}" target="_blank">View Project →</a></p>`:''}</div>`).join(''):'<p>No projects added yet.</p>'}
  <p style="color:#94a3b8;font-size:0.8rem;margin-top:2rem">Generated by CampusIQ — Powered by Papi</p>
  </body></html>`);
}

// =====================================================================
// FEATURE: "WHO'S HIRING THIS MONTH" LIVE TICKER
// =====================================================================
function renderHiringTicker(){
  const allJobs=[...JOBS,...getPostedJobs()];
  const recentJobs=[...allJobs].sort(()=>Math.random()-0.5).slice(0,12);
  const items=recentJobs.map(j=>`🔥 <strong>${j.company}</strong> is hiring: ${j.role} (${j.location}) — ${j.pay}`);
  const tickerText=items.join('&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;');
  const el=document.getElementById('hiring-ticker-inner');
  el.innerHTML=tickerText+'&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;'+tickerText;
}

// =====================================================================
// FEATURE: SMART DEADLINE REMINDERS (banner on jobs page)
// =====================================================================
function checkDeadlineReminders(){
  const jd=getJobData();
  const savedOrApplied=Object.keys(jd).filter(id=>jd[id]==='saved');
  const urgent=JOBS.filter(j=>savedOrApplied.includes(j.id)&&j.deadlineDate)
    .map(j=>({...j,daysLeft:Math.ceil((j.deadlineDate.getTime()-Date.now())/(1000*60*60*24))}))
    .filter(j=>j.daysLeft>=0&&j.daysLeft<=7)
    .sort((a,b)=>a.daysLeft-b.daysLeft);
  if(!urgent.length)return;
  const banner=document.createElement('div');
  banner.className='gc gold';
  banner.style.marginBottom='1.25rem';
  banner.innerHTML=`<div style="display:flex;align-items:flex-start;gap:0.75rem">
    <span style="font-size:1.3rem;flex-shrink:0">⏰</span>
    <div style="flex:1">
      <div style="font-weight:600;font-size:0.85rem;margin-bottom:0.4rem">Deadline Reminders</div>
      ${urgent.map(j=>`<div style="font-size:0.8rem;color:#94a3b8;margin-bottom:0.3rem">Your saved job <strong style="color:#fcd34d">${j.role}</strong> at ${j.company} closes in <strong style="color:${j.daysLeft<=2?'#ef4444':'#fcd34d'}">${j.daysLeft} day${j.daysLeft!==1?'s':''}</strong> — <a href="#" onclick="openJob('${j.id}');return false" style="color:#60c8ff">apply now →</a></div>`).join('')}
    </div>
  </div>`;
  const grid=document.getElementById('jobs-grid');
  grid.parentNode.insertBefore(banner,grid);
}

// ===== INIT =====
renderJobs();
renderCourseJobs();
renderEmployers();
renderMyApplications();
renderEmployerPosted();
renderHiringTicker();
setTimeout(checkDeadlineReminders,300);

// Handle URL tab param
const tabParam=urlParams.get('tab');
if(tabParam==='employers')setTimeout(()=>showSec('employers',2),100);
if(tabParam==='post')setTimeout(()=>showSec('employer-portal',9),100);
</script>
</body>
</html>
