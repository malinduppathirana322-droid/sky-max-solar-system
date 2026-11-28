
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>SKY MAX SOLAR - Dashboard</title>
<style>
*{box-sizing:border-box;margin:0;padding:0}
body{font-family:Arial,sans-serif;background:#f1f5f9;color:#172554}
header{background:#102a56;color:white;padding:18px 22px;display:flex;justify-content:space-between;align-items:center}
header h2{font-size:20px}
header span{color:#facc15}
.layout{display:flex;min-height:calc(100vh - 60px)}
.sidebar{width:235px;background:#102a56;padding:20px 12px;color:white;flex-shrink:0}
.sidebar h3{padding:10px 12px 20px;color:#facc15}
.sidebar button{display:block;width:100%;text-align:left;background:transparent;color:white;border:0;padding:13px 14px;border-radius:7px;margin:3px 0;font-size:14px;cursor:pointer}
.sidebar button:hover,.sidebar button.active{background:#234879}
main{padding:25px;width:100%;min-width:0}
.welcome{margin-bottom:24px}
.welcome h1{font-size:25px;margin-bottom:7px}
.welcome p{color:#64748b}
.cards{display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:16px;margin-bottom:25px}
.card{background:white;padding:20px;border-radius:12px;box-shadow:0 2px 10px #0000000a}
.card p{font-size:13px;color:#64748b;margin-bottom:12px}
.card h2{font-size:25px;color:#102a56}
.section{background:white;padding:20px;border-radius:12px;overflow-x:auto}
.section h2{font-size:18px;margin-bottom:18px}
table{width:100%;border-collapse:collapse;min-width:500px}
th,td{text-align:left;padding:14px 10px;border-bottom:1px solid #e2e8f0;font-size:13px}
th{color:#64748b;background:#f8fafc}
.status{background:#dcfce7;color:#166534;padding:5px 9px;border-radius:20px;font-size:11px}
.page{display:none}
.page.active{display:block}
.notice{margin-top:18px;color:#64748b;font-size:12px}
.mobile-menu{display:none;background:#234879;color:white;border:0;padding:9px 12px;border-radius:6px}
@media(max-width:850px){
.cards{grid-template-columns:repeat(2,minmax(0,1fr))}
.sidebar{width:200px}
}
@media(max-width:600px){
header{padding:15px}
header h2{font-size:16px}
.mobile-menu{display:block}
.layout{display:block}
.sidebar{width:100%;display:none;padding:10px}
.sidebar.open{display:block}
main{padding:17px 12px}
.cards{gap:10px}
.card{padding:15px}
.card h2{font-size:21px}
.welcome h1{font-size:22px}
}
</style>
</head>
<body>

<header>
<h2><span>☀</span> SKY MAX SOLAR</h2>
<button class="mobile-menu" onclick="toggleMenu()">☰ Menu</button>
</header>

<div class="layout">
<aside class="sidebar" id="sidebar">
<h3>MANAGEMENT SYSTEM</h3>
<button class="active" onclick="showPage('dashboard',this)">▣ Dashboard</button>
<button onclick="showPage('customers',this)">♙ Customers</button>
<button onclick="showPage('loans',this)">▤ Loans</button>
<button onclick="showPage('guarantors',this)">♧ Guarantors</button>
<button onclick="showPage('payments',this)">＄ Payments</button>
<button onclick="showPage('documents',this)">▧ Loan Documents</button>
<button onclick="showPage('reports',this)">▥ Reports</button>
<button onclick="showPage('staff',this)">♙ Staff Management</button>
<button onclick="showPage('settings',this)">⚙ Settings</button>
</aside>

<main>
<section class="page active" id="dashboard">
<div class="welcome">
<h1>Dashboard Overview</h1>
<p>Welcome to SKY MAX SOLAR Management System.</p>
</div>

<div class="cards">
<div class="card"><p>Total Customers</p><h2>0</h2></div>
<div class="card"><p>Active Loans</p><h2>0</h2></div>
<div class="card"><p>Total Payments</p><h2>Rs. 0.00</h2></div>
<div class="card"><p>Outstanding Balance</p><h2>Rs. 0.00</h2></div>
</div>

<div class="section">
<h2>Recent Loan Activities</h2>
<table>
<thead><tr><th>Customer</th><th>Loan Amount</th><th>Loan Date</th><th>Status</th></tr></thead>
<tbody><tr><td colspan="4">No loan records available yet.</td></tr></tbody>
</table>
</div>
<p class="notice">Dashboard preview. Connect the secure database to display real company records.</p>
</section>

<section class="page" id="customers">
<div class="welcome"><h1>Customers</h1><p>Manage customer information and records.</p></div>
<div class="section"><h2>Customer Management</h2><p>No customer records available yet.</p></div>
</section>

<section class="page" id="loans">
<div class="welcome"><h1>Loans</h1><p>Manage loan applications and approvals.</p></div>
<div class="section"><h2>Loan Management</h2><p>No loan records available yet.</p></div>
</section>

<section class="page" id="guarantors">
<div class="welcome"><h1>Guarantors</h1><p>Manage loan guarantor information.</p></div>
<div class="section"><h2>Guarantor Management</h2><p>No guarantor records available yet.</p></div>
</section>

<section class="page" id="payments">
<div class="welcome"><h1>Payments</h1><p>Manage customer loan payments and receipts.</p></div>
<div class="section"><h2>Payment Management</h2><p>No payment records available yet.</p></div>
</section>

<section class="page" id="documents">
<div class="welcome"><h1>Loan Documents</h1><p>Manage customer and guarantor documents.</p></div>
<div class="section"><h2>Document Management</h2><p>No documents available yet.</p></div>
</section>

<section class="page" id="reports">
<div class="welcome"><h1>Reports</h1><p>View company loan and payment reports.</p></div>
<div class="section"><h2>Reports</h2><p>Reports will be available after connecting the database.</p></div>
</section>

<section class="page" id="staff">
<div class="welcome"><h1>Staff Management</h1><p>Manage authorized company staff.</p></div>
<div class="section"><h2>Staff Accounts</h2><p>No staff records available yet.</p></div>
</section>

<section class="page" id="settings">
<div class="welcome"><h1>Settings</h1><p>Company system settings.</p></div>
<div class="section"><h2>Company Information</h2><p>SKY MAX SOLAR</p></div>
</section>
</main>
</div>

<script>
function showPage(id,button){
 document.querySelectorAll('.page').forEach(p=>p.classList.remove('active'));
 document.getElementById(id).classList.add('active');
 document.querySelectorAll('.sidebar button').forEach(b=>b.classList.remove('active'));
 button.classList.add('active');
 document.getElementById('sidebar').classList.remove('open');
}
function toggleMenu(){
 document.getElementById('sidebar').classList.toggle('open');
}
</script>

</body>
</html>
