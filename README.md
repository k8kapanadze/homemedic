
<html lang="ka">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>სამედიცინო ასისტენცია - კლინიკური უსაფრთხოება</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/normalize/8.0.1/normalize.min.css">
    <style>
        /* ფონტების იმპორტი და ძირითადი სტილები */
        @import url('https://fonts.googleapis.com/css2?family=Noto+Sans+Georgian:wght@300;400;700&display=swap');

        :root {
            --primary-dark: #1a1a1a;
            --accent-blue: #004a99;
            --soft-gray: #f9f9f9;
            --border-color: #e0e0e0;
            --text-main: #333;
        }

        body {
            font-family: 'Noto Sans Georgian', sans-serif;
            line-height: 1.6;
            color: var(--text-main);
            background-color: #fff;
            scroll-behavior: smooth;
        }

        /* ზედა ზოლი - Header */
        header {
            position: fixed;
            top: 0;
            width: 100%;
            background: rgba(255, 255, 255, 0.95);
            border-bottom: 1px solid var(--border-color);
            z-index: 1000;
            padding: 15px 0;
        }

        .nav-container {
            max-width: 1100px;
            margin: 0 auto;
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 0 20px;
        }

        .brand {
            font-weight: 700;
            font-size: 1.2rem;
            letter-spacing: 1px;
            color: var(--primary-dark);
        }

        .contact-top {
            font-weight: 400;
            color: var(--accent-blue);
        }

        /* მთავარი სექცია - Hero */
        .hero {
            padding: 160px 20px 100px;
            max-width: 900px;
            margin: 0 auto;
            text-align: center;
        }

        h1 {
            font-size: 2.8rem;
            line-height: 1.2;
            color: var(--primary-dark);
            margin-bottom: 30px;
        }

        .subtitle {
            font-size: 1.1rem;
            color: #666;
            margin-bottom: 40px;
            max-width: 750px;
            margin-left: auto;
            margin-right: auto;
        }

        .cta-button {
            display: inline-block;
            padding: 15px 40px;
            border: 1px solid var(--primary-dark);
            text-decoration: none;
            color: var(--primary-dark);
            font-weight: 700;
            transition: all 0.3s ease;
        }

        .cta-button:hover {
            background: var(--primary-dark);
            color: #fff;
        }

        /* სექციების ზოგადი სტილი */
        section {
            padding: 80px 20px;
            max-width: 1100px;
            margin: 0 auto;
        }

        .section-title {
            font-size: 1.8rem;
            text-align: center;
            margin-bottom: 60px;
            text-transform: uppercase;
            letter-spacing: 2px;
        }

        /* ფუნდამენტური პრინციპები - გრიდი */
        .principles-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 40px;
        }

        .principle-card h3 {
            border-left: 3px solid var(--accent-blue);
            padding-left: 15px;
            margin-bottom: 15px;
        }

        /* მომსახურების სფერო - სია */
        .services-list {
            background: var(--soft-gray);
            padding: 60px 40px;
            border-radius: 4px;
        }

        .service-item {
            margin-bottom: 30px;
            padding-bottom: 20px;
            border-bottom: 1px solid var(--border-color);
        }

        .service-item:last-child { border: none; }

        .service-item strong {
            display: block;
            font-size: 1.2rem;
            margin-bottom: 10px;
            color: var(--accent-blue);
        }

        /* კლინიკური პროტოკოლის დინამიკა - სვეტები */
        .protocol-steps {
            display: flex;
            gap: 30px;
            flex-wrap: wrap;
        }

        .step-box {
            flex: 1;
            min-width: 280px;
            padding: 30px;
            border: 1px solid var(--border-color);
            transition: transform 0.3s ease;
        }

        .step-box:hover {
            border-color: var(--primary-dark);
            transform: translateY(-5px);
        }

        .step-num {
            font-weight: 700;
            font-size: 0.9rem;
            color: #aaa;
            margin-bottom: 10px;
            display: block;
        }

        /* ანიმაციური სექცია - უსაფრთხოების სტანდარტი */
        .safety-strip {
            background: var(--primary-dark);
            color: #fff;
            text-align: center;
            padding: 100px 20px;
            margin-top: 40px;
        }

        .safety-visual {
            font-style: italic;
            opacity: 0.8;
            margin-bottom: 20px;
            letter-spacing: 1px;
        }

        /* მომსახურების სამი ნაბიჯი - ხაზოვანი */
        .process-flow {
            display: flex;
            justify-content: space-between;
            align-items: flex-start;
            margin-top: 40px;
            text-align: center;
        }

        .process-point {
            flex: 1;
            position: relative;
            padding: 0 10px;
        }

        .process-point::after {
            content: '→';
            position: absolute;
            right: -10px;
            top: 0;
            color: var(--border-color);
        }

        .process-point:last-child::after { content: ''; }

        /* ფუტერი */
        footer {
            background: #fff;
            border-top: 1px solid var(--border-color);
            padding: 60px 20px;
            text-align: center;
        }

        .contact-info p { margin: 10px 0; }
        
        .socials { margin-top: 20px; }
        .socials a {
            margin: 0 15px;
            text-decoration: none;
            color: var(--text-main);
            font-weight: 700;
        }

        @media (max-width: 768px) {
            h1 { font-size: 2rem; }
            .process-flow { flex-direction: column; gap: 40px; }
            .process-point::after { content: '↓'; bottom: -25px; right: 50%; }
        }
    </style>
</head>
<body>

    <header>
        <div class="nav-container">
            <div class="brand">სამედიცინო ასისტენცია</div>
            <div class="contact-top">📞 5XX XX XX XX</div>
        </div>
    </header>

    <main>
        <section class="hero">
            <h1>კლინიკური უსაფრთხოება და პერსონალიზებული ზრუნვა თქვენს გარემოში.</h1>
            <p class="subtitle">ჩვენი საქმიანობა ეფუძნება სამედიცინო ეთიკას, პაციენტის ავტონომიის პრინციპსა და მკაცრ კლინიკურ პროტოკოლებს. სტაციონარული სტანდარტის ადაპტაცია ინდივიდუალურ სივრცეში — ეს ჩვენი პროფესიული პასუხისმგებლობაა.</p>
            <a href="#protocol" class="cta-button">იხილეთ კლინიკური პროტოკოლი</a>
        </section>

        <section>
            <h2 class="section-title">ფუნდამენტური პრინციპები</h2>
            <div class="principles-grid">
                <div class="principle-card">
                    <h3>კლინიკური კომპეტენცია</h3>
                    <p>ჩვენი გუნდი შედგება პრაქტიკოსი სპეციალისტებისგან, რომელთა გამოცდილებაც კრიტიკული მედიცინისა და ინტენსიური თერაპიის სფეროებში გარანტიაა.</p>
                </div>
                <div class="principle-card">
                    <h3>სტერილობის აბსოლუტური პროტოკოლი</h3>
                    <p>ასეპტიკისა და ანტისეპტიკის ნორმების მკაცრი დაცვა. ჩვენი მუშაობის პროცესი სრულად გამჭვირვალეა და ეფუძნება საერთაშორისო სტანდარტებს.</p>
                </div>
                <div class="principle-card">
                    <h3>დროითი რეგლამენტი</h3>
                    <p>ოპერატიული რეაგირება და პროცესების ზუსტი დაგეგმვა. ჩვენ პატივს ვცემთ პაციენტის დროს და უზრუნველყოფთ ასისტენციას დათქმულ ვადებში.</p>
                </div>
            </div>
        </section>

        <section>
            <h2 class="section-title">მომსახურების სფერო</h2>
            <div class="services-list">
                <div class="service-item">
                    <strong>ინექციური მანიპულაციები</strong>
                    <p>ნემსის გაკეთების სრული ციკლი (კუნთშიდა, კანქვეშა, ვენაშიდა) უსაფრთხოების წესების სრული დაცვით.</p>
                </div>
                <div class="service-item">
                    <strong>ინტრავენური ინფუზიური თერაპია</strong>
                    <p>ორგანიზმის სითხოვანი და მედიკამენტური ბალანსის აღდგენა (გადასხმა) ექიმის დანიშნულების შესაბამისად.</p>
                </div>
                <div class="service-item">
                    <strong>ჭრილობების მართვა</strong>
                    <p>რთული ჭრილობების პირველადი და მეორადი დამუშავება, ნახვევების შეცვლა და აღდგენის ხელშემწყობი მეთოდები.</p>
                </div>
                <div class="service-item">
                    <strong>ინვაზიური დახმარება</strong>
                    <p>შარდის ბუშტის კათეტერის დაყენება, შეცვლა ან მოხსნა მაქსიმალური სიფრთხილით.</p>
                </div>
            </div>
        </section>

        <section id="protocol">
            <h2 class="section-title">კლინიკური პროტოკოლის დინამიკა</h2>
            <div class="protocol-steps">
                <div class="step-box">
                    <span class="step-num">ეტაპი I</span>
                    <h3>ვალიდაცია და ანამნეზი</h3>
                    <p>ნებისმიერი ინტერვენცია იწყება სამედიცინო დანიშნულების ვერიფიკაციითა და პაციენტის სტატუსის შეფასებით.</p>
                </div>
                <div class="step-box">
                    <span class="step-num">ეტაპი II</span>
                    <h3>პერსონალიზებული მოდელირება</h3>
                    <p>მანიპულაციის ტექნიკა და მასალების შერჩევა ხდება ინდივიდუალურად, ბიოლოგიური თავისებურებების გათვალისწინებით.</p>
                </div>
                <div class="step-box">
                    <span class="step-num">ეტაპი III</span>
                    <h3>პოსტ-პროცედურული მონიტორინგი</h3>
                    <p>ვიზიტი არ სრულდება მანიპულაციით. ჩვენ უზრუნველყოფთ მდგომარეობის დინამიკურ დაკვირვებას.</p>
                </div>
            </div>
        </section>

        <div class="safety-strip">
            <div class="safety-visual">სტერილური ინსტრუმენტების გახსნის ვიზუალური იდენტიფიკაცია...</div>
            <h2 style="font-size: 1.5rem; font-weight: 300;">„ჩვენი უსაფრთხოების სტანდარტი — იხსნება მხოლოდ თქვენს თვალწინ“</h2>
        </div>

        <section>
            <h2 class="section-title">თანამშრომლობის ეტაპები</h2>
            <div class="process-flow">
                <div class="process-point">
                    <h4 style="margin-bottom: 10px;">იდენტიფიკაცია</h4>
                    <p style="font-size: 0.9rem;">ირჩევთ სასურველ პროცედურას და დროს.</p>
                </div>
                <div class="process-point">
                    <h4 style="margin-bottom: 10px;">ვერიფიკაცია</h4>
                    <p style="font-size: 0.9rem;">სპეციალისტი გიკავშირდებათ დეტალების დასაზუსტებლად.</p>
                </div>
                <div class="process-point">
                    <h4 style="margin-bottom: 10px;">ინტერვენცია</h4>
                    <p style="font-size: 0.9rem;">იღებთ პროფესიულ დახმარებას სახლიდან გაუსვლელად.</p>
                </div>
            </div>
        </section>
    </main>

    <footer>
        <div class="contact-info">
            <p><strong>ტელეფონი:</strong> 5XX XX XX XX</p>
            <p><strong>ელ-ფოსტა:</strong> info@medicalassistance.ge</p>
        </div>
        <div class="socials">
            <a href="#">Facebook</a>
            <a href="#">Instagram</a>
        </div>
        <p style="margin-top: 40px; font-size: 0.8rem; color: #999;">&copy; 2024 ყველა უფლება დაცულია. სამედიცინო ეთიკის სტანდარტი.</p>
    </footer>

</body>
</html>
