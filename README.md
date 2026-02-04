# Fun-dash-game-
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover">
    <title>Seattle Dash - Giselle ❤️</title>
    <style>
        /* CSS to ensure everything fits the phone screen */
        * { margin: 0; padding: 0; box-sizing: border-box; -webkit-tap-highlight-color: transparent; touch-action: none; }
        body, html { 
            width: 100%; height: 100%; overflow: hidden; 
            background: #192a56; font-family: -apple-system, sans-serif;
            position: fixed; /* Prevents bouncing/scrolling on iOS */
        }

        #game-container {
            position: relative; width: 100vw; height: 100vh;
            background: #2f3640; overflow: hidden;
        }

        /* HUD - Positioned below the iPhone notch */
        #hud {
            position: absolute; top: 12%; width: 100%;
            display: flex; flex-direction: column; align-items: center;
            z-index: 200; color: white; font-weight: bold; text-shadow: 1px 1px 3px #000;
        }
        .progress-wrap { width: 70%; height: 10px; background: rgba(0,0,0,0.4); border-radius: 5px; margin-top: 8px; overflow: hidden; border: 1px solid #fff; }
        #progress-bar { width: 0%; height: 100%; background: #00d2d3; transition: width 0.3s; }

        /* Road Lines */
        .lane-line { position: absolute; top: 0; bottom: 0; width: 2px; background: rgba(255,255,255,0.2); z-index: 1; }

        /* Player - Sized for thumbs */
        #player {
            position: absolute; bottom: 18%; width: 60px; height: 60px;
            font-size: 50px; display: flex; justify-content: center; align-items: center;
            transition: left 0.2s ease-out; z-index: 100; transform: translateX(-50%);
        }

        /* Aiming Line */
        #aim-line {
            position: absolute; bottom: 18%; width: 3px; height: 200px;
            background: linear-gradient(to top, gold, transparent);
            transform-origin: bottom center; display: none; z-index: 50;
        }

        .item { position: absolute; font-size: 40px; transform: translateX(-50%); z-index: 80; }
        .arrow { position: absolute; width: 5px; height: 40px; background: gold; border-radius: 10px; box-shadow: 0 0 10px gold; z-index: 90; }
        .heart-particle { position: absolute; font-size: 20px; z-index: 70; animation: heartBurst 0.6s forwards; }
        @keyframes heartBurst { from { opacity: 1; transform: translate(-50%, 0) scale(1); } to { opacity: 0; transform: translate(-50%, -80px) scale(1.4); } }

        /* Full Screen Overlays */
        .full-overlay {
            position: fixed; inset: 0; background: rgba(0,0,0,0.95);
            display: flex; flex-direction: column; justify-content: center;
            align-items: center; text-align: center; z-index: 1000; padding: 25px; color: white;
        }
        .btn-start { padding: 20px 60px; border-radius: 40px; background: #00d2d3; color: white; border: none; font-size: 1.3rem; font-weight: bold; margin-top: 25px; }
    </style>
</head>
<body>

<div id="game-container">
    <div class="lane-line" style="left: 33%;"></div>
    <div class="lane-line" style="left: 66%;"></div>
    <div id="aim-line"></div>
    <div id="player">🏃‍♀️</div>

    <div id="hud">
        <div>Tickets Found: <span id="score">0</span>/15</div>
        <div class="progress-wrap"><div id="progress-bar"></div></div>
    </div>
</div>

<div id="start-menu" class="full-overlay">
    <h1 style="color: #00d2d3; font-size: 2.2rem;">Seattle Dash! ✈️</h1>
    <p style="margin-top: 15px; line-height: 1.5;">Swipe LEFT/RIGHT to move.<br>Swipe UP to shoot gold arrows!<br>Grab 15 tickets to win.</p>
    <button class="btn-start" onclick="beginGame()">START DASH 🏔️</button>
</div>

<div id="win-menu" class="full-overlay" style="display:none; background: white; color: #333;">
    <h1 style="color: #00d2d3;">We're in Seattle! 🏔️</h1>
    <p style="margin: 20px 0;">Time to check in at citizenM.</p>
    <p style="font-size: 1.5rem; font-weight: bold;">I love you, Giselle! ❤️</p>
</div>

<audio id="audio-bg" loop><source src="https://www.bensound.com/bensound-music/bensound-sunny.mp3" type="audio/mpeg"></audio>

<script>
    let isRunning = false, ticketCount = 0, playerLane = 1, isInvincible = false;
    const laneX = [16.6, 50, 83.3];
    const playerObj = document.getElementById('player');
    const aimObj = document.getElementById('aim-line');
    const scoreVal = document.getElementById('score');
    const barFill = document.getElementById('progress-bar');

    function beginGame() {
        document.getElementById('start-menu').style.display = 'none';
        isRunning = true;
        document.getElementById('audio-bg').play().catch(() => {});
        mainSpawn();
    }

    // Touch Handling
    let startTouchX, startTouchY;
    document.addEventListener('touchstart', (e) => {
        startTouchX = e.touches[0].clientX;
        startTouchY = e.touches[0].clientY;
        if(isRunning) { aimObj.style.display = 'block'; updateAimLine(e.touches[0]); }
    });

    document.addEventListener('touchmove', (e) => { if(isRunning) updateAimLine(e.touches[0]); });

    function updateAimLine(t) {
        let dx = t.clientX - startTouchX;
        let dy = t.clientY - startTouchY;
        let angle = Math.atan2(dx, -dy) * (180 / Math.PI);
        aimObj.style.left = laneX[playerLane] + '%';
        aimObj.style.transform = `translateX(-50%) rotate(${angle}deg)`;
    }

    document.addEventListener('touchend', (e) => {
        if(!isRunning) return;
        aimObj.style.display = 'none';
        let dx = e.changedTouches[0].clientX - startTouchX;
        let dy = e.changedTouches[0].clientY - startTouchY;

        // Logic: Short sideways swipe = Move. Upward swipe = Shoot.
        if (Math.abs(dx) > 40 && Math.abs(dy) < 50) {
            if (dx > 0 && playerLane < 2) playerLane++;
            else if (dx < 0 && playerLane > 0) playerLane--;
            playerObj.style.left = laneX[playerLane] + '%';
        } else if (dy < -60) {
            let angle = Math.atan2(dx, -dy) * (180 / Math.PI);
            fireArrow(angle);
        }
    });

    function fireArrow(deg) {
        const arrow = document.createElement('div');
        arrow.className = 'arrow';
        arrow.style.left = laneX[playerLane] + '%';
        arrow.style.bottom = '18%';
        arrow.style.transform = `translateX(-50%) rotate(${deg}deg)`;
        document.getElementById('game-container').appendChild(arrow);

        let dist = 18;
        const rad = deg * (Math.PI/180);
        const vx = Math.sin(rad) * 12;
        const vy = Math.cos(rad) * 12;
        let x = laneX[playerLane];

        const moveLoop = setInterval(() => {
            dist += vy;
            x += (vx / window.innerWidth) * 100;
            arrow.style.bottom = dist + '%';
            arrow.style.left = x + '%';

            document.querySelectorAll('.item').forEach(target => {
                let aRect = arrow.getBoundingClientRect();
                let tRect = target.getBoundingClientRect();
                if (aRect.left < tRect.right && aRect.right > tRect.left && aRect.top < tRect.bottom && aRect.bottom > tRect.top) {
                    if (target.dataset.type === 't') { ticketCount++; updateHUD(); }
                    else if (target.dataset.type === 'k') { goPower(); }
                    target.remove(); arrow.remove(); clearInterval(moveLoop);
                }
            });

            if(dist > 110 || x < -10 || x > 110) { clearInterval(moveLoop); arrow.remove(); }
        }, 16);
    }

    function mainSpawn() {
        if(!isRunning) return;
        const item = document.createElement('div');
        item.className = 'item';
        let roll = Math.random();
        item.dataset.type = (roll > 0.93) ? 'k' : (roll > 0.5 ? 't' : 'b');
        item.innerHTML = (item.dataset.type === 'k') ? '🔑' : (item.dataset.type === 't' ? '✈️' : '📚');
        item.style.left = laneX[Math.floor(Math.random()*3)] + '%';
        item.style.top = '-50px';
        document.getElementById('game-container').appendChild(item);

        let y = -50;
        const fallLoop = setInterval(() => {
            y += (isInvincible ? 12 : 6);
            item.style.top = y + 'px';

            let pRect = playerObj.getBoundingClientRect();
            let iRect = item.getBoundingClientRect();
            if (pRect.left < iRect.right && pRect.right > iRect.left && pRect.top < iRect.bottom && pRect.bottom > iRect.top) {
                if (item.dataset.type === 'b' && !isInvincible) {
                    alert("The study stress was too much! Try again.");
                    location.reload();
                } else if (item.dataset.type === 't') {
                    ticketCount++; updateHUD(); item.remove();
                } else if (item.dataset.type === 'k') {
                    goPower(); item.remove();
                }
            }
            if(y > window.innerHeight) { clearInterval(fallLoop); item.remove(); }
        }, 16);
        setTimeout(mainSpawn, 900);
    }

    function updateHUD() {
        scoreVal.innerText = ticketCount;
        barFill.style.width = (ticketCount / 15 * 100) + '%';
        if(ticketCount >= 15) { isRunning = false; document.getElementById('win-menu').style.display = 'flex'; }
    }

    function goPower() {
        isInvincible = true;
        playerObj.innerHTML = '✈️';
        const trail = setInterval(() => {
            if(!isInvincible) { clearInterval(trail); return; }
            const h = document.createElement('div');
            h.className = 'heart-particle';
            h.innerHTML = '❤️';
            h.style.left = playerObj.style.left;
            h.style.bottom = '18%';
            document.getElementById('game-container').appendChild(h);
            setTimeout(() => h.remove(), 600);
        }, 100);
        setTimeout(() => { isInvincible = false; playerObj.innerHTML = '🏃‍♀️'; }, 4000);
    }

    playerObj.style.left = '50%';
</script>
</body>
</html>
