# Imposter-
Imposter 
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>IMPOSTER ELITE</title>
    <style>
        :root { --neon: #00f2ff; --imp: #ff0055; --bg: #030303; }
        body { margin: 0; background: var(--bg); color: white; font-family: 'Segoe UI', sans-serif; display: flex; justify-content: center; align-items: center; height: 100vh; overflow: hidden; }
        .container { width: 92%; max-width: 400px; text-align: center; }
        .panel { background: #0f0f0f; padding: 30px; border-radius: 30px; border: 1px solid #222; box-shadow: 0 20px 40px rgba(0,0,0,0.6); }
        h1 { font-size: 1.4rem; letter-spacing: 4px; color: var(--neon); margin: 0 0 25px 0; text-transform: uppercase; }
        label { display: block; text-align: left; font-size: 10px; color: var(--neon); margin: 12px 0 6px 6px; letter-spacing: 2px; text-transform: uppercase; }
        select, input { width: 100%; padding: 16px; background: #000; border: 1px solid #333; color: white; border-radius: 14px; margin-bottom: 12px; box-sizing: border-box; font-size: 1rem; outline: none; }
        .btn { width: 100%; padding: 20px; border: none; border-radius: 16px; background: linear-gradient(to right, #00d2ff, #00f2ff); color: black; font-weight: 900; text-transform: uppercase; cursor: pointer; letter-spacing: 2px; }
        .btn:active { transform: scale(0.98); }
        .card { width: 100%; height: 320px; background: #0a0a0a; border: 2px dashed #333; border-radius: 25px; display: flex; flex-direction: column; align-items: center; justify-content: center; margin: 25px 0; cursor: pointer; transition: 0.3s; }
        .card.active { border: 2px solid var(--neon); background: #000; }
        .word-display { font-size: 2rem; font-weight: 900; letter-spacing: 1px; line-height: 1.2; }
        .hidden { display: none !important; }
        #pTitle { color: var(--neon); letter-spacing: 6px; font-weight: 300; }
        .sub-text { font-size: 11px; opacity: 0.4; margin-top: 10px; }
    </style>
</head>
<body>

<div class="container">
    <div id="setup" class="panel">
        <h1>الجاصوص</h1>
        <label>Category</label><select id="cat"></select>
        <label>Players</label><input type="number" id="pc" value="4">
        <label>Imposters</label><input type="number" id="ic" value="1">
        <button class="btn" onclick="start()">START</button>
    </div>

    <div id="play" class="hidden">
        <h2 id="pTitle">PLAYER 1</h2>
        <div id="card" class="card" onclick="toggleReveal()">
            <div id="cardText" style="letter-spacing: 3px; opacity: 0.6;">TAP TO DECRYPT</div>
        </div>
        <button id="nextBtn" class="btn hidden" onclick="next()">Confirm Identity</button>
        <p class="sub-text" id="instruction">Tap to reveal word.</p>
        
        <div id="end" class="hidden">
            <div style="font-size: 70px; margin-bottom: 20px;">🕵️</div>
            <h2 style="letter-spacing: 4px; color: var(--neon);">VOTING PHASE</h2>
            <button class="btn" onclick="location.reload()" style="background:#222; color:white; margin-top:20px;">NEW MISSION</button>
        </div>
    </div>
</div>

<script>
    const DB = {
        "Strange Animals": [{w:"AXOLOTL",e:"🦎"},{w:"TARDIGRADE",e:"🦠"},{w:"PLATYPUS",e:"🦆"},{w:"PANGOLIN",e:"🛡️"},{w:"NARWHAL",e:"🦄"},{w:"CAPYBARA",e:"🐹"},{w:"TAPIR",e:"🐘"},{w:"LEMUR",e:"🐒"}],
        "Hard Countries": [{w:"AZERBAIJAN",e:"🇦🇿"},{w:"KAZAKHSTAN",e:"🇰🇿"},{w:"UZBEKISTAN",e:"🇺🇿"},{w:"SURINAME",e:"🇸🇷"},{w:"MAURITIUS",e:"🇲🇺"},{w:"DJIBOUTI",e:"🇩🇯"},{w:"ESTONIA",e:"🇪🇪"},{w:"PARAGUAY",e:"🇵🇾"}],
        "Exoplanets": [{w:"PROXIMA B",e:"🪐"},{w:"KEPLER-186F",e:"🔭"},{w:"TRAPPIST-1",e:"☄️"},{w:"GLIESE 581G",e:"🌌"},{w:"55 CANCRI E",e:"💎"},{w:"HD 189733B",e:"⛈️"},{w:"WASP-12B",e:"🔥"},{w:"OGLE-TR-56B",e:"✨"}],
        "Global Cities": [{w:"REYKJAVIK",e:"🇮🇸"},{w:"BUCHAREST",e:"🇷🇴"},{w:"KATHMANDU",e:"🇳🇵"},{w:"CASABLANCA",e:"🇲🇦"},{w:"TASHKENT",e:"🇺🇿"},{w:"HELSINKI",e:"🇫🇮"},{w:"BOGOTA",e:"🇨🇴"},{w:"NAGOYA",e:"🇯🇵"}],
        "Rare Minerals": [{w:"OBSIDIAN",e:"⬛"},{w:"AMETHYST",e:"💜"},{w:"LAPIS LAZULI",e:"🔷"},{w:"MALACHITE",e:"💚"},{w:"PYRITE",e:"🟡"},{w:"QUARTZ",e:"💎"},{w:"BISMUTH",e:"🌈"},{w:"ANTRACITE",e:"🪨"}],
        "Deep Sea": [{w:"ANGLERFISH",e:"🏮"},{w:"DUMBO OCTOPUS",e:"🐙"},{w:"GIANT ISOPOD",e:"🐛"},{w:"COELACANTH",e:"🐟"},{w:"FRILLED SHARK",e:"🦈"},{w:"SIPHONOPHORE",e:"🧬"},{w:"GULPER EEL",e:"🐍"},{w:"BLOBFISH",e:"💧"}],
        "Landmarks": [{w:"MACHU PICCHU",e:"⛰️"},{w:"PETRA",e:"🏺"},{w:"CHICHEN ITZA",e:"🗿"},{w:"ANGKOR WAT",e:"🛕"},{w:"SAGRADA FAMILIA",e:"⛪"},{w:"BURJ KHALIFA",e:"🏙️"},{w:"HAGIA SOPHIA",e:"🕌"},{w:"NEUSCHWANSTEIN",e:"🏰"}],
        "Ancient Life": [{w:"TRILOBITE",e:"🐚"},{w:"MEGALODON",e:"🦈"},{w:"PLESIOSAUR",e:"🐉"},{w:"PTERODACTYL",e:"🦅"},{w:"MAMMOTH",e:"🦣"},{w:"AMMONITE",e:"🌀"},{w:"GLYPTODON",e:"🐢"},{w:"VELOCIRAPTOR",e:"🦎"}],
        "Anatomy": [{w:"CEREBELLUM",e:"🧠"},{w:"PHALANGES",e:"🦴"},{w:"DIAPHRAGM",e:"🫁"},{w:"DUODENUM",e:"🌀"},{w:"CLAVICLE",e:"🦴"},{w:"VENTRICLE",e:"❤️"},{w:"HYPOTHALAMUS",e:"🧬"},{w:"EPIDERMIS",e:"🖐️"}],
        "Tech/Cyber": [{w:"MAINFRAME",e:"🖥️"},{w:"BLOCKCHAIN",e:"⛓️"},{w:"ALGORITHM",e:"🔢"},{w:"ENCRYPTION",e:"🔐"},{w:"QUANTUM CHIP",e:"⚛️"},{w:"NANOBOT",e:"🤖"},{w:"FIREWALL",e:"🔥"},{w:"BANDWIDTH",e:"📶"}],
        "Random": [{w:"QUASAR",e:"🌌"},{w:"MYCELIUM",e:"🍄"},{w:"CACOPHONY",e:"📢"},{w:"OBLIVION",e:"🕳️"},{w:"EUREKA",e:"💡"},{w:"SYNERGY",e:"🤝"},{w:"PARADOX",e:"🌀"},{w:"ZENITH",e:"🏔️"},{w:"KINETIC",e:"⚡"},{w:"VOID",e:"⚫"}]
    };

    let pData = [], cur = 0, revealed = false;
    const sel = document.getElementById('cat');
    Object.keys(DB).forEach(k => { let o = document.createElement('option'); o.value = k; o.innerText = k; sel.appendChild(o); });

    function start() {
        const total = parseInt(document.getElementById('pc').value);
        const iCount = parseInt(document.getElementById('ic').value);
        if(iCount >= total || total < 3) return alert("System Error: Check counts.");
        const category = DB[sel.value];
        const secretObj = category[Math.floor(Math.random() * category.length)];
        let roles = new Array(total).fill('crew');
        let slots = [...Array(total).keys()];
        for(let i=0; i<iCount; i++) roles[slots.splice(Math.floor(Math.random()*slots.length), 1)[0]] = 'imp';
        pData = roles.map(r => r === 'imp' ? {w: "IMPOSTER", e: "🎭", c: "#ff0055"} : {w: secretObj.w, e: secretObj.e, c: "#00f2ff"});
        document.getElementById('setup').classList.add('hidden');
        document.getElementById('play').classList.remove('hidden');
        update();
    }

    function toggleReveal() {
        const card = document.getElementById('card');
        const content = document.getElementById('cardText');
        revealed = !revealed;
        if(revealed) {
            content.innerHTML = `<div class="word-display" style="color:${pData[cur].c}"><span style="font-size:50px">${pData[cur].e}</span><br>${pData[cur].w}</div>`;
            card.classList.add('active');
            document.getElementById('nextBtn').classList.remove('hidden');
        } else {
            content.innerHTML = "TAP TO DECRYPT";
            card.classList.remove('active');
        }
    }

    function next() {
        cur++; revealed = false;
        document.getElementById('nextBtn').classList.add('hidden');
        document.getElementById('cardText').innerHTML = "TAP TO DECRYPT";
        document.getElementById('card').classList.remove('active');
        if(cur < pData.length) {
            document.getElementById('pTitle').innerText = "PLAYER " + (cur + 1);
        } else {
            document.getElementById('pTitle').innerText = "SYSTEM LOCK";
            document.getElementById('card').classList.add('hidden');
            document.getElementById('instruction').classList.add('hidden');
            document.getElementById('end').classList.remove('hidden');
        }
    }

    function update() { document.getElementById('pTitle').innerText = "PLAYER " + (cur + 1); }
</script>
</body>
</html>
