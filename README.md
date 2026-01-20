<style>
    @import url('https://fonts.googleapis.com/css2?family=Orbitron:wght@400;700&family=Rajdhani:wght@500;700&display=swap');

    body {
        background-color: #0d0d00;
        color: #ffea00;
        font-family: 'Rajdhani', sans-serif;
        display: flex;
        justify-content: center;
        align-items: center;
        min-height: 100vh;
        margin: 0;
        padding: 20px;
    }

    .terminal-box {
        width: 100%;
        max-width: 450px;
        background: rgba(15, 15, 0, 0.95);
        border: 2px solid #ffea00;
        box-shadow: 0 0 30px rgba(255, 234, 0, 0.2);
        padding: 25px;
        border-radius: 4px;
        border-left: 10px solid #ffea00;
    }

    .header h1 {
        font-family: 'Orbitron', sans-serif;
        font-size: 20px;
        text-align: center;
        text-shadow: 0 0 15px #ffea00;
        margin-bottom: 20px;
    }

    .section-title {
        font-size: 11px;
        background: #ffea00;
        color: #000;
        padding: 4px 10px;
        display: block;
        margin: 15px 0 10px 0;
        font-weight: bold;
    }

    .campo { margin-bottom: 12px; }
    label { font-size: 11px; display: block; margin-bottom: 4px; font-weight: bold; }

    input, textarea {
        width: 100%;
        background: rgba(0, 0, 0, 0.8);
        border: 1px solid #ffea00;
        color: #fff;
        padding: 10px;
        font-size: 13px;
        outline: none;
    }

    .btn-transmitir {
        width: 100%;
        padding: 15px;
        margin-top: 20px;
        background: #ffea00;
        border: none;
        color: #000;
        font-family: 'Orbitron', sans-serif;
        font-weight: bold;
        cursor: pointer;
        transition: 0.4s;
    }

    .btn-transmitir:hover {
        background: #fff;
        box-shadow: 0 0 30px #ffea00;
    }
</style>

<div class="terminal-box">
    <div class="header"><h1>WHITELIST — IMPÉRIO CITY</h1></div>

    <form id="wlForm">
        <span class="section-title">DADOS DO JOGADOR</span>
        <div class="campo"><label>Nome RP</label><input type="text" id="nome" required></div>
        <div class="campo"><label>Nick Discord</label><input type="text" id="discord" required></div>

        <span class="section-title">CONHECIMENTO RP</span>
        <div class="campo"><label>O que é RP, Anti-RP e Metagaming?</label><textarea id="rp1" required></textarea></div>
        <div class="campo"><label>O que é Powergaming e Combat Logging?</label><textarea id="rp2" required></textarea></div>

        <span class="section-title">PERSONAGEM & SITUAÇÕES</span>
        <div class="campo"><label>História do Personagem</label><textarea id="historia" required></textarea></div>
        <div class="campo"><label>Se for abordado pela polícia, o que faz?</label><textarea id="sit" required></textarea></div>

        <button type="button" class="btn-transmitir" onclick="enviarParaDiscord()">TRANSMITIR AO DISCORD</button>
    </form>
</div>

<script>
    async function enviarParaDiscord() {
        // SEU LINK JÁ CONFIGURADO AQUI:
        const webhook = "https://discord.com/api/webhooks/1463215717330456586/oJPre1Bm__uAuKFdGLR7pElMTn0XIZB2i-rbyUC9zwLORIrZgsT7t-nwpK1i501v37m6";

        const dados = {
            nome: document.getElementById('nome').value,
            discord: document.getElementById('discord').value,
            rp1: document.getElementById('rp1').value,
            rp2: document.getElementById('rp2').value,
            historia: document.getElementById('historia').value,
            sit: document.getElementById('sit').value
        };

        // Filtro anti "Não sei"
        if(dados.rp1.toLowerCase().includes("nao sei") || dados.historia.length < 10) {
            alert("ERRO: Preencha as respostas corretamente!");
            return;
        }

        const payload = {
            embeds: [{
                title: "👑 NOVA WHITELIST: IMPÉRIO CITY",
                color: 16771840,
                fields: [
                    { name: "👤 Jogador", value: dados.nome, inline: true },
                    { name: "💬 Discord", value: dados.discord, inline: true },
                    { name: "🧠 Conhecimento", value: dados.rp1 + "\n" + dados.rp2 },
                    { name: "📖 História", value: dados.historia },
                    { name: "⚖️ Abordagem", value: dados.sit }
                ]
            }]
        };

        const response = await fetch(webhook, {
            method: 'POST',
            headers: {'Content-Type': 'application/json'},
            body: JSON.stringify(payload)
        });

        if(response.ok) {
            alert("ENVIADO COM SUCESSO!");
        } else {
            alert("ERRO AO ENVIAR.");
        }
    }
</script>
