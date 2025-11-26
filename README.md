# Securite-hse-
Sécurité hse 
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>HSE Sécurité</title>
    <!-- Google Fonts -->
    <link href="https://fonts.googleapis.com/css2?family=Roboto:wght@400;700&display=swap" rel="stylesheet">
    <!-- Font Awesome pour icônes -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css" integrity="sha512-..." crossorigin="anonymous" referrerpolicy="no-referrer" />
    <style>
        * {margin:0; padding:0; box-sizing:border-box; font-family:'Roboto', sans-serif;}
        body {background:#f4f6f8; color:#333;}
        header {background:#2c3e50; color:#fff; padding:25px 0; text-align:center;}
        header h1 {font-size:2.2rem;}
        nav ul {list-style:none; display:flex; justify-content:center; gap:30px; margin-top:15px;}
        nav ul li a {color:#fff; text-decoration:none; font-weight:700; transition:0.3s;}
        nav ul li a:hover {color:#1abc9c;}
        section {padding:80px 20px; max-width:1100px; margin:auto;}
        section h2 {color:#2c3e50; margin-bottom:25px; text-align:center; font-size:2rem;}
        section p {text-align:justify; line-height:1.6;}
        .cards {display:flex; flex-wrap:wrap; gap:25px; justify-content:center; margin-top:40px;}
        .card {background:#fff; padding:25px; border-radius:12px; box-shadow:0 6px 15px rgba(0,0,0,0.1); flex:1 1 300px; max-width:300px; text-align:center; transition:0.4s;}
        .card:hover {transform:translateY(-10px); box-shadow:0 10px 20px rgba(0,0,0,0.15);}
        .card i {font-size:2.5rem; color:#1abc9c; margin-bottom:15px;}
        form {max-width:500px; margin:auto; display:flex; flex-direction:column; gap:15px;}
        input, textarea {padding:12px; border-radius:6px; border:1px solid #ccc; font-size:1rem;}
        button {padding:12px; background:#1abc9c; color:white; border:none; border-radius:6px; font-weight:bold; cursor:pointer; transition:0.3s;}
        button:hover {background:#16a085;}
        footer {background:#2c3e50; color:#fff; text-align:center; padding:20px 0; margin-top:40px;}
        footer a {color:#1abc9c; text-decoration:none;}
        @media(max-width:768px) {nav ul {flex-direction:column;} .cards {flex-direction:column; align-items:center;}}
    </style>
</head>
<body>

<header>
    <h1>HSE Sécurité</h1>
    <nav>
        <ul>
            <li><a href="#accueil">Accueil</a></li>
            <li><a href="#hse">À propos</a></li>
            <li><a href="#services">Services</a></li>
            <li><a href="#contact">Contact</a></li>
        </ul>
    </nav>
</header>

<section id="accueil">
    <h2>Bienvenue sur HSE Sécurité</h2>
    <p>Nous assurons la sécurité et la prévention des risques dans vos entreprises grâce à des solutions HSE efficaces et adaptées. Notre objectif : protéger vos employés, réduire les risques et améliorer les conditions de travail.</p>
</section>

<section id="hse">
    <h2>À propos du HSE</h2>
    <p>Le HSE (Hygiène, Sécurité, Environnement) regroupe toutes les actions pour garantir la sécurité des employés et la conformité environnementale. Il inclut la prévention des accidents, la gestion des déchets, le respect des normes et la formation du personnel.</p>
</section>

<section id="services">
    <h2>Nos Services</h2>
    <div class="cards">
        <div class="card">
            <i class="fas fa-search"></i>
            <h3>Audit HSE</h3>
            <p>Évaluation complète des risques et recommandations pour un environnement de travail sûr et conforme.</p>
        </div>
        <div class="card">
            <i class="fas fa-chalkboard-teacher"></i>
            <h3>Formation</h3>
            <p>Programmes de sensibilisation et formations pratiques pour vos équipes sur la sécurité au travail.</p>
        </div>
        <div class="card">
            <i class="fas fa-hand-holding-heart"></i>
            <h3>Conseil</h3>
            <p>Accompagnement dans la mise en place de politiques de sécurité et conformité réglementaire HSE.</p>
        </div>
    </div>
</section>

<section id="contact">
    <h2>Contactez-nous</h2>
    <p>Pour toute question ou demande, envoyez-nous un message :</p>
    <form>
        <input type="text" placeholder="Votre nom" required>
        <input type="email" placeholder="Votre email" required>
        <textarea placeholder="Votre message" required></textarea>
        <button type="submit">Envoyer</button>
    </form>
</section>

<footer>
    <p>&copy; 2025 HSE Sécurité. Tous droits réservés. | <a href="#accueil">Accueil</a></p>
</footer>

</body>
</html>
