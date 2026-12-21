<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Yrish Anne | Personal Portfolio</title>

<link href="https://fonts.googleapis.com/css2?family=DM+Serif+Display&family=Quicksand:wght@400;500;600;700&display=swap" rel="stylesheet">
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css">

<style>
:root {
    --purple: #80649e;
    --purple-dark: #49345e;
    --purple-light: #e9dff2;
    --pink: #e8b5ce;
    --pink-light: #f9eaf1;
    --white: #fff;
    --bg: #fcf9fc;
    --text: #62556b;
    --border: #eee4f1;
}

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    scroll-behavior: smooth;
}

body {
    font-family: 'Quicksand', sans-serif;
    background: var(--bg);
    color: var(--text);
    overflow-x: hidden;
}

a {
    text-decoration: none;
    color: inherit;
}

::selection {
    background: var(--pink);
    color: var(--purple-dark);
}

/* NAVIGATION */

nav {
    width: min(1100px, 92%);
    margin: 20px auto;
    padding: 17px 25px;
    background: rgba(255,255,255,.92);
    border: 1px solid var(--border);
    border-radius: 50px;
    position: sticky;
    top: 12px;
    z-index: 100;
    backdrop-filter: blur(12px);
}

.nav-content {
    display: flex;
    justify-content: center;
    align-items: center;
    flex-wrap: wrap;
    gap: 28px;
}

.nav-content a {
    color: var(--purple);
    font-size: 13px;
    font-weight: 700;
    transition: .3s;
}

.nav-content a:hover {
    color: #d58eae;
}

/* GENERAL */

.container {
    width: min(1000px, 90%);
    margin: auto;
}

.eyebrow {
    text-transform: uppercase;
    letter-spacing: 4px;
    color: #bb8eae;
    font-size: 11px;
    font-weight: 700;
}

/* HERO PROFILE PHOTO SPACE */

.hero-layout {
    width: min(950px, 100%);
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 48px;
    position: relative;
    z-index: 2;
    text-align: left;
}

.hero-photo-frame {
    width: 270px;
    height: 330px;
    flex: 0 0 270px;
    padding: 9px;
    border-radius: 46% 46% 28px 28px;
    background: linear-gradient(145deg, #e8b5ce, #e9dff2);
    box-shadow: 0 15px 35px rgba(110,80,130,.13);
    overflow: hidden;
}

.hero-photo-frame img {
    width: 100%;
    height: 100%;
    display: block;
    object-fit: cover;
    border-radius: 46% 46% 21px 21px;
}

.hero-photo-placeholder {
    width: 100%;
    height: 100%;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    gap: 12px;
    border: 2px dashed rgba(128,100,158,.45);
    border-radius: 46% 46% 21px 21px;
    color: var(--purple);
    background: rgba(255,255,255,.55);
    text-align: center;
    font-size: 12px;
    font-weight: 700;
    letter-spacing: 1px;
    padding: 18px;
}

.hero-photo-placeholder i {
    font-size: 42px;
}

.hero-content {
    max-width: 570px;
}

.hero-content p {
    margin-left: 0;
}

@media(max-width: 700px) {
    .hero-layout {
        flex-direction: column;
        gap: 28px;
        text-align: center;
    }

    .hero-photo-frame {
        width: 210px;
        height: 250px;
        flex-basis: 250px;
    }

    .hero-content p {
        margin-left: auto;
    }
}

/* HERO */

.hero {
    min-height: 540px;
    display: flex;
    align-items: center;
    justify-content: center;
    text-align: center;
    padding: 70px 20px;
    background:
        radial-gradient(circle at 15% 20%, #f8e6f0, transparent 30%),
        radial-gradient(circle at 85% 75%, #e8ddf4, transparent 35%),
        linear-gradient(135deg, #fff, #f8eff8);
    border: 1px solid white;
    border-radius: 35px;
    position: relative;
    overflow: hidden;
}

.hero::before {
    content: "✿";
    position: absolute;
    font-size: 130px;
    color: rgba(216,174,206,.18);
    top: 20px;
    left: 35px;
    transform: rotate(-20deg);
}

.hero::after {
    content: "✧";
    position: absolute;
    font-size: 150px;
    color: rgba(157,128,190,.18);
    bottom: 5px;
    right: 45px;
}

.hero-content {
    max-width: 720px;
    position: relative;
    z-index: 2;
}

.hero-label {
    display: inline-block;
    padding: 10px 20px;
    background: white;
    border: 1px solid var(--border);
    border-radius: 30px;
    color: var(--purple);
    font-size: 12px;
    font-weight: 700;
    margin-bottom: 25px;
}

.hero h1 {
    font-family: 'DM Serif Display', serif;
    color: var(--purple-dark);
    font-size: clamp(45px, 8vw, 75px);
    line-height: 1.12;
    margin-bottom: 20px;
}

.hero h1 span {
    color: #d99fbd;
    font-style: italic;
}

.hero p {
    max-width: 560px;
    margin: auto;
    font-size: 15px;
    line-height: 2;
}

.hero-button {
    display: inline-block;
    margin-top: 30px;
    padding: 14px 27px;
    background: var(--purple);
    color: white;
    border-radius: 30px;
    font-size: 13px;
    font-weight: 700;
    transition: .3s;
}

.hero-button:hover {
    background: #d59bb9;
    transform: translateY(-4px);
}

/* SECTION HEADERS */

.section {
    padding: 85px 0 20px;
}

.section-heading {
    text-align: center;
    margin-bottom: 35px;
}

.section-heading h2 {
    font-family: 'DM Serif Display', serif;
    font-size: 39px;
    color: var(--purple-dark);
    margin-top: 12px;
}

.section-heading p {
    font-size: 13px;
    margin-top: 10px;
}

/* ABOUT */

.about-box {
    background: white;
    padding: 40px;
    border-radius: 25px;
    border: 1px solid var(--border);
    display: grid;
    grid-template-columns: 1fr 1.5fr;
    gap: 35px;
    align-items: center;
    box-shadow: 0 10px 30px rgba(110,80,130,.05);
}

.about-decoration {
    min-height: 240px;
    border-radius: 20px;
    background: linear-gradient(145deg, #f8e4ef, #e9def4);
    display: flex;
    justify-content: center;
    align-items: center;
    flex-direction: column;
    color: var(--purple);
}

.about-decoration i {
    font-size: 55px;
    margin-bottom: 15px;
}

.about-decoration span {
    font-size: 12px;
    font-weight: 700;
    letter-spacing: 2px;
}

.about-text h3 {
    font-family: 'DM Serif Display', serif;
    font-size: 30px;
    color: var(--purple-dark);
    margin-bottom: 15px;
}

.about-text p {
    font-size: 14px;
    line-height: 2;
}

/* ABOUT PHOTO */

.about-photo {
    width: 100%;
    height: 280px;
    object-fit: cover;
    border-radius: 18px;
    display: block;
    border: 5px solid var(--pink-light);
}

/* INFORMATION CARDS */

.info-list {
    display: flex;
    flex-direction: column;
    gap: 18px;
}

.info-card {
    background: white;
    border: 1px solid var(--border);
    border-radius: 22px;
    padding: 25px 30px;
    transition: .3s;
}

.info-card:hover {
    transform: translateY(-4px);
    border-color: var(--pink);
    box-shadow: 0 10px 25px rgba(150,100,150,.08);
}

.card-top {
    display: flex;
    align-items: center;
    gap: 20px;
}

.card-icon {
    width: 55px;
    height: 55px;
    min-width: 55px;
    display: grid;
    place-items: center;
    background: var(--purple-light);
    color: var(--purple);
    border-radius: 17px;
    font-size: 21px;
}

.info-card:nth-child(even) .card-icon {
    background: var(--pink-light);
    color: #c27c9f;
}

.card-title {
    flex: 1;
}

.card-title h3 {
    color: var(--purple-dark);
    font-size: 17px;
    margin-bottom: 5px;
}

.card-title p {
    font-size: 12px;
    line-height: 1.6;
}

.view-btn {
    background: var(--pink-light);
    border: none;
    border-radius: 25px;
    padding: 10px 17px;
    color: var(--purple-dark);
    font-family: inherit;
    font-size: 11px;
    font-weight: 700;
    cursor: pointer;
    transition: .3s;
}

.view-btn:hover {
    background: var(--purple);
    color: white;
}

.card-details {
    display: none;
    margin-top: 23px;
    padding-top: 20px;
    border-top: 1px solid var(--border);
}

.card-details.show {
    display: block;
    animation: appear .3s ease;
}

.card-details ul {
    list-style: none;
}

.card-details li {
    padding: 11px 14px;
    margin-bottom: 9px;
    background: #fcf8fc;
    border-radius: 12px;
    font-size: 13px;
    line-height: 1.7;
}

.card-details li strong {
    color: var(--purple-dark);
}

@keyframes appear {
    from {
        opacity: 0;
        transform: translateY(8px);
    }

    to {
        opacity: 1;
        transform: translateY(0);
    }
}

/* QUOTE */

.quote-section {
    margin-top: 85px;
    padding: 55px 25px;
    border-radius: 28px;
    background: linear-gradient(120deg, #f7e8f1, #ebe3f5);
    text-align: center;
}

.quote-section .quote {
    font-family: 'DM Serif Display', serif;
    font-size: 28px;
    color: var(--purple-dark);
    max-width: 650px;
    margin: 15px auto;
    line-height: 1.5;
}

.quote-section p {
    font-size: 12px;
    color: var(--purple);
}

/* CONTACT */

.contact {
    text-align: center;
    padding: 75px 20px;
}

.contact h2 {
    font-family: 'DM Serif Display', serif;
    font-size: 40px;
    color: var(--purple-dark);
    margin: 12px 0;
}

.contact p {
    font-size: 14px;
    line-height: 1.8;
}

.social-links {
    display: flex;
    justify-content: center;
    gap: 13px;
    flex-wrap: wrap;
    margin-top: 27px;
}

.social-links a {
    padding: 13px 22px;
    border-radius: 30px;
    background: white;
    border: 1px solid var(--border);
    color: var(--purple);
    font-size: 13px;
    font-weight: 700;
    transition: .3s;
}

.social-links a:hover {
    background: var(--purple);
    color: white;
}

/* FOOTER */

footer {
    background: #eee5f3;
    padding: 25px;
    text-align: center;
    color: var(--purple-dark);
    font-size: 12px;
    font-weight: 600;
}

.footer-note {
    margin-top: 7px;
    font-size: 10px;
    opacity: .7;
}

/* MOBILE */

@media(max-width: 700px) {
    nav {
        border-radius: 20px;
    }

    .nav-content {
        gap: 15px;
    }

    .nav-content a {
        font-size: 11px;
    }

    .hero {
        min-height: 450px;
        border-radius: 25px;
    }

    .hero::before {
        font-size: 70px;
    }

    .hero::after {
        font-size: 80px;
    }

    .about-box {
        grid-template-columns: 1fr;
        padding: 22px;
    }

    .about-decoration {
        min-height: 170px;
    }

    .info-card {
        padding: 20px;
    }

    .card-top {
        flex-wrap: wrap;
    }

    .card-title {
        min-width: 65%;
    }

    .view-btn {
        margin-left: auto;
    }

    .section-heading h2 {
        font-size: 32px;
    }

    .quote-section .quote {
        font-size: 23px;
    }
}
</style>
</head>

