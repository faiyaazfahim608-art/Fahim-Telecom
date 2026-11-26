# Fahim-Telecom
Fahim Telecom
<!DOCTYPE html>
<html lang="bn">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>FN Telecom</title>

<style>
body {
    margin: 0;
    font-family: Arial, sans-serif;
    background: #f1f5f9;
}
header {
    background: #0757c8;
    color: white;
    padding: 22px;
    text-align: center;
}
.container {
    padding: 15px;
}
.balance {
    background: white;
    padding: 20px;
    border-radius: 12px;
    text-align: center;
    box-shadow: 0 2px 8px #ddd;
}
.balance h2 {
    color: #0757c8;
}
.title {
    font-weight: bold;
    margin-top: 25px;
}
.services {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 12px;
}
.item {
    background: white;
    padding: 22px 10px;
    text-align: center;
    border-radius: 12px;
    font-size: 17px;
    box-shadow: 0 2px 7px #ddd;
    cursor: pointer;
}
.item:active {
    background: #dbeafe;
}
footer {
    text-align: center;
    padding: 20px;
    color: #666;
}
</style>
</head>

<body>

<header>
    <h1>FN Telecom</h1>
    <p>আপনার বিশ্বস্ত টেলিকম সেবা</p>
</header>

<div class="container">

<div class="balance">
    <h3>স্বাগতম FN Telecom-এ</h3>
    <h2>আপনার সেবার জন্য প্রস্তুত</h2>
</div>

<p class="title">📱 আমাদের সার্ভিস</p>

<div class="services">

<div class="item" onclick="service('বিকাশ')">
💳<br>বিকাশ
</div>

<div class="item" onclick="service('নগদ')">
💰<br>নগদ
</div>

<div class="item" onclick="service('রকেট')">
🚀<br>রকেট
</div>

<div class="item" onclick="service('ইন্টারনেট')">
🌐<br>ইন্টারনেট
</div>

<div class="item" onclick="service('মোবাইল রিচার্জ')">
📞<br>মোবাইল রিচার্জ
</div>

<div class="item" onclick="service('কাস্টমার সাপোর্ট')">
🎧<br>কাস্টমার সাপোর্ট
</div>

</div>
</div>

<footer>
    <p>FN Telecom © 2026</p>
    <p>সকল স্বত্ব সংরক্ষিত</p>
</footer>

<script>
function service(name) {
    alert(name + ' সার্ভিসটি শীঘ্রই চালু হবে।');
}
</script>

</body>
</html>
