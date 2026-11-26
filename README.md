<!DOCTYPE html><html lang="bn">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>FN Telecom</title><style>
*{box-sizing:border-box}
body{
margin:0;
font-family:Arial,sans-serif;
background:#f0f4fa;
}
header{
background:#0757c8;
color:white;
text-align:center;
padding:25px 10px;
}
header h1{margin:0;font-size:28px}
header p{margin-bottom:0}
.container{padding:16px}
.welcome{
background:white;
padding:22px;
border-radius:15px;
text-align:center;
box-shadow:0 3px 10px #ddd;
}
.welcome h2{color:#0757c8}
.title{
font-size:19px;
font-weight:bold;
margin:25px 0 14px;
}
.services{
display:grid;
grid-template-columns:repeat(2,1fr);
gap:14px;
}
.item{
background:white;
border-radius:15px;
padding:23px 8px;
text-align:center;
box-shadow:0 3px 10px #ddd;
cursor:pointer;
}
.item:active{transform:scale(.97)}
.logo{font-size:38px;margin-bottom:10px}
.item strong{font-size:17px}
footer{
background:#0757c8;
color:white;
text-align:center;
padding:20px;
margin-top:25px;
}
</style></head><body><header>
<h1>FN Telecom</h1>
<p>আপনার বিশ্বস্ত টেলিকম সেবা</p>
</header><div class="container"><div class="welcome">
<h2>স্বাগতম FN Telecom-এ</h2>
<p>সহজেই নিন আপনার পছন্দের টেলিকম সেবা</p>
</div><div class="title">💳 মোবাইল ব্যাংকিং</div><div class="services"><div class="item" onclick="openService('বিকাশ')">
<div class="logo">💗</div>
<strong>বিকাশ</strong>
</div><div class="item" onclick="openService('নগদ')">
<div class="logo">🟠</div>
<strong>নগদ</strong>
</div><div class="item" onclick="openService('রকেট')">
<div class="logo">🚀</div>
<strong>রকেট</strong>
</div></div><div class="title">📱 অন্যান্য সার্ভিস</div><div class="services"><div class="item" onclick="openService('ইন্টারনেট প্যাকেজ')">
<div class="logo">🌐</div>
<strong>ইন্টারনেট প্যাকেজ</strong>
</div><div class="item" onclick="openService('মোবাইল রিচার্জ')">
<div class="logo">📞</div>
<strong>মোবাইল রিচার্জ</strong>
</div><div class="item" onclick="openService('কাস্টমার সাপোর্ট')">
<div class="logo">🎧</div>
<strong>কাস্টমার সাপোর্ট</strong>
</div></div>
</div><footer>
<h3>FN Telecom</h3>
<p>যোগাযোগ: 01640592773</p>
<p>© 2026 All Rights Reserved</p>
</footer><script>
function openService(name){
alert(name+" নির্বাচন করেছেন। এই সার্ভিসের বিস্তারিত কাজ পরবর্তী ধাপে যুক্ত হবে।");
}
</script></body>
</html>
<!DOCTYPE html><html lang="bn">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>FN Telecom</title><style>
*{box-sizing:border-box}
body{
margin:0;
font-family:Arial,sans-serif;
background:#f1f5f9;
}
header{
background:#0757c8;
color:white;
text-align:center;
padding:22px;
}
header h1{margin:0}
.container{padding:15px}
.welcome{
background:white;
padding:22px;
border-radius:15px;
text-align:center;
margin-bottom:20px;
}
h3{color:#0757c8}
.title{
font-size:19px;
font-weight:bold;
margin:20px 0 12px;
}
.services{
display:grid;
grid-template-columns:repeat(2,1fr);
gap:13px;
}
.item{
background:white;
border-radius:15px;
padding:22px 10px;
text-align:center;
box-shadow:0 3px 8px #ddd;
cursor:pointer;
}
.logo{
font-size:35px;
margin-bottom:8px;
}
.item strong{font-size:17px}
.item:active{background:#dbeafe}
button{
border:0;
background:#0757c8;
color:white;
padding:12px 20px;
border-radius:8px;
font-size:16px;
}
footer{
text-align:center;
padding:20px;
color:#666;
}
</style></head><body><header>
<h1>FN Telecom</h1>
<p>আপনার বিশ্বস্ত টেলিকম সেবা</p>
</header><div class="container"><div class="welcome">
<h2>স্বাগতম FN Telecom-এ</h2>
<p>আপনার সকল টেলিকম সেবা এখন এক জায়গায়</p>
</div><div class="title">💳 মোবাইল ব্যাংকিং</div><div class="services"><div class="item" onclick="service('বিকাশ')">
<div class="logo">💗</div>
<strong>বিকাশ</strong>
</div><div class="item" onclick="service('নগদ')">
<div class="logo">🟠</div>
<strong>নগদ</strong>
</div><div class="item" onclick="service('রকেট')">
<div class="logo">🚀</div>
<strong>রকেট</strong>
</div><div class="item" onclick="service('ইন্টারনেট প্যাকেজ')">
<div class="logo">🌐</div>
<strong>ইন্টারনেট প্যাকেজ</strong>
</div><div class="item" onclick="service('মোবাইল রিচার্জ')">
<div class="logo">📱</div>
<strong>মোবাইল রিচার্জ</strong>
</div><div class="item" onclick="service('কাস্টমার সাপোর্ট')">
<div class="logo">🎧</div>
<strong>কাস্টমার সাপোর্ট</strong>
</div></div>
</div><footer>
<p><b>FN Telecom</b></p>
<p>যোগাযোগ: 01640592773</p>
<p>© 2026 All Rights Reserved</p>
</footer><script>
function service(name){
alert(name+" সার্ভিসটি নির্বাচন করেছেন। বিস্তারিত তথ্য শীঘ্রই যুক্ত হবে।");
}
</script> <div id="authBox" style="max-width:350px;margin:30px auto;padding:20px;background:white;border-radius:12px;box-shadow:0 2px 10px #ccc;text-align:center;">
  <h2>Fahim Ahmad Telecom</h2>
  <h3>Login / Register</h3>

  <input id="email" type="email" placeholder="Email Address"
  style="width:95%;padding:12px;margin:8px 0;">

  <input id="password" type="password" placeholder="Password"
  style="width:95%;padding:12px;margin:8px 0;">

  <button id="registerBtn" style="padding:12px;width:100%;margin:5px;background:#087d45;color:white;border:0;">
    Create Account
  </button>

  <button id="loginBtn" style="padding:12px;width:100%;margin:5px;background:#0755aa;color:white;border:0;">
    Login
  </button>

  <p id="authMessage"></p>
  <button id="logoutBtn" style="display:none;">Logout</button>
</div>

<script type="module">
import { getAuth, createUserWithEmailAndPassword, signInWithEmailAndPassword, onAuthStateChanged, signOut } from "https://www.gstatic.com/firebasejs/13.4.0/firebase-auth.js";

import { getApp } from "https://www.gstatic.com/firebasejs/13.4.0/firebase-app.js";

const auth = getAuth(getApp());

const email = document.getElementById("email");
const password = document.getElementById("password");
const message = document.getElementById("authMessage");

document.getElementById("registerBtn").onclick = async () => {
  try {
    await createUserWithEmailAndPassword(auth, email.value, password.value);
    message.innerText = "Account created successfully!";
  } catch(error) {
    message.innerText = error.message;
  }
};

document.getElementById("loginBtn").onclick = async () => {
  try {
    await signInWithEmailAndPassword(auth, email.value, password.value);
    message.innerText = "Login successful!";
  } catch(error) {
    message.innerText = error.message;
  }
};

document.getElementById("logoutBtn").onclick = () => signOut(auth);

onAuthStateChanged(auth, user => {
  document.getElementById("logoutBtn").style.display = user ? "block" : "none";
  message.innerText = user ? "Logged in: " + user.email : "Please login";
});
</script></body>
</html>
