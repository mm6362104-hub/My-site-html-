# My-site-html-
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>OSCP | Online Service Complaint Portal</title>
<style>
:root{--bg:#f4f7fb;--surface:#fff;--ink:#172033;--muted:#718096;--line:#e6ebf2;--primary:#315efb;--primary2:#2148d8;--nav:#111b32;--green:#159b72;--amber:#d88a12;--red:#d94c58;--shadow:0 10px 30px rgba(24,39,75,.07)}
*{box-sizing:border-box}body{margin:0;background:var(--bg);color:var(--ink);font-family:Inter,Segoe UI,Arial,sans-serif}button,input,select,textarea{font:inherit}button{cursor:pointer}.app{min-height:100vh;display:flex}.sidebar{width:250px;background:var(--nav);color:#fff;padding:26px 17px;display:flex;flex-direction:column;flex-shrink:0}.brand{display:flex;align-items:center;gap:12px;padding:0 10px 30px}.brand-mark{width:39px;height:39px;border-radius:12px;background:linear-gradient(135deg,#5f83ff,#315efb);display:grid;place-items:center;font-weight:800}.brand strong{display:block;font-size:15px;letter-spacing:.3px}.brand small{color:#9eacc6;font-size:11px}.nav-label{color:#73819c;font-size:10px;font-weight:700;letter-spacing:1.5px;padding:12px 12px 8px}.nav button{width:100%;border:0;background:transparent;color:#aebbd1;text-align:left;padding:12px;border-radius:9px;margin:3px 0;display:flex;gap:12px;align-items:center;font-size:13px}.nav button:hover,.nav button.active{background:#243453;color:#fff}.nav .ico{width:19px;text-align:center;font-size:16px}.side-bottom{margin-top:auto;padding:17px 10px 0;border-top:1px solid #2a3851;color:#91a0ba;font-size:11px;line-height:1.6}.main{min-width:0;flex:1}.topbar{height:76px;background:#fff;border-bottom:1px solid var(--line);display:flex;align-items:center;justify-content:space-between;padding:0 34px}.crumb{font-size:13px;color:var(--muted)}.crumb strong{color:var(--ink)}.profile{display:flex;align-items:center;gap:11px;font-size:12px}.avatar{height:36px;width:36px;border-radius:50%;background:#e9efff;color:var(--primary);display:grid;place-items:center;font-weight:800}.content{padding:30px 34px;max-width:1440px;margin:auto}.heading{display:flex;justify-content:space-between;align-items:flex-start;gap:16px;margin-bottom:24px}.heading h1{font-size:25px;margin:0 0 7px;letter-spacing:-.5px}.heading p{margin:0;color:var(--muted);font-size:13px}.btn{border:0;border-radius:9px;padding:11px 16px;background:var(--primary);color:#fff;font-weight:650;font-size:12px;box-shadow:0 5px 12px #315efb25}.btn:hover{background:var(--primary2)}.btn.secondary{background:#edf1ff;color:var(--primary);box-shadow:none}.btn.ghost{background:#fff;color:#526078;border:1px solid var(--line);box-shadow:none}.btn.danger{background:#fff0f1;color:var(--red);box-shadow:none}.stats{display:grid;grid-template-columns:repeat(4,1fr);gap:16px;margin-bottom:22px}.stat,.panel{background:var(--surface);border:1px solid var(--line);border-radius:14px;box-shadow:var(--shadow)}.stat{padding:19px}.stat-top{display:flex;justify-content:space-between;align-items:center;color:var(--muted);font-size:12px}.stat-icon{height:34px;width:34px;border-radius:10px;display:grid;place-items:center;background:#eef2ff;color:var(--primary);font-size:16px}.stat strong{display:block;font-size:27px;margin-top:13px;letter-spacing:-.7px}.stat small{color:var(--muted);font-size:11px}.layout{display:grid;grid-template-columns:minmax(0,1.65fr) minmax(260px,.85fr);gap:18px}.panel{padding:20px;margin-bottom:18px}.panel-head{display:flex;align-items:center;justify-content:space-between;gap:10px;margin-bottom:17px}.panel h2{font-size:15px;margin:0}.muted{color:var(--muted);font-size:12px}.table-wrap{overflow-x:auto}table{border-collapse:collapse;width:100%;font-size:12px}th{text-align:left;color:#8290a4;font-weight:650;font-size:10px;text-transform:uppercase;letter-spacing:.7px;padding:12px 10px;border-bottom:1px solid var(--line)}td{padding:14px 10px;border-bottom:1px solid #f0f2f6;white-space:nowrap}tr:last-child td{border-bottom:0}.id{color:var(--primary);font-weight:700}.status{display:inline-block;border-radius:20px;padding:5px 9px;font-size:10px;font-weight:700}.REGISTERED{background:#edf1ff;color:#4262d6}.IN_PROGRESS{background:#fff4df;color:#b7770d}.RESOLVED{background:#e5f7f0;color:#13845f}.empty{text-align:center;color:var(--muted);padding:30px}.activity{display:flex;gap:12px;padding:12px 0;border-bottom:1px solid #f0f2f6}.activity:last-child{border:0}.dot{width:8px;height:8px;border-radius:50%;background:var(--primary);margin-top:5px;flex-shrink:0}.activity strong{font-size:12px}.activity p{font-size:11px;color:var(--muted);margin:4px 0 0}.bar-row{display:grid;grid-template-columns:85px 1fr 25px;gap:10px;align-items:center;margin:15px 0;font-size:11px;color:var(--muted)}.bar{height:8px;background:#edf0f6;border-radius:9px;overflow:hidden}.bar span{display:block;height:100%;background:var(--primary);border-radius:9px}.page{display:none}.page.active{display:block}.form-grid{display:grid;grid-template-columns:1fr 1fr;gap:16px}.field{display:flex;flex-direction:column;gap:7px}.field.full{grid-column:1/-1}.field label{font-size:11px;font-weight:700;color:#526078}.field input,.field select,.field textarea,.toolbar input,.toolbar select{border:1px solid #dfe5ee;background:#fff;border-radius:8px;padding:11px 12px;color:var(--ink);outline:none;font-size:12px}.field input:focus,.field select:focus,.field textarea:focus,.toolbar input:focus{border-color:#8ca4ff;box-shadow:0 0 0 3px #315efb13}.field textarea{min-height:105px;resize:vertical}.form-actions{display:flex;gap:9px;justify-content:flex-end;margin-top:20px}.toolbar{display:flex;gap:10px;flex-wrap:wrap;margin-bottom:15px}.toolbar input{min-width:220px;flex:1}.toolbar select{min-width:145px}.detail-grid{display:grid;grid-template-columns:1fr 1fr;gap:12px}.detail-item{padding:13px;background:#f8faff;border-radius:9px}.detail-item small{display:block;color:var(--muted);font-size:10px;margin-bottom:5px}.detail-item strong{font-size:12px}.report-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:14px}.report-box{background:#f8faff;border-radius:10px;padding:17px}.report-box small{color:var(--muted);font-size:11px}.report-box strong{display:block;font-size:24px;margin-top:8px}.notice{border:1px solid #dce6ff;background:#f4f7ff;color:#42557f;border-radius:10px;padding:13px;font-size:11px;line-height:1.5;margin-top:14px}.toast{position:fixed;right:22px;bottom:22px;background:#172033;color:#fff;padding:13px 17px;border-radius:10px;font-size:12px;box-shadow:var(--shadow);opacity:0;transform:translateY(10px);transition:.25s;pointer-events:none;z-index:10}.toast.show{opacity:1;transform:translateY(0)}.modal-backdrop{position:fixed;inset:0;background:#0b153080;display:none;align-items:center;justify-content:center;padding:20px;z-index:5}.modal-backdrop.show{display:flex}.modal{background:#fff;border-radius:14px;padding:22px;width:min(560px,100%);max-height:90vh;overflow:auto;box-shadow:0 20px 60px #101b3540}.modal-head{display:flex;justify-content:space-between;align-items:center;margin-bottom:17px}.modal-head h2{font-size:17px;margin:0}.close{border:0;background:#f1f3f7;border-radius:8px;width:30px;height:30px}.footer-note{font-size:10px;color:#98a3b4;text-align:center;margin:20px 0 5px}
@media(max-width:1000px){.stats{grid-template-columns:repeat(2,1fr)}.layout{grid-template-columns:1fr}.sidebar{width:215px}.content{padding:25px 22px}}
@media(max-width:680px){.app{display:block}.sidebar{width:100%;padding:12px 14px}.brand{padding:0 5px 10px}.nav{display:flex;overflow:auto;gap:5px}.nav-label,.side-bottom{display:none}.nav button{white-space:nowrap;width:auto;padding:9px 11px;margin:0;font-size:11px}.topbar{height:55px;padding:0 17px}.content{padding:22px 15px}.heading{align-items:flex-start;flex-direction:column}.heading h1{font-size:22px}.stats{gap:10px}.stat{padding:14px}.stat strong{font-size:23px}.form-grid{grid-template-columns:1fr}.field.full{grid-column:auto}.report-grid{grid-template-columns:1fr}.panel{padding:15px}.profile span{display:none}}
</style>
</head>
<body>
<div class="app">
<aside class="sidebar">
  <div class="brand"><div class="brand-mark">O</div><div><strong>OSCP PORTAL</strong><small>Service complaint management</small></div></div>
  <div class="nav-label">WORKSPACE</div>
  <nav class="nav">
    <button class="active" data-page="dashboard"><span class="ico">▦</span>Dashboard</button>
    <button data-page="register"><span class="ico">＋</span>Register Complaint</button>
    <button data-page="complaints"><span class="ico">☷</span>All Complaints</button>
    <button data-page="reports"><span class="ico">▤</span>Reports</button>
  </nav>
  <div class="side-bottom">ONLINE SERVICE COMPLAINT PORTAL<br>Core complaint workflow demo<br><br>Data is stored in this browser.</div>
</aside>
<main class="main">
<header class="topbar"><div class="crumb">Workspace / <strong id="crumb">Dashboard</strong></div><div class="profile"><div class="avatar">AD</div><span><strong>Administrator</strong><br><small class="muted">Portal manager</small></span></div></header>
<div class="content">
<section class="page active" id="page-dashboard">
  <div class="heading"><div><h1>Dashboard overview</h1><p>Monitor customer complaints and service performance.</p></div><button class="btn" onclick="showPage('register')">＋ New complaint</button></div>
  <div class="stats">
    <div class="stat"><div class="stat-top">Total complaints <span class="stat-icon">☷</span></div><strong id="totalStat">0</strong><small>All registered complaints</small></div>
    <div class="stat"><div class="stat-top">Registered <span class="stat-icon">◷</span></div><strong id="registeredStat">0</strong><small>Awaiting processing</small></div>
    <div class="stat"><div class="stat-top">In progress <span class="stat-icon">↻</span></div><strong id="progressStat">0</strong><small>Currently being handled</small></div>
    <div class="stat"><div class="stat-top">Resolved <span class="stat-icon">✓</span></div><strong id="resolvedStat">0</strong><small>Successfully closed</small></div>
  </div>
  <div class="layout">
    <div class="panel"><div class="panel-head"><h2>Recent complaints</h2><button class="btn secondary" onclick="showPage('complaints')">View all</button></div><div class="table-wrap"><table><thead><tr><th>Complaint ID</th><th>Customer</th><th>Service</th><th>Date</th><th>Status</th></tr></thead><tbody id="recentRows"></tbody></table></div></div>
    <div class="panel"><div class="panel-head"><h2>Status summary</h2><span class="muted">Live overview</span></div><div id="statusBars"></div><div class="notice">Use the complaint list to open a record and update its status. Status changes are validated before saving.</div></div>
  </div>
  <div class="panel"><div class="panel-head"><h2>Latest activity</h2><span class="muted">Recent portal events</span></div><div id="activityList"></div></div>
</section>

<section class="page" id="page-register">
  <div class="heading"><div><h1>Register a complaint</h1><p>Enter the customer and service issue details below.</p></div></div>
  <div class="panel">
    <div class="panel-head"><h2>Complaint information</h2><span class="muted">All fields marked * are required</span></div>
    <form id="complaintForm">
      <div class="form-grid">
        <div class="field"><label for="userName">Customer name *</label><input id="userName" maxlength="60" required placeholder="Enter full name"></div>
        <div class="field"><label for="serviceType">Service type *</label><select id="serviceType" required><option value="">Select service</option><option>Internet</option><option>Banking</option><option>Electricity</option><option>Water Supply</option><option>Institutional Service</option><option>Other</option></select></div>
        <div class="field full"><label for="description">Complaint description *</label><textarea id="description" maxlength="500" required placeholder="Describe the issue clearly (minimum 10 characters)"></textarea></div>
        <div class="field"><label for="complaintDate">Date of complaint *</label><input type="date" id="complaintDate" required></div>
        <div class="field"><label>Initial status</label><input value="REGISTERED" disabled></div>
      </div>
      <div class="form-actions"><button type="reset" class="btn ghost">Clear form</button><button type="submit" class="btn">Register complaint</button></div>
    </form>
  </div>
</section>

<section class="page" id="page-complaints">
  <div class="heading"><div><h1>Complaint management</h1><p>Search, review and process all registered complaints.</p></div><button class="btn" onclick="showPage('register')">＋ New complaint</button></div>
  <div class="panel">
    <div class="toolbar"><input id="searchInput" placeholder="Search ID, customer or description…"><select id="filterStatus"><option value="ALL">All statuses</option><option value="REGISTERED">Registered</option><option value="IN_PROGRESS">In progress</option><option value="RESOLVED">Resolved</option></select><select id="filterService"><option value="ALL">All services</option><option>Internet</option><option>Banking</option><option>Electricity</option><option>Water Supply</option><option>Institutional Service</option><option>Other</option></select></div>
    <div class="table-wrap"><table><thead><tr><th>Complaint ID</th><th>Customer</th><th>Service type</th><th>Date</th><th>Status</th><th>Action</th></tr></thead><tbody id="allRows"></tbody></table></div>
    <div class="muted" id="resultCount" style="margin-top:14px"></div>
  </div>
</section>

<section class="page" id="page-reports">
  <div class="heading"><div><h1>Reports & analytics</h1><p>Complaint summary for administrative review.</p></div><button class="btn" onclick="exportCSV()">↓ Export CSV</button></div>
  <div class="panel"><div class="panel-head"><h2>Complaint summary</h2><span class="muted" id="reportDate"></span></div><div class="report-grid"><div class="report-box"><small>Total complaints</small><strong id="rTotal">0</strong></div><div class="report-box"><small>Pending / registered</small><strong id="rPending">0</strong></div><div class="report-box"><small>Resolved complaints</small><strong id="rResolved">0</strong></div></div><div style="margin-top:22px"><h2 style="margin-bottom:12px">Complaints by service</h2><div id="serviceBars"></div></div></div>
  <div class="panel"><div class="panel-head"><h2>Processing overview</h2></div><div id="reportRows"></div><div class="notice">This report is generated from the complaint records currently saved in this browser. Export CSV to keep a copy.</div></div>
</section>
<div class="footer-note">OSCP · Online Service Complaint Portal · Demonstration application</div>
</div>
</main>
</div>

<div class="modal-backdrop" id="detailModal" role="dialog" aria-modal="true" aria-labelledby="modalTitle">
<div class="modal"><div class="modal-head"><h2 id="modalTitle">Complaint details</h2><button class="close" onclick="closeModal()" aria-label="Close">✕</button></div><div id="modalBody"></div></div>
</div>
<div class="toast" id="toast"></div>

<script>
"use strict";
const STORAGE_KEY = "oscp_complaints_v1";
const ACTIVITY_KEY = "oscp_activity_v1";
const allowedTransitions = {REGISTERED:["IN_PROGRESS"],IN_PROGRESS:["RESOLVED"],RESOLVED:[]};
let complaints = load(STORAGE_KEY, []);
let activities = load(ACTIVITY_KEY, []);
let currentComplaintId = null;

function load(key, fallback){try{const raw=localStorage.getItem(key);return raw?JSON.parse(raw):fallback}catch(e){return fallback}}
function save(){localStorage.setItem(STORAGE_KEY,JSON.stringify(complaints));localStorage.setItem(ACTIVITY_KEY,JSON.stringify(activities))}
function escapeHTML(value){return String(value??"").replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]))}
function makeId(){let next=1;complaints.forEach(c=>{const n=Number(String(c.id).replace("CMP-",""));if(Number.isFinite(n))next=Math.max(next,n+1)});return "CMP-"+String(next).padStart(4,"0")}
function addActivity(message){activities.unshift({message,time:new Date().toLocaleString()});activities=activities.slice(0,8)}
function toast(message){const el=document.getElementById("toast");el.textContent=message;el.classList.add("show");setTimeout(()=>el.classList.remove("show"),2600)}
function statusLabel(status){return status==="IN_PROGRESS"?"In progress":status.charAt(0)+status.slice(1).toLowerCase()}
function badge(status){return `<span class="status ${status}">${statusLabel(status)}</span>`}
function showPage(name){document.querySelectorAll(".page").forEach(p=>p.classList.remove("active"));document.getElementById("page-"+name).classList.add("active");document.querySelectorAll(".nav button").forEach(b=>b.classList.toggle("active",b.dataset.page===name));document.getElementById("crumb").textContent=({dashboard:"Dashboard",register:"Register Complaint",complaints:"All Complaints",reports:"Reports"})[name];render();if(name==="register")document.getElementById("complaintDate").value=new Date().toISOString().slice(0,10)}
document.querySelectorAll(".nav button").forEach(b=>b.addEventListener("click",()=>showPage(b.dataset.page)));

function render(){
 const count=s=>complaints.filter(c=>c.status===s).length;
 document.getElementById("totalStat").textContent=complaints.length;
 document.getElementById("registeredStat").textContent=count("REGISTERED");
 document.getElementById("progressStat").textContent=count("IN_PROGRESS");
 document.getElementById("resolvedStat").textContent=count("RESOLVED");
 const recent=complaints.slice().sort((a,b)=>b.createdAt-a.createdAt).slice(0,5);
 document.getElementById("recentRows").innerHTML=recent.length?recent.map(c=>`<tr><td class="id">${escapeHTML(c.id)}</td><td>${escapeHTML(c.userName)}</td><td>${escapeHTML(c.serviceType)}</td><td>${escapeHTML(c.date)}</td><td>${badge(c.status)}</td></tr>`).join(""):`<tr><td colspan="5" class="empty">No complaints registered yet.</td></tr>`;
 const statuses=["REGISTERED","IN_PROGRESS","RESOLVED"];
 document.getElementById("statusBars").innerHTML=statuses.map(s=>{const n=count(s),pct=complaints.length?Math.round(n/complaints.length*100):0;return `<div class="bar-row"><span>${statusLabel(s)}</span><div class="bar"><span style="width:${pct}%"></span></div><strong>${n}</strong></div>`}).join("");
 document.getElementById("activityList").innerHTML=activities.length?activities.slice(0,5).map(a=>`<div class="activity"><span class="dot"></span><div><strong>${escapeHTML(a.message)}</strong><p>${escapeHTML(a.time)}</p></div></div>`).join(""):`<div class="empty">No activity yet. Register a complaint to get started.</div>`;
 renderTable();renderReports();
}
function renderTable(){
 const q=(document.getElementById("searchInput")?.value||"").toLowerCase().trim(),st=document.getElementById("filterStatus")?.value||"ALL",sv=document.getElementById("filterService")?.value||"ALL";
 const list=complaints.filter(c=>(st==="ALL"||c.status===st)&&(sv==="ALL"||c.serviceType===sv)&&(!q||[c.id,c.userName,c.description,c.serviceType].some(x=>String(x).toLowerCase().includes(q)))).sort((a,b)=>b.createdAt-a.createdAt);
 document.getElementById("allRows").innerHTML=list.length?list.map(c=>`<tr><td class="id">${escapeHTML(c.id)}</td><td>${escapeHTML(c.userName)}</td><td>${escapeHTML(c.serviceType)}</td><td>${escapeHTML(c.date)}</td><td>${badge(c.status)}</td><td><button class="btn secondary" style="padding:7px 10px" onclick="openDetails('${escapeHTML(c.id)}')">View / Update</button></td></tr>`).join(""):`<tr><td colspan="6" class="empty">No matching complaints found.</td></tr>`;
 document.getElementById("resultCount").textContent=`Showing ${list.length} of ${complaints.length} complaints`;
}
["searchInput","filterStatus","filterService"].forEach(id=>document.getElementById(id).addEventListener("input",renderTable));

document.getElementById("complaintForm").addEventListener("submit",e=>{
 e.preventDefault();
 const userName=document.getElementById("userName").value.trim(),serviceType=document.getElem
