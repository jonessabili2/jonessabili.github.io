
<!DOCTYPE html>
<html lang="nl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Mijn Portfolio | ICT</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    scroll-behavior: smooth;
}

:root {
    --green: #39ff70;
    --dark: #020b05;
    --panel: #0b2412;
    --white: #ffffff;
}

body {
    font-family: Arial, sans-serif;
    background: var(--dark);
    color: var(--white);
    line-height: 1.6;
}

body.light {
    --dark: #edf5ef;
    --panel: #ffffff;
    --white: #102016;
    color: var(--white);
}

a {
    text-decoration: none;
    color: inherit;
}

button {
    font-family: inherit;
    cursor: pointer;
}

.container {
    width: 88%;
    max-width: 1250px;
    margin: auto;
}

.green {
    color: var(--green);
}

/* NAVIGATIE */

nav {
    position: sticky;
    top: 0;
    z-index: 100;
    background: #001407;
    border-bottom: 1px solid var(--green);
    padding: 16px 6%;
    display: flex;
    justify-content: space-between;
    align-items: center;
}

.logo {
    font-size: 25px;
    font-weight: bold;
    color: white;
}

.logo span {
    color: var(--green);
}

.nav-links {
    display: flex;
    gap: 22px;
}

.nav-links a {
    color: white;
    transition: .3s;
}

.nav-links a:hover {
    color: var(--green);
}

.nav-buttons {
    display: flex;
    gap: 10px;
}

.nav-button {
    background: transparent;
    border: 1px solid var(--green);
    color: var(--green);
    padding: 9px 13px;
    border-radius: 20px;
}

/* HOME */

.hero {
    min-height: 600px;
    display: flex;
    align-items: center;
    background:
        radial-gradient(circle at 75% 50%, #087c32, transparent 35%),
        linear-gradient(120deg, #001407, #020b05);
    overflow: hidden;
}

.hero-content {
    width: 88%;
    max-width: 1250px;
    margin: auto;
}

.hero h1 {
    font-size: clamp(42px, 7vw, 75px);
    line-height: 1.1;
    max-width: 750px;
}

.hero p {
    color: #ccc;
    font-size: 19px;
    margin-top: 20px;
    max-width: 600px;
}

.hero-label {
    color: var(--green);
    letter-spacing: 3px;
    margin-bottom: 20px;
}

.button {
    display: inline-block;
    background: var(--green);
    color: #001407;
    padding: 14px 26px;
    border-radius: 30px;
    font-weight: bold;
    margin-top: 25px;
    border: none;
    transition: .3s;
}

.button:hover {
    transform: translateY(-5px);
    box-shadow: 0 0 22px var(--green);
}

.button-outline {
    background: transparent;
    border: 1px solid var(--green);
    color: var(--green);
    margin-left: 10px;
}

/* ALGEMENE SECTIES */

section {
    padding: 85px 0;
}

.section-heading {
    text-align: center;
    margin-bottom: 45px;
}

.section-heading h2 {
    font-size: 36px;
    color: var(--green);
}

.section-heading p {
    color: #aaa;
    margin-top: 10px;
}

/* OVER MIJ */

.about {
    background: #06160b;
}

.about-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 40px;
    align-items: center;
}

.about-box {
    background: var(--panel);
    padding: 30px;
    border: 1px solid #176a31;
    border-radius: 18px;
}

.about-box p {
    color: #ccc;
    margin-top: 15px;
}

.profile-icon {
    font-size: 90px;
    text-align: center;
    padding: 35px;
    background: linear-gradient(135deg, #003b17, #0b2412);
    border-radius: 18px;
}

/* SKILLS */

.skills-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(230px, 1fr));
    gap: 20px;
}

.skill-card {
    background: var(--panel);
    border: 1px solid #176a31;
    border-radius: 15px;
    padding: 25px;
    transition: .3s;
}

.skill-card:hover {
    transform: translateY(-6px);
    box-shadow: 0 0 15px #087c32;
}

.skill-card h3 {
    color: var(--green);
    margin-bottom: 15px;
}

.progress {
    height: 10px;
    background: #193322;
    border-radius: 20px;
    margin-top: 15px;
    overflow: hidden;
}

.progress div {
    height: 100%;
    width: 0;
    background: var(--green);
    border-radius: 20px;
    transition: width 1.5s ease;
}

/* OPLEIDING */

.education {
    background: #06160b;
}

.education-card {
    background: var(--panel);
    border-left: 4px solid var(--green);
    border-radius: 10px;
    padding: 30px;
    max-width: 800px;
    margin: auto;
}

.education-card h3 {
    color: var(--green);
}

/* PROJECTEN */

.project-tools {
    display: flex;
    justify-content: center;
    flex-wrap: wrap;
    gap: 10px;
    margin-bottom: 30px;
}

.filter {
    background: transparent;
    border: 1px solid var(--green);
    color: var(--green);
    padding: 10px 20px;
    border-radius: 25px;
}

.filter.active,
.filter:hover {
    background: var(--green);
    color: #001407;
}

.project-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    gap: 25px;
}

.project-card {
    background: var(--panel);
    border: 1px solid #176a31;
    border-radius: 15px;
    overflow: hidden;
    transition: .3s;
}

.project-card:hover {
    transform: translateY(-8px);
    box-shadow: 0 0 20px #087c32;
}

.project-image {
    background: linear-gradient(135deg, #003b17, #0b2412);
    font-size: 55px;
    padding: 35px;
    text-align: center;
}

.project-info {
    padding: 25px;
}

.project-info h3 {
    color: var(--green);
    margin-bottom: 10px;
}

.project-info p {
    color: #ccc;
}

/* INTERESSES */

.interest-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
    gap: 20px;
}

.interest {
    background: var(--panel);
    border: 1px solid #176a31;
    padding: 30px;
    border-radius: 15px;
    text-align: center;
    transition: .3s;
}

.interest:hover {
    transform: scale(1.05);
    box-shadow: 0 0 15px var(--green);
}

.interest span {
    font-size: 40px;
}

/* TIJDLIJN */

.timeline {
    max-width: 750px;
    margin: auto;
    border-left: 3px solid var(--green);
    padding-left: 30px;
}

.timeline-item {
    background: var(--panel);
    padding: 22px;
    margin-bottom: 25px;
    border-radius: 12px;
}

.timeline-item h3 {
    color: var(--green);
}

/* DOELEN */

.goals {
    background: #06160b;
}

.goal {
    background: var(--panel);
    border-left: 4px solid var(--green);
    border-radius: 10px;
    padding: 20px;
    margin-bottom: 15px;
}

/* GALERIJ */

.gallery-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
    gap: 20px;
}

.gallery-item {
    background: linear-gradient(135deg, #003b17, #0b2412);
    border: 1px solid #176a31;
    padding: 55px 15px;
    text-align: center;
    border-radius: 15px;
    font-size: 40px;
}

.gallery-item p {
    font-size: 16px;
    margin-top: 10px;
}

/* CONTACT */

.contact {
    background: #003014;
}

.contact-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 35px;
}

.contact-form {
    background: #0b2412;
    border: 1px solid #176a31;
    padding: 30px;
    border-radius: 15px;
}

.contact-form input,
.contact-form textarea {
    width: 100%;
    background: #102d18;
    color: white;
    border: 1px solid #176a31;
    border-radius: 8px;
    padding: 15px;
    margin-bottom: 15px;
    font-size: 15px;
}

.contact-form textarea {
    min-height: 130px;
    resize: vertical;
}

.contact-form button {
    width: 100%;
}

/* FOOTER */

footer {
    background: #001407;
    border-top: 1px solid var(--green);
    text-align: center;
    padding: 30px;
    color: #aaa;
}

.back-top {
    position: fixed;
    bottom: 25px;
    right: 25px;
    background: var(--green);
    color: #001407;
    padding: 13px 17px;
    border-radius: 50%;
    font-size: 20px;
    display: none;
    z-index: 20;
}

.back-top.show {
    display: block;
}

/* MOBIEL */

@media(max-width: 850px) {
    nav {
        flex-wrap: wrap;
        gap: 15px;
    }

    .nav-links {
        order: 3;
        width: 100%;
        overflow-x: auto;
        padding: 10px 0;
    }

    .about-grid,
    .contact-grid {
        grid-template-columns: 1fr;
    }

    .hero {
        min-height: 480px;
    }

    section {
        padding: 60px 0;
    }
}
</style>
</head>

<body>

<!-- NAVIGATIE -->

<nav>
    <div class="logo">♛ Mijn <span>Portfolio</span></div>

    <div class="nav-links">
        <a href="#home">Home</a>
        <a href="#over">Over mij</a>
        <a href="#opleiding">Opleiding</a>
        <a href="#skills">Skills</a>
        <a href="#projecten">Projecten</a>
        <a href="#interesses">Interesses</a>
        <a href="#contact">Contact</a>
    </div>

    <div class="nav-buttons">
        <button class="nav-button" onclick="toggleTheme()">☀ / ☾</button>
    </div>
</nav>

<!-- HOME -->

<header class="hero" id="home">
    <div class="hero-content">
        <div class="hero-label">WELKOM OP MIJN PORTFOLIO</div>

        <h1>Welkom op mijn <span class="green">website!</span></h1>

        <p>
            Ik ben geïnteresseerd in ICT, computers,
            technologie, netwerken en gaming.
            Ontdek mijn projecten en vaardigheden.
        </p>

        <a href="#over" class="button">Ontdek meer →</a>
        <a href="#projecten" class="button button-outline">
            Mijn projecten
        </a>
    </div>
</header>

<!-- OVER MIJ -->

<section class="about" id="over">
<div class="container">
    <div class="section-heading">
        <h2>Over mij</h2>
        <p>Leer meer over mijn interesses en ontwikkeling.</p>
    </div>

    <div class="about-grid">
        <div class="about-box">
            <h2>Hallo! 👋</h2>
            <p>
                Welkom op mijn persoonlijke ICT-portfolio.
                Ik vind computers, technologie en gaming interessant.
                Op deze website laat ik mijn projecten zien
                en vertel ik meer over wat ik leer.
            </p>
            <a href="#opleiding" class="button">Mijn opleiding →</a>
        </div>

        <div class="profile-icon">💻</div>
    </div>
</div>
</section>

<!-- OPLEIDING -->

<section class="education" id="opleiding">
<div class="container">
    <div class="section-heading">
        <h2>Mijn opleiding</h2>
        <p>Mijn ontwikkeling binnen de ICT.</p>
    </div>

    <div class="education-card">
        <h3>🎓 ICT - MBO</h3>
        <p>
            Ik leer werken met computers, software,
            netwerken, servers en technologie.
            Ook werk ik aan verschillende praktische projecten.
        </p>
    </div>
</div>
</section>

<!-- SKILLS -->

<section id="skills">
<div class="container">
    <div class="section-heading">
        <h2>Mijn vaardigheden</h2>
        <p>Onderwerpen waarmee ik werk en leer.</p>
    </div>

    <div class="skills-grid">

        <div class="skill-card">
            <h3>HTML</h3>
            <p>Websites structureren.</p>
            <div class="progress"><div data-width="60%"></div></div>
        </div>

        <div class="skill-card">
            <h3>CSS</h3>
            <p>Websites ontwerpen.</p>
            <div class="progress"><div data-width="50%"></div></div>
        </div>

        <div class="skill-card">
            <h3>C#</h3>
            <p>Programmeren en coderen.</p>
            <div class="progress"><div data-width="35%"></div></div>
        </div>

        <div class="skill-card">
            <h3>Netwerken</h3>
            <p>Netwerken configureren.</p>
            <div class="progress"><div data-width="50%"></div></div>
        </div>

        <div class="skill-card">
            <h3>Windows</h3>
            <p>Computers installeren.</p>
            <div class="progress"><div data-width="65%"></div></div>
        </div>

        <div class="skill-card">
            <h3>Linux</h3>
            <p>Werken met Linux-servers.</p>
            <div class="progress"><div data-width="40%"></div></div>
        </div>

    </div>
</div>
</section>

<!-- PROJECTEN -->

<section class="about" id="projecten">
<div class="container">
    <div class="section-heading">
        <h2>Mijn projecten</h2>
        <p>Een overzicht van mijn ICT-projecten.</p>
    </div>

    <div class="project-tools">
        <button class="filter active" onclick="filterProjects('all',this)">Alles</button>
        <button class="filter" onclick="filterProjects('web',this)">Websites</button>
        <button class="filter" onclick="filterProjects('network',this)">Netwerken</button>
        <button class="filter" onclick="filterProjects('system',this)">Systemen</button>
    </div>

    <div class="project-grid">

        <div class="project-card" data-category="web">
            <div class="project-image">🌐</div>
            <div class="project-info">
                <h3>Mijn website</h3>
                <p>Een persoonlijke website met HTML en CSS.</p>
            </div>
        </div>

        <div class="project-card" data-category="network">
            <div class="project-image">🔌</div>
            <div class="project-info">
                <h3>Packet Tracer</h3>
                <p>Een netwerk ontwerpen en configureren.</p>
            </div>
        </div>

        <div class="project-card" data-category="system">
            <div class="project-image">🖥️</div>
            <div class="project-info">
                <h3>Windows 11</h3>
                <p>Windows installeren en configureren.</p>
            </div>
        </div>

        <div class="project-card" data-category="system">
            <div class="project-image">🐧</div>
            <div class="project-info">
                <h3>Debian Server</h3>
                <p>Werken met Linux en serverbeheer.</p>
            </div>
        </div>

        <div class="project-card" data-category="system">
            <div class="project-image">📁</div>
            <div class="project-info">
                <h3>File Browser</h3>
                <p>Bestanden en gebruikersrechten beheren.</p>
            </div>
        </div>

        <div class="project-card" data-category="system">
            <div class="project-image">🎫</div>
            <div class="project-info">
                <h3>TOPdesk</h3>
                <p>Werken met servicedeskbeheer en meldingen.</p>
            </div>
        </div>

    </div>
</div>
</section>

<!-- INTERESSES -->

<section id="interesses">
<div class="container">
    <div class="section-heading">
        <h2>Mijn interesses</h2>
        <p>Dit vind ik interessant.</p>
    </div>

    <div class="interest-grid">
        <div class="interest"><span>🎮</span><h3>Gaming</h3></div>
        <div class="interest"><span>💻</span><h3>Computers</h3></div>
        <div class="interest"><span>🔐</span><h3>Cybersecurity</h3></div>
        <div class="interest"><span>🌐</span><h3>Netwerken</h3></div>
        <div class="interest"><span>🐧</span><h3>Linux</h3></div>
        <div class="interest"><span>☁️</span><h3>Cloud</h3></div>
    </div>
</div>
</section>

<!-- ONTWIKKELING -->

<section class="about">
<div class="container">
    <div class="section-heading">
        <h2>Mijn ontwikkeling</h2>
        <p>Een overzicht van mijn leerproces.</p>
    </div>

    <div class="timeline">
        <div class="timeline-item">
            <h3>Stap 1 - Computerkennis</h3>
            <p>Meer leren over computers en technologie.</p>
        </div>

        <div class="timeline-item">
            <h3>Stap 2 - Webontwikkeling</h3>
            <p>HTML en CSS leren gebruiken.</p>
        </div>

        <div class="timeline-item">
            <h3>Stap 3 - Netwerken</h3>
            <p>Netwerken ontwerpen met Packet Tracer.</p>
        </div>

        <div class="timeline-item">
            <h3>Stap 4 - Systeembeheer</h3>
            <p>Werken met Windows en Linux.</p>
        </div>
    </div>
</div>
</section>

<!-- DOELEN -->

<section class="goals">
<div class="container">
    <div class="section-heading">
        <h2>Mijn toekomstdoelen</h2>
        <p>Wat ik nog wil bereiken.</p>
    </div>

    <div class="goal">
        <h3>🎯 ICT-specialist worden</h3>
        <p>Mijn kennis en vaardigheden verder ontwikkelen.</p>
    </div>

    <div class="goal">
        <h3>🔐 Cybersecurity leren</h3>
        <p>Meer begrijpen over digitale veiligheid.</p>
    </div>

    <div class="goal">
        <h3>☁️ Cloud technologie</h3>
        <p>Meer leren over servers en cloudsystemen.</p>
    </div>

    <div class="goal">
        <h3>🚀 Een goede carrière</h3>
        <p>Later werken in een ICT-functie die bij mij past.</p>
    </div>
</div>
</section>

<!-- GALERIJ -->

<section>
<div class="container">
    <div class="section-heading">
        <h2>Mijn galerij</h2>
        <p>Een plek voor afbeeldingen van mijn projecten.</p>
    </div>

    <div class="gallery-grid">
        <div class="gallery-item">💻<p>Computers</p></div>
        <div class="gallery-item">🌐<p>Netwerken</p></div>
        <div class="gallery-item">🖥️<p>Servers</p></div>
        <div class="gallery-item">🎮<p>Gaming</p></div>
    </div>
</div>
</section>

<!-- CONTACT -->

<section class="contact" id="contact">
<div class="container">
    <div class="section-heading">
        <h2>Contact</h2>
        <p>Heb je een vraag? Stuur een bericht.</p>
    </div>

    <div class="contact-grid">

        <div>
            <h2>Neem contact op</h2>
            <p>Bedankt voor het bekijken van mijn portfolio!</p>
            <p class="green">📧 E-mail: voeg hier je e-mailadres toe</p>
        </div>

        <form class="contact-form" onsubmit="sendMessage(event)">
            <input type="text" id="name" placeholder="Je naam" required>
            <input type="email" id="email" placeholder="Je e-mailadres" required>
            <textarea id="message" placeholder="Je bericht" required></textarea>
            <button type="submit" class="button">Verstuur bericht →</button>
            <p id="form-status"></p>
        </form>

    </div>
</div>
</section>

<!-- FOOTER -->

<footer>
    <p>♛ Mijn Portfolio</p>
    <p>© 2026 Mijn Portfolio | Alle rechten voorbehouden</p>
    <a href="#home" class="green">Terug naar boven ↑</a>
</footer>

<a href="#home" class="back-top" id="backTop">↑</a>

<script>

// DONKER / LICHT THEMA

function toggleTheme() {
    document.body.classList.toggle("light");
}

// PROJECTEN FILTEREN

function filterProjects(category, button) {
    const projects = document.querySelectorAll(".project-card");

    projects.forEach(project => {
        if (category === "all" ||
            project.dataset.category === category) {
            project.style.display = "block";
        } else {
            project.style.display = "none";
        }
    });

    document.querySelectorAll(".filter").forEach(item => {
        item.classList.remove("active");
    });

    button.classList.add("active");
}

// VAARDIGHEDEN ANIMEREN

const progressBars = document.querySelectorAll(".progress div");

const observer = new IntersectionObserver(entries => {
    entries.forEach(entry => {
        if (entry.isIntersecting) {
            const bar = entry.target;
            bar.style.width = bar.dataset.width;
        }
    });
}, { threshold: 0.3 });

progressBars.forEach(bar => observer.observe(bar));

// TERUG NAAR BOVEN

const backTop = document.getElementById("backTop");

window.addEventListener("scroll", () => {
    if (window.scrollY > 400) {
        backTop.classList.add("show");
    } else {
        backTop.classList.remove("show");
    }
});

// CONTACTFORMULIER

function sendMessage(event) {
    event.preventDefault();

    const name = document.getElementById("name").value;
    const email = document.getElementById("email").value;
    const message = document.getElementById("message").value;

    const subject = encodeURIComponent("Bericht van " + name);
    const body = encodeURIComponent(
        "Naam: " + name +
        "\nE-mail: " + email +
        "\n\nBericht:\n" + message
    );

    document.getElementById("form-status").textContent =
        "Je e-mailprogramma wordt geopend.";

    window.location.href =
        "mailto:VUL-HIER-JE-EMAIL-IN?subject=" +
        subject + "&body=" + body;
}

</script>

</body>
</html>

