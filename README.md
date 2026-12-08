
<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>CR7 | The Legend</title>

<style>
@import url('https://fonts.googleapis.com/css2?family=Vazirmatn:wght@300;400;600;800;900&display=swap');

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

html {
    scroll-behavior: smooth;
}

body {
    background: #080808;
    color: white;
    font-family: 'Vazirmatn', sans-serif;
}

header {
    height: 80px;
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 0 8%;
    background: #101010;
    border-bottom: 1px solid #292929;
}

.logo {
    font-size: 30px;
    font-weight: 900;
    color: #d6ad55;
    letter-spacing: 3px;
}

nav a {
    color: #ccc;
    text-decoration: none;
    margin-right: 25px;
    transition: .3s;
}

nav a:hover {
    color: #d6ad55;
}

.hero {
    min-height: 600px;
    display: flex;
    align-items: center;
    padding: 70px 10%;
    background:
    linear-gradient(90deg, #080808 20%, rgba(8,8,8,.7)),
    url('ronaldo.jpg') center/cover;
}

.hero-content {
    max-width: 600px;
}

.hero h1 {
    font-size: clamp(45px, 7vw, 85px);
    font-weight: 900;
    color: #d6ad55;
    line-height: 1.2;
}

.hero h2 {
    font-size: 27px;
    margin: 15px 0;
}

.hero p {
    color: #aaa;
    line-height: 2.2;
    font-size: 16px;
}

.btn {
    display: inline-block;
    margin-top: 25px;
    padding: 13px 30px;
    background: #d6ad55;
    color: #080808;
    text-decoration: none;
    border-radius: 5px;
    font-weight: 800;
    transition: .3s;
}

.btn:hover {
    background: white;
    transform: translateY(-4px);
}

section {
    padding: 85px 10%;
}

.section-title {
    text-align: center;
    font-size: 35px;
    color: #d6ad55;
    margin-bottom: 45px;
}

.about {
    text-align: center;
}

.about p {
    color: #bbb;
    line-height: 2.5;
    max-width: 850px;
    margin: auto;
    font-size: 17px;
}

.cards {
    display: grid;
    grid-template-columns: repeat(auto-fit,minmax(200px,1fr));
    gap: 20px;
}

.card {
    background: #141414;
    border: 1px solid #292929;
    padding: 30px 20px;
    border-radius: 12px;
    text-align: center;
    transition: .3s;
}

.card:hover {
    transform: translateY(-8px);
    border-color: #d6ad55;
}

.card h3 {
    color: #d6ad55;
    font-size: 23px;
    margin-bottom: 12px;
}

.card p {
    color: #aaa;
    line-height: 2;
}

.video-section {
    background: #101010;
    text-align: center;
}

.video-box {
    max-width: 900px;
    margin: auto;
    border: 2px solid #d6ad55;
    border-radius: 12px;
    overflow: hidden;
    background: black;
}

video {
    width: 100%;
    display: block;
}

.video-section p {
    color: #aaa;
    margin-top: 20px;
}

.quote {
    text-align: center;
    background: #080808;
}

.quote p {
    color: #d6ad55;
    font-size: 25px;
    font-weight: 800;
    line-height: 2;
}

footer {
    text-align: center;
    padding: 30px;
    background: #111;
    color: #777;
    border-top: 1px solid #292929;
}

@media(max-width:650px) {
    header {
        padding: 0 5%;
    }

    nav a {
        margin-right: 8px;
        font-size: 12px;
    }

    .hero {
        padding: 60px 7%;
    }

    section {
        padding: 65px 7%;
    }
}
</style>
</head>

<body>

<header>
    <div class="logo">CR7</div>

    <nav>
        <a href="#home">خانه</a>
        <a href="#about">زندگی‌نامه</a>
        <a href="#career">مسیر حرفه‌ای</a>
        <a href="#video">فیلم</a>
    </nav>
</header>

<div class="hero" id="home">
    <div class="hero-content">
        <h1>CRISTIANO<br>RONALDO</h1>
        <h2>فراتر از یک فوتبالیست</h2>
        <p>
            داستان پسری از مادیرا که با تلاش، اراده و
            رویاهای بزرگ توانست به یکی از بزرگ‌ترین
            اسطوره‌های تاریخ فوتبال تبدیل شود.
        </p>
        <a href="#video" class="btn">تماشای لحظات طلایی</a>
    </div>
</div>

<section class="about" id="about">
    <h2 class="section-title">داستان یک اسطوره</h2>

    <p>
        کریستیانو رونالدو در ۵ فوریه ۱۹۸۵ در جزیره مادیرا
        پرتغال متولد شد. او از کودکی عاشق فوتبال بود و
        با وجود سختی‌های زندگی، هرگز از رؤیای خود دست نکشید.

        <br><br>

        استعداد، تمرین مداوم و انضباط شخصی باعث شد
        مسیر زندگی او تغییر کند. رونالدو از اسپورتینگ
        لیسبون به منچستریونایتد رفت و سپس در رئال مادرید
        به یکی از درخشان‌ترین دوران حرفه‌ای خود رسید.

        <br><br>

        او با پیراهن تیم‌های بزرگی مانند منچستریونایتد،
        رئال مادرید، یوونتوس و النصر بازی کرده و
        همچنان یکی از چهره‌های شناخته‌شده فوتبال جهان است.
    </p>
</section>

<section id="career">
    <h2 class="section-title">ایستگاه‌های افتخار</h2>

    <div class="cards">

        <div class="card">
            <h3>2003</h3>
            <p>شروع دوران درخشان در منچستریونایتد</p>
        </div>

        <div class="card">
            <h3>2009</h3>
            <p>شروع فصل جدید در رئال مادرید</p>
        </div>

        <div class="card">
            <h3>2018</h3>
            <p>آغاز ماجراجویی در یوونتوس</p>
        </div>

        <div class="card">
            <h3>2023</h3>
            <p>ادامه مسیر فوتبالی در النصر عربستان</p>
        </div>

    </div>
</section>

<section class="video-section" id="video">
    <h2 class="section-title">لحظات فراموش‌نشدنی CR7</h2>

    <div class="video-box">
        <video controls poster="ronaldo.mp4">
            <source src="ronaldo.mp4" type="video/mp4">
            مرورگر شما از پخش ویدیو پشتیبانی نمی‌کند.
        </video>
    </div>

    <p>اینجا جایی است که می‌توانی فیلم اختصاصی رونالدو را تماشا کنی.</p>
</section>

<section class="quote">
    <p>
        استعداد به تنهایی کافی نیست؛
        تلاش است که رؤیاها را به واقعیت تبدیل می‌کند.
    </p>
</section>

<footer>
    CR7 | THE LEGEND
    <br>
    ساخته شده برای طرفداران کریستیانو رونالدو
</footer>

</body>
</html>


