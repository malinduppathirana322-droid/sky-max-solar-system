
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>SKY MAX SOLAR | Management System</title>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: Arial, sans-serif;
  background: linear-gradient(135deg, #0b1f45, #164e87);
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 20px;
}

.login-box {
  background: white;
  width: 100%;
  max-width: 420px;
  padding: 35px 28px;
  border-radius: 18px;
  box-shadow: 0 15px 40px rgba(0,0,0,0.25);
  text-align: center;
}

.logo {
  background: #facc15;
  color: #102a56;
  width: 75px;
  height: 75px;
  border-radius: 18px;
  display: flex;
  justify-content: center;
  align-items: center;
  margin: auto auto 18px;
  font-size: 30px;
  font-weight: bold;
}

h1 {
  color: #102a56;
  font-size: 25px;
  margin-bottom: 8px;
}

.subtitle {
  color: #64748b;
  font-size: 14px;
  margin-bottom: 30px;
}

label {
  display: block;
  text-align: left;
  color: #263b59;
  font-size: 14px;
  font-weight: bold;
  margin-bottom: 8px;
}

input {
  width: 100%;
  padding: 14px;
  border: 1px solid #cbd5e1;
  border-radius: 9px;
  margin-bottom: 20px;
  font-size: 15px;
}

input:focus {
  outline: 2px solid #facc15;
  border-color: #facc15;
}

button {
  width: 100%;
  padding: 15px;
  border: none;
  border-radius: 9px;
  background: #102a56;
  color: white;
  font-size: 16px;
  font-weight: bold;
  cursor: pointer;
}

button:hover {
  background: #1d4e89;
}

.footer {
  margin-top: 25px;
  color: #94a3b8;
  font-size: 12px;
}

</style>
</head>

<body>

<div class="login-box">

  <div class="logo">SM</div>

  <h1>SKY MAX SOLAR</h1>

  <p class="subtitle">
    Company Management System
  </p>

  <form id="loginForm">

    <label>Email Address</label>
    <input
      type="email"
      id="email"
      placeholder="Enter your email"
      required
    >

    <label>Password</label>
    <input
      type="password"
      id="password"
      placeholder="Enter your password"
      required
    >

    <button type="submit">SIGN IN</button>

  </form>

  <p class="footer">
    © 2026 SKY MAX SOLAR<br>
    All Rights Reserved
  </p>

</div>

<script>
document.getElementById("loginForm").addEventListener("submit", function(e) {
  e.preventDefault();
  alert("Login system is being configured. Please try again later.");
});
</script>

</body>
</html>
