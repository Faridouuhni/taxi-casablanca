<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>طاكسي فريد - الدار البيضاء</title>
<style>
body{
  font-family: Arial, sans-serif;
  margin:0;
  background:#f4f6f9;
  text-align:center;
}
header{
  background:#111827;
  color:white;
  padding:20px;
}
h1{margin:0;}
.hero{
  padding:60px 20px;
  background:linear-gradient(to right,#2563eb,#1e3a8a);
  color:white;
}
button{
  padding:15px 25px;
  border:none;
  border-radius:30px;
  font-size:18px;
  cursor:pointer;
  margin:10px;
}
.whatsapp{background:#25D366;color:white;}
.call{background:#2563eb;color:white;}
footer{background:#111827;color:white;padding:20px;margin-top:40px;}
form{
  background:white;
  padding:20px;
  margin:20px auto;
  border-radius:15px;
  max-width:400px;
  box-shadow:0 4px 10px rgba(0,0,0,0.1);
  text-align:right;
}
input, select{
  width:100%;
  padding:10px;
  margin:10px 0;
  border-radius:8px;
  border:1px solid #ccc;
  font-size:16px;
}
.submit-btn{
  background:#2563eb;
  color:white;
  font-weight:bold;
  cursor:pointer;
  transition:0.3s;
}
.submit-btn:hover{background:#1e3a8a;}
</style>
</head>
<body>

<header>
<h1>🚕 طاكسي فريد</h1>
<p>الدار البيضاء</p>
</header>

<section class="hero">
<h2>وصلتك الآمنة فـ كازا</h2>
<p>خدمة طاكسي سريعة وموثوقة 24/24</p>

<a href="https://wa.me/212627222931" target="_blank">
<button class="whatsapp">📱 اطلب الطاكسي عبر واتساب</button>
</a>

<a href="tel:0627222931">
<button class="call">📞 اتصل دابا</button>
</a>
</section>

<!-- فورم حجز سريع -->
<section>
<form action="https://wa.me/212627222931" method="get" target="_blank">
  <h3>حجز سريع</h3>
  <label>الاسم:</label>
  <input type="text" name="text" placeholder="اسمك" required>
  
  <label>مكان الانطلاق:</label>
  <input type="text" name="start" placeholder="مثال: حي الأندلس" required>
  
  <label>الوجهة:</label>
  <input type="text" name="destination" placeholder="مثال: عين السبع" required>
  
  <label>ملاحظات إضافية:</label>
  <input type="text" name="note" placeholder="مثال: رحلة فورية">
  
  <button type="submit" class="submit-btn">احجز الآن</button>
</form>
</section>

<footer>
© 2026 طاكسي فريد - جميع الحقوق محفوظة
</footer>

</body>
</html>
