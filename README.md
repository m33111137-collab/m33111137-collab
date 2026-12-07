
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Developer Profile</title>

    <style>
        :root {
            --bg: #0b1116;
            --panel: #13212a;
            --text: #edf6f8;
            --muted: #a5b7c0;
            --mint: #43e0c2;
        }

        * {
            box-sizing: border-box;
        }

        html {
            scroll-behavior: smooth;
        }

        body {
            margin: 0;
            background: radial-gradient(
                circle at 15% 0%,
                #163a3a 0,
                transparent 32rem
            ), var(--bg);
            color: var(--text);
            font: 16px/1.65 system-ui, sans-serif;
        }

        .wrap {
            width: min(1000px, calc(100% - 32px));
            margin: auto;
        }

        header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 24px 0;
            border-bottom: 1px solid #ffffff20;
        }

        .brand {
            font-weight: 900;
            letter-spacing: .08em;
        }

        .brand span,
        h1 span {
            color: var(--mint);
        }

        a {
            color: inherit;
            text-decoration: none;
        }

        nav {
            display: flex;
            gap: 18px;
            color: var(--muted);
        }

        nav a:hover {
            color: var(--mint);
        }

        .hero {
            display: grid;
            grid-template-columns: 1.3fr .7fr;
            gap: 40px;
            align-items: center;
            padding: 80px 0;
        }

        .eyebrow {
            color: var(--mint);
            font-size: .8rem;
            letter-spacing: .14em;
            text-transform: uppercase;
            font-weight: 800;
        }

        h1 {
            font-size: clamp(2.5rem, 6vw, 4.6rem);
            line-height: 1.05;
            letter-spacing: -.04em;
            margin: 16px 0;
        }

        .lead,
        .muted {
            color: var(--muted);
        }

        .btn {
            display: inline-block;
            margin: 18px 10px 0 0;
            padding: 10px 16px;
            border: 1px solid #ffffff2b;
            border-radius: 12px;
            font-weight: 700;
            transition: .2s;
        }

        .btn.primary {
            background: var(--mint);
            color: #08211d;
            border-color: var(--mint);
        }

        .btn:hover {
            transform: translateY(-3px);
        }

        .profile,
        .card {
            background: linear-gradient(
                145deg,
                #172a34,
                #101a20
            );
            border: 1px solid #ffffff20;
            border-radius: 20px;
            padding: 24px;
        }

        .profile {
            text-align: center;
            animation: float 5s ease-in-out infinite;
        }

        .symbol {
            display: grid;
            place-items: center;
            width: 120px;
            height: 120px;
            border-radius: 50%;
            margin: 0 auto 18px;
            border: 1px solid var(--mint);
            color: var(--mint);
            font-size: 2.5rem;
            background: #1b3a3e;
        }

        section {
            padding: 28px 0 40px;
        }

        .grid {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 16px;
        }

        .card {
            transition: transform .2s, border-color .2s;
        }

        .card:hover {
            transform: translateY(-5px);
            border-color: #43e0c280;
        }

        h2 {
            font-size: 2rem;
            margin: 0 0 8px;
        }

        h3 {
            margin: 0 0 8px;
        }

        .card p {
            margin: 0;
            color: var(--muted);
        }

        .chips {
            display: flex;
            flex-wrap: wrap;
            gap: 10px;
        }

        .chip {
            border: 1px solid #ffffff24;
            background: #172a34;
            padding: 7px 13px;
            border-radius: 99px;
            transition: .2s;
        }

        .chip:hover {
            color: var(--mint);
            border-color: var(--mint);
            transform: translateY(-2px);
        }

        .project {
            display: flex;
            justify-content: space-between;
            gap: 20px;
        }

        .tag {
            color: var(--mint);
            white-space: nowrap;
            font-size: .85rem;
        }

        .note {
            border-left: 3px solid var(--mint);
            padding: 16px 20px;
            background: #43e0c20c;
            border-radius: 0 12px 12px 0;
            color: var(--muted);
        }

        .reveal {
            opacity: 0;
            transform: translateY(16px);
            transition: opacity .7s, transform .7s;
        }

        .reveal.visible {
            opacity: 1;
            transform: none;
        }

        footer {
            border-top: 1px solid #ffffff20;
            padding: 24px 0;
            color: var(--muted);
            font-size: .9rem;
        }

        @keyframes float {
            50% {
                transform: translateY(-8px);
            }
        }

        @media (max-width: 720px) {
            .hero {
                grid-template-columns: 1fr;
                padding: 50px 0;
            }

            .grid {
                grid-template-columns: 1fr;
            }

            nav {
                gap: 10px;
                font-size: .85rem;
            }
        }

        @media (max-width: 450px) {
            header {
                align-items: flex-start;
                flex-direction: column;
                gap: 12px;
            }

            nav {
                flex-wrap: wrap;
            }
        }

        @media (prefers-reduced-motion: reduce) {
            * {
                animation: none !important;
                transition: none !important;
                scroll-behavior: auto !important;
            }

            .reveal {
                opacity: 1;
                transform: none;
            }
        }
    </style>
</head>

<body>
<div class="wrap">

    <header>
        <a class="brand" href="#">
            DEV<span>.</span>PROFILE
        </a>

        <nav>
            <a href="#about">About</a>
            <a href="#skills">Skills</a>
            <a href="#projects">Projects</a>
            <a href="#goals">Goals</a>
        </nav>
    </header>

    <main>
        <div class="hero">
            <div>
                <div class="eyebrow">
                    Computer Science Student · Beginner Developer
                </div>

                <h1>
                    Learning today.<br>
                    <span>Building tomorrow.</span>
                </h1>

                <p class="lead">
                    I'm a beginner programmer passionate about software
                    development and artificial intelligence. I enjoy
                    understanding how things work, practicing consistently,
                    and turning what I learn into useful projects.
                </p>

                <a class="btn primary" href="#projects">
                    Explore my work ↓
                </a>

                <a class="btn" href="#skills">
                    View skills
                </a>
            </div>

            <aside class="profile">
                <div class="symbol">&lt;/&gt;</div>

                <h2>Programmer in Progress</h2>

                <p class="muted">
                    Curious mind · Consistent learner
                </p>

                <p class="muted">
                    ● Currently learning databases and SQL
                </p>
            </aside>
        </div>

        <section id="about" class="reveal">
            <h2>About me</h2>
            <p class="muted">
                A little about what I’m learning and where I’m headed.
            </p>

            <div class="grid">
                <article class="card">
                    <h3>🎓 Student</h3>
                    <p>
                        Computer Science student building a strong
                        foundation in programming and problem-solving.
                    </p>
                </article>

                <article class="card">
                    <h3>🌱 Learning</h3>
                    <p>
                        Currently exploring database systems and SQL,
                        with an interest in backend development.
                    </p>
                </article>

                <article class="card">
                    <h3>🤖 Interested in AI</h3>
                    <p>
                        Working toward understanding artificial
                        intelligence and machine learning through practical study.
                    </p>
                </article>
            </div>
        </section>

        <section id="skills" class="reveal">
            <h2>Skills & technologies</h2>
            <p class="muted">
                Technologies I have studied and am continuing to practice.
            </p>

            <div class="card">
                <h3>Programming languages</h3>

                <div class="chips" style="margin:12px 0 22px">
                    <span class="chip">C</span>
                    <span class="chip">C++</span>
                    <span class="chip">Python</span>
                    <span class="chip">Java</span>
                </div>

                <h3>Web development</h3>

                <div class="chips" style="margin-top:12px">
                    <span class="chip">HTML</span>
                    <span class="chip">CSS</span>
                    <span class="chip">JavaScript</span>
                </div>
            </div>
        </section>

        <section id="projects" class="reveal">
            <h2>Projects</h2>
            <p class="muted">
                This portfolio will grow as I complete more projects.
            </p>

            <article class="card project">
                <div>
                    <h3>More projects coming soon</h3>
                    <p>
                        I’ll add my completed work here, including what
                        each project does and the technologies used.
                    </p>
                </div>

                <span class="tag">In progress</span>
            </article>
        </section>

        <section id="goals" class="reveal">
            <h2>What I’m working toward</h2>
            <p class="muted">Small steps, real progress.</p>

            <div class="note">
                Strengthen my programming fundamentals, learn database
                design and backend development, build useful software,
                and gradually explore artificial intelligence and
                machine learning.
            </div>
        </section>
    </main>

    <footer>
        <p>
            I use GitHub to organize my code, track my progress,
            and share what I build.
        </p>

        <p>
            © <span id="year"></span> · Built with HTML, CSS & a little JavaScript.
        </p>
    </footer>

</div>

<script>
    // تحديث السنة تلقائيًا
    document.getElementById("year").textContent =
        new Date().getFullYear();

    // إظهار الأقسام تدريجيًا عند التمرير
    const items = document.querySelectorAll(".reveal");

    if ("IntersectionObserver" in window) {
        const observer = new IntersectionObserver(
            (entries, obs) => {
                entries.forEach(entry => {
                    if (entry.isIntersecting) {
                        entry.target.classList.add("visible");
                        obs.unobserve(entry.target);
                    }
                });
            },
            { threshold: 0.12 }
        );

        items.forEach(item => observer.observe(item));
    } else {
        items.forEach(item => item.classList.add("visible"));
    }
</script>

</body>
</html>

>ا
