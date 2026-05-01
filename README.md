# expense-tracker
A Django expense tracker web app with login, dashboard and expense management
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8"/>
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>
<title>Spendly</title>
<link href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600&family=Fraunces:wght@700&display=swap" rel="stylesheet"/>
<style>
*,*::before,*::after{box-sizing:border-box;margin:0;padding:0;}
:root{
  --bg:#eeedf5;--card:#fff;--purple:#6b3fa0;--purple-light:#e8e0f5;
  --orange:#f5a623;--teal:#2bbcb0;--text:#1a1535;--muted:#7a78a0;
  --border:#ddd9f0;--input:#f4f3fa;--radius:16px;
}
body{font-family:'DM Sans',sans-serif;background:var(--bg);min-height:100vh;color:var(--text);}
 
/* ── PAGES ── */
.page{display:none;min-height:100vh;}
.page.active{display:block;}
 
/* ── AUTH PAGES ── */
.auth-wrap{min-height:100vh;display:flex;flex-direction:column;align-items:center;justify-content:center;padding:24px;gap:24px;}
.logo-icon{width:64px;height:64px;background:var(--purple-light);border-radius:18px;display:flex;align-items:center;justify-content:center;}
.brand h1{font-family:'Fraunces',serif;font-size:2.2rem;color:var(--text);text-align:center;}
.brand p{color:var(--muted);font-size:.93rem;text-align:center;margin-top:6px;}
.card{width:100%;max-width:420px;background:var(--card);border-radius:20px;padding:32px 28px 28px;box-shadow:0 4px 32px rgba(100,80,160,.08);}
.card h2{font-size:1.2rem;font-weight:600;margin-bottom:6px;}
.card .sub{font-size:.85rem;color:var(--muted);margin-bottom:22px;line-height:1.5;}
.field{margin-bottom:16px;}
.field label{display:block;font-size:.85rem;font-weight:500;margin-bottom:7px;}
.field input{width:100%;padding:13px 15px;border:1.5px solid var(--border);border-radius:12px;background:var(--input);font-family:inherit;font-size:.95rem;color:var(--text);outline:none;transition:border .2s,box-shadow .2s;}
.field input:focus{border-color:var(--purple);box-shadow:0 0 0 3px rgba(107,63,160,.12);background:#fff;}
.field input::placeholder{color:#b0adcc;}
.btn-primary{width:100%;padding:14px;margin-top:6px;background:var(--purple);color:#fff;border:none;border-radius:12px;font-family:inherit;font-size:1rem;font-weight:600;cursor:pointer;box-shadow:0 4px 16px rgba(107,63,160,.3);transition:background .2s,transform .1s;}
.btn-primary:hover{background:#5a3390;}
.btn-primary:active{transform:scale(.98);}
.auth-footer{font-size:.875rem;color:var(--muted);text-align:center;}
.auth-footer a{color:var(--purple);font-weight:600;text-decoration:none;cursor:pointer;}
.err{color:#e53e3e;font-size:.82rem;margin-top:10px;text-align:center;min-height:18px;}
 
/* ── APP SHELL ── */
.app-wrap{max-width:480px;margin:0 auto;}
.topbar{display:flex;align-items:center;justify-content:space-between;padding:16px 20px 14px;background:#fff;border-bottom:1px solid var(--border);position:sticky;top:0;z-index:10;}
.topbar-brand{display:flex;align-items:center;gap:8px;font-family:'Fraunces',serif;font-size:1.3rem;color:var(--purple);font-weight:700;}
.topbar-right{display:flex;align-items:center;gap:14px;}
.icon-btn{background:none;border:none;cursor:pointer;color:var(--muted);display:flex;align-items:center;padding:4px;}
.icon-btn svg{width:20px;height:20px;}
.menu-dropdown{position:absolute;top:60px;right:16px;background:#fff;border-radius:12px;box-shadow:0 8px 32px rgba(0,0,0,.12);padding:8px 0;min-width:160px;display:none;z-index:20;}
.menu-dropdown.open{display:block;}
.menu-item{padding:11px 18px;font-size:.9rem;cursor:pointer;color:var(--text);transition:background .15s;}
.menu-item:hover{background:var(--input);}
.menu-item.danger{color:#e53e3e;}
 
.content{padding:20px;}
.page-title{font-family:'Fraunces',serif;font-size:1.8rem;font-weight:700;margin-bottom:4px;}
.page-subtitle{color:var(--muted);font-size:.9rem;margin-bottom:20px;}
 
/* stat cards */
.stat-card{border-radius:var(--radius);padding:20px 22px;color:#fff;margin-bottom:14px;}
.stat-card.purple{background:linear-gradient(135deg,#7c3aed,#a855f7);}
.stat-card.orange{background:linear-gradient(135deg,#f97316,#fbbf24);}
.stat-card.teal{background:linear-gradient(135deg,#0891b2,#22d3ee);}
.stat-label{font-size:.85rem;opacity:.85;margin-bottom:8px;display:flex;align-items:center;gap:6px;}
.stat-amount{font-size:2rem;font-weight:700;font-family:'Fraunces',serif;margin-bottom:4px;}
.stat-note{font-size:.8rem;opacity:.8;}
 
/* budget banner */
.budget-banner{border:1.5px dashed var(--border);border-radius:var(--radius);padding:14px 18px;display:flex;align-items:center;gap:10px;margin-bottom:20px;font-size:.88rem;color:var(--muted);}
.budget-banner a{color:var(--purple);font-weight:600;cursor:pointer;text-decoration:none;}
 
/* section card */
.section-card{background:#fff;border-radius:var(--radius);padding:22px;box-shadow:0 2px 16px rgba(100,80,160,.06);margin-bottom:18px;}
.section-head{display:flex;align-items:flex-start;justify-content:space-between;margin-bottom:16px;}
.section-head h3{font-size:1.05rem;font-weight:600;}
.section-head p{font-size:.82rem;color:var(--muted);margin-top:2px;}
.view-all{color:var(--purple);font-size:.88rem;font-weight:600;cursor:pointer;text-decoration:none;white-space:nowrap;display:flex;align-items:center;gap:4px;}
 
/* empty state */
.empty{border:1.5px dashed var(--border);border-radius:12px;padding:36px 20px;text-align:center;color:var(--muted);}
.empty svg{width:36px;height:36px;margin-bottom:10px;opacity:.4;}
.empty p{font-size:.88rem;line-height:1.5;}
 
/* expense list */
.expense-item{display:flex;align-items:center;gap:12px;padding:11px 0;border-bottom:1px solid var(--border);}
.expense-item:last-child{border-bottom:none;}
.exp-icon{width:38px;height:38px;border-radius:10px;display:flex;align-items:center;justify-content:center;font-size:1.1rem;flex-shrink:0;}
.exp-info{flex:1;}
.exp-name{font-size:.92rem;font-weight:500;}
.exp-meta{font-size:.78rem;color:var(--muted);}
.exp-amt{font-size:.95rem;font-weight:600;color:#e53e3e;}
 
/* category bars */
.cat-row{margin-bottom:14px;}
.cat-row-head{display:flex;justify-content:space-between;margin-bottom:5px;font-size:.85rem;}
.cat-bar-bg{height:7px;background:var(--input);border-radius:99px;overflow:hidden;}
.cat-bar-fill{height:100%;border-radius:99px;background:var(--purple);}
 
/* category pill colors */
.cat-pill{display:inline-block;padding:2px 10px;border-radius:99px;font-size:.75rem;font-weight:500;}
 
/* chart tooltip */
.chart-tooltip{position:absolute;background:#fff;border-radius:12px;padding:10px 14px;box-shadow:0 4px 20px rgba(0,0,0,.15);display:none;pointer-events:none;z-index:5;min-width:130px;}
.ct-date{font-size:.85rem;font-weight:600;color:var(--text);margin-bottom:2px;}
.ct-amt{font-size:.82rem;color:var(--purple);font-weight:500;}
 
/* chart section header */
.chart-section-icon{display:flex;align-items:center;gap:8px;margin-bottom:2px;}
.chart-section-icon svg{width:18px;height:18px;color:var(--purple);}
.chart-section-icon h3{font-size:1.05rem;font-weight:600;}
 
/* donut legend */
.donut-legend{display:flex;flex-direction:column;gap:8px;width:100%;}
.legend-item{display:flex;align-items:center;gap:10px;font-size:.85rem;color:var(--text);}
.legend-dot{width:12px;height:12px;border-radius:50%;flex-shrink:0;}
 
/* delete button */
.delete-btn{background:none;border:none;cursor:pointer;color:#ccc;padding:4px;margin-left:4px;}
.delete-btn:hover{color:#e53e3e;}
 
/* new expense btn */
.fab{position:fixed;bottom:24px;right:calc(50% - 220px);background:var(--purple);color:#fff;border:none;border-radius:50px;padding:14px 22px;font-family:inherit;font-size:.95rem;font-weight:600;cursor:pointer;display:flex;align-items:center;gap:8px;box-shadow:0 6px 20px rgba(107,63,160,.4);transition:background .2s,transform .1s;z-index:5;}
.fab:hover{background:#5a3390;}
.fab:active{transform:scale(.97);}
@media(max-width:480px){.fab{right:20px;}}
 
/* settings page */
.settings-section{background:#fff;border-radius:var(--radius);padding:20px;margin-bottom:16px;box-shadow:0 2px 12px rgba(100,80,160,.06);}
.settings-section h4{font-size:.85rem;font-weight:600;color:var(--muted);text-transform:uppercase;letter-spacing:.06em;margin-bottom:14px;}
.settings-row{display:flex;align-items:center;justify-content:space-between;padding:10px 0;border-bottom:1px solid var(--border);}
.settings-row:last-child{border-bottom:none;}
.settings-row label{font-size:.92rem;}
.settings-row input{padding:8px 10px;border:1.5px solid var(--border);border-radius:8px;font-family:inherit;font-size:.92rem;width:130px;outline:none;}
.settings-row input:focus{border-color:var(--purple);}
.btn-sm{padding:8px 16px;background:var(--purple);color:#fff;border:none;border-radius:8px;font-family:inherit;font-size:.85rem;font-weight:600;cursor:pointer;}
/* settings new cards */
.set-card{background:#fff;border-radius:18px;padding:20px;margin-bottom:16px;box-shadow:0 2px 16px rgba(100,80,160,.06);}
.set-card-title{font-size:1rem;font-weight:700;color:var(--text);margin-bottom:8px;}
.set-card-desc{display:flex;align-items:flex-start;gap:8px;font-size:.85rem;color:var(--muted);line-height:1.5;}
body.dark .set-card{background:var(--card);}
 
/* all expenses filter chips */
.filter-row{display:flex;gap:8px;margin-bottom:16px;flex-wrap:wrap;}
.chip{padding:6px 14px;border-radius:99px;border:1.5px solid var(--border);background:#fff;font-family:inherit;font-size:.82rem;cursor:pointer;color:var(--muted);transition:all .15s;}
.chip.active,.chip:hover{background:var(--purple);color:#fff;border-color:var(--purple);}
.back-btn{display:flex;align-items:center;gap:6px;color:var(--purple);font-weight:600;font-size:.9rem;cursor:pointer;margin-bottom:16px;border:none;background:none;font-family:inherit;}
 
/* ── DARK MODE ── */
body.dark{--bg:#12101f;--card:#1e1b30;--text:#e8e6f5;--muted:#8f8db0;--border:#2e2b46;--input:#252240;--purple-light:#2d2250;}
body.dark .topbar{background:var(--card);border-color:var(--border);}
body.dark .section-card{background:var(--card);}
body.dark .settings-section{background:var(--card);}
body.dark .chart-tooltip{background:var(--card);color:var(--text);}
body.dark .ct-date{color:var(--text);}
body.dark .menu-dropdown{background:var(--card);border:1px solid var(--border);}
body.dark .menu-item:hover{background:var(--input);}
body.dark .budget-banner{border-color:var(--border);}
body.dark .ae-field input,body.dark .ae-field select,body.dark .ae-field textarea{background:var(--input);border-color:var(--border);color:var(--text);}
body.dark .card{background:var(--card);}
body.dark .field input{background:var(--input);border-color:var(--border);color:var(--text);}
body.dark .auth-wrap{background:var(--bg);}
body.dark .chip{background:var(--card);border-color:var(--border);color:var(--muted);}
body.dark .expense-item{border-color:var(--border);}
body.dark .empty{border-color:var(--border);}
body.dark .cat-bar-bg{background:var(--input);}
body.dark .recurring-card,body.dark [style*="background:var(--bg)"]{background:var(--input)!important;}
 
/* ── ADD EXPENSE FULL PAGE ── */
.ae-field{margin-bottom:20px;}
.ae-field label{display:block;font-size:.9rem;font-weight:500;color:var(--text);margin-bottom:8px;}
.ae-field input,.ae-field select,.ae-field textarea{
  width:100%;padding:14px 16px;
  border:1.5px solid var(--border);border-radius:14px;
  background:var(--input);font-family:inherit;font-size:.95rem;color:var(--text);
  outline:none;transition:border .2s,box-shadow .2s;
  appearance:none;-webkit-appearance:none;
}
.ae-field input:focus,.ae-field select:focus,.ae-field textarea:focus{
  border-color:var(--purple);box-shadow:0 0 0 3px rgba(107,63,160,.1);background:#fff;
}
.ae-field input::placeholder,.ae-field textarea::placeholder{color:#b0adcc;}
.ae-field select option[value=""]{color:#b0adcc;}
/* toggle switch */
.sw{width:48px;height:28px;background:#d4d0e8;border-radius:99px;position:relative;cursor:pointer;transition:background .25s;flex-shrink:0;border:none;outline:none;}
.sw.on{background:var(--purple);}
.sw::after{content:'';position:absolute;top:4px;left:4px;width:20px;height:20px;background:#fff;border-radius:50%;transition:left .25s;box-shadow:0 1px 4px rgba(0,0,0,.18);}
.sw.on::after{left:24px;}
 
/* settings page */
.settings-section{background:#fff;border-radius:var(--radius);padding:20px;margin-bottom:16px;box-shadow:0 2px 12px rgba(100,80,160,.06);}
.settings-section h4{font-size:.85rem;font-weight:600;color:var(--muted);text-transform:uppercase;letter-spacing:.06em;margin-bottom:14px;}
.settings-row{display:flex;align-items:center;justify-content:space-between;padding:10px 0;border-bottom:1px solid var(--border);}
.settings-row:last-child{border-bottom:none;}
.settings-row label{font-size:.92rem;}
.settings-row input{padding:8px 10px;border:1.5px solid var(--border);border-radius:8px;font-family:inherit;font-size:.92rem;width:130px;outline:none;}
.settings-row input:focus{border-color:var(--purple);}
.btn-sm{padding:8px 16px;background:var(--purple);color:#fff;border:none;border-radius:8px;font-family:inherit;font-size:.85rem;font-weight:600;cursor:pointer;}
 
/* all expenses page */
.filter-row{display:flex;gap:8px;margin-bottom:16px;flex-wrap:wrap;}
.chip{padding:6px 14px;border-radius:99px;border:1.5px solid var(--border);background:#fff;font-family:inherit;font-size:.82rem;cursor:pointer;color:var(--muted);transition:all .15s;}
.chip.active,.chip:hover{background:var(--purple);color:#fff;border-color:var(--purple);}
.delete-btn{background:none;border:none;cursor:pointer;color:#ccc;padding:4px;margin-left:4px;}
.delete-btn:hover{color:#e53e3e;}
 
.back-btn{display:flex;align-items:center;gap:6px;color:var(--purple);font-weight:600;font-size:.9rem;cursor:pointer;margin-bottom:16px;border:none;background:none;font-family:inherit;}
 
/* dark mode toggle placeholder */
.toggle{width:42px;height:24px;background:var(--border);border-radius:99px;position:relative;cursor:pointer;transition:background .2s;}
.toggle.on{background:var(--purple);}
.toggle::after{content:'';position:absolute;top:3px;left:3px;width:18px;height:18px;background:#fff;border-radius:50%;transition:left .2s;}
.toggle.on::after{left:21px;}
 
/* ── SIDE DRAWER ── */
.drawer-item{display:flex;align-items:center;gap:14px;padding:14px 16px;border-radius:14px;cursor:pointer;font-size:.98rem;font-weight:500;color:var(--text);transition:background .15s,color .15s;margin-bottom:4px;}
.drawer-item:hover{background:var(--purple-light);color:var(--purple);}
.drawer-item.active{background:var(--purple-light);color:var(--purple);font-weight:600;}
.drawer-icon{width:36px;height:36px;border-radius:10px;display:flex;align-items:center;justify-content:center;background:var(--input);flex-shrink:0;color:var(--muted);}
.drawer-item.active .drawer-icon,.drawer-item:hover .drawer-icon{background:var(--purple-light);color:var(--purple);}
.danger-item{color:var(--muted);}
.danger-item:hover{background:#fef2f2;color:#e53e3e;}
.danger-item:hover .drawer-icon{background:#fef2f2;color:#e53e3e;}
body.dark #side-drawer{background:var(--card);}
body.dark .drawer-item.active{background:#2d2250;}
body.dark .drawer-icon{background:var(--input);}
body.dark .drawer-item.active .drawer-icon{background:#2d2250;}
</style>
</head>
<body>
 
<!-- ══════════ SIGN IN PAGE ══════════ -->
<div class="page active" id="page-login">
  <div class="auth-wrap">
    <div class="logo-icon">
      <svg viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" width="30" height="30">
        <rect x="2" y="6" width="20" height="14" rx="3" fill="#6b3fa0" opacity=".2"/>
        <path d="M2 10h20" stroke="#6b3fa0" stroke-width="1.8" stroke-linecap="round"/>
        <rect x="2" y="6" width="20" height="14" rx="3" stroke="#6b3fa0" stroke-width="1.8"/>
        <circle cx="17" cy="15" r="1.5" fill="#6b3fa0"/>
        <path d="M5 6V5a3 3 0 0 1 3-3h8a3 3 0 0 1 3 3v1" stroke="#6b3fa0" stroke-width="1.8" stroke-linecap="round"/>
      </svg>
    </div>
    <div class="brand"><h1>Spendly</h1><p>A calm space to track your personal finances.</p></div>
    <div class="card">
      <h2>Sign In</h2>
      <p class="sub">Enter your email and password to access your account</p>
      <div class="field"><label>Email</label><input id="li-email" type="email" placeholder="you@example.com"/></div>
      <div class="field"><label>Password</label><input id="li-pass" type="password" placeholder="••••••••"/></div>
      <div class="err" id="li-err"></div>
      <button class="btn-primary" onclick="doLogin()">Sign In</button>
    </div>
    <p class="auth-footer">Don't have an account? <a onclick="show('page-signup')">Create one</a></p>
  </div>
</div>
 
<!-- ══════════ SIGN UP PAGE ══════════ -->
<div class="page" id="page-signup">
  <div class="auth-wrap">
    <div class="logo-icon">
      <svg viewBox="0 0 24 24" fill="none" width="30" height="30">
        <rect x="2" y="6" width="20" height="14" rx="3" fill="#6b3fa0" opacity=".2"/>
        <path d="M2 10h20" stroke="#6b3fa0" stroke-width="1.8" stroke-linecap="round"/>
        <rect x="2" y="6" width="20" height="14" rx="3" stroke="#6b3fa0" stroke-width="1.8"/>
        <circle cx="17" cy="15" r="1.5" fill="#6b3fa0"/>
        <path d="M5 6V5a3 3 0 0 1 3-3h8a3 3 0 0 1 3 3v1" stroke="#6b3fa0" stroke-width="1.8" stroke-linecap="round"/>
      </svg>
    </div>
    <div class="brand"><h1>Spendly</h1><p>Create your free account today.</p></div>
    <div class="card">
      <h2>Create Account</h2>
      <p class="sub">Fill in your details to get started</p>
      <div class="field"><label>Name</label><input id="su-name" type="text" placeholder="Your name"/></div>
      <div class="field"><label>Email</label><input id="su-email" type="email" placeholder="you@example.com"/></div>
      <div class="field"><label>Password</label><input id="su-pass" type="password" placeholder="Min 6 characters"/></div>
      <div class="err" id="su-err"></div>
      <button class="btn-primary" onclick="doSignup()">Create Account</button>
    </div>
    <p class="auth-footer">Already have an account? <a onclick="show('page-login')">Sign in</a></p>
  </div>
</div>
 
<!-- ══════════ DASHBOARD PAGE ══════════ -->
<div class="page" id="page-dashboard">
  <div class="app-wrap">
    <div class="topbar">
      <div class="topbar-brand">
        <svg viewBox="0 0 24 24" fill="none" width="22" height="22">
          <rect x="2" y="6" width="20" height="14" rx="3" fill="#6b3fa0" opacity=".2"/>
          <path d="M2 10h20" stroke="#6b3fa0" stroke-width="1.8" stroke-linecap="round"/>
          <rect x="2" y="6" width="20" height="14" rx="3" stroke="#6b3fa0" stroke-width="1.8"/>
          <circle cx="17" cy="15" r="1.5" fill="#6b3fa0"/>
        </svg>
        Spendly
      </div>
      <div class="topbar-right">
        <button class="icon-btn" title="Dark mode" onclick="toggleDark()">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M21 12.79A9 9 0 1 1 11.21 3 7 7 0 0 0 21 12.79z"/></svg>
        </button>
        <button class="icon-btn" title="Menu" onclick="openDrawer('page-dashboard')">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><line x1="3" y1="6" x2="21" y2="6"/><line x1="3" y1="12" x2="21" y2="12"/><line x1="3" y1="18" x2="21" y2="18"/></svg>
        </button>
      </div>
    </div>
 
    <div class="content">
      <div class="page-title">Dashboard</div>
      <p class="page-subtitle">Here is how your finances are looking.</p>
      <button class="btn-primary" style="width:auto;padding:11px 20px;margin-bottom:20px;display:flex;align-items:center;gap:7px;border-radius:50px;" onclick="openModal()">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" width="16" height="16"><circle cx="12" cy="12" r="10"/><line x1="12" y1="8" x2="12" y2="16"/><line x1="8" y1="12" x2="16" y2="12"/></svg>
        New Expense
      </button>
 
      <!-- budget banner -->
      <div class="budget-banner" id="budget-banner">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" width="18" height="18"><circle cx="12" cy="12" r="10"/><line x1="12" y1="8" x2="12" y2="12"/><line x1="12" y1="16" x2="12.01" y2="16"/></svg>
        <span>No budget set — <a onclick="navTo('page-settings')">set one in Settings</a></span>
      </div>
 
      <!-- stat cards -->
      <div class="stat-card purple">
        <div class="stat-label">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" width="14" height="14"><rect x="3" y="4" width="18" height="18" rx="2"/><line x1="16" y1="2" x2="16" y2="6"/><line x1="8" y1="2" x2="8" y2="6"/><line x1="3" y1="10" x2="21" y2="10"/></svg>
          This Month
        </div>
        <div class="stat-amount" id="stat-month">₹0.00</div>
        <div class="stat-note" id="stat-month-count">0 transactions total</div>
      </div>
      <div class="stat-card orange">
        <div class="stat-label">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" width="14" height="14"><polyline points="23 6 13.5 15.5 8.5 10.5 1 18"/><polyline points="17 6 23 6 23 12"/></svg>
          All Time Total
        </div>
        <div class="stat-amount" id="stat-all">₹0.00</div>
        <div class="stat-note">across all categories</div>
      </div>
      <div class="stat-card teal">
        <div class="stat-label">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" width="14" height="14"><polyline points="23 6 13.5 15.5 8.5 10.5 1 18"/><polyline points="17 6 23 6 23 12"/></svg>
          Top Category
        </div>
        <div class="stat-amount" id="stat-top-cat" style="font-size:1.5rem;">None yet</div>
        <div class="stat-note" id="stat-top-amt">₹0.00 spent</div>
      </div>
 
      <!-- Balance card -->
      <div id="balance-card" style="display:none;margin-bottom:14px;">
        <div style="background:linear-gradient(135deg,#1a1535 0%,#2d1f5e 50%,#1a1535 100%);border-radius:20px;padding:24px 22px;position:relative;overflow:hidden;">
          <!-- decorative circles -->
          <div style="position:absolute;top:-30px;right:-30px;width:120px;height:120px;border-radius:50%;background:rgba(255,255,255,.06);"></div>
          <div style="position:absolute;bottom:-20px;left:-20px;width:80px;height:80px;border-radius:50%;background:rgba(255,255,255,.04);"></div>
          <div style="position:absolute;top:50%;right:60px;width:50px;height:50px;border-radius:50%;background:rgba(168,85,247,.15);"></div>
          <!-- content -->
          <div style="position:relative;z-index:1;">
            <div style="display:flex;align-items:center;gap:8px;margin-bottom:14px;">
              <div style="width:32px;height:32px;border-radius:10px;background:rgba(255,255,255,.12);display:flex;align-items:center;justify-content:center;">
                <svg viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2" width="16" height="16"><rect x="2" y="6" width="20" height="14" rx="3"/><path d="M2 10h20"/><circle cx="17" cy="15" r="1.5" fill="white"/></svg>
              </div>
              <span style="color:rgba(255,255,255,.7);font-size:.85rem;font-weight:500;letter-spacing:.04em;text-transform:uppercase;">Available Balance</span>
            </div>
            <div id="stat-balance" style="font-family:'Fraunces',serif;font-size:2.4rem;font-weight:700;color:#fff;letter-spacing:-0.5px;margin-bottom:6px;">₹0.00</div>
            <div style="display:flex;align-items:center;gap:16px;margin-top:12px;padding-top:12px;border-top:1px solid rgba(255,255,255,.1);">
              <div>
                <div style="font-size:.72rem;color:rgba(255,255,255,.5);margin-bottom:2px;">INCOME</div>
                <div id="bal-income" style="font-size:.9rem;font-weight:600;color:#a78bfa;">₹0.00</div>
              </div>
              <div style="width:1px;height:28px;background:rgba(255,255,255,.1);"></div>
              <div>
                <div style="font-size:.72rem;color:rgba(255,255,255,.5);margin-bottom:2px;">SPENT</div>
                <div id="bal-spent" style="font-size:.9rem;font-weight:600;color:#f87171;">₹0.00</div>
              </div>
              <div style="width:1px;height:28px;background:rgba(255,255,255,.1);"></div>
              <div>
                <div style="font-size:.72rem;color:rgba(255,255,255,.5);margin-bottom:2px;">SAVED</div>
                <div id="bal-pct" style="font-size:.9rem;font-weight:600;color:#34d399;">0%</div>
              </div>
            </div>
            <!-- progress bar -->
            <div style="margin-top:14px;">
              <div style="height:6px;background:rgba(255,255,255,.12);border-radius:99px;overflow:hidden;">
                <div id="bal-bar" style="height:100%;border-radius:99px;background:linear-gradient(90deg,#a78bfa,#34d399);width:0%;transition:width .6s ease;"></div>
              </div>
              <div id="bal-bar-label" style="font-size:.72rem;color:rgba(255,255,255,.4);margin-top:5px;text-align:right;">0% of income saved</div>
            </div>
          </div>
        </div>
      </div>
 
      <!-- monthly spending chart -->
      <div class="section-card">
        <div class="section-head">
          <div>
            <div class="chart-section-icon">
              <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="3" y="3" width="4" height="18" rx="1"/><rect x="10" y="8" width="4" height="13" rx="1"/><rect x="17" y="5" width="4" height="16" rx="1"/></svg>
              <h3>Monthly Spending</h3>
            </div>
            <p>Last 12 months at a glance</p>
          </div>
        </div>
        <div style="position:relative;">
          <canvas id="bar-chart" height="160" style="width:100%;display:block;cursor:crosshair;"></canvas>
          <div class="chart-tooltip" id="bar-tooltip">
            <div class="ct-date" id="tt-date"></div>
            <div class="ct-amt" id="tt-amt"></div>
          </div>
        </div>
      </div>
 
      <!-- recent expenses -->
      <div class="section-card">
        <div class="section-head">
          <div><h3>Recent Expenses</h3><p>Your latest transactions</p></div>
          <a class="view-all" onclick="navTo('page-all')">View all →</a>
        </div>
        <div id="recent-list">
          <div class="empty">
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><rect x="2" y="6" width="20" height="14" rx="3"/><path d="M2 10h20"/><circle cx="17" cy="15" r="1.5" fill="currentColor"/></svg>
            <p>No expenses yet. Add one to get started!</p>
          </div>
        </div>
      </div>
 
      <!-- category breakdown donut -->
      <div class="section-card" style="margin-bottom:100px;">
        <div class="section-head">
          <div><h3>Category Breakdown</h3><p>All-time spending by category</p></div>
        </div>
        <div id="cat-breakdown">
          <div class="empty">
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><polyline points="23 6 13.5 15.5 8.5 10.5 1 18"/><polyline points="17 6 23 6 23 12"/></svg>
            <p>No data yet — add your first expense!</p>
          </div>
        </div>
      </div>
    </div>
  </div>
</div>
 
<!-- ══════════ ALL EXPENSES PAGE ══════════ -->
<div class="page" id="page-all">
  <div class="app-wrap">
    <div class="topbar">
      <div class="topbar-brand">
        <svg viewBox="0 0 24 24" fill="none" width="22" height="22">
          <rect x="2" y="6" width="20" height="14" rx="3" fill="#6b3fa0" opacity=".2"/>
          <path d="M2 10h20" stroke="#6b3fa0" stroke-width="1.8" stroke-linecap="round"/>
          <rect x="2" y="6" width="20" height="14" rx="3" stroke="#6b3fa0" stroke-width="1.8"/>
          <circle cx="17" cy="15" r="1.5" fill="#6b3fa0"/>
        </svg>
        Spendly
      </div>
      <div class="topbar-right">
        <button class="icon-btn" onclick="openDrawer('page-all')">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><line x1="3" y1="6" x2="21" y2="6"/><line x1="3" y1="12" x2="21" y2="12"/><line x1="3" y1="18" x2="21" y2="18"/></svg>
        </button>
      </div>
    </div>
    <div class="content" style="padding-bottom:30px;">
 
      <div class="page-title">All Expenses</div>
      <p class="page-subtitle">Review and manage your transaction history.</p>
 
      <!-- Action buttons -->
      <div style="display:flex;gap:10px;margin-bottom:20px;">
        <button onclick="exportPDF()" style="flex:1;display:flex;align-items:center;justify-content:center;gap:7px;padding:13px 10px;border:1.5px solid var(--border);border-radius:50px;background:#fff;font-family:inherit;font-size:.9rem;font-weight:600;cursor:pointer;color:var(--text);">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" width="16" height="16"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/><polyline points="7 10 12 15 17 10"/><line x1="12" y1="15" x2="12" y2="3"/></svg>
          Export PDF
        </button>
        <button onclick="openModal()" style="flex:1.4;display:flex;align-items:center;justify-content:center;gap:7px;padding:13px 10px;border:none;border-radius:50px;background:var(--purple);color:#fff;font-family:inherit;font-size:.9rem;font-weight:600;cursor:pointer;box-shadow:0 4px 14px rgba(107,63,160,.3);">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" width="16" height="16"><circle cx="12" cy="12" r="10"/><line x1="12" y1="8" x2="12" y2="16"/><line x1="8" y1="12" x2="16" y2="12"/></svg>
          New Expense
        </button>
      </div>
 
      <!-- Search + Filter card -->
      <div style="background:#fff;border-radius:18px;padding:16px;box-shadow:0 2px 16px rgba(100,80,160,.07);margin-bottom:16px;">
        <!-- Search -->
        <div style="position:relative;margin-bottom:12px;">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" width="16" height="16" style="position:absolute;left:14px;top:50%;transform:translateY(-50%);color:var(--muted);pointer-events:none;"><circle cx="11" cy="11" r="8"/><line x1="21" y1="21" x2="16.65" y2="16.65"/></svg>
          <input id="all-search" type="text" placeholder="Search expenses..." oninput="renderAllExpenses()"
            style="width:100%;padding:12px 14px 12px 40px;border:1.5px solid var(--border);border-radius:50px;background:var(--input);font-family:inherit;font-size:.92rem;color:var(--text);outline:none;"/>
        </div>
 
        <!-- Category filter dropdown -->
        <div style="position:relative;display:flex;align-items:center;gap:10px;">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" width="16" height="16" style="color:var(--muted);flex-shrink:0;"><polygon points="22 3 2 3 10 12.46 10 19 14 21 14 12.46 22 3"/></svg>
          <div style="position:relative;flex:1;">
            <select id="all-cat-filter" onchange="renderAllExpenses()"
              style="width:100%;padding:12px 36px 12px 14px;border:1.5px solid var(--border);border-radius:50px;background:var(--input);font-family:inherit;font-size:.92rem;color:var(--text);outline:none;appearance:none;-webkit-appearance:none;cursor:pointer;">
              <option value="All">All Categories</option>
              <option value="🍔 Food">Food &amp; Dining</option>
              <option value="🚗 Transport">Transportation</option>
              <option value="🛍️ Shopping">Shopping</option>
              <option value="🎬 Entertainment">Entertainment</option>
              <option value="⚡ Utilities">Bills &amp; Utilities</option>
              <option value="💊 Health">Health &amp; Fitness</option>
              <option value="✈️ Travel">Travel</option>
              <option value="📚 Education">Education</option>
              <option value="📦 Other">Other</option>
            </select>
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" width="14" height="14" style="position:absolute;right:14px;top:50%;transform:translateY(-50%);color:var(--muted);pointer-events:none;"><polyline points="6 9 12 15 18 9"/></svg>
          </div>
        </div>
      </div>
 
      <p id="all-count" style="font-size:.85rem;color:var(--muted);margin-bottom:12px;">0 expenses</p>
      <div id="all-list"></div>
    </div>
  </div>
</div>
 
<!-- ══════════ SETTINGS PAGE ══════════ -->
<div class="page" id="page-settings">
  <div class="app-wrap">
    <div class="topbar">
      <div class="topbar-brand">
        <svg viewBox="0 0 24 24" fill="none" width="22" height="22">
          <rect x="2" y="6" width="20" height="14" rx="3" fill="#6b3fa0" opacity=".2"/>
          <path d="M2 10h20" stroke="#6b3fa0" stroke-width="1.8" stroke-linecap="round"/>
          <rect x="2" y="6" width="20" height="14" rx="3" stroke="#6b3fa0" stroke-width="1.8"/>
          <circle cx="17" cy="15" r="1.5" fill="#6b3fa0"/>
        </svg>
        Spendly
      </div>
      <div class="topbar-right">
        <button class="icon-btn" onclick="openDrawer('page-settings')">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><line x1="3" y1="6" x2="21" y2="6"/><line x1="3" y1="12" x2="21" y2="12"/><line x1="3" y1="18" x2="21" y2="18"/></svg>
        </button>
      </div>
    </div>
 
    <div class="content" style="padding-bottom:120px;">
 
      <!-- Title -->
      <div style="display:flex;align-items:center;gap:12px;margin-bottom:6px;">
        <svg viewBox="0 0 24 24" fill="none" stroke="var(--purple)" stroke-width="2" width="28" height="28"><circle cx="12" cy="12" r="3"/><path d="M19.4 15a1.65 1.65 0 0 0 .33 1.82l.06.06a2 2 0 0 1-2.83 2.83l-.06-.06a1.65 1.65 0 0 0-1.82-.33 1.65 1.65 0 0 0-1 1.51V21a2 2 0 0 1-4 0v-.09A1.65 1.65 0 0 0 9 19.4a1.65 1.65 0 0 0-1.82.33l-.06.06a2 2 0 0 1-2.83-2.83l.06-.06A1.65 1.65 0 0 0 4.68 15a1.65 1.65 0 0 0-1.51-1H3a2 2 0 0 1 0-4h.09A1.65 1.65 0 0 0 4.6 9a1.65 1.65 0 0 0-.33-1.82l-.06-.06a2 2 0 0 1 2.83-2.83l.06.06A1.65 1.65 0 0 0 9 4.68a1.65 1.65 0 0 0 1-1.51V3a2 2 0 0 1 4 0v.09a1.65 1.65 0 0 0 1 1.51 1.65 1.65 0 0 0 1.82-.33l.06-.06a2 2 0 0 1 2.83 2.83l-.06.06A1.65 1.65 0 0 0 19.4 9a1.65 1.65 0 0 0 1.51 1H21a2 2 0 0 1 0 4h-.09a1.65 1.65 0 0 0-1.51 1z"/></svg>
        <div class="page-title" style="margin-bottom:0;">Settings</div>
      </div>
      <p class="page-subtitle">Manage your preferences and financial goals.</p>
 
      <!-- Preferred Currency -->
      <div class="set-card">
        <div class="set-card-title">Preferred Currency</div>
        <div class="set-card-desc">
          <svg viewBox="0 0 24 24" fill="none" stroke="var(--purple)" stroke-width="2" width="16" height="16" style="flex-shrink:0;"><circle cx="12" cy="12" r="10"/><line x1="2" y1="12" x2="22" y2="12"/><path d="M12 2a15.3 15.3 0 0 1 4 10 15.3 15.3 0 0 1-4 10 15.3 15.3 0 0 1-4-10 15.3 15.3 0 0 1 4-10z"/></svg>
          All amounts will be shown in your chosen currency
        </div>
        <div style="position:relative;margin-top:14px;">
          <select id="set-currency" style="width:100%;padding:13px 36px 13px 40px;border:1.5px solid var(--border);border-radius:14px;background:var(--input);font-family:inherit;font-size:.95rem;color:var(--text);outline:none;appearance:none;-webkit-appearance:none;cursor:pointer;">
            <option value="₹">₹ Indian Rupee (INR)</option>
            <option value="$">$ US Dollar (USD)</option>
            <option value="€">€ Euro (EUR)</option>
            <option value="£">£ British Pound (GBP)</option>
            <option value="¥">¥ Japanese Yen (JPY)</option>
            <option value="A$">A$ Australian Dollar (AUD)</option>
            <option value="C$">C$ Canadian Dollar (CAD)</option>
            <option value="₩">₩ South Korean Won (KRW)</option>
            <option value="د.إ">د.إ UAE Dirham (AED)</option>
            <option value="S$">S$ Singapore Dollar (SGD)</option>
          </select>
          <span style="position:absolute;left:14px;top:50%;transform:translateY(-50%);font-size:1rem;color:var(--muted);pointer-events:none;" id="cur-symbol-preview">₹</span>
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" width="14" height="14" style="position:absolute;right:14px;top:50%;transform:translateY(-50%);color:var(--muted);pointer-events:none;"><polyline points="6 9 12 15 18 9"/></svg>
        </div>
      </div>
 
      <!-- Monthly Income -->
      <div class="set-card">
        <div class="set-card-title">Monthly Income / Pocket Money</div>
        <div class="set-card-desc">
          <svg viewBox="0 0 24 24" fill="none" stroke="var(--purple)" stroke-width="2" width="16" height="16" style="flex-shrink:0;"><rect x="2" y="6" width="20" height="14" rx="3"/><path d="M2 10h20"/><circle cx="17" cy="15" r="1.5" fill="var(--purple)"/></svg>
          Your total monthly income or allowance. The dashboard will show how much is left after expenses.
        </div>
        <label style="display:block;font-size:.88rem;font-weight:500;color:var(--text);margin-top:14px;margin-bottom:8px;">Monthly income</label>
        <div style="position:relative;">
          <span style="position:absolute;left:14px;top:50%;transform:translateY(-50%);color:var(--muted);font-size:1rem;pointer-events:none;" id="inc-symbol">₹</span>
          <input id="set-income" type="number" min="0" placeholder="e.g. 50000"
            style="width:100%;padding:13px 14px 13px 34px;border:1.5px solid var(--border);border-radius:14px;background:var(--input);font-family:inherit;font-size:.95rem;color:var(--text);outline:none;"/>
        </div>
      </div>
 
      <!-- Monthly Spending Budget -->
      <div class="set-card">
        <div class="set-card-title">Monthly Spending Budget</div>
        <div class="set-card-desc">
          <svg viewBox="0 0 24 24" fill="none" stroke="var(--purple)" stroke-width="2" width="16" height="16" style="flex-shrink:0;"><circle cx="12" cy="12" r="10"/><line x1="12" y1="8" x2="12" y2="12"/><line x1="12" y1="16" x2="12.01" y2="16"/></svg>
          Get alerted on the dashboard when you hit 80% of this limit.
        </div>
        <label style="display:block;font-size:.88rem;font-weight:500;color:var(--text);margin-top:14px;margin-bottom:8px;">Spending limit</label>
        <div style="position:relative;">
          <span style="position:absolute;left:14px;top:50%;transform:translateY(-50%);color:var(--muted);font-size:1rem;pointer-events:none;" id="bud-symbol">₹</span>
          <input id="budget-input" type="number" min="0" placeholder="e.g. 20000"
            style="width:100%;padding:13px 14px 13px 34px;border:1.5px solid var(--border);border-radius:14px;background:var(--input);font-family:inherit;font-size:.95rem;color:var(--text);outline:none;"/>
        </div>
      </div>
 
      <!-- Profile -->
      <div class="set-card">
        <div class="set-card-title">Profile</div>
        <div style="display:flex;justify-content:space-between;align-items:center;padding:10px 0;border-bottom:1px solid var(--border);">
          <span style="font-size:.92rem;color:var(--muted);">Name</span>
          <span id="set-name" style="font-size:.92rem;font-weight:500;color:var(--text);"></span>
        </div>
        <div style="display:flex;justify-content:space-between;align-items:center;padding:10px 0;">
          <span style="font-size:.92rem;color:var(--muted);">Email</span>
          <span id="set-email" style="font-size:.82rem;color:var(--muted);"></span>
        </div>
      </div>
 
      <!-- Danger Zone -->
      <div class="set-card" style="border:1.5px solid #fecaca;">
        <div class="set-card-title" style="color:#e53e3e;">Danger Zone</div>
        <div style="display:flex;justify-content:space-between;align-items:center;padding:10px 0;border-bottom:1px solid var(--border);">
          <span style="font-size:.92rem;">Clear all expenses</span>
          <button class="btn-sm" style="background:#e53e3e;" onclick="clearExpenses()">Clear</button>
        </div>
        <div style="display:flex;justify-content:space-between;align-items:center;padding:10px 0;">
          <span style="font-size:.92rem;">Sign out</span>
          <button class="btn-sm" style="background:var(--muted);" onclick="doLogout()">Sign Out</button>
        </div>
      </div>
 
      <p id="budget-msg" style="font-size:.85rem;color:var(--purple);text-align:center;margin-top:4px;min-height:20px;"></p>
    </div>
 
    <!-- Save button pinned at bottom -->
    <div style="position:fixed;bottom:0;left:0;right:0;padding:16px 20px 32px;background:var(--bg);max-width:480px;margin:0 auto;">
      <button onclick="saveSettings()" style="padding:15px 32px;background:var(--purple);color:#fff;border:none;border-radius:50px;font-family:inherit;font-size:1rem;font-weight:600;cursor:pointer;box-shadow:0 4px 16px rgba(107,63,160,.35);">
        Save Settings
      </button>
    </div>
  </div>
</div>
 
<!-- ══════════ CONFIRM MODAL ══════════ -->
<div id="confirm-overlay" style="position:fixed;inset:0;background:rgba(0,0,0,.45);z-index:100;display:none;align-items:center;justify-content:center;padding:24px;">
  <div style="background:#fff;border-radius:20px;padding:28px 24px;width:100%;max-width:340px;box-shadow:0 20px 60px rgba(0,0,0,.2);animation:fadeUp .2s ease;">
    <div id="confirm-icon" style="width:52px;height:52px;border-radius:50%;display:flex;align-items:center;justify-content:center;margin:0 auto 14px;font-size:1.4rem;">🗑️</div>
    <h3 id="confirm-title" style="font-size:1.1rem;font-weight:700;text-align:center;margin-bottom:8px;color:#1a1535;">Delete Expense?</h3>
    <p id="confirm-msg" style="font-size:.88rem;color:#7a78a0;text-align:center;line-height:1.5;margin-bottom:22px;">This action cannot be undone.</p>
    <div style="display:flex;gap:10px;">
      <button onclick="closeConfirm()" style="flex:1;padding:13px;border:1.5px solid #ddd9f0;border-radius:50px;background:#fff;font-family:inherit;font-size:.95rem;font-weight:500;cursor:pointer;color:#7a78a0;">Cancel</button>
      <button id="confirm-btn" style="flex:1;padding:13px;border:none;border-radius:50px;background:#e53e3e;color:#fff;font-family:inherit;font-size:.95rem;font-weight:600;cursor:pointer;">Delete</button>
    </div>
  </div>
</div>
 
<!-- ══════════ ADD EXPENSE PAGE ══════════ -->
<div class="page" id="page-add">
  <div class="app-wrap" style="min-height:100vh;display:flex;flex-direction:column;">
 
    <!-- Header -->
    <div style="padding:20px 20px 0;">
      <div style="display:flex;align-items:center;gap:12px;margin-bottom:4px;">
        <button onclick="closeAddPage()" style="background:none;border:none;cursor:pointer;padding:4px;color:var(--text);display:flex;align-items:center;">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" width="22" height="22"><path d="M19 12H5"/><polyline points="12 19 5 12 12 5"/></svg>
        </button>
        <div>
          <div style="font-family:'Fraunces',serif;font-size:1.9rem;font-weight:700;color:var(--text);line-height:1.1;">Add Expense</div>
          <div style="color:var(--muted);font-size:.9rem;margin-top:2px;">Record a new transaction.</div>
        </div>
      </div>
    </div>
 
    <!-- Card with all fields -->
    <div style="flex:1;padding:18px 16px 0;">
      <div style="background:#fff;border-radius:20px;padding:22px 18px 18px;box-shadow:0 2px 20px rgba(100,80,160,.07);">
 
        <!-- What was this for -->
        <div class="ae-field">
          <label>What was this for?</label>
          <input id="ae-desc" type="text" placeholder="e.g. Coffee at Blue Bottle"/>
        </div>
 
        <!-- Amount -->
        <div class="ae-field">
          <label>Amount</label>
          <div style="position:relative;">
            <span style="position:absolute;left:15px;top:50%;transform:translateY(-50%);color:var(--muted);font-size:1rem;pointer-events:none;">₹</span>
            <input id="ae-amt" type="number" placeholder="0.00" min="0" step="0.01" style="padding-left:30px;"/>
          </div>
        </div>
 
        <!-- Date -->
        <div class="ae-field">
          <label>Date</label>
          <div style="position:relative;">
            <input id="ae-date" type="date" style="padding-right:36px;"/>
            <span style="position:absolute;right:14px;top:50%;transform:translateY(-50%);color:var(--muted);font-size:.75rem;pointer-events:none;">❯</span>
          </div>
        </div>
 
        <!-- Category -->
        <div class="ae-field">
          <label>Category</label>
          <div style="position:relative;">
            <select id="ae-cat" style="padding-right:36px;color:inherit;">
              <option value="" disabled selected style="color:#b0adcc;">Select a category</option>
              <option value="🍔 Food">🍔 Food</option>
              <option value="🚗 Transport">🚗 Transport</option>
              <option value="🛍️ Shopping">🛍️ Shopping</option>
              <option value="🎬 Entertainment">🎬 Entertainment</option>
              <option value="💊 Health">💊 Health</option>
              <option value="📚 Education">📚 Education</option>
              <option value="🏠 Housing">🏠 Housing</option>
              <option value="⚡ Utilities">⚡ Utilities</option>
              <option value="✈️ Travel">✈️ Travel</option>
              <option value="📦 Other">📦 Other</option>
            </select>
            <span style="position:absolute;right:14px;top:50%;transform:translateY(-50%);color:var(--muted);font-size:.75rem;pointer-events:none;">❯</span>
          </div>
        </div>
 
        <!-- Recurring card -->
        <div style="background:var(--bg);border-radius:14px;padding:16px 16px;display:flex;align-items:center;justify-content:space-between;margin-bottom:20px;">
          <div>
            <div style="font-size:.95rem;font-weight:600;color:var(--text);margin-bottom:4px;">Recurring Expense</div>
            <div style="font-size:.82rem;color:var(--muted);line-height:1.45;max-width:200px;">Does this expense repeat on a schedule?</div>
          </div>
          <button class="sw" id="recur-toggle" onclick="toggleRecurring()"></button>
        </div>
 
        <!-- Recurring frequency (hidden until toggled) -->
        <div id="recur-opts" style="display:none;margin-bottom:20px;">
          <div class="ae-field" style="margin-bottom:0;">
            <label>Repeats</label>
            <div style="position:relative;">
              <select id="ae-recur-freq" style="padding-right:36px;">
                <option value="daily">Daily</option>
                <option value="weekly">Weekly</option>
                <option value="monthly" selected>Monthly</option>
                <option value="yearly">Yearly</option>
              </select>
              <span style="position:absolute;right:14px;top:50%;transform:translateY(-50%);color:var(--muted);font-size:.75rem;pointer-events:none;">❯</span>
            </div>
          </div>
        </div>
 
        <!-- Notes -->
        <div class="ae-field" style="margin-bottom:6px;">
          <label>Notes (Optional)</label>
          <textarea id="ae-notes" placeholder="Any extra details..." style="height:96px;resize:none;line-height:1.5;"></textarea>
        </div>
 
        <div class="err" id="ae-err" style="margin-top:8px;"></div>
      </div>
    </div>
 
    <!-- Bottom buttons — fixed to bottom -->
    <div style="padding:16px 16px 32px;display:flex;gap:12px;background:var(--bg);margin-top:auto;">
      <button onclick="saveExpenseFull()" style="flex:2;padding:16px;background:var(--purple);color:#fff;border:none;border-radius:50px;font-family:inherit;font-size:1rem;font-weight:600;cursor:pointer;box-shadow:0 4px 16px rgba(107,63,160,.35);transition:background .2s;" onmouseover="this.style.background='#5a3390'" onmouseout="this.style.background='var(--purple)'">Save Expense</button>
      <button onclick="closeAddPage()" style="flex:1;padding:16px;background:#fff;color:var(--text);border:1.5px solid var(--border);border-radius:50px;font-family:inherit;font-size:1rem;font-weight:500;cursor:pointer;">Cancel</button>
    </div>
 
  </div>
</div>
 
<!-- ══════════ SIDE DRAWER ══════════ -->
<div id="drawer-overlay" onclick="closeDrawer()" style="position:fixed;inset:0;background:rgba(0,0,0,0);z-index:40;display:none;transition:background .3s;"></div>
<div id="side-drawer" style="position:fixed;top:0;right:-320px;width:300px;max-width:85vw;height:100%;background:#fff;z-index:50;transition:right .3s cubic-bezier(.4,0,.2,1);box-shadow:-4px 0 40px rgba(0,0,0,.15);display:flex;flex-direction:column;padding:0;">
 
  <!-- Drawer header -->
  <div style="display:flex;align-items:center;justify-content:flex-end;padding:18px 20px 10px;">
    <button onclick="closeDrawer()" style="width:36px;height:36px;border-radius:50%;border:2px solid var(--border);background:#fff;cursor:pointer;display:flex;align-items:center;justify-content:center;color:var(--muted);">
      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" width="18" height="18"><line x1="18" y1="6" x2="6" y2="18"/><line x1="6" y1="6" x2="18" y2="18"/></svg>
    </button>
  </div>
 
  <!-- Nav items -->
  <nav style="flex:1;padding:8px 16px;">
    <div class="drawer-item" id="ditem-dashboard" onclick="drawerNav('page-dashboard')">
      <div class="drawer-icon">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" width="18" height="18"><rect x="3" y="3" width="7" height="7" rx="1"/><rect x="14" y="3" width="7" height="7" rx="1"/><rect x="14" y="14" width="7" height="7" rx="1"/><rect x="3" y="14" width="7" height="7" rx="1"/></svg>
      </div>
      <span>Dashboard</span>
    </div>
 
    <div class="drawer-item" id="ditem-all" onclick="drawerNav('page-all')">
      <div class="drawer-icon">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" width="18" height="18"><rect x="3" y="5" width="18" height="14" rx="2"/><path d="M3 10h18"/><path d="M8 3v4M16 3v4"/></svg>
      </div>
      <span>All Expenses</span>
    </div>
 
    <div class="drawer-item" id="ditem-add" onclick="drawerNav('page-add')">
      <div class="drawer-icon">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" width="18" height="18"><circle cx="12" cy="12" r="10"/><line x1="12" y1="8" x2="12" y2="16"/><line x1="8" y1="12" x2="16" y2="12"/></svg>
      </div>
      <span>Add Expense</span>
    </div>
 
    <div class="drawer-item" id="ditem-settings" onclick="drawerNav('page-settings')">
      <div class="drawer-icon">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" width="18" height="18"><circle cx="12" cy="12" r="3"/><path d="M19.4 15a1.65 1.65 0 0 0 .33 1.82l.06.06a2 2 0 0 1-2.83 2.83l-.06-.06a1.65 1.65 0 0 0-1.82-.33 1.65 1.65 0 0 0-1 1.51V21a2 2 0 0 1-4 0v-.09A1.65 1.65 0 0 0 9 19.4a1.65 1.65 0 0 0-1.82.33l-.06.06a2 2 0 0 1-2.83-2.83l.06-.06A1.65 1.65 0 0 0 4.68 15a1.65 1.65 0 0 0-1.51-1H3a2 2 0 0 1 0-4h.09A1.65 1.65 0 0 0 4.6 9a1.65 1.65 0 0 0-.33-1.82l-.06-.06a2 2 0 0 1 2.83-2.83l.06.06A1.65 1.65 0 0 0 9 4.68a1.65 1.65 0 0 0 1-1.51V3a2 2 0 0 1 4 0v.09a1.65 1.65 0 0 0 1 1.51 1.65 1.65 0 0 0 1.82-.33l.06-.06a2 2 0 0 1 2.83 2.83l-.06.06A1.65 1.65 0 0 0 19.4 9a1.65 1.65 0 0 0 1.51 1H21a2 2 0 0 1 0 4h-.09a1.65 1.65 0 0 0-1.51 1z"/></svg>
      </div>
      <span>Settings</span>
    </div>
 
    <!-- divider -->
    <div style="height:1px;background:var(--border);margin:12px 0;"></div>
 
    <div class="drawer-item danger-item" onclick="doLogout()">
      <div class="drawer-icon" style="color:#9b59b6;">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" width="18" height="18"><path d="M9 21H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h4"/><polyline points="16 17 21 12 16 7"/><line x1="21" y1="12" x2="9" y2="12"/></svg>
      </div>
      <span>Sign Out</span>
    </div>
  </nav>
</div>
 
<script>
// ── DB helpers ──────────────────────────────────────────────
const DB = {
  users(){
    try{ return JSON.parse(localStorage.getItem('sp_users')||'{}'); }catch(e){ return {}; }
  },
  saveUsers(u){
    try{ localStorage.setItem('sp_users', JSON.stringify(u)); }catch(e){}
  },
  session(){
    // Check localStorage first, then sessionStorage as fallback
    return localStorage.getItem('sp_session') || sessionStorage.getItem('sp_session') || null;
  },
  setSession(e){
    localStorage.setItem('sp_session', e);
    sessionStorage.setItem('sp_session', e);
  },
  clearSession(){
    localStorage.removeItem('sp_session');
    sessionStorage.removeItem('sp_session');
  },
  userData(email){
    const u = this.users();
    return u[email] || { expenses:[], budget:0 };
  },
  saveUserData(email, data){
    const u = this.users();
    u[email] = { ...(u[email]||{}), ...data };
    this.saveUsers(u);
  }
};
 
let currentUser = null;
 
// ── Page nav ────────────────────────────────────────────────
function show(id){
  document.querySelectorAll('.page').forEach(p=>p.classList.remove('active'));
  document.getElementById(id).classList.add('active');
  closeAllMenus();
  window.scrollTo(0,0);
}
function navTo(id){
  if(id==='page-dashboard') renderDashboard();
  if(id==='page-all') renderAllExpenses();
  if(id==='page-settings') renderSettings();
  show(id);
}
 
// ── DRAWER ───────────────────────────────────────────────────
let _drawerActivePage = 'page-dashboard';
function openDrawer(activePage){
  _drawerActivePage = activePage;
  // set active item
  ['dashboard','all','add','settings'].forEach(k=>{
    const el=document.getElementById('ditem-'+k);
    if(el) el.classList.remove('active');
  });
  const map={'page-dashboard':'dashboard','page-all':'all','page-add':'add','page-settings':'settings'};
  const key=map[activePage];
  if(key){ const el=document.getElementById('ditem-'+key); if(el) el.classList.add('active'); }
 
  const overlay=document.getElementById('drawer-overlay');
  const drawer=document.getElementById('side-drawer');
  overlay.style.display='block';
  setTimeout(()=>{
    overlay.style.background='rgba(0,0,0,0.4)';
    drawer.style.right='0';
  },10);
}
function closeDrawer(){
  const overlay=document.getElementById('drawer-overlay');
  const drawer=document.getElementById('side-drawer');
  overlay.style.background='rgba(0,0,0,0)';
  drawer.style.right='-320px';
  setTimeout(()=>{ overlay.style.display='none'; },300);
}
function drawerNav(pageId){
  closeDrawer();
  setTimeout(()=>{
    if(pageId==='page-add') openModal();
    else navTo(pageId);
  },200);
}
function toggleMenu(){ openDrawer(_drawerActivePage||'page-dashboard'); }
function closeAllMenus(){ closeDrawer(); }
 
// ── AUTH ─────────────────────────────────────────────────────
function doSignup(){
  const name = document.getElementById('su-name').value.trim();
  const email = document.getElementById('su-email').value.trim().toLowerCase();
  const pass = document.getElementById('su-pass').value;
  const err = document.getElementById('su-err');
  err.textContent='';
  if(!name||!email||!pass){ err.textContent='Please fill all fields.'; return; }
  if(!/^[^@]+@[^@]+\.[^@]+$/.test(email)){ err.textContent='Enter a valid email.'; return; }
  if(pass.length<6){ err.textContent='Password must be at least 6 characters.'; return; }
  const users = DB.users();
  if(users[email]){ err.textContent='An account with this email already exists.'; return; }
  users[email] = { name, pass, expenses:[], budget:0 };
  DB.saveUsers(users);
  DB.setSession(email);
  currentUser = email;
  loginSuccess();
}
 
function doLogin(){
  const email = document.getElementById('li-email').value.trim().toLowerCase();
  const pass = document.getElementById('li-pass').value;
  const err = document.getElementById('li-err');
  err.textContent='';
  if(!email||!pass){ err.textContent='Please fill all fields.'; return; }
  const users = DB.users();
  if(!users[email]){ err.textContent='No account found with this email.'; return; }
  if(users[email].pass!==pass){ err.textContent='Incorrect password.'; return; }
  DB.setSession(email); // saves to both localStorage + sessionStorage
  currentUser = email;
  loginSuccess();
}
 
function loginSuccess(){
  renderDashboard();
  show('page-dashboard');
}
 
function doLogout(){
  DB.clearSession();
  currentUser=null;
  closeAllMenus();
  show('page-login');
}
 
// ── EXPENSES ─────────────────────────────────────────────────
function getExpenses(){
  return DB.userData(currentUser).expenses || [];
}
function saveExpenses(list){
  DB.saveUserData(currentUser,{ expenses:list });
}
 
let _addExpenseReturnPage = 'page-dashboard';
 
function openModal(){
  closeAllMenus();
  _editId = null;
  const active = document.querySelector('.page.active');
  _addExpenseReturnPage = active.id;
  // reset form
  document.getElementById('ae-desc').value='';
  document.getElementById('ae-amt').value='';
  document.getElementById('ae-cat').value='';
  document.getElementById('ae-notes').value='';
  document.getElementById('ae-err').textContent='';
  // set today's date
  const today = new Date().toISOString().split('T')[0];
  document.getElementById('ae-date').value=today;
  // reset recurring
  const sw=document.getElementById('recur-toggle');
  sw.classList.remove('on');
  document.getElementById('recur-opts').classList.remove('show');
  show('page-add');
}
 
function closeAddPage(){
  if(_addExpenseReturnPage==='page-all') renderAllExpenses();
  else renderDashboard();
  show(_addExpenseReturnPage);
}
 
function toggleRecurring(){
  const sw=document.getElementById('recur-toggle');
  sw.classList.toggle('on');
  document.getElementById('recur-opts').style.display=sw.classList.contains('on')?'block':'none';
}
 
function saveExpenseFull(){
  const desc = document.getElementById('ae-desc').value.trim();
  const amt = parseFloat(document.getElementById('ae-amt').value);
  const cat = document.getElementById('ae-cat').value;
  const date = document.getElementById('ae-date').value;
  const notes = document.getElementById('ae-notes').value.trim();
  const recurring = document.getElementById('recur-toggle').classList.contains('on');
  const recurFreq = document.getElementById('ae-recur-freq').value;
  const err = document.getElementById('ae-err');
  err.textContent='';
  if(!desc){ err.textContent='Please enter a description.'; return; }
  if(!amt||amt<=0){ err.textContent='Enter a valid amount.'; return; }
  if(!cat){ err.textContent='Please select a category.'; return; }
  if(!date){ err.textContent='Please select a date.'; return; }
 
  let list = getExpenses();
  if(_editId){
    // Edit mode — update existing
    list = list.map(e => Number(e.id)===Number(_editId) ? {...e, desc, amt, cat, date:date+'T00:00:00', notes, recurring, recurFreq:recurring?recurFreq:null} : e);
    _editId = null;
  } else {
    // New expense
    list.unshift({ id: Date.now(), desc, amt, cat, date: date+'T00:00:00', notes, recurring, recurFreq: recurring?recurFreq:null });
  }
  saveExpenses(list);
  closeAddPage();
}
 
// ── CONFIRM MODAL ─────────────────────────────────────────────
function showConfirm({icon='🗑️', title='Are you sure?', msg='This cannot be undone.', btnText='Delete', btnColor='#e53e3e', onConfirm}){
  document.getElementById('confirm-icon').textContent = icon;
  document.getElementById('confirm-title').textContent = title;
  document.getElementById('confirm-msg').textContent = msg;
  const btn = document.getElementById('confirm-btn');
  btn.textContent = btnText;
  btn.style.background = btnColor;
  btn.onclick = ()=>{ closeConfirm(); onConfirm(); };
  const ov = document.getElementById('confirm-overlay');
  ov.style.display = 'flex';
}
function closeConfirm(){
  document.getElementById('confirm-overlay').style.display = 'none';
}
// close on backdrop click
document.getElementById('confirm-overlay').addEventListener('click', e=>{
  if(e.target === document.getElementById('confirm-overlay')) closeConfirm();
});
 
function deleteExpense(id){
  id = Number(id);
  const e = getExpenses().find(x=>Number(x.id)===id);
  const name = e ? e.desc : 'this expense';
  showConfirm({
    icon: '🗑️',
    title: 'Delete Expense?',
    msg: `"${name}" will be permanently deleted.`,
    btnText: 'Delete',
    btnColor: '#e53e3e',
    onConfirm(){
      saveExpenses(getExpenses().filter(x=>Number(x.id)!==id));
      const active = document.querySelector('.page.active');
      if(active.id==='page-dashboard') renderDashboard();
      if(active.id==='page-all') renderAllExpenses();
    }
  });
}
 
function clearExpenses(){
  showConfirm({
    icon: '⚠️',
    title: 'Clear All Expenses?',
    msg: 'All your expenses will be permanently deleted. This cannot be undone.',
    btnText: 'Clear All',
    btnColor: '#e53e3e',
    onConfirm(){
      saveExpenses([]);
      document.getElementById('budget-msg').textContent = '✓ All expenses cleared.';
      setTimeout(()=>{ document.getElementById('budget-msg').textContent=''; }, 2500);
    }
  });
}
 
// ── CATEGORY COLORS ──────────────────────────────────────────
const CAT_COLORS = {
  '🍔 Food':        {bg:'#ffe8e8',text:'#d93025',circle:'#e85d4a'},
  '🚗 Transport':   {bg:'#fff3cd',text:'#b45309',circle:'#f59e0b'},
  '🛍️ Shopping':   {bg:'#fce7f3',text:'#be185d',circle:'#ec4899'},
  '🎬 Entertainment':{bg:'#ede9fe',text:'#6d28d9',circle:'#7c3aed'},
  '💊 Health':      {bg:'#dcfce7',text:'#15803d',circle:'#22c55e'},
  '📚 Education':   {bg:'#dbeafe',text:'#1d4ed8',circle:'#3b82f6'},
  '🏠 Housing':     {bg:'#fef3c7',text:'#92400e',circle:'#d97706'},
  '⚡ Utilities':   {bg:'#ecfdf5',text:'#065f46',circle:'#10b981'},
  '✈️ Travel':      {bg:'#e0f2fe',text:'#0369a1',circle:'#0ea5e9'},
  '📦 Other':       {bg:'#f3f4f6',text:'#374151',circle:'#9ca3af'},
};
const DONUT_COLORS=['#7c3aed','#f97316','#0ea5e9','#22c55e','#ec4899','#f59e0b','#10b981','#e85d4a','#3b82f6','#9ca3af'];
 
function catColor(cat){ return CAT_COLORS[cat]||{bg:'#e8e0f5',text:'#6b3fa0',circle:'#6b3fa0'}; }
 
// ── DARK MODE ────────────────────────────────────────────────
function toggleDark(){
  document.body.classList.toggle('dark');
  localStorage.setItem('sp_dark', document.body.classList.contains('dark')?'1':'0');
  renderDashboard();
}
 
// ── RENDER DASHBOARD ─────────────────────────────────────────
function renderDashboard(){
  if(!currentUser) return;
  const data = DB.userData(currentUser);
  const expenses = data.expenses||[];
  const budget = data.budget||0;
 
  // stats
  const now=new Date();
  const thisMonth=expenses.filter(e=>{
    const d=new Date(e.date);
    return d.getMonth()===now.getMonth()&&d.getFullYear()===now.getFullYear();
  });
  const monthTotal=thisMonth.reduce((s,e)=>s+e.amt,0);
  const allTotal=expenses.reduce((s,e)=>s+e.amt,0);
 
  const cur = getCurrency();
  const income = data.income||0;
 
  document.getElementById('stat-month').textContent=cur+monthTotal.toFixed(2);
  document.getElementById('stat-month-count').textContent=thisMonth.length+' transaction'+(thisMonth.length!==1?'s':'')+' total';
  document.getElementById('stat-all').textContent=cur+allTotal.toFixed(2);
 
  // top category
  const catMap={};
  expenses.forEach(e=>{ catMap[e.cat]=(catMap[e.cat]||0)+e.amt; });
  const topCat=Object.entries(catMap).sort((a,b)=>b[1]-a[1])[0];
  const topCatName=topCat?topCat[0].replace(/^\S+\s/,''):'None yet';
  document.getElementById('stat-top-cat').textContent=topCatName;
  document.getElementById('stat-top-amt').textContent=(topCat?cur+topCat[1].toFixed(2):cur+'0.00')+' spent';
 
  // balance card
  const balCard = document.getElementById('balance-card');
  if(income>0){
    const remaining = income - monthTotal;
    const savedPct = Math.max(0, Math.min(100, (remaining/income*100)));
    const spentPct = Math.min(100, (monthTotal/income*100));
    balCard.style.display='block';
    document.getElementById('stat-balance').textContent = cur+remaining.toFixed(2);
    document.getElementById('bal-income').textContent = cur+income.toFixed(2);
    document.getElementById('bal-spent').textContent = cur+monthTotal.toFixed(2);
    document.getElementById('bal-pct').textContent = savedPct.toFixed(0)+'%';
    document.getElementById('bal-bar-label').textContent = savedPct.toFixed(0)+'% of income remaining';
    // animate bar
    setTimeout(()=>{ document.getElementById('bal-bar').style.width = savedPct.toFixed(0)+'%'; },100);
    // color balance based on remaining
    const balEl = document.getElementById('stat-balance');
    balEl.style.color = remaining<0?'#f87171':remaining<income*0.2?'#fbbf24':'#fff';
  } else {
    balCard.style.display='none';
  }
 
  // budget banner
  const banner=document.getElementById('budget-banner');
  if(budget>0){
    const pct=Math.min(100,(monthTotal/budget*100)).toFixed(0);
    const warn = pct>=80;
    banner.innerHTML=`<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" width="18" height="18"><circle cx="12" cy="12" r="10"/><line x1="12" y1="8" x2="12" y2="12"/><line x1="12" y1="16" x2="12.01" y2="16"/></svg>
    Budget: ${cur}${monthTotal.toFixed(2)} / ${cur}${budget.toFixed(2)} (${pct}% used)${warn?' ⚠️ Approaching limit!':''}`;
    banner.style.borderColor=monthTotal>budget?'#e53e3e':warn?'#f97316':'var(--purple)';
    banner.style.color=monthTotal>budget?'#e53e3e':warn?'#f97316':'var(--text)';
  } else {
    banner.innerHTML=`<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" width="18" height="18"><circle cx="12" cy="12" r="10"/><line x1="12" y1="8" x2="12" y2="12"/><line x1="12" y1="16" x2="12.01" y2="16"/></svg>
    No budget set — <a onclick="navTo('page-settings')">set one in Settings</a>`;
    banner.style.borderColor='';banner.style.color='';
  }
 
  // draw bar chart (defer so canvas is visible and sized)
  setTimeout(()=>drawBarChart(expenses), 30);
 
  // recent list
  const rl=document.getElementById('recent-list');
  const recent=expenses.slice(0,5);
  if(!recent.length){
    rl.innerHTML=`<div class="empty"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><rect x="2" y="6" width="20" height="14" rx="3"/><path d="M2 10h20"/><circle cx="17" cy="15" r="1.5" fill="currentColor"/></svg><p>No expenses yet. Add one to get started!</p></div>`;
  } else {
    rl.innerHTML=recent.map(e=>expenseRow(e)).join('');
  }
 
  // donut chart
  const cb=document.getElementById('cat-breakdown');
  if(!Object.keys(catMap).length){
    cb.innerHTML=`<div class="empty"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><polyline points="23 6 13.5 15.5 8.5 10.5 1 18"/><polyline points="17 6 23 6 23 12"/></svg><p>No data yet — add your first expense!</p></div>`;
  } else {
    drawDonut(catMap, allTotal, cb);
  }
}
 
// ── BAR CHART ────────────────────────────────────────────────
function drawBarChart(expenses){
  const canvas=document.getElementById('bar-chart');
  if(!canvas) return;
  const isDark=document.body.classList.contains('dark');
 
  // build last 12 months buckets
  const now=new Date();
  const months=[];
  for(let i=11;i>=0;i--){
    const d=new Date(now.getFullYear(), now.getMonth()-i, 1);
    months.push({
      label: d.toLocaleDateString('en-IN',{month:'short', year:'2-digit'}),
      month: d.getMonth(), year: d.getFullYear(), total:0
    });
  }
  expenses.forEach(e=>{
    const d=new Date(e.date);
    const m=months.find(x=>x.month===d.getMonth()&&x.year===d.getFullYear());
    if(m) m.total+=e.amt;
  });
  const nonEmpty=months.filter(m=>m.total>0);
  const data= nonEmpty.length? nonEmpty : months.slice(-3);
 
  const W=canvas.offsetWidth||300;
  const H=160;
  canvas.width=W*window.devicePixelRatio;
  canvas.height=H*window.devicePixelRatio;
  canvas.style.width=W+'px'; canvas.style.height=H+'px';
  const ctx=canvas.getContext('2d');
  ctx.scale(window.devicePixelRatio,window.devicePixelRatio);
 
  const pad={l:40,r:12,t:12,b:28};
  const cW=W-pad.l-pad.r, cH=H-pad.t-pad.b;
  const maxVal=Math.max(...data.map(d=>d.total),1);
  const gridLines=[0,0.25,0.5,0.75,1.0];
 
  ctx.clearRect(0,0,W,H);
 
  // grid
  gridLines.forEach(g=>{
    const y=pad.t+cH*(1-g);
    ctx.beginPath();
    ctx.strokeStyle=isDark?'rgba(255,255,255,.07)':'rgba(0,0,0,.06)';
    ctx.setLineDash([4,4]);
    ctx.lineWidth=1;
    ctx.moveTo(pad.l,y); ctx.lineTo(W-pad.r,y);
    ctx.stroke();
    ctx.setLineDash([]);
    ctx.fillStyle=isDark?'#8f8db0':'#9ca3af';
    ctx.font='10px DM Sans';
    ctx.textAlign='right';
    ctx.fillText(Math.round(maxVal*g), pad.l-4, y+4);
  });
 
  // bars
  const bw=Math.min(36, (cW/data.length)*0.55);
  const gap=(cW-bw*data.length)/(data.length+1);
  const barMeta=[];
  data.forEach((d,i)=>{
    const bh=(d.total/maxVal)*cH;
    const x=pad.l+gap*(i+1)+bw*i;
    const y=pad.t+cH-bh;
 
    // bar gradient
    const grad=ctx.createLinearGradient(0,y,0,y+bh);
    grad.addColorStop(0,'#7c3aed');
    grad.addColorStop(1,'#a855f7');
    ctx.fillStyle=grad;
    ctx.beginPath();
    const r=Math.min(6,bw/2);
    ctx.moveTo(x+r,y); ctx.lineTo(x+bw-r,y);
    ctx.arcTo(x+bw,y,x+bw,y+r,r);
    ctx.lineTo(x+bw,y+bh); ctx.lineTo(x,y+bh);
    ctx.arcTo(x,y,x+r,y,r);
    ctx.closePath();
    ctx.fill();
 
    // x label
    ctx.fillStyle=isDark?'#8f8db0':'#9ca3af';
    ctx.font='10px DM Sans';
    ctx.textAlign='center';
    ctx.fillText(d.label, x+bw/2, H-pad.b+14);
 
    barMeta.push({x,y,w:bw,h:bh,label:d.label,total:d.total});
  });
 
  // tooltip interaction
  const tooltip=document.getElementById('bar-tooltip');
  canvas.onmousemove=canvas.ontouchmove=function(ev){
    ev.preventDefault();
    const rect=canvas.getBoundingClientRect();
    const cx=(ev.touches?ev.touches[0].clientX:ev.clientX)-rect.left;
    const cy=(ev.touches?ev.touches[0].clientY:ev.clientY)-rect.top;
    let hit=null;
    barMeta.forEach(b=>{ if(cx>=b.x&&cx<=b.x+b.w&&cy>=b.y&&cy<=b.y+b.h+cH*0) hit=b; });
    // more forgiving hit: just check x
    barMeta.forEach(b=>{ if(cx>=b.x-4&&cx<=b.x+b.w+4) hit=b; });
    if(hit&&hit.total>0){
      document.getElementById('tt-date').textContent=hit.label;
      document.getElementById('tt-amt').textContent='Spent : ₹'+hit.total.toFixed(2);
      tooltip.style.display='block';
      const tx=Math.min(hit.x+hit.w/2, W-120);
      const ty=Math.max(hit.y-60,8);
      tooltip.style.left=tx+'px'; tooltip.style.top=ty+'px';
    } else {
      tooltip.style.display='none';
    }
  };
  canvas.onmouseleave=()=>{ tooltip.style.display='none'; };
}
 
// ── DONUT CHART ──────────────────────────────────────────────
function drawDonut(catMap, total, container){
  const entries=Object.entries(catMap).sort((a,b)=>b[1]-a[1]);
  const size=220;
  const cx=size/2, cy=size/2, R=90, r=54;
  let svgArcs='';
  let angle=-Math.PI/2;
  for(let i=0;i<entries.length;i++){
    const cat=entries[i][0], amt=entries[i][1];
    const slice=(amt/total)*2*Math.PI;
    const x1=cx+R*Math.cos(angle), y1=cy+R*Math.sin(angle);
    const x2=cx+R*Math.cos(angle+slice), y2=cy+R*Math.sin(angle+slice);
    const ix1=cx+r*Math.cos(angle), iy1=cy+r*Math.sin(angle);
    const ix2=cx+r*Math.cos(angle+slice), iy2=cy+r*Math.sin(angle+slice);
    const large=slice>Math.PI?1:0;
    const col=DONUT_COLORS[i%DONUT_COLORS.length];
    svgArcs+=`<path d="M${ix1.toFixed(2)},${iy1.toFixed(2)} L${x1.toFixed(2)},${y1.toFixed(2)} A${R},${R} 0 ${large},1 ${x2.toFixed(2)},${y2.toFixed(2)} L${ix2.toFixed(2)},${iy2.toFixed(2)} A${r},${r} 0 ${large},0 ${ix1.toFixed(2)},${iy1.toFixed(2)} Z" fill="${col}" stroke="white" stroke-width="2.5"/>`;
    angle+=slice;
  }
 
  const legend=entries.map(([cat,amt],i)=>`
    <div class="legend-item">
      <div class="legend-dot" style="background:${DONUT_COLORS[i%DONUT_COLORS.length]}"></div>
      <span>${cat.replace(/^\S+\s/,'')} — ₹${amt.toFixed(2)}</span>
    </div>`).join('');
 
  container.innerHTML=`
    <div style="display:flex;flex-direction:column;align-items:center;gap:16px;">
      <svg width="${size}" height="${size}" viewBox="0 0 ${size} ${size}" style="overflow:visible;">${svgArcs}</svg>
      <div class="donut-legend">${legend}</div>
    </div>`;
}
 
function expenseRow(e, showActions=false){
  const d=new Date(e.date);
  const dateStr=d.toLocaleDateString('en-IN',{day:'numeric',month:'short'});
  const cat=e.cat||'📦 Other';
  const cc=catColor(cat);
  const letter=e.desc.trim()[0].toUpperCase();
  const catName=cat.replace(/^\S+\s/,'');
  const recurBadge=e.recurring?`<span style="font-size:.7rem;background:var(--purple-light);color:var(--purple);border-radius:99px;padding:2px 7px;margin-left:6px;">🔁 ${e.recurFreq||'recurring'}</span>`:'';
  const noteStr=e.notes?`<div style="font-size:.76rem;color:var(--muted);margin-top:2px;font-style:italic;">${e.notes}</div>`:'';
 
  if(showActions){
    return `<div class="expense-item" style="align-items:flex-start;padding:14px 0;">
      <div style="width:42px;height:42px;border-radius:50%;background:${cc.circle};display:flex;align-items:center;justify-content:center;font-size:1rem;font-weight:700;color:#fff;flex-shrink:0;margin-top:2px;">${letter}</div>
      <div class="exp-info" style="flex:1;min-width:0;">
        <div style="display:flex;align-items:center;justify-content:space-between;gap:8px;">
          <span class="exp-name" style="font-weight:600;">${e.desc}${recurBadge}</span>
          <span style="font-size:1rem;font-weight:700;color:var(--text);white-space:nowrap;">₹${e.amt.toFixed(2)}</span>
        </div>
        <div style="display:flex;align-items:center;gap:6px;margin-top:4px;flex-wrap:wrap;">
          <span style="background:${cc.bg};color:${cc.text};padding:2px 10px;border-radius:99px;font-size:.75rem;font-weight:500;">${catName}</span>
          <span style="font-size:.78rem;color:var(--muted);">• ${dateStr}</span>
        </div>
        ${noteStr}
        <div style="display:flex;gap:8px;margin-top:10px;">
          <button onclick="editExpense(${e.id})" style="display:flex;align-items:center;gap:5px;padding:6px 14px;border:1.5px solid var(--border);border-radius:99px;background:#fff;font-family:inherit;font-size:.78rem;font-weight:500;cursor:pointer;color:var(--muted);">
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" width="12" height="12"><path d="M11 4H4a2 2 0 0 0-2 2v14a2 2 0 0 0 2 2h14a2 2 0 0 0 2-2v-7"/><path d="M18.5 2.5a2.121 2.121 0 0 1 3 3L12 15l-4 1 1-4 9.5-9.5z"/></svg>
            Edit
          </button>
          <button onclick="deleteExpense(${e.id})" style="display:flex;align-items:center;gap:5px;padding:6px 14px;border:1.5px solid #fecaca;border-radius:99px;background:#fff;font-family:inherit;font-size:.78rem;font-weight:500;cursor:pointer;color:#e53e3e;">
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" width="12" height="12"><polyline points="3 6 5 6 21 6"/><path d="M19 6v14a2 2 0 0 1-2 2H7a2 2 0 0 1-2-2V6m3 0V4a1 1 0 0 1 1-1h4a1 1 0 0 1 1 1v2"/></svg>
            Delete
          </button>
        </div>
      </div>
    </div>`;
  }
 
  return `<div class="expense-item">
    <div style="width:42px;height:42px;border-radius:50%;background:${cc.circle};display:flex;align-items:center;justify-content:center;font-size:1rem;font-weight:700;color:#fff;flex-shrink:0;">${letter}</div>
    <div class="exp-info">
      <div class="exp-name" style="font-weight:600;">${e.desc}${recurBadge}</div>
      <div style="display:flex;align-items:center;gap:6px;margin-top:4px;flex-wrap:wrap;">
        <span style="background:${cc.bg};color:${cc.text};padding:2px 10px;border-radius:99px;font-size:.75rem;font-weight:500;">${catName}</span>
        <span style="font-size:.78rem;color:var(--muted);">• ${dateStr}</span>
      </div>
      ${noteStr}
    </div>
    <div style="display:flex;align-items:center;gap:4px;flex-shrink:0;">
      <span style="font-size:1rem;font-weight:700;color:var(--text);">₹${e.amt.toFixed(2)}</span>
      <button class="delete-btn" onclick="deleteExpense(${e.id})" title="Delete">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" width="14" height="14"><polyline points="3 6 5 6 21 6"/><path d="M19 6v14a2 2 0 0 1-2 2H7a2 2 0 0 1-2-2V6m3 0V4a1 1 0 0 1 1-1h4a1 1 0 0 1 1 1v2"/></svg>
      </button>
    </div>
  </div>`;
}
 
// ── RENDER ALL EXPENSES ───────────────────────────────────────
function renderAllExpenses(){
  const expenses = getExpenses();
  const search = (document.getElementById('all-search')?.value||'').toLowerCase().trim();
  const catFilter = document.getElementById('all-cat-filter')?.value || 'All';
 
  let filtered = expenses;
  if(catFilter !== 'All') filtered = filtered.filter(e => e.cat === catFilter);
  if(search) filtered = filtered.filter(e =>
    e.desc.toLowerCase().includes(search) ||
    e.cat.toLowerCase().includes(search) ||
    (e.notes||'').toLowerCase().includes(search)
  );
 
  document.getElementById('all-count').textContent = filtered.length + ' expense' + (filtered.length!==1?'s':'');
  const al = document.getElementById('all-list');
  if(!filtered.length){
    al.innerHTML=`<div class="empty">
      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" width="36" height="36"><rect x="2" y="6" width="20" height="14" rx="3"/><path d="M2 10h20"/><circle cx="17" cy="15" r="1.5" fill="currentColor"/></svg>
      <p>${search||catFilter!=='All'?'No expenses match your search.':'No expenses yet. Add one!'}</p>
    </div>`;
  } else {
    al.innerHTML = '<div style="background:#fff;border-radius:18px;padding:4px 16px;box-shadow:0 2px 16px rgba(100,80,160,.06);">'
      + filtered.map(e => expenseRow(e, true)).join('') + '</div>';
  }
}
function setFilter(cat){ renderAllExpenses(); }
 
// ── EDIT EXPENSE ─────────────────────────────────────────────
let _editId = null;
function editExpense(id){
  id = Number(id);
  const expenses = getExpenses();
  const e = expenses.find(x=>Number(x.id)===id);
  if(!e) return;
  _editId = id;
  _addExpenseReturnPage = 'page-all';
  document.getElementById('ae-desc').value = e.desc;
  document.getElementById('ae-amt').value = e.amt;
  document.getElementById('ae-date').value = e.date.split('T')[0];
  document.getElementById('ae-cat').value = e.cat;
  document.getElementById('ae-notes').value = e.notes||'';
  const sw = document.getElementById('recur-toggle');
  if(e.recurring){ sw.classList.add('on'); document.getElementById('recur-opts').style.display='block'; document.getElementById('ae-recur-freq').value=e.recurFreq||'monthly'; }
  else { sw.classList.remove('on'); document.getElementById('recur-opts').style.display='none'; }
  document.getElementById('ae-err').textContent='';
  show('page-add');
}
 
// ── EXPORT PDF ───────────────────────────────────────────────
async function exportPDF(){
  const expenses = getExpenses();
  if(!expenses.length){ alert('No expenses to export!'); return; }
 
  const users = DB.users();
  const name = users[currentUser]?.name || currentUser;
  const cur = getCurrency();
  const total = expenses.reduce((s,e)=>s+e.amt,0);
  const data = DB.userData(currentUser);
  const income = data.income||0;
 
  // Load jsPDF from CDN
  if(!window.jspdf){
    await new Promise((res,rej)=>{
      const s=document.createElement('script');
      s.src='https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js';
      s.onload=res; s.onerror=rej;
      document.head.appendChild(s);
    });
  }
 
  const { jsPDF } = window.jspdf;
  const doc = new jsPDF({ orientation:'portrait', unit:'mm', format:'a4' });
  const pw = doc.internal.pageSize.getWidth();
  const ph = doc.internal.pageSize.getHeight();
 
  // — Header background —
  doc.setFillColor(107,63,160);
  doc.roundedRect(0,0,pw,42,0,0,'F');
 
  // — Logo area —
  doc.setFillColor(255,255,255,0.15);
  doc.setTextColor(255,255,255);
  doc.setFontSize(22);
  doc.setFont('helvetica','bold');
  doc.text('Spendly', 14, 18);
  doc.setFontSize(9);
  doc.setFont('helvetica','normal');
  doc.setTextColor(220,200,255);
  doc.text('Expense Report', 14, 25);
  doc.setTextColor(255,255,255);
  doc.setFontSize(8);
  doc.text(`For: ${name}`, 14, 32);
  doc.text(`Exported: ${new Date().toLocaleDateString('en-IN',{day:'numeric',month:'long',year:'numeric'})}`, 14, 38);
 
  // — Summary boxes —
  let y = 50;
  const boxW = (pw-28-8)/3;
  const boxes = [
    {label:'Total Spent', val: cur+total.toFixed(2), color:[107,63,160]},
    {label:'Total Expenses', val: expenses.length+' items', color:[249,115,22]},
    {label:'Avg per Expense', val: cur+(total/expenses.length).toFixed(2), color:[14,165,233]},
  ];
  boxes.forEach((b,i)=>{
    const bx = 14 + i*(boxW+4);
    doc.setFillColor(...b.color);
    doc.roundedRect(bx,y,boxW,20,3,3,'F');
    doc.setTextColor(255,255,255);
    doc.setFontSize(7);
    doc.setFont('helvetica','normal');
    doc.text(b.label, bx+4, y+7);
    doc.setFontSize(11);
    doc.setFont('helvetica','bold');
    doc.text(b.val, bx+4, y+16);
  });
 
  // income row if set
  y += 26;
  if(income>0){
    const remaining = income-total;
    doc.setFillColor(240,235,252);
    doc.roundedRect(14,y,pw-28,10,2,2,'F');
    doc.setTextColor(107,63,160);
    doc.setFontSize(8);
    doc.setFont('helvetica','bold');
    doc.text(`Monthly Income: ${cur}${income.toFixed(2)}`, 18, y+7);
    doc.text(`Balance Remaining: ${cur}${remaining.toFixed(2)}`, pw/2, y+7);
    y += 16;
  }
 
  // — Table header —
  doc.setFillColor(245,243,255);
  doc.rect(14,y,pw-28,8,'F');
  doc.setTextColor(107,63,160);
  doc.setFontSize(8);
  doc.setFont('helvetica','bold');
  doc.text('Description', 16, y+5.5);
  doc.text('Category', 75, y+5.5);
  doc.text('Date', 120, y+5.5);
  doc.text('Amount', pw-28, y+5.5, {align:'right'});
  y += 10;
 
  // — Table rows —
  doc.setFont('helvetica','normal');
  doc.setFontSize(8);
  expenses.forEach((e,i)=>{
    if(y > ph-20){
      doc.addPage();
      y = 16;
    }
    const isEven = i%2===0;
    if(isEven){ doc.setFillColor(252,250,255); doc.rect(14,y-4,pw-28,9,'F'); }
    doc.setTextColor(30,25,53);
    const desc = e.desc.length>30 ? e.desc.slice(0,29)+'…' : e.desc;
    doc.text(desc, 16, y+1);
    const catName = (e.cat||'Other').replace(/^\S+\s/,'');
    doc.text(catName.length>18?catName.slice(0,17)+'…':catName, 75, y+1);
    const dt = new Date(e.date).toLocaleDateString('en-IN',{day:'numeric',month:'short',year:'numeric'});
    doc.text(dt, 120, y+1);
    doc.setFont('helvetica','bold');
    doc.text(cur+e.amt.toFixed(2), pw-14, y+1, {align:'right'});
    doc.setFont('helvetica','normal');
    // thin separator
    doc.setDrawColor(230,225,245);
    doc.line(14, y+4, pw-14, y+4);
    y += 9;
  });
 
  // — Total row —
  y += 2;
  doc.setFillColor(107,63,160);
  doc.roundedRect(14,y,pw-28,10,2,2,'F');
  doc.setTextColor(255,255,255);
  doc.setFontSize(9);
  doc.setFont('helvetica','bold');
  doc.text('Total', 16, y+7);
  doc.text(cur+total.toFixed(2), pw-14, y+7, {align:'right'});
 
  // — Footer —
  doc.setTextColor(180,170,210);
  doc.setFontSize(7);
  doc.setFont('helvetica','normal');
  doc.text('Generated by Spendly · Your personal finance tracker', pw/2, ph-8, {align:'center'});
 
  doc.save(`spendly-report-${new Date().toISOString().slice(0,10)}.pdf`);
}
 
// ── RENDER SETTINGS ───────────────────────────────────────────
function renderSettings(){
  const data = DB.userData(currentUser);
  const users = DB.users();
  document.getElementById('set-name').textContent = users[currentUser]?.name||'';
  document.getElementById('set-email').textContent = currentUser;
  document.getElementById('budget-input').value = data.budget||'';
  document.getElementById('set-income').value = data.income||'';
  // currency
  const cur = data.currency||'₹';
  const sel = document.getElementById('set-currency');
  if(sel){ for(let o of sel.options){ if(o.value===cur){ o.selected=true; break; } } }
  document.getElementById('cur-symbol-preview').textContent = cur;
  document.getElementById('inc-symbol').textContent = cur;
  document.getElementById('bud-symbol').textContent = cur;
  document.getElementById('budget-msg').textContent='';
}
function saveSettings(){
  const budget = parseFloat(document.getElementById('budget-input').value)||0;
  const income = parseFloat(document.getElementById('set-income').value)||0;
  const currency = document.getElementById('set-currency').value||'₹';
  DB.saveUserData(currentUser,{ budget, income, currency });
  document.getElementById('budget-msg').textContent='✓ Settings saved!';
  setTimeout(()=>{ document.getElementById('budget-msg').textContent=''; },2500);
}
function saveBudget(){
  const val=parseFloat(document.getElementById('budget-input').value);
  if(!val||val<0){ document.getElementById('budget-msg').textContent='Enter a valid amount.'; return; }
  DB.saveUserData(currentUser,{budget:val});
  document.getElementById('budget-msg').textContent='✓ Budget saved!';
}
 
// ── CURRENCY HELPER ───────────────────────────────────────────
function getCurrency(){ return DB.userData(currentUser).currency||'₹'; }
 
// currency preview in settings
document.addEventListener('change', e=>{
  if(e.target.id==='set-currency'){
    const sym = e.target.value;
    document.getElementById('cur-symbol-preview').textContent=sym;
    document.getElementById('inc-symbol').textContent=sym;
    document.getElementById('bud-symbol').textContent=sym;
  }
});
(function boot(){
  if(localStorage.getItem('sp_dark')==='1') document.body.classList.add('dark');
  
  const session = DB.session();
  const users = DB.users();
  
  // Valid session = email exists in storage AND has a user record
  if(session && users[session]){
    currentUser = session;
    // Re-save session to refresh both storages
    DB.setSession(session);
    renderDashboard();
    show('page-dashboard');
  } else {
    // Clear any stale session
    DB.clearSession();
    show('page-login');
  }
})();
</script>
</body>
</html>
