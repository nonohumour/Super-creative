<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Galerie Privée d'Art</title>
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;600&display=swap" rel="stylesheet">
    <style>
        :root {
            --primary-color: #007bff;
            --primary-dark: #0056b3;
            --background-light: #f4f7f6;
            --text-dark: #333;
            --text-light: #fff;
            --card-bg: #fff;
            --shadow: 0 4px 15px rgba(0, 0, 0, 0.1);
            --border-radius: 12px;
        }

        body {
            font-family: 'Poppins', sans-serif;
            background-color: var(--background-light);
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            margin: 0;
            padding: 2rem;
            color: var(--text-dark);
        }
        .container {
            text-align: center;
            padding: 2.5rem;
            background-color: var(--card-bg);
            border-radius: var(--border-radius);
            box-shadow: var(--shadow);
            max-width: 900px;
            width: 100%;
            transition: transform 0.3s ease-in-out;
        }
        #login-form {
            display: block;
        }
        #gallery-section {
            display: none;
        }
        h1 {
            font-weight: 600;
            color: var(--text-dark);
            margin-bottom: 1rem;
        }
        p {
            color: #666;
            margin-bottom: 2rem;
        }
        input[type="password"] {
            padding: 1rem;
            border: 2px solid #ddd;
            border-radius: var(--border-radius);
            margin-bottom: 1rem;
            width: 100%;
            max-width: 300px;
            box-sizing: border-box;
            font-size: 1rem;
            transition: border-color 0.3s;
        }
        input[type="password"]:focus {
            outline: none;
            border-color: var(--primary-color);
        }
        button {
            padding: 1rem 2rem;
            border: none;
            border-radius: var(--border-radius);
            background-color: var(--primary-color);
            color: var(--text-light);
            cursor: pointer;
            font-size: 1rem;
            font-weight: 600;
            transition: background-color 0.3s, transform 0.2s;
        }
        button:hover {
            background-color: var(--primary-dark);
            transform: translateY(-2px);
        }
        #message {
            margin-top: 1rem;
            color: red;
            font-weight: 600;
        }
        #image-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
            gap: 2rem;
            margin-top: 2rem;
        }
        .gallery-image {
            width: 100%;
            height: auto;
            border-radius: var(--border-radius);
            box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
            transition: transform 0.3s;
        }
        .gallery-image:hover {
            transform: scale(1.03);
        }
        .upload-area {
            margin-top: 2rem;
            padding: 2rem;
            border: 2px dashed #c0c0c0;
            border-radius: var(--border-radius);
            background-color: #fafafa;
            transition: background-color 0.3s;
        }
        .upload-area h3 {
            margin-top: 0;
            font-weight: 400;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 0.5rem;
        }
        .upload-area input {
            padding: 1rem;
        }
    </style>
</head>
<body>

    <div class="container" id="login-form">
        <h1>Bienvenue sur la Galerie Privée</h1>
        <p>Pour accéder aux créations de la communauté, veuillez entrer le mot de passe.</p>
        <input type="password" id="password-input" placeholder="Mot de passe">
        <button onclick="checkPassword()">Accéder</button>
        <p id="message"></p>
    </div>

    <div class="container" id="gallery-section">
        <h1>Galerie des Créations</h1>
        <div class="upload-area">
            <h3>Ajouter votre œuvre 🎨</h3>
            <input type="file" id="image-upload" accept="image/*">
            <button onclick="uploadImage()">Ajouter l'image</button>
        </div>
        <div id="image-grid">
            </div>
    </div>

    <script>
        const correctPassword = "Az12749@^";
        const loginForm = document.getElementById('login-form');
        const gallerySection = document.getElementById('gallery-section');
        const imageGrid = document.getElementById('image-grid');
        const message = document.getElementById('message');

        function checkPassword() {
            const enteredPassword = document.getElementById('password-input').value;
            if (enteredPassword === correctPassword) {
                loginForm.style.display = 'none';
                gallerySection.style.display = 'block';
                loadImages();
            } else {
                message.textContent = "Mot de passe incorrect. Réessayez.";
                message.style.color = "red";
            }
        }

        function loadImages() {
            const images = JSON.parse(localStorage.getItem('galleryImages')) || [];
            imageGrid.innerHTML = '';
            images.forEach(imageUrl => {
                const img = document.createElement('img');
                img.src = imageUrl;
                img.classList.add('gallery-image');
                imageGrid.appendChild(img);
            });
        }

        function uploadImage() {
            const fileInput = document.getElementById('image-upload');
            const file = fileInput.files[0];

            if (file) {
                const reader = new FileReader();
                reader.onload = function(e) {
                    const imageUrl = e.target.result;
                    const images = JSON.parse(localStorage.getItem('galleryImages')) || [];
                    images.push(imageUrl);
                    localStorage.setItem('galleryImages', JSON.stringify(images));
                    loadImages();
                    alert("Image ajoutée avec succès !");
                    fileInput.value = '';
                };
                reader.readAsDataURL(file);
            } else {
                alert("Veuillez sélectionner une image à ajouter.");
            }
        }
    </script>
</body>
</html>
