#shrapnel.html
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>صفحة اسمي,محمد ميثاق - ShrapnelX</title>
    <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;700&family=Share+Tech+Mono&display=swap" rel="stylesheet">
    <style>
        :root {
            --dark-bg: #0d0d0d;
            --card-bg: #1a1a1a;
            --text-color: #f0f0f0;
            --impact-color: #e74c3c;
            --impact-glow: #ff0000;
            --mono-font:  Share Tech Mono , monospace;
            --main-font:  Cairo , sans-serif;
            --accent-color: #00ff00;
        }

        body {
            font-family: var(--main-font);
            background-color: var(--dark-bg);
            color: var(--text-color);
            margin: 0;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            direction: rtl;
            overflow: hidden;
            position: relative;
        }

        /* تأثير الخلفية - خطوط خضراء متحركة */
        body::before {
            content: "";
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: 
                linear-gradient(90deg, transparent 79%, rgba(0, 255, 0, 0.03) 80%, transparent 81%),
                linear-gradient(transparent 79%, rgba(0, 255, 0, 0.03) 80%, transparent 81%);
            background-size: 30px 30px;
            z-index: -1;
            animation: matrix 20s linear infinite;
        }

        @keyframes matrix {
            0% { transform: translateY(0); }
            100% { transform: translateY(30px); }
        }

        .profile-card {
            background-color: var(--card-bg);
            border-radius: 5px;
            box-shadow: 0 0 20px rgba(231, 76, 60, 0.4);
            padding: 40px;
            width: 90%;
            max-width: 480px;
            text-align: center;
            border: 1px solid var(--impact-color);
            animation: pulse 4s infinite;
            position: relative;
            overflow: hidden;
            transition: transform 0.3s ease;
        }

        .profile-card:hover {
            transform: translateY(-5px);
        }

        /* تأثير نبض خفيف على البطاقة */
        @keyframes pulse {
            0% { box-shadow: 0 0 10px rgba(231, 76, 60, 0.2); }
            50% { box-shadow: 0 0 30px rgba(231, 76, 60, 0.7); }
            100% { box-shadow: 0 0 10px rgba(231, 76, 60, 0.2); }
        }

        /* تأثير النيون المتقطع */
        .profile-card::before {
            content: "";
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            border: 1px solid var(--impact-color);
            border-radius: 5px;
            animation: neon-flicker 2s infinite alternate;
            pointer-events: none;
        }

        @keyframes neon-flicker {
            0%, 19%, 21%, 23%, 25%, 54%, 56%, 100% {
                opacity: 1;
                box-shadow: 0 0 5px var(--impact-color), 0 0 10px var(--impact-color);
            }
            20%, 24%, 55% {
                opacity: 0.5;
                box-shadow: none;
            }
        }

        .alias {
            color: var(--accent-color);
            font-size: 1.5em;
            margin-bottom: 5px;
            font-family: var(--mono-font);
            text-shadow: 0 0 5px var(--accent-color);
            animation: blink 2s infinite;
        }

        @keyframes blink {
            0%, 50% { opacity: 1; }
            51%, 100% { opacity: 0.3; }
        }

        .full-name {
            font-size: 2.5em;
            font-weight: 700;
            margin-top: 0;
            margin-bottom: 10px;
            text-shadow: 0 0 5px var(--impact-glow);
            position: relative;
        }

        .full-name::after {
            content: "";
            position: absolute;
            bottom: -5px;
            left: 0;
            width: 100%;
            height: 2px;
            background: linear-gradient(90deg, transparent, var(--impact-color), transparent);
        }
        
        h2 {
            font-size: 1.1em;
            color: #ccc;
            margin-bottom: 20px;
        }

        .bio {
            color: #aaaaaa;
            font-size: 1em;
            margin-bottom: 30px;
            line-height: 1.8;
            font-family: var(--mono-font);
            border-left: 2px solid var(--impact-color);
            padding-left: 15px;
            text-align: left;
        }

        .contact-button {
            display: block;
            background-color: var(--impact-color);
            color: var(--dark-bg);
            text-decoration: none;
            padding: 15px 25px;
            border-radius: 3px;
            font-weight: bold;
            transition: background-color 0.3s ease, box-shadow 0.3s ease;
            margin-top: 15px;
            font-family: var(--main-font);
            position: relative;
            overflow: hidden;
        }

        .contact-button::before {
            content: "";
            position: absolute;
            top: 0;
            left: -100%;
            width: 100%;
            height: 100%;
            background: linear-gradient(90deg, transparent, rgba(255,255,255,0.2), transparent);
            transition: left 0.5s;
        }

        .contact-button:hover {
            background-color: #c0392b;
            box-shadow: 0 0 15px var(--impact-glow);
        }

        .contact-button:hover::before {
            left: 100%;
        }

        /* تأثير الكتابة المتقطع */
        .typing {
            overflow: hidden;
            border-right: 2px solid var(--accent-color);
            white-space: nowrap;
            margin: 0 auto;
            animation: typing 3.5s steps(40, end), blink-caret 0.75s step-end infinite;
        }

        @keyframes typing {
            from { width: 0 }
            to { width: 100% }
        }

        @keyframes blink-caret {
            from, to { border-color: transparent }
            50% { border-color: var(--accent-color) }
        }

        /* تأثيرات إضافية */
        .glitch {
            position: relative;
        }

        .glitch::before, .glitch::after {
            content: attr(data-text);
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
        }

        .glitch::before {
            left: 2px;
            text-shadow: -2px 0 var(--accent-color);
            clip: rect(44px, 450px, 56px, 0);
            animation: glitch-anim 5s infinite linear alternate-reverse;
        }

        .glitch::after {
            left: -2px;
            text-shadow: -2px 0 var(--impact-color);
            clip: rect(44px, 450px, 56px, 0);
            animation: glitch-anim2 5s infinite linear alternate-reverse;
        }

        @keyframes glitch-anim {
            0% { clip: rect(42px, 9999px, 44px, 0); }
            5% { clip: rect(12px, 9999px, 59px, 0); }
            10% { clip: rect(48px, 9999px, 29px, 0); }
            15% { clip: rect(42px, 9999px, 73px, 0); }
            20% { clip: rect(63px, 9999px, 27px, 0); }
            25% { clip: rect(34px, 9999px, 55px, 0); }
            30% { clip: rect(86px, 9999px, 73px, 0); }
            35% { clip: rect(20px, 9999px, 20px, 0); }
            40% { clip: rect(26px, 9999px, 60px, 0); }
            45% { clip: rect(25px, 9999px, 66px, 0); }
            50% { clip: rect(57px, 9999px, 98px, 0); }
            55% { clip: rect(5px, 9999px, 46px, 0); }
            60% { clip: rect(82px, 9999px, 31px, 0); }
            65% { clip: rect(54px, 9999px, 27px, 0); }
            70% { clip: rect(28px, 9999px, 99px, 0); }
            75% { clip: rect(45px, 9999px, 69px, 0); }
            80% { clip: rect(23px, 9999px, 85px, 0); }
            85% { clip: rect(54px, 9999px, 84px, 0); }
            90% { clip: rect(45px, 9999px, 47px, 0); }
            95% { clip: rect(37px, 9999px, 20px, 0); }
            100% { clip: rect(4px, 9999px, 91px, 0); }
        }

        @keyframes glitch-anim2 {
            0% { clip: rect(65px, 9999px, 100px, 0); }
            5% { clip: rect(52px, 9999px, 74px, 0); }
            10% { clip: rect(79px, 9999px, 85px, 0); }
            15% { clip: rect(75px, 9999px, 5px, 0); }
            20% { clip: rect(67px, 9999px, 61px, 0); }
            25% { clip: rect(14px, 9999px, 79px, 0); }
            30% { clip: rect(1px, 9999px, 66px, 0); }
            35% { clip: rect(86px, 9999px, 30px, 0); }
            40% { clip: rect(23px, 9999px, 98px, 0); }
            45% { clip: rect(85px, 9999px, 72px, 0); }
            50% { clip: rect(71px, 9999px, 75px, 0); }
            55% { clip: rect(2px, 9999px, 48px, 0); }
            60% { clip: rect(30px, 9999px, 16px, 0); }
            65% { clip: rect(59px, 9999px, 50px, 0); }
            70% { clip: rect(41px, 9999px, 62px, 0); }
            75% { clip: rect(2px, 9999px, 82px, 0); }
            80% { clip: rect(47px, 9999px, 73px, 0); }
            85% { clip: rect(3px, 9999px, 27px, 0); }
            90% { clip: rect(26px, 9999px, 55px, 0); }
            95% { clip: rect(42px, 9999px, 97px, 0); }
            100% { clip: rect(38px, 9999px, 49px, 0); }
        }
    </style>
</head>
<body>
    <div class="profile-card">
        <p class="alias">[ACCESS GRANTED]</p>
        <h1 class="full-name glitch" data-text="اسمي,محمد ميثاق">اسمي,محمد ميثاق</h1>
        <h2 class="typing">يا هلأ والله فيكم💀؛ طالب في كلية الحاسب الآلي وتكنولوجيا المعلومات</h2>
        
        <p class="bio">
            تخصص علوم حاسوب CS<br>
            فارغ من كل أنواع المشاعر اصنع الأكواد والمواقع ولكن احب اختراقها وأشياء كثيرة💀
        </p>

        <a href="https://t.me/x66z0" class="contact-button">تواصل معي على التلجرام</a>
    </div>

    <script>
        // تأثيرات إضافية بالجافاسكريبت
        document.addEventListener( DOMContentLoaded , function() {
            const card = document.querySelector( .profile-card );
            
            // تأثير عند مرور الماوس على البطاقة
            card.addEventListener( mouseenter , function() {
                this.style.animation =  pulse 1s infinite, neon-flicker 1s infinite alternate ;
            });
            
            card.addEventListener( mouseleave , function() {
                this.style.animation =  pulse 4s infinite ;
            });
            
            // تأثير الكتابة المتقطع للنص
            const typingElement = document.querySelector( .typing );
            const text = typingElement.textContent;
            typingElement.textContent =   ;
            let i = 0;
            
            function typeWriter() {
                if (i < text.length) {
                    typingElement.textContent += text.charAt(i);
                    i++;
                    setTimeout(typeWriter, 100);
                }
            }
            
            // بدء تأثير الكتابة بعد تحميل الصفحة
            setTimeout(typeWriter, 1000);
        });
    </script>
</body>
</html>
