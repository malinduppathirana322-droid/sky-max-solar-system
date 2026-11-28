
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>SKY MAX SOLAR | Management System</title>
  <style>
    * { box-sizing: border-box; }
    body {
      margin: 0;
      font-family: Arial, sans-serif;
      background: #f1f5f9;
      color: #172554;
      min-height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 20px;
    }
    .login-card {
      width: 100%;
      max-width: 420px;
      background: white;
      padding: 35px 28px;
      border-radius: 16px;
      box-shadow: 0 8px 30px rgba(0,0,0,.08);
      text-align: center;
    }
    .logo {
      width: 65px;
      height: 65px;
      margin: 0 auto 15px;
      border-radius: 16px;
      background: #facc15;
      color: #172554;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 25px;
      font-weight: bold;
    }
    h1 { font-size: 23px; margin: 8px 0; }
    .subtitle { color: #64748b; font-size: 14px; margin-bottom: 28px; }
    label {
      display: block;
      text-align: left;
      font-size: 14px;
      font-weight: bold;
      margin: 15px 0 7px;
    }
    input {
      width: 100%;
      padding: 13px;
      border: 1px solid #cbd5e1;
      border-radius: 8px;
      font-size: 15px;
    }
    button {
      width: 100%;
      margin-top: 22px;
      padding: 14px;
      border: 0;
      border-radius: 8px;
      background: #172554;
      color: white;
      font-size: 16px;
      font-weight: bold;
    }
    .footer { margin-top: 25px; color: #94a3b8; font-size: 12px; }
  </style>
</head>
<body>
  <main class="login-card">
    <div class="logo">SM</div>
    <h1>SKY MAX SOLAR</h1>
    <p class="subtitle">Company Management System</p>

    <form id="loginForm">
      <label for="email">Email Address</label>
      <input id="email" type="email" placeholder="Enter your email" required>

      <label for="password">Password</label>
      <input id="password" type="password" placeholder="Enter your password" required>

      <button type="submit">Sign In</button>
    </form>

    <p class="footer">© 2026 SKY MAX SOLAR. All rights reserved.</p>
  </main>
  <script>
    document.getElementById("loginForm").addEventListener("submit", function(event) {
      event.preventDefault();
      alert("Login connection will be configured in the next step.");
    });
  </script>
</body>
</html>
