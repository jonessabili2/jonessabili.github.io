
<!DOCTYPE html>
<html lang="nl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mijn Mini Website</title>

    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 0;
            background: #eef3f8;
            text-align: center;
        }

        header {
            background: #183153;
            color: white;
            padding: 20px;
        }

        main {
            padding: 40px 20px;
        }

        .kaart {
            background: white;
            padding: 25px;
            max-width: 350px;
            margin: auto;
            border-radius: 12px;
            box-shadow: 0 4px 12px #ccc;
        }

        button {
            background: #183153;
            color: white;
            padding: 12px 20px;
            border: none;
            border-radius: 6px;
            cursor: pointer;
        }

        footer {
            background: #183153;
            color: white;
            padding: 12px;
            margin-top: 50px;
        }
    </style>
</head>

<body>

    <header>
        <h1>Mijn Website</h1>
        <p>Welkom op mijn pagina!</p>
    </header>

    <main>
        <div class="kaart">
            <h2>Hallo!</h2>
            <p>Dit is mijn eigen mini website.</p>
            <p>Leuk dat je komt kijken!</p>
            <button onclick="alert('Welkom op mijn website!')">
                Klik hier
            </button>
        </div>
    </main>

    <footer>
        <p>© 2026 Mijn Website</p>
    </footer>

</body>
</html>
