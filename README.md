# placement-tracker-
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Placement Interaction System (Demo)</title>
  <style>
    :root{
      --bg:#0f1724; --card:#0b1320; --accent:#06b6d4; --muted:#94a3b8;
      --glass: rgba(255,255,255,0.04);
      --ok:#10b981; --warn:#f59e0b; --danger:#ef4444;
      --card-radius:14px;
      font-family: Inter, ui-sans-serif, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
      color-scheme: dark;
    }
    *{box-sizing:border-box}
    html,body{height:100%}
    body{
      margin:0;
      background:linear-gradient(180deg,#071024 0%, #091423 65%);
      color:#e6eef6;
      -webkit-font-smoothing:antialiased; -moz-osx-font-smoothing:grayscale;
      padding:24px;
    }
    .container{max-width:1100px;margin:0 auto}
    header{display:flex;align-items:center;gap:16px;margin-bottom:20px}
    h1{font-size:20px;margin:0}
    .role-pills{margin-left:auto;display:flex;gap:8px;align-items:center}
    .pill{background:var(--glass);padding:8px 12px;border-radius:999px;cursor:pointer;opacity:0.9}
    .pill.active{background:linear-gradient(90deg, rgba(6,182,212,0.12), rgba(6,182,212,0.04));border:1px solid rgba(6,182,212,0.12)}
    .card{background:linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01));border-radius:var(--card-radius);padding:16px;margin-bottom:16px;box-shadow:0 6px 18px rgba(2,6,23,0.6)}
    .grid{display:grid;grid-template-columns:1fr 360px;gap:16px}
    .jobs-list{display:grid;gap:12px}
    .job{border-radius:10px;padding:12px;background:linear-gradient(180deg, rgba(255,255,255,0.015), transparent);display:flex;justify-content:space-between;align-items:center}
    .job .meta{max-width:68%}
    .job h3{margin:0 0 6px 0;font-size:16px}
    .job p{margin:0;color:var(--muted);font-size:13px}
    .btn{display:inline-block;padding:8px 12px;border-radius:9px;background:var(--accent);color:#022;cursor:pointer;border:none;font-weight:600}
    .btn.ghost{background:transparent;border:1px solid rgba(255,255,255,0.06);color:var(--muted);font-weight:600}
    .small{font-size:13px;padding:6px 10px;border-radius:8px}
    .muted{color:var(--muted)}
    label{display:block;margin:8px 0 6px 0;font-size:13px;color:var(--muted)}
    input[type="text"], input[type="number"], select, textarea{width:100%;padding:10px;border-radius:8px;border:1px solid rgba(255,255,255,0.04);background:transparent;color:inherit;font-size:14px;}
    textarea{min-height:90px;resize:vertical}
    .flex{display:flex;gap:8px;align-items:center}
    .stat{display:flex;gap:10px;align-items:center;padding:12px;border-radius:10px;background:rgba(255,255,255,0.02)}
    .stat .num{font-size:18px;font-weight:700}
    .controls{display:flex;gap:8px;flex-wrap:wrap}
    table{width:100%;border-collapse:collapse}
    th,td{padding:8px;border-bottom:1px solid rgba(255,255,255,0.03);text-align:left;font-size:13px}
    .status-chip{padding:6px 8px;border-radius:999px;font-weight:600;font-size:12px}
    .status-Applied{background:rgba(99,102,241,0.12);color:#a5b4fc}
    .status-Shortlisted{background:rgba(6,182,212,0.08);color:var(--accent)}
    .status-Interview{background:rgba(245,158,11,0.08);color:var(--warn)}
    .status-Offered{background:rgba(16,185,129,0.08);color:var(--ok)}
    .status-Rejected{background:rgba(239,68,68,0.08);color:var(--danger)}
    .status-Hired{background:linear-gradient(90deg,#06b6d4, #10b981); color:#022}
    .center{display:flex;justify-content:center;align-items:center}
    .topbar{display:flex;gap:8px;align-items:center; margin-bottom:12px}
    .search{flex:1}
    .notice{padding:10px;border-radius:8px;background:rgba(255,255,255,0.02);color:var(--muted);font-size:13px}
    footer{margin-top:20px;color:var(--muted);font-size:13px;text-align:center}
    @media (max-width:980px){.grid{grid-template-columns:1fr; }.role-pills{flex-wrap:wrap;justify-content:flex-end}}
    .link{color:var(--accent);cursor:pointer;text-decoration:underline;font-weight:600}
    .tiny{font-size:12px;color:var(--muted)}
    .danger{background:linear-gradient(90deg, rgba(239,68,68,0.12), rgba(239,68,68,0.05)); color:var(--danger)}
    .ok{background:linear-gradient(90deg, rgba(16,185,129,0.12), rgba(16,185,129,0.02)); color:var(--ok)}
    /* Login page */
    .login-wrap{display:flex;min-height:70vh;align-items:center;justify-content:center}
    .login-card{width:100%;max-width:720px;border-radius:14px;background:linear-gradient(180deg,#071021,#071523);padding:28px;border:1px solid rgba(255,255,255,0.03);box-shadow:0 10px 40px rgba(2,6,23,0.8)}
    .logo{font-weight:800;font-size:18px;letter-spacing:0.2px}
    .muted-block{color:var(--muted);margin-top:8px}
    .role-selects{display:flex;gap:8px;flex-wrap:wrap;margin-top:8px}
    /* small helpers for modal */
    #modal{position:fixed;inset:0;display:none;align-items:center;justify-content:center;padding:24px;z-index:9999}
  </style>
</head>
<body>
  <div class="container" id="appContainer">
    <!-- header + content rendered by JS -->
  </div>

  <!-- Modal container -->
  <div id="modal">
    <div style="max-width:920px;width:100%;border-radius:14px;background:linear-gradient(180deg,#071021,#071523);padding:18px;border:1px solid rgba(255,255,255,0.03);box-shadow:0 10px 40px rgba(2,6,23,0.8)">
      <div id="modalContent"></div>
    </div>
  </div>

<script>
/* ----------------------- Placement Interaction System - Single-file demo -----------------------
   - Persist: localStorage
   - Roles: Student, Employer, Placement Officer, Admin
   - Added: Login page (first screen). Clicking Login opens main interface for that user
-----------------------------------------------------------------------------------------------*/

const ROLES = ["Student","Employer","Placement Officer","Admin"];
const LS_KEY = "placement_demo_v2";

let state = null; // loaded full app state
let currentUser = null; // {id,name,role,company?}

// ---------- Utilities ----------
function uid(prefix='id'){ return prefix + '_' + Math.random().toString(36).slice(2,10); }
function nowISO(){ return new Date().toISOString(); }

function saveState(){
  localStorage.setItem(LS_KEY, JSON.stringify(state));
}
function loadState(){
  const raw = localStorage.getItem(LS_KEY);
  if(!raw) return null;
  try { return JSON.parse(raw); } catch(e){ console.warn('Failed to parse state', e); return null; }
}

function toast(msg, time=2400){
  console.log('[toast]', msg);
  const el = document.createElement('div');
  el.textContent = msg;
  el.style.position='fixed';
  el.style.bottom='28px';
  el.style.left='50%';
  el.style.transform='translateX(-50%)';
  el.style.background='rgba(0,0,0,0.6)';
  el.style.padding='10px 14px';
  el.style.borderRadius='10px';
  el.style.zIndex=99999;
  document.body.appendChild(el);
  setTimeout(()=>el.remove(), time);
}

// ---------- Default data model ----------
function defaultState(){
  return {
    users:[
      {id:'u_admin', name:'System Admin', role:'Admin'},
      {id:'u_officer', name:'Placement Officer', role:'Placement Officer'},
      {id:'u_employer1', name:'HR - AstroTech', role:'Employer', company:'AstroTech'},
      {id:'u_student1', name:'PUNITH VENKATA NAGA SAI', role:'Student'},
      {id:'u_student2', name:'SIDDHARTH', role:'Student'},
    ],
    jobs: [],
    applications: []
  };
}

// ---------- Escape helpers ----------
function escapeHtml(s){
  if (s === null || s === undefined) return '';
  return String(s)
    .replace(/&/g,'&amp;')
    .replace(/</g,'&lt;')
    .replace(/>/g,'&gt;')
    .replace(/"/g,'&quot;')
    .replace(/'/g,'&#39;');
}
function escapeAttr(s){
  if (s === null || s === undefined) return '';
  return String(s).replace(/"/g,'&quot;').replace(/&/g,'&amp;');
}
function truncate(s,n=140){
  if(!s) return '';
  return s.length>n ? s.slice(0,n-1)+'…' : s;
}
function timeAgo(iso){
  if(!iso) return '';
  const diff = Date.now() - new Date(iso).getTime();
  const sec = Math.round(diff/1000);
  if(sec < 60) return sec + 's ago';
  const min = Math.round(sec/60);
  if(min < 60) return min + 'm ago';
  const hr = Math.round(min/60);
  if(hr < 24) return hr + 'h ago';
  const days = Math.round(hr/24);
  if(days < 30) return days + 'd ago';
  return new Date(iso).toLocaleDateString();
}

// ---------- App initialization ----------
function init(){
  state = loadState();
  if(!state){
    state = defaultState();
    saveState();
  }
  // start on login page
  renderLogin();
  bindModalBackground();
  updateSidebarStats(); // optionally update stats if header exists later
}

// ---------- Login Page ----------
function renderLogin(){
  const container = document.getElementById('appContainer');
  container.innerHTML = `
    <div class="login-wrap">
      <div class="login-card">
        <div style="display:flex;justify-content:space-between;align-items:center;gap:12px">
          <div>
            <div class="logo">Placement Interaction System — Demo</div>
            <div class="muted-block">Client-side demo — data stored in browser (localStorage)</div>
          </div>
          <div class="tiny muted">No password required — choose a role and user</div>
        </div>

        <div style="height:18px"></div>

        <div style="display:grid;grid-template-columns:1fr 320px;gap:16px">
          <div>
            <label>Name</label>
            <input id="loginName" placeholder="Your name" />

            <label style="margin-top:8px">Role</label>
            <select id="loginRole">
              ${ROLES.map(r=>`<option>${r}</option>`).join('')}
            </select>

            <label style="margin-top:8px">Company (if Employer)</label>
            <input id="loginCompany" placeholder="Company name (optional)" />

            <div style="height:12px"></div>
            <div style="display:flex;gap:8px;justify-content:flex-start">
              <button class="btn" id="loginBtn">Login</button>
              <button class="btn ghost" id="loginSeed">Seed demo</button>
              <button class="btn ghost danger" id="loginReset">Reset all</button>
            </div>
          </div>

          <div>
            <div class="muted">Quick pick existing demo users</div>
            <div style="height:8px"></div>
            <div class="role-selects" id="demoUsers"></div>
            <div style="height:12px"></div>
            <div class="muted">Notes</div>
            <div class="tiny muted">This demo stores everything in your browser. Use "Reset all" to clear data. Switch roles later using the top-right pills.</div>
          </div>
        </div>
      </div>
    </div>
  `;

  document.getElementById('loginBtn').onclick = ()=> {
    const name = (document.getElementById('loginName').value || '').trim();
    const role = document.getElementById('loginRole').value;
    const company = (document.getElementById('loginCompany').value || '').trim();

    if(!name){
      alert('Enter a name to continue');
      return;
    }
    // find existing user with same name & role (case-insensitive)
    let user = state.users.find(u => u.name.toLowerCase() === name.toLowerCase() && u.role === role);
    if(!user){
      // create user
      user = { id: uid('u'), name, role };
      if(role === 'Employer' && company) user.company = company;
      state.users.push(user);
      saveState();
    }
    currentUser = user;
    renderAppShell();
    renderMain();
  };

  document.getElementById('loginSeed').onclick = ()=> {
    seedDemo();
    // re-render user picks
    renderDemoUsers();
    toast('Demo seeded');
  };
  document.getElementById('loginReset').onclick = ()=> {
    if(confirm('This will clear all demo data stored in your browser. Continue?')){
      localStorage.removeItem(LS_KEY);
      state = defaultState();
      saveState();
      currentUser = null;
      renderLogin();
      toast('Data reset');
    }
  };

  renderDemoUsers();
}

function renderDemoUsers(){
  const el = document.getElementById('demoUsers');
  if(!el) return;
  el.innerHTML = '';
  (state.users || []).forEach(u=>{
    const btn = document.createElement('div');
    btn.className = 'pill';
    btn.style.cursor='pointer';
    btn.textContent = `${u.name} — ${u.role}`;
    btn.onclick = ()=> {
      currentUser = u;
      renderAppShell();
      renderMain();
    };
    el.appendChild(btn);
  });
}

// ---------- App shell (header + grid) ----------
function renderAppShell(){
  const container = document.getElementById('appContainer');
  container.innerHTML = `
    <header>
      <div>
        <h1>Placement Interaction System</h1>
        <div class="tiny">Client-side demo — data stored in browser (localStorage)</div>
      </div>
      <div class="role-pills" id="rolePills"></div>
    </header>

    <div class="grid">
      <main>
        <div id="mainContent"></div>
      </main>

      <aside>
        <div class="card" id="sidebar">
          <div class="muted">Quick actions</div>
          <div style="height:12px"></div>
          <div class="controls">
            <button class="btn" id="btnNewJob">Post Job</button>
            <button class="btn ghost" id="btnMyApps">My Applications</button>
            <button class="btn ghost" id="btnReports">Reports</button>
          </div>
          <div style="height:12px"></div>

          <div class="muted">Statistics</div>
          <div style="height:8px"></div>
          <div class="stat">
            <div>
              <div class="num" id="statJobs">0</div>
              <div class="tiny muted">Active jobs</div>
            </div>
            <div style="flex:1"></div>
            <div>
              <div class="num" id="statApplications">0</div>
              <div class="tiny muted">Applications</div>
            </div>
          </div>
          <div style="height:12px"></div>
          <div class="muted">Demo data</div>
          <div style="height:8px"></div>
          <div class="controls">
            <button class="btn ghost" id="btnSeed">Seed demo</button>
            <button class="btn ghost danger" id="btnReset">Reset all</button>
          </div>
        </div>

        <div style="height:12px"></div>

        <div class="card">
          <div class="muted">Info</div>
          <div style="height:8px"></div>
          <div class="tiny">Use the top-right pills to switch roles (no password). Data is in localStorage — safe to experiment.</div>
        </div>
      </aside>
    </div>

    <footer class="tiny">Built for demo purposes. You can adapt this to a backend by replacing localStorage calls.</footer>
  `;

  renderRolePills();
  bindSidebar();
  updateSidebarStats();
}

// render role pills
function renderRolePills(){
  const box = document.getElementById('rolePills');
  box.innerHTML = '';
  ROLES.forEach(r=>{
    const p = document.createElement('div');
    p.className = 'pill' + (currentUser && currentUser.role === r ? ' active' : '');
    p.textContent = r;
    p.onclick = ()=> switchRole(r);
    box.appendChild(p);
  });

  // user display pill
  const userEl = document.createElement('div');
  userEl.className = 'pill';
  userEl.style.marginLeft = '8px';
  userEl.innerHTML = `<strong style="font-weight:700">${escapeHtml(currentUser?.name || 'Guest')}</strong><div class="tiny muted">${escapeHtml(currentUser?.role || '')}</div>`;
  userEl.onclick = ()=> {
    // quick logout / re-login action
    if(confirm('Logout and return to login screen?')) {
      currentUser = null;
      renderLogin();
    }
  };
  box.appendChild(userEl);
}

function switchRole(role){
  // pick a sample user of that role from state if exists
  const sample = state && state.users && state.users.find(u => u.role === role);
  if(sample){
    currentUser = sample;
  } else {
    currentUser = { id: uid('u'), name: `Demo ${role}`, role };
    state.users.push(currentUser);
    saveState();
  }
  renderAppShell();
  renderMain();
}

// ---------- Main renderer (delegates by role) ----------
function renderMain(){
  const el = document.getElementById('mainContent');
  el.innerHTML = '';
  if(!currentUser){
    el.innerHTML = `<div class="card"><div class="muted">No user</div><div style="height:8px"></div><div>Please login to continue.</div></div>`;
    return;
  }
  if(currentUser.role === 'Student') renderStudentView(el);
  else if(currentUser.role === 'Employer') renderEmployerView(el);
  else if(currentUser.role === 'Placement Officer') renderOfficerView(el);
  else if(currentUser.role === 'Admin') renderAdminView(el);
  updateSidebarStats();
}

/* ---------------- Student View ---------------- */
function renderStudentView(container){
  const card = document.createElement('div'); card.className='card';
  card.innerHTML = `
    <div class="topbar">
      <div style="flex:1">
        <div class="muted">Student Portal</div>
        <h2 style="margin:2px 0 0 0">${escapeHtml(currentUser?.name || 'Student')}</h2>
        <div class="tiny muted">Role: Student — browse and apply to opportunities</div>
      </div>
      <div style="width:36%">
        <label class="tiny muted">Search</label>
        <input id="jobSearch" placeholder="Search by title, company, location..." />
      </div>
    </div>
    <div id="jobsContainer"></div>
  `;
  container.appendChild(card);
  const jobsContainer = card.querySelector('#jobsContainer');
  const search = card.querySelector('#jobSearch');
  search.addEventListener('input', ()=> loadJobsList(jobsContainer, search.value));
  loadJobsList(jobsContainer,'');
}

function loadJobsList(container, filter){
  const jobs = (state.jobs || []).filter(j=> j.active !== false);
  const q = (filter || '').toLowerCase();
  const filtered = jobs.filter(j=>{
    if(!q) return true;
    return `${j.title} ${j.company} ${j.location}`.toLowerCase().includes(q);
  }).sort((a,b)=> new Date(b.createdAt) - new Date(a.createdAt));

  container.innerHTML = '';
  if(filtered.length === 0){
    container.innerHTML = `<div class="notice">No jobs found. Employers can post positions. Try seeding demo data.</div>`;
    return;
  }
  const jl = document.createElement('div'); jl.className='jobs-list';
  filtered.forEach(job=>{
    const jobEl = document.createElement('div'); jobEl.className='job';
    jobEl.innerHTML = `
      <div class="meta">
        <h3>${escapeHtml(job.title)} <span class="tiny muted"> — ${escapeHtml(job.company)}</span></h3>
        <p>${escapeHtml(job.location)} · ${job.salary ? '₹'+escapeHtml(job.salary) : 'Salary info not provided'}</p>
        <div class="tiny muted" style="margin-top:6px">${truncate(escapeHtml(job.description),160)}</div>
      </div>
      <div class="center" style="flex-direction:column;gap:8px">
        <div class="tiny muted">Posted ${timeAgo(job.createdAt)}</div>
        <div style="height:6px"></div>
        <button class="small btn" onclick="viewJob('${job.id}')">View & Apply</button>
      </div>
    `;
    jl.appendChild(jobEl);
  });
  container.appendChild(jl);
}

/* ---------- View job modal & apply ---------- */
function viewJob(jobId){
  const job = state.jobs.find(j => j.id === jobId);
  if(!job){ toast('Job not found'); return; }
  showModal(`
    <div style="display:flex;gap:12px">
      <div style="flex:1">
        <h2 style="margin:0">${escapeHtml(job.title)}</h2>
        <div class="tiny muted">${escapeHtml(job.company)} • ${escapeHtml(job.location)}</div>
        <div style="height:12px"></div>
        <div class="muted">Description</div>
        <div style="height:6px"></div>
        <div class="tiny" style="white-space:pre-wrap">${escapeHtml(job.description)}</div>
        <div style="height:10px"></div>
        <div class="muted">Salary</div>
        <div class="tiny">${job.salary ? '₹' + escapeHtml(job.salary) : 'Not specified'}</div>
        <div style="height:12px"></div>
        <div class="muted">Status: <strong class="tiny">${job.active ? 'Open' : 'Closed'}</strong></div>
      </div>

      <div style="width:320px">
        <div class="muted">Apply</div>
        <div style="height:8px"></div>
        <label>Name</label><input id="applyName" value="${escapeAttr(currentUser?.name || '')}" />
        <label>Resume (paste / brief)</label><textarea id="applyResume" placeholder="Describe your skills, CGPA, projects..."></textarea>

        <div style="height:8px"></div>
        <div class="flex center" style="justify-content:flex-end">
          <button class="btn ghost" onclick="closeModal()">Cancel</button>
          <button class="btn" id="applyBtn">Apply</button>
        </div>
      </div>
    </div>
  `);
  document.getElementById('applyBtn').onclick = ()=> {
    const name = document.getElementById('applyName').value.trim();
    const resume = document.getElementById('applyResume').value.trim();
    if(!name || !resume){ alert('Please provide name and resume text'); return; }
    submitApplication(jobId, name, resume);
  };
}

function submitApplication(jobId, name, resume){
  const job = state.jobs.find(j => j.id === jobId);
  if(!job || job.active === false){ alert('Job closed'); closeModal(); return; }
  const existing = state.applications.find(a => a.jobId === jobId && a.studentName.toLowerCase() === name.toLowerCase());
  if(existing){ alert('You already applied to this job'); return; }
  const app = {
    id: uid('app'),
    jobId: jobId,
    studentId: currentUser?.id || uid('u'),
    studentName: name,
    resume,
    status: 'Applied',
    appliedAt: nowISO(),
    history: [{status:'Applied', at: nowISO(), by: name}]
  };
  state.applications.push(app);
  saveState();
  closeModal();
  toast('Application submitted');
  updateSidebarStats();
}

/* ---------------- Employer View ---------------- */
function renderEmployerView(container){
  const employerUser = currentUser || {id:uid('u'), name:'Employer', role:'Employer', company:'YourCo'};
  const myCompany = employerUser.company || 'Your Company';
  const card = document.createElement('div'); card.className='card';
  card.innerHTML = `
    <div style="display:flex;align-items:center;gap:12px;justify-content:space-between">
      <div>
        <div class="muted">Employer Portal</div>
        <h2 style="margin:2px 0 0 0">${escapeHtml(myCompany)}</h2>
        <div class="tiny muted">Post jobs and review applicants</div>
      </div>
      <div class="flex">
        <button class="btn" id="btnPostJobNow">New Job</button>
        <button class="btn ghost" id="btnViewApps">All Applications</button>
      </div>
    </div>
    <div style="height:12px"></div>
    <div id="employerJobs"></div>
  `;
  container.appendChild(card);
  card.querySelector('#btnPostJobNow').onclick = ()=> openJobForm();
  card.querySelector('#btnViewApps').onclick = ()=> renderEmployerApplications();
  loadEmployerJobs(card.querySelector('#employerJobs'));
}

function loadEmployerJobs(container){
  const jobs = (state.jobs || []).filter(j => j.postedBy === currentUser?.id);
  container.innerHTML = '';
  if(jobs.length === 0){
    container.innerHTML = `<div class="notice">You have not posted any jobs. Click "New Job" to create one.</div>`;
    return;
  }
  const list = document.createElement('div'); list.className='jobs-list';
  jobs.sort((a,b)=> new Date(b.createdAt) - new Date(a.createdAt)).forEach(job=>{
    const el = document.createElement('div'); el.className='job';
    el.innerHTML = `
      <div>
        <h3>${escapeHtml(job.title)}</h3>
        <div class="tiny muted">${escapeHtml(job.location)} · ${job.active ? 'Open' : 'Closed'}</div>
        <div class="tiny muted">${truncate(escapeHtml(job.description),120)}</div>
      </div>
      <div style="display:flex;flex-direction:column;align-items:flex-end;gap:8px">
        <button class="small btn ghost" onclick="editJob('${job.id}')">Edit</button>
        <div style="display:flex;gap:6px">
          <button class="small btn" onclick="viewJobApplicants('${job.id}')">View Applicants</button>
          <button class="small btn" onclick="toggleJobActive('${job.id}')">${job.active ? 'Close' : 'Reopen'}</button>
        </div>
      </div>
    `;
    list.appendChild(el);
  });
  container.appendChild(list);
}

/* ---------- Job form (create/edit) ---------- */
let _editingJobId = null;
function openJobForm(editId){
  const editJob = editId ? state.jobs.find(j => j.id === editId) : null;
  _editingJobId = editId || null;
  showModal(`
    <div style="display:flex;gap:12px">
      <div style="flex:1">
        <h2>${editJob ? 'Edit Job' : 'Post New Job'}</h2>
        <label>Title</label><input id="jobTitle" value="${escapeAttr(editJob?.title||'')}" />
        <label>Location</label><input id="jobLocation" value="${escapeAttr(editJob?.location||'')}" />
        <label>Salary (optional)</label><input id="jobSalary" type="number" value="${escapeAttr(editJob?.salary||'')}" />
        <label>Company</label><input id="jobCompany" value="${escapeAttr(editJob?.company || (currentUser?.company || ''))}" />
        <label>Description</label><textarea id="jobDesc">${escapeAttr(editJob?.description||'')}</textarea>
        <div style="height:10px"></div>
        <div class="flex" style="justify-content:flex-end">
          <button class="btn ghost" onclick="closeModal()">Cancel</button>
          <button class="btn" id="saveJobBtn">${editJob ? 'Save' : 'Post'}</button>
        </div>
      </div>
    </div>
  `);
  document.getElementById('saveJobBtn').onclick = ()=> {
    const title = document.getElementById('jobTitle').value.trim();
    const location = document.getElementById('jobLocation').value.trim();
    const salary = document.getElementById('jobSalary').value.trim();
    const company = document.getElementById('jobCompany').value.trim();
    const desc = document.getElementById('jobDesc').value.trim();
    if(!title || !company || !desc){ alert('Please provide title, company, and description'); return; }

    if(_editingJobId){
      const job = state.jobs.find(j => j.id === _editingJobId);
      if(!job) { alert('Job not found'); closeModal(); return; }
      job.title = title; job.location = location; job.salary = salary || null; job.company = company; job.description = desc;
      saveState();
      closeModal();
      toast('Job updated');
      renderMain();
      updateSidebarStats();
    } else {
      const job = {
        id: uid('job'),
        title,
        location,
        salary: salary || null,
        company,
        description: desc,
        createdAt: nowISO(),
        active: true,
        postedBy: currentUser?.id || uid('u')
      };
      state.jobs.push(job);
      saveState();
      closeModal();
      toast('Job posted');
      renderMain();
      updateSidebarStats();
    }
  };
}
function editJob(id){ openJobForm(id); }
function toggleJobActive(id){
  const job = state.jobs.find(j => j.id === id);
  if(!job) return;
  job.active = !job.active;
  saveState();
  toast(job.active ? 'Job reopened' : 'Job closed');
  renderMain();
  updateSidebarStats();
}

/* ---------- View applicants for a job ---------- */
function viewJobApplicants(jobId){
  const job = state.jobs.find(j => j.id === jobId);
  if(!job){ toast('Job not found'); return; }
  const apps = state.applications.filter(a => a.jobId === jobId).sort((a,b)=> new Date(b.appliedAt) - new Date(a.appliedAt));
  showModal(`
    <div style="display:flex;gap:12px">
      <div style="flex:1">
        <h2>${escapeHtml(job.title)} — Applicants</h2>
        <div class="tiny muted">${apps.length} applications</div>
        <div style="height:8px"></div>
        <table style="width:100%"><thead><tr><th>Student</th><th>Applied</th><th>Status</th><th></th></tr></thead><tbody id="appTableBody"></tbody></table>
      </div>
    </div>
  `);
  const tbody = document.getElementById('appTableBody');
  tbody.innerHTML = '';
  if(apps.length === 0){
    tbody.innerHTML = `<tr><td colspan="4" class="muted tiny">No applications yet</td></tr>`;
    return;
  }
  apps.forEach(app=>{
    const tr = document.createElement('tr');
    tr.innerHTML = `
      <td>${escapeHtml(app.studentName)}</td>
      <td class="tiny muted">${new Date(app.appliedAt).toLocaleString()}</td>
      <td><span class="status-chip status-${escapeHtml(app.status)}">${escapeHtml(app.status)}</span></td>
      <td style="text-align:right"><button class="small btn ghost" onclick='viewApplication("${app.id}")'>View</button></td>
    `;
    tbody.appendChild(tr);
  });
}

/* ---------- View single application and update status ---------- */
function viewApplication(appId){
  const app = state.applications.find(a => a.id === appId);
  if(!app){ toast('Application not found'); return; }
  const job = state.jobs.find(j => j.id === app.jobId) || {};
  showModal(`
    <div style="display:flex;gap:12px">
      <div style="flex:1">
        <h2>${escapeHtml(app.studentName)}</h2>
        <div class="tiny muted">${escapeHtml(job.title)} • ${escapeHtml(job.company)}</div>
        <div style="height:8px"></div>
        <div class="muted">Resume</div>
        <div style="height:6px"></div>
        <div class="tiny" style="white-space:pre-wrap">${escapeHtml(app.resume)}</div>
        <div style="height:12px"></div>
        <div class="muted">History</div>
        <div style="height:6px"></div>
        <div class="tiny muted" id="appHistory">${escapeHtml(app.history.map(h=>`${h.status} — ${new Date(h.at).toLocaleString()} by ${h.by || 'system'}`).join('\\n'))}</div>
      </div>

      <div style="width:300px">
        <div class="muted">Change status</div>
        <div style="height:8px"></div>
        <select id="statusSelect">
          <option>Applied</option>
          <option>Shortlisted</option>
          <option>Interview</option>
          <option>Offered</option>
          <option>Rejected</option>
          <option>Hired</option>
        </select>
        <div style="height:10px"></div>
        <label class="tiny muted">Comment (optional)</label>
        <input id="statusBy" placeholder="Interviewer / HR name" value="${escapeAttr(currentUser?.name || '')}" />
        <div style="height:12px"></div>
        <div style="display:flex;justify-content:flex-end;gap:8px">
          <button class="btn ghost" onclick="closeModal()">Close</button>
          <button class="btn" id="saveStatusBtn">Save</button>
        </div>
      </div>
    </div>
  `);
  document.getElementById('statusSelect').value = app.status;
  document.getElementById('saveStatusBtn').onclick = ()=> {
    const status = document.getElementById('statusSelect').value;
    const by = document.getElementById('statusBy').value.trim() || currentUser?.name || 'HR';
    updateApplicationStatus(appId, status, by);
    closeModal();
    renderMain();
    updateSidebarStats();
  };
}

function updateApplicationStatus(appId, status, by){
  const app = state.applications.find(a => a.id === appId);
  if(!app) return;
  app.status = status;
  app.history = app.history || [];
  app.history.push({ status, at: nowISO(), by });
  saveState();
  toast('Application status updated to ' + status);
}

/* ---------------- Placement Officer View ---------------- */
function renderOfficerView(container){
  const card = document.createElement('div'); card.className='card';
  card.innerHTML = `
    <div style="display:flex;align-items:center;justify-content:space-between">
      <div>
        <div class="muted">Placement Officer</div>
        <h2 style="margin:2px 0 0 0">${escapeHtml(currentUser?.name || 'Placement Officer')}</h2>
        <div class="tiny muted">Track placement records and generate reports</div>
      </div>
      <div style="width:38%">
        <label class="tiny muted">Filter by status</label>
        <select id="filterStatus">
          <option value="">All</option>
          <option>Applied</option>
          <option>Shortlisted</option>
          <option>Interview</option>
          <option>Offered</option>
          <option>Hired</option>
          <option>Rejected</option>
        </select>
      </div>
    </div>
    <div style="height:10px"></div>
    <div id="officerTable"></div>
    <div style="height:8px"></div>
    <div style="display:flex;gap:8px;justify-content:flex-end">
      <button class="btn ghost" id="downloadCSV">Download CSV</button>
      <button class="btn ok" id="generatePlacement">Generate Placement Report</button>
    </div>
  `;
  container.appendChild(card);

  const tableWrap = card.querySelector('#officerTable');
  const filter = card.querySelector('#filterStatus');
  filter.onchange = ()=> loadOfficerTable(tableWrap, filter.value);
  loadOfficerTable(tableWrap, '');

  card.querySelector('#downloadCSV').onclick = ()=> downloadCSV();
  card.querySelector('#generatePlacement').onclick = ()=> generatePlacementReport();
}

function loadOfficerTable(container, status){
  let apps = state.applications.slice().sort((a,b)=> new Date(b.appliedAt)-new Date(a.appliedAt));
  if(status) apps = apps.filter(a => a.status === status);
  container.innerHTML = '';
  if(apps.length === 0){
    container.innerHTML = `<div class="notice">No applications found for that filter.</div>`;
    return;
  }
  const table = document.createElement('table');
  table.innerHTML = `<thead><tr><th>Student</th><th>Job</th><th>Company</th><th>Applied</th><th>Status</th><th></th></tr></thead><tbody></tbody>`;
  const tbody = table.querySelector('tbody');
  apps.forEach(a=>{
    const job = state.jobs.find(j => j.id === a.jobId) || {};
    const tr = document.createElement('tr');
    tr.innerHTML = `
      <td>${escapeHtml(a.studentName)}</td>
      <td>${escapeHtml(job.title || '--')}</td>
      <td>${escapeHtml(job.company || '--')}</td>
      <td class="tiny muted">${new Date(a.appliedAt).toLocaleString()}</td>
      <td><span class="status-chip status-${escapeHtml(a.status)}">${escapeHtml(a.status)}</span></td>
      <td style="text-align:right"><button class="small btn ghost" onclick='viewApplication("${a.id}")'>View</button></td>
    `;
    tbody.appendChild(tr);
  });
  container.appendChild(table);
}

function downloadCSV(){
  const rows = [['Application ID','Student','Job','Company','Status','Applied At','Resume']];
  state.applications.forEach(a=>{
    const job = state.jobs.find(j => j.id === a.jobId) || {};
    rows.push([a.id, a.studentName, job.title || '', job.company || '', a.status, a.appliedAt, (a.resume || '').replace(/\n/g,' ')]);
  });
  const csv = rows.map(r => r.map(c => `"${String(c).replace(/"/g,'""')}"`).join(',')).join('\n');
  const blob = new Blob([csv], {type:'text/csv'});
  const url = URL.createObjectURL(blob);
  const a = document.createElement('a');
  a.href = url;
  a.download = 'applications.csv';
  document.body.appendChild(a); a.click(); a.remove();
  URL.revokeObjectURL(url);
  toast('CSV downloaded');
}

function generatePlacementReport(){
  const hired = state.applications.filter(a => a.status === 'Hired');
  if(hired.length === 0){ alert('No placements (Hired) found'); return; }
  const report = hired.map(h=>{
    const job = state.jobs.find(j => j.id === h.jobId) || {};
    return `${h.studentName} — ${job.title || '--'} at ${job.company || '--'} (applied ${new Date(h.appliedAt).toLocaleDateString()})`;
  }).join('\n');
  showModal(`
    <div>
      <h2>Placement Report — ${hired.length} Hired</h2>
      <div style="height:8px"></div>
      <textarea style="min-height:200px;width:100%">${escapeAttr(report)}</textarea>
      <div style="height:10px"></div>
      <div style="display:flex;justify-content:flex-end;gap:8px">
        <button class="btn ghost" onclick="closeModal()">Close</button>
        <button class="btn" id="downloadReport">Download</button>
      </div>
    </div>
  `);
  document.getElementById('downloadReport').onclick = ()=> {
    const blob = new Blob([report], {type:'text/plain'});
    const url = URL.createObjectURL(blob);
    const a = document.createElement('a'); a.href = url; a.download = 'placement-report.txt';
    document.body.appendChild(a); a.click(); a.remove(); URL.revokeObjectURL(url);
    toast('Report downloaded');
  };
}

/* ---------------- Admin View ---------------- */
function renderAdminView(container){
  const card = document.createElement('div'); card.className='card';
  card.innerHTML = `
    <div style="display:flex;align-items:center;justify-content:space-between">
      <div>
        <div class="muted">Admin Console</div>
        <h2 style="margin:2px 0 0 0">${escapeHtml(currentUser?.name || 'Admin')}</h2>
        <div class="tiny muted">Manage users and system data</div>
      </div>
      <div style="display:flex;gap:8px">
        <button class="btn" id="btnAddUser">Add User</button>
        <button class="btn ghost danger" id="btnResetAll">Reset Data</button>
      </div>
    </div>
    <div style="height:12px"></div>
    <div id="adminUsers"></div>
  `;
  container.appendChild(card);
  card.querySelector('#btnAddUser').onclick = ()=> openAddUserForm();
  card.querySelector('#btnResetAll').onclick = ()=> {
    if(confirm('Reset everything? This clears local data.')) {
      resetAll();
    }
  };
  loadAdminUsers(card.querySelector('#adminUsers'));
}

function loadAdminUsers(container){
  const users = state.users || [];
  container.innerHTML = '';
  const table = document.createElement('table');
  table.innerHTML = `<thead><tr><th>Name</th><th>Role</th><th>Company</th><th></th></tr></thead><tbody></tbody>`;
  const tbody = table.querySelector('tbody');
  users.forEach(u=>{
    const row = document.createElement('tr');
    row.innerHTML = `
      <td>${escapeHtml(u.name)}</td>
      <td>${escapeHtml(u.role)}</td>
      <td>${escapeHtml(u.company || '')}</td>
      <td style="text-align:right">
        <button class="small btn ghost" onclick='editUser("${u.id}")'>Edit</button>
        <button class="small btn danger" onclick='deleteUser("${u.id}")'>Delete</button>
      </td>
    `;
    tbody.appendChild(row);
  });
  container.appendChild(table);
}

function openAddUserForm(){
  showModal(`
    <div>
      <h2>Create User</h2>
      <label>Name</label><input id="newName" />
      <label>Role</label>
      <select id="newRole">${ROLES.map(r=>`<option>${r}</option>`).join('')}</select>
      <label>Company (if Employer)</label><input id="newCompany" />
      <div style="height:12px"></div>
      <div style="display:flex;justify-content:flex-end;gap:8px">
        <button class="btn ghost" onclick="closeModal()">Cancel</button>
        <button class="btn" id="createUserBtn">Create</button>
      </div>
    </div>
  `);
  document.getElementById('createUserBtn').onclick = ()=> {
    const name = document.getElementById('newName').value.trim();
    const role = document.getElementById('newRole').value;
    const company = document.getElementById('newCompany').value.trim();
    if(!name || !role){ alert('Name and role required'); return; }
    state.users.push({ id: uid('u'), name, role, company: company || undefined });
    saveState();
    closeModal();
    renderMain();
    toast('User created');
  };
}

function editUser(id){
  const u = state.users.find(x => x.id === id);
  if(!u) return;
  showModal(`
    <div>
      <h2>Edit User</h2>
      <label>Name</label><input id="editName" value="${escapeAttr(u.name)}" />
      <label>Role</label>
      <select id="editRole">${ROLES.map(r=>`<option ${r===u.role ? 'selected':''}>${r}</option>`).join('')}</select>
      <label>Company</label><input id="editCompany" value="${escapeAttr(u.company || '')}" />
      <div style="height:12px"></div>
      <div style="display:flex;justify-content:flex-end;gap:8px">
        <button class="btn ghost" onclick="closeModal()">Cancel</button>
        <button class="btn" id="saveUserBtn">Save</button>
      </div>
    </div>
  `);
  document.getElementById('saveUserBtn').onclick = ()=> {
    u.name = document.getElementById('editName').value.trim();
    u.role = document.getElementById('editRole').value;
    u.company = document.getElementById('editCompany').value.trim() || undefined;
    saveState();
    closeModal();
    renderMain();
    toast('User updated');
  };
}
function deleteUser(id){
  if(!confirm('Delete this user?')) return;
  state.users = state.users.filter(u => u.id !== id);
  saveState();
  renderMain();
  toast('User deleted');
}

/* ---------------- Sidebar binds & utilities ---------------- */
function bindSidebar(){
  const btnNew = document.getElementById('btnNewJob');
  if(btnNew) btnNew.onclick = ()=> {
    if(!currentUser || currentUser.role !== 'Employer'){ alert('Switch to Employer role to post jobs'); return; }
    openJobForm();
  };
  const btnMy = document.getElementById('btnMyApps');
  if(btnMy) btnMy.onclick = ()=> {
    if(!currentUser || currentUser.role !== 'Student'){ alert('Switch to Student to see your applications'); return; }
    showMyApplications();
  };
  const btnRpt = document.getElementById('btnReports');
  if(btnRpt) btnRpt.onclick = ()=> {
    if(!currentUser || currentUser.role !== 'Placement Officer'){ alert('Switch to Placement Officer to see reports'); return; }
    // switch view to Placement Officer
    switchRole('Placement Officer');
  };
  const btnSeed = document.getElementById('btnSeed');
  if(btnSeed) btnSeed.onclick = seedDemo;
  const btnReset = document.getElementById('btnReset');
  if(btnReset) btnReset.onclick = ()=> { if(confirm('Clear all local demo data?')) resetAll(); };

  // Also bind login-level seed/reset if present
  const loginSeed = document.getElementById('loginSeed');
  if(loginSeed) loginSeed.onclick = seedDemo;
}

/* ---------- Student: my apps ---------- */
function showMyApplications(){
  const my = state.applications.filter(a => (currentUser?.id && a.studentId === currentUser.id) || (a.studentName.toLowerCase() === (currentUser?.name || '').toLowerCase()));
  showModal(`
    <div>
      <h2>My Applications</h2>
      <div class="tiny muted">Total: ${my.length}</div>
      <div style="height:8px"></div>
      <table><thead><tr><th>Job</th><th>Company</th><th>Applied</th><th>Status</th></tr></thead><tbody id="myAppsBody"></tbody></table>
      <div style="height:12px"></div>
      <div style="display:flex;justify-content:flex-end"><button class="btn ghost" onclick="closeModal()">Close</button></div>
    </div>
  `);
  const tbody = document.getElementById('myAppsBody');
  tbody.innerHTML = '';
  my.sort((a,b)=> new Date(b.appliedAt) - new Date(a.appliedAt)).forEach(a=>{
    const job = state.jobs.find(j => j.id === a.jobId) || {};
    const tr = document.createElement('tr');
    tr.innerHTML = `
      <td>${escapeHtml(job.title || '--')}</td>
      <td>${escapeHtml(job.company || '--')}</td>
      <td class="tiny muted">${new Date(a.appliedAt).toLocaleString()}</td>
      <td><span class="status-chip status-${escapeHtml(a.status)}">${escapeHtml(a.status)}</span></td>
    `;
    tbody.appendChild(tr);
  });
}

/* ---------- Seed / Reset ---------- */
function seedDemo(){
  state = defaultState();
  // sample jobs
  state.jobs = [
    {id:'job_1', title:'Frontend Developer', company:'AstroTech', location:'Bengaluru', salary:1200000, description:'Work on React-based UI, collaborate with design team. Preferably 1-3 years experience.', createdAt: new Date(Date.now()-1000*60*60*24*7).toISOString(), active:true, postedBy:'u_employer1'},
    {id:'job_2', title:'Data Analyst', company:'DataHive', location:'Hyderabad', salary:800000, description:'Data analysis, SQL, basic ML, reporting dashboards.', createdAt: new Date(Date.now()-1000*60*60*24*10).toISOString(), active:true, postedBy:'u_employer1'},
    {id:'job_3', title:'NOC Engineer', company:'NetWorks', location:'Remote', salary:600000, description:'Networks monitoring, incident management.', createdAt: new Date(Date.now()-1000*60*60*24*2).toISOString(), active:true, postedBy:'u_employer1'}
  ];
  state.applications = [
    {id:'app_1', jobId:'job_1', studentId:'u_student1', studentName:'Ananya Sharma', resume:'CGPA 8.2; React, JS, internship at XYZ', status:'Interview', appliedAt: new Date(Date.now()-1000*60*60*24*5).toISOString(), history:[{status:'Applied',at:new Date(Date.now()-1000*60*60*24*5).toISOString(),by:'Ananya Sharma'},{status:'Shortlisted',at:new Date(Date.now()-1000*60*60*24*4).toISOString(),by:'HR'}]},
    {id:'app_2', jobId:'job_2', studentId:'u_student2', studentName:'Ramesh Kumar', resume:'CGPA 7.5; SQL, Excel; internship — analytics', status:'Applied', appliedAt: new Date(Date.now()-1000*60*60*24*2).toISOString(), history:[{status:'Applied',at:new Date(Date.now()-1000*60*60*24*2).toISOString(),by:'Ramesh Kumar'}]}
  ];
  saveState();
  renderLogin(); // jump to login so user can pick seeded users
  toast('Demo data seeded');
}

function resetAll(){
  localStorage.removeItem(LS_KEY);
  state = defaultState();
  saveState();
  currentUser = null;
  renderLogin();
  toast('Data reset');
}

/* ---------------- Modal helpers ---------------- */
function showModal(html){
  const m = document.getElementById('modal');
  m.style.display = 'flex';
  document.getElementById('modalContent').innerHTML = html;
  // close on background click handled globally
}
function closeModal(){
  const m = document.getElementById('modal');
  m.style.display = 'none';
  document.getElementById('modalContent').innerHTML = '';
}
function bindModalBackground(){
  const m = document.getElementById('modal');
  m.addEventListener('click', (e) => {
    // if clicked outside inner card, close
    if(e.target === m) closeModal();
  });
}

/* ---------------- Small helpers ---------------- */
function updateSidebarStats(){
  const elJobs = document.getElementById('statJobs');
  const elApps = document.getElementById('statApplications');
  if(elJobs) elJobs.textContent = (state.jobs || []).filter(j => j.active !== false).length;
  if(elApps) elApps.textContent = (state.applications || []).length;
}

/* ----------------- Misc admin helpers for demo ----------------- */
function renderEmployerApplications(){
  const jobs = state.jobs.filter(j => j.postedBy === currentUser?.id).map(j => j.id);
  const apps = state.applications.filter(a => jobs.includes(a.jobId));
  showModal(`
    <div>
      <h2>All Applications</h2>
      <div class="tiny muted">Total: ${apps.length}</div>
      <div style="height:8px"></div>
      <table><thead><tr><th>Student</th><th>Job</th><th>Status</th><th>Applied</th><th></th></tr></thead><tbody id="empAppsBody"></tbody></table>
      <div style="height:12px"></div>
      <div style="display:flex;justify-content:flex-end"><button class="btn ghost" onclick="closeModal()">Close</button></div>
    </div>
  `);
  const tbody = document.getElementById('empAppsBody');
  tbody.innerHTML = '';
  apps.forEach(a=>{
    const job = state.jobs.find(j => j.id === a.jobId) || {};
    const tr = document.createElement('tr');
    tr.innerHTML = `
      <td>${escapeHtml(a.studentName)}</td>
      <td>${escapeHtml(job.title || '--')}</td>
      <td><span class="status-chip status-${escapeHtml(a.status)}">${escapeHtml(a.status)}</span></td>
      <td class="tiny muted">${new Date(a.appliedAt).toLocaleString()}</td>
      <td style="text-align:right"><button class="small btn ghost" onclick='viewApplication("${a.id}")'>View</button></td>
    `;
    tbody.appendChild(tr);
  });
}

/* ----------------- Startup ----------------- */
init();

/* ----------------- Expose some functions used inline in HTML strings ----------------- */
window.openJobForm = openJobForm;
window.viewJob = viewJob;
window.viewJobApplicants = viewJobApplicants;
window.viewApplication = viewApplication;
window.editJob = editJob;
window.toggleJobActive = toggleJobActive;
window.seedDemo = seedDemo;
window.resetAll = resetAll;
window.editUser = editUser;
window.deleteUser = deleteUser;
</script>
</body>
</html>
