<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Ajude as Crianças da África</title>
    <style>
        * { box-sizing: border-box; margin: 0; padding: 0; }

        body {
            font-family: 'Arial', sans-serif;
            background: #f0f8ff;
            color: #333;
            overflow-x: hidden;
        }

        header {
            background: linear-gradient(90deg, #ff9a9e, #fad0c4);
            text-align: center;
            padding: 50px 20px;
            color: white;
            animation: slideDown 1s ease-out;
        }

        header h1 {
            font-size: 3em;
            margin-bottom: 10px;
            opacity: 0;
            animation: fadeIn 1s ease-out forwards 0.5s;
        }

        header h2 {
            font-size: 1.6em;
            font-weight: normal;
            opacity: 0;
            animation: fadeIn 1s ease-out forwards 1s;
        }

        .content {
            display: flex;
            flex-direction: column;
            align-items: center;
            padding: 40px 20px;
        }

        .hero-container {
            width: 100%;
            max-width: 800px;
            overflow: hidden;
            border-radius: 15px;
            margin-bottom: 30px;
            box-shadow: 0 8px 20px rgba(0,0,0,0.15);
        }

        .hero-img {
            width: 100%;
            transition: transform 0.2s ease-out;
            display: block;
        }

        .donation-card {
            background: #fff;
            border-radius: 15px;
            padding: 30px;
            text-align: center;
            max-width: 350px;
            width: 100%;
            box-shadow: 0 10px 25px rgba(0,0,0,0.1);
            transition: transform 0.3s ease, box-shadow 0.3s ease;
            opacity: 0;
            transform: translateY(30px);
            animation: fadeSlideUp 1s ease-out forwards 2s;
        }

        .donation-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 15px 35px rgba(0,0,0,0.2);
        }

        .donation-card h3 {
            margin-bottom: 20px;
            color: #ff6f61;
        }

        .donation-card img.qr-code {
            width: 200px;
            height: 200px;
            margin-bottom: 15px;
            border-radius: 10px;
        }

        .donation-card button {
            background-color: #ff6f61;
            color: white;
            border: none;
            padding: 15px 30px;
            font-size: 1em;
            border-radius: 10px;
            cursor: pointer;
            transition: background 0.3s ease, transform 0.2s ease;
            animation: pulse 2s infinite;
        }

        .donation-card button:hover {
            background-color: #ff3b2f;
            transform: scale(1.05);
        }

        footer {
            text-align: center;
            padding: 20px;
            background: #ffe0e0;
            color: #333;
            margin-top: 40px;
        }

        @media(max-width: 480px) {
            header h1 { font-size: 2em; }
            header h2 { font-size: 1.2em; }
            .donation-card { padding: 20px; }
            .donation-card img.qr-code { width: 150px; height: 150px; }
            .donation-card button { padding: 12px 25px; }
        }

        /* Animações */
        @keyframes slideDown {
            from { transform: translateY(-50px); opacity: 0; }
            to { transform: translateY(0); opacity: 1; }
        }

        @keyframes fadeIn {
            from { opacity: 0; }
            to { opacity: 1; }
        }

        @keyframes fadeSlideUp {
            from { opacity: 0; transform: translateY(30px); }
            to { opacity: 1; transform: translateY(0); }
        }

        @keyframes pulse {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.05); }
        }
    </style>
</head>
<body>
    <header>
        <h1>Do Governo Africano</h1>
        <h2>Ajude as Crianças da África</h2>
    </header>

    <div class="content">
        <div class="hero-container">
            <img class="hero-img" src="https://images.unsplash.com/photo-1560807707-8cc77767d783?crop=entropy&cs=tinysrgb&fit=max&fm=jpg&ixid=MnwxMTc3M3wwfDF8c2VhcmNofDF8fGNoaWxkcmVuJTIwYWZyaWNhfGVufDB8fHx8MTY5ODUxNzQ0OQ&ixlib=rb-4.0.3&q=80&w=1080" alt="Crianças pequenas da África se alimentando">
        </div>

        <div class="donation-card">
            <h3>Faça uma doação via PIX</h3>
            <img class="qr-code" src="https://api.qrserver.com/v1/create-qr-code/?data=PIX10286450151&size=200x200" alt="QR Code PIX">
            <p>Chave PIX: 102.864.501-51</p>
            <button>Copiar chave PIX</button>
        </div>
    </div>

    <footer>
        &copy; 2025 Ajude as Crianças da África
    </footer>

    <script>
        const button = document.querySelector('button');
        button.addEventListener('click', () => {
            const pixKey = '102.864.501-51';
            navigator.clipboard.writeText(pixKey).then(() => {
                alert('Chave PIX copiada para a área de transferência!');
            });
        });

        // Parallax simples
        const heroImg = document.querySelector('.hero-img');
        window.addEventListener('scroll', () => {
            const offset = window.pageYOffset;
            heroImg.style.transform = `translateY(${offset * 0.2}px)`;
        });
    </script>
</body>
</html>
