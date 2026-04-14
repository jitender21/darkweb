# darkweb
dark mode full web site 
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Modern Dark Portfolio</title>
    <style>
        :root {
            --bg: #0f172a;
            --card-bg: #1e293b;
            --accent: #38bdf8;
            --text: #f8fafc;
            --muted: #94a3b8;
        }
        body {
            font-family: system-ui, -apple-system, sans-serif;
            background-color: var(--bg);
            color: var(--text);
            margin: 0;
            line-height: 1.6;
            scroll-behavior: smooth;
        }
        nav {
            display: flex;
            justify-content: space-between;
            padding: 1.5rem 5%;
            background: rgba(15, 23, 42, 0.95);
            position: sticky;
            top: 0;
            z-index: 100;
        }
        .nav-links a {
            color: var(--text);
            text-decoration: none;
            margin-left: 20px;
            font-weight: 500;
        }
        .nav-links a:hover { color: var(--accent); }
        .hero {
            height: 80vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            padding: 0 10%;
        }
        h1 { font-size: 3.5rem; margin-bottom: 1rem; }
        .accent { color: var(--accent); }
        .btn {
            background: var(--accent);
            color: #0f172a;
            padding: 12px 24px;
            border-radius: 8px;
            text-decoration: none;
            font-weight: bold;
            display: inline-block;
            margin-top: 20px;
        }
        section { padding: 100px 10%; }
        .grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 24px;
            margin-top: 40px;
        }
        .card {
            background: var(--card-bg);
            padding: 30px;
            border-radius: 12px;
            border: 1px solid #334155;
        }
        form {
            max-width: 600px;
            margin: auto;
            display: flex;
            flex-direction: column;
            gap: 20px;
        }
        input, textarea {
            background: var(--card-bg);
            border: 1px solid #334155;
            padding: 14px;
            color: white;
            border-radius: 8px;
        }
        footer { text-align: center; padding: 50px; color: var(--muted); border-top: 1px solid #334155; }
    </style>
</head>
<body>
    <nav>
        <div class="logo"><strong>MY BRAND</strong></div>
        <div class="nav-links">
            <a href="#home">Home</a>
            <a href="#about">About</a>
            <a href="#services">Services</a>
            <a href="#contact">Contact</a>
        </div>
    </nav>

    <section id="home" class="hero">
        <h1>Modern <span class="accent">Design</span> for the Web</h1>
        <p style="color: var(--muted); max-width: 600px; font-size: 1.2rem;">Building high-performance digital experiences that look great in any light.</p>
        <a href="#contact" class="btn">Get In Touch</a>
    </section>

    <section id="about">
        <h2>About Me</h2>
        <p style="max-width: 800px;">I specialize in creating clean, effective web solutions for businesses and individuals looking to stand out online.</p>
    </section>

    <section id="services">
        <h2>What I Do</h2>
        <div class="grid">
            <div class="card">
                <h3 class="accent">Web Design</h3>
                <p>Custom UI/UX designs focused on user engagement.</p>
            </div>
            <div class="card">
                <h3 class="accent">Development</h3>
                <p>Responsive, fast-loading code using modern standards.</p>
            </div>
            <div class="card">
                <h3 class="accent">Strategy</h3>
                <p>Digital planning to help your brand grow effectively.</p>
            </div>
        </div>
    </section>

    <section id="contact">
        <h2 style="text-align: center;">Contact</h2>
        <form>
            <input type="text" placeholder="Your Name" required>
            <input type="email" placeholder="Your Email" required>
            <textarea rows="6" placeholder="Your Message" required></textarea>
            <button type="submit" class="btn" style="border: none; cursor: pointer; width: 100%;">Send Message</button>
        </form>
    </section>

    <footer>
        <p>&copy; 2024 My Brand. Built with modern dark mode standards.</p>
    </footer>
</body>
</html>
