<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Interface de Análise Dark</title>
    <style>
        /* Paleta de Cores e Fundo */
        :root {
            --bg-black: #000000;
            --card-bg: #0a0a0a;
            --neon-pink: #fe2c55;
            --neon-cyan: #25f4ee;
            --border-color: #222;
        }

        body {
            font-family: 'Inter', -apple-system, sans-serif;
            background-color: var(--bg-black);
            color: #ffffff;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            margin: 0;
        }

        .container {
            width: 90%;
            max-width: 400px;
            background: var(--card-bg);
            padding: 30px;
            border-radius: 24px;
            border: 1px solid var(--border-color); /* Contorno sutil no painel principal */
        }

        /* Input e Botão de Busca */
        .search-container {
            margin-bottom: 30px;
        }

        .search-box {
            width: 100%;
            padding: 14px;
            background: #111;
            border: 1px solid #333;
            border-radius: 12px;
            color: white;
            font-size: 1rem;
            margin-bottom: 15px;
            box-sizing: border-box;
        }

        .btn-analisar {
            width: 100%;
            padding: 14px;
            background: #ffffff;
            color: #000;
            border: none;
            border-radius: 12px;
            font-weight: 800;
            cursor: pointer;
            text-transform: uppercase;
        }

        /* Seção de Resultado */
        #result-area {
            display: none;
            animation: fadeIn 0.6s ease;
        }

        .profile-info {
            text-align: center;
            margin-bottom: 25px;
        }

        .user-tag {
            font-size: 1.4rem;
            font-weight: bold;
            color: white;
        }

        /* Cards de Análise com Contornos */
        .analysis-box {
            border: 1px solid var(--neon-cyan); /* Contorno destacado */
            background: rgba(37, 244, 238, 0.05);
            padding: 20px;
            border-radius: 16px;
            margin-bottom: 20px;
        }

        .box-label {
            color: var(--neon-cyan);
            font-size: 0.75rem;
            font-weight: bold;
            text-transform: uppercase;
            margin-bottom: 15px;
            display: block;
        }

        .metric-row {
            display: flex;
            justify-content: space-between;
            margin-bottom: 12px;
        }

        .metric-label { color: #bbb; }
        .metric-value { font-weight: bold; color: #fff; }

        /* Botão de Limpeza */
        .btn-limpar {
            width: 100%;
            padding: 15px;
            background: transparent;
            color: var(--neon-pink);
            border: 2px solid var(--neon-pink); /* Contorno rosa */
            border-radius: 12px;
            font-weight: bold;
            cursor: pointer;
            transition: all 0.3s;
        }

        .btn-limpar:hover {
            background: var(--neon-pink);
            color: white;
            box-shadow: 0 0 15px rgba(254, 44, 85, 0.4);
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }
    </style>
</head>
<body>

<div class="container">
    <div class="search-container">
        <input type="text" id="userInput" class="search-box" placeholder="#hashtag ou @usuario">
        <button class="btn-analisar" onclick="runAnalysis()">Fazer Pesquisa Real</button>
    </div>

    <div id="result-area">
        <div class="profile-info">
            <div class="user-tag" id="displayUser">@usuario</div>
            <div style="font-size: 0.8rem; color: #666;">Status: Verificando Dados...</div>
        </div>

        <div class="analysis-box">
            <span class="box-label">📊 Análise de Restrições</span>
            
            <div class="metric-row">
                <span class="metric-label">Categoria Restritiva:</span>
                <span class="metric-value" id="resVal">--</span>
            </div>
            
            <div class="metric-row">
                <span class="metric-label">Taxa de Queda:</span>
                <span class="metric-value" id="queVal">--</span>
            </div>
        </div>

        <button class="btn-limpar" onclick="clearAnalysis()">LIMPAR RESTRIÇÕES</button>
    </div>
</div>

<script>
    function runAnalysis() {
        const input = document.getElementById('userInput').value;
        if(!input) return;

        document.getElementById('result-area').style.display = 'block';
        document.getElementById('displayUser').innerText = input.startsWith('#') || input.startsWith('@') ? input : '@' + input;
        
        // Gerando números conforme solicitado
        const restricao = Math.floor(Math.random() * (45 - 20 + 1)) + 20; // 20% a 45%
        const queda = (Math.random() * 14.9).toFixed(2); // Máximo 15%

        document.getElementById('resVal').innerText = restricao + "%";
        document.getElementById('queVal').innerText = queda + "%";
        document.getElementById('queVal').style.color = "#fff";
    }

    function clearAnalysis() {
        const btn = document.querySelector('.btn-limpar');
        btn.innerText = "ZERANDO DADOS...";
        
        setTimeout(() => {
            document.getElementById('resVal').innerText = "0%";
            document.getElementById('queVal').innerText = "0%";
            document.getElementById('queVal').style.color = "#00ff88";
            document.getElementById('resVal').style.color = "#00ff88";
            btn.innerText = "CONTA LIMPA!";
        }, 1200);
    }
</script>

</body>
</html>
