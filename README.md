# -EcoBox-
Це компанія, що поєднує онлайн-магазин та екологічну логістику. Ми доставляємо продукти, побутову хімію та товари повсякденного вжитку у багаторазовій упаковці, яку потім забираємо, дезінфікуємо та використовуємо повторно. Ціль — мінімізувати пластикові відходи та зробити сталий спосіб життя зручним для кожного.
<!DOCTYPE html>
<html lang="uk">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>EcoBox — Екологічна доставка</title>

    <style>
        body {
            margin: 0;
            font-family: Arial, sans-serif;
            background-color: #ffffff;
            color: #333;
            line-height: 1.6;
        }

        header {
            background: linear-gradient(90deg, #2E7D32, #1565C0);
            color: white;
            padding: 30px;
            text-align: center;
        }

        nav {
            background-color: #1565C0;
            padding: 15px;
            text-align: center;
        }

        nav a {
            color: white;
            margin: 0 20px;
            text-decoration: none;
            font-weight: bold;
            transition: 0.3s;
        }

        nav a:hover {
            text-decoration: underline;
        }

        section {
            padding: 50px 10%;
        }

        .hero {
            background-color: #E8F5E9;
            text-align: center;
        }

        .btn {
            background-color: #2E7D32;
            color: white;
            padding: 14px 25px;
            border: none;
            text-decoration: none;
            display: inline-block;
            margin-top: 20px;
            transition: 0.3s;
        }

        .btn:hover {
            background-color: #1B5E20;
        }

        .features {
            display: flex;
            gap: 20px;
            flex-wrap: wrap;
        }

        .feature-box {
            flex: 1;
            min-width: 250px;
            background: #f9f9f9;
            padding: 25px;
            border-left: 5px solid #2E7D32;
        }

        .products {
            display: flex;
            gap: 20px;
            flex-wrap: wrap;
        }

        .card {
            border: 1px solid #ddd;
            padding: 25px;
            width: 30%;
            background-color: #ffffff;
            box-shadow: 0 4px 10px rgba(0,0,0,0.1);
            transition: 0.3s;
        }

        .card:hover {
            transform: translateY(-5px);
        }

        footer {
            background-color: #1565C0;
            color: white;
            text-align: center;
            padding: 25px;
        }

        @media (max-width: 768px) {
            .products, .features {
                flex-direction: column;
            }

            .card {
                width: 100%;
            }
        }
    </style>
</head>

<body>

<header>
    <h1>EcoBox</h1>
    <p>Сервіс екологічної доставки товарів у багаторазовій тарі</p>
</header>

<nav>
    <a href="#">Головна</a>
    <a href="#">Каталог</a>
    <a href="#">Як це працює</a>
    <a href="#">Про нас</a>
    <a href="#">Контакти</a>
</nav>

<section class="hero">
    <h2>Зробіть свої покупки екологічними</h2>
    <p>
        EcoBox — це сучасна онлайн-платформа, яка дозволяє замовляти товари щоденного вжитку 
        з мінімальним впливом на довкілля. Ми використовуємо багаторазову тару, що повертається 
        та повторно застосовується після дезінфекції.
    </p>
    <p>
        Наш сервіс створений для тих, хто цінує комфорт, якість і відповідальне споживання. 
        Ви отримуєте необхідні товари швидко, зручно та без зайвих відходів.
    </p>
    <a href="#" class="btn">Перейти до каталогу</a>
</section>

<section>
    <h2>Переваги сервісу</h2>
    <div class="features">
        <div class="feature-box">
            <h3>Екологічність</h3>
            <p>
                Використання багаторазової тари дозволяє значно зменшити кількість пластикових відходів.
            </p>
        </div>

        <div class="feature-box">
            <h3>Зручність</h3>
            <p>
                Усі покупки здійснюються онлайн, а доставка відбувається прямо до вашого дому.
            </p>
        </div>

        <div class="feature-box">
            <h3>Якість</h3>
            <p>
                Ми співпрацюємо лише з перевіреними постачальниками та гарантуємо високу якість продукції.
            </p>
        </div>
    </div>
</section>

<section>
    <h2>Популярні категорії товарів</h2>
    <div class="products">

        <div class="card">
            <h3>Продукти харчування</h3>
            <p>
                Свіжі овочі, фрукти, крупи та інші продукти, доставлені у безпечній багаторазовій упаковці.
            </p>
        </div>

        <div class="card">
            <h3>Побутова хімія</h3>
            <p>
                Екологічні засоби для прибирання та догляду за домом, що не шкодять природі.
            </p>
        </div>

        <div class="card">
            <h3>Товари щоденного вжитку</h3>
            <p>
                Все необхідне для повсякденного життя з можливістю повторного використання упаковки.
            </p>
        </div>

    </div>
</section>

<section>
    <h2>Як працює сервіс</h2>
    <p>
        Ви обираєте товари на сайті та оформлюєте замовлення. Ми доставляємо їх у спеціальній тарі, 
        яку можна повернути при наступному замовленні. Після цього вона проходить очищення та знову 
        використовується для нових клієнтів.
    </p>
    <p>
        Такий підхід дозволяє значно скоротити кількість відходів і зробити процес споживання більш відповідальним.
    </p>
</section>

<section>
    <h2>Контактна інформація</h2>
    <p>Email: ecobox@gmail.com</p>
    <p>Телефон: +380123456789</p>
</section>

<footer>
    <p>© 2026 EcoBox. Всі права захищені.</p>
    <p>Розробник: Усов Дмитро Андрійович, 2026</p>
</footer>

</body>
</html>
