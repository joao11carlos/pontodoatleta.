<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <title>Ponto do Atleta</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 0;
            background: #f5f5f5;
            color: #333;
            display: flex;
            flex-direction: column;
            min-height: 100vh;
        }
        header {
            background: #0a5c36;
            color: white;
            text-align: center;
            padding: 20px;
        }
        header img {
            max-width: 150px;
            height: auto;
            display: block;
            margin: 0 auto 10px;
        }
        header h1 {
            margin: 0;
            font-size: 2rem;
        }
        .descricao {
            text-align: center;
            padding: 20px;
            font-size: 1.2rem;
            background: #fff;
        }
        .contato {
            flex-grow: 1;
            display: flex;
            justify-content: center;
            align-items: center;
            background: #fff;
        }
        .contato a {
            background: #0a5c36;
            color: white;
            font-weight: bold;
            padding: 15px 30px;
            text-decoration: none;
            border-radius: 8px;
            font-size: 1.25rem;
            transition: background 0.3s ease, transform 0.3s ease;
        }
        .contato a:hover {
            background: #097233;
            transform: scale(1.05);
        }
        footer {
            text-align: center;
            padding: 15px;
            background: #0a5c36;
            color: white;
            font-size: 0.9rem;
        }
    </style>
</head>
<body>

<header>
    <img src="leao cocozado.png" alt="Logo Ponto do Atleta" />
    <h1>Ponto do Atleta</h1>
</header>

<section class="descricao">
    <p>Camisas de ótima qualidade, para você vestir a paixão pelo seu time.</p>
</section>

<section class="contato">
    <a href="https://wa.me/555180135390?text=Ol%C3%A1,%20estava%20vendo%20a%20sua%20loja%20e%20estou%20com%20interesse%20em%20ver%20algumas%20camisas" 
       aria-label="Contato via WhatsApp do Ponto do Atleta" target="_blank" rel="noopener noreferrer">
       📞 Entrar em contato pelo WhatsApp
    </a>
</section>

<footer>
    &copy; 2025 Ponto do Atleta - Todos os direitos reservados.
</footer>

</body>
</html>
