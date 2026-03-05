<!DOCTYPE html>
<html lang="ur" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>H.A Badshah | Digital Education & AI</title>
    <style>
        :root {
            --primary-color: #2575fc;
            --secondary-color: #6a11cb;
            --dark-bg: #121212;
            --card-bg: #ffffff;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            margin: 0;
            padding: 0;
            line-height: 1.6;
            background-color: #f8f9fa;
            color: #333;
        }

        header {
            background: linear-gradient(45deg, var(--secondary-color), var(--primary-color));
            color: #fff;
            padding: 40px 0;
            text-align: center;
            box-shadow: 0 4px 10px rgba(0,0,0,0.2);
        }

        nav ul {
            list-style: none;
            display: flex;
            justify-content: center;
            padding: 20px 0;
            margin: 0;
            background: rgba(0,0,0,0.1);
        }

        nav ul li { margin: 0 15px; }

        nav ul li a {
            color: #fff;
            text-decoration: none;
            font-weight: bold;
            transition: 0.3s;
        }

        nav ul li a:hover { color: #ffeb3b; }

        section { padding: 80px 20px; text-align: center; max-width: 1200px; margin: auto; }

        h2 { font-size: 2.5rem; margin-bottom: 30px; color: var(--secondary-color); }

        .services, .gallery {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 25px;
            padding: 20px;
        }

        .card {
            background: var(--card-bg);
            padding: 30px;
            border-radius: 15px;
            box-shadow: 0 10px 20px rgba(0,0,0,0.05);
            transition: transform 0.3s ease;
            border-bottom: 4px solid var(--primary-color);
        }

        .card:hover {
            transform: translateY(-10px);
            box-shadow: 0 15px 30px rgba(0,0,0,0.1);
        }

        .gallery img, .gallery video {
            width: 100%;
            height: 200px;
            object-fit: cover;
            border-radius: 10px;
            margin-bottom: 10px;
        }

        #contact {
            background: #1a1a1a;
            color: white;
            border-radius: 20px;
            margin-bottom: 40px;
        }

        .social-links a {
            color: #ffeb3b;
            margin: 0 10px;
            text-decoration: none;
            font-size: 1.2rem;
        }

        footer {
            background: #111;
            color: #ccc;
            text-align: center;
            padding: 25px 0;
            font-size: 0.9rem;
        }

        @media(max-width:768px){
            nav ul { flex-direction: column; gap: 10px; }
        }
    </style>
</head>
<body>

<header>
    <h1>H.A Badshah</h1>
    <p>ڈیجیٹل تعلیم | آرٹس اور اسکلز | AI ویڈیوز اور تصاویر</p>
</header>

<nav>
    <ul>
        <li><a href="#home">ہوم</a></li>
        <li><a href="#about">ہمارے بارے میں</a></li>
        <li><a href="#services">سروسز</a></li>
        <li><a href="#portfolio">پورٹ فولیو</a></li>
        <li><a href="#contact">رابطہ</a></li>
    </ul>
</nav>

<section id="home">
    <h2>ایچ اے بادشاہ کی ڈیجیٹل دنیا میں خوش آمدید</h2>
    <p>جدید دور کی AI ٹیکنالوجی اور ڈیجیٹل اسکلز سیکھنے کا بہترین مرکز۔</p>
</section>

<section id="services">
    <h2>میری خدمات</h2>
    <div class="services">
        <div class="card">
            <h3>ڈیجیٹل تعلیم</h3>
            <p>اپنے کیریئر کو چار چاند لگانے کے لیے جدید ڈیجیٹل مہارتیں سیکھیں۔</p>
        </div>
        <div class="card">
            <h3>AI ویڈیوز</h3>
            <p>سوشل میڈیا کے لیے پروفیشنل AI جنریٹڈ ویڈیوز بنوائیں۔</p>
        </div>
        <div class="card">
            <h3>AI تصاویر</h3>
            <p>اپنے پروجیکٹس کے لیے حقیقت سے قریب تر AI تصاویر حاصل کریں۔</p>
        </div>
    </div>
</section>

<section id="portfolio">
    <h2>گیلری / پورٹ فولیو</h2>
    <div class="gallery">
        <div class="card">
            <img src="https://images.unsplash.com/photo-1675271591211-126ad94e495d?auto=format&fit=crop&q=80&w=400" alt="AI Art">
            <h4>AI آرٹ ورک</h4>
        </div>
        <div class="card">
            <video controls>
                <source src="https://www.w3schools.com/html/mov_bbb.mp4" type="video/mp4">
            </video>
            <h4>AI ویڈیو نمونہ</h4>
        </div>
    </div>
</section>

<section id="contact">
    <h2>مجھ سے رابطہ کریں</h2>
    <p>ای میل: habadshah@example.com</p>
    <div class="social-links">
        <a href="#">YouTube</a> | <a href="#">Instagram</a> | <a href="#">Facebook</a>
    </div>
</section>

<footer>
    <p>&copy; 2026 H.A Badshah | جملہ حقوق محفوظ ہیں</p>
</footer>

</body>
</html>
