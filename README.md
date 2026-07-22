# Ypur-day-
.....
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Happy Birthday!</title>
    <!-- Linking the external CSS file -->
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <!-- Starry Night Background -->
    <div class="sky">
        <div class="moon"></div>
    </div>

    <!-- Main Content Layout Section -->
    <div class="container">
        
        <!-- Left Column: Messages & Live Counter -->
        <div class="left-content">
            <div class="moving-text">
                <div class="text-slide">
                    <div class="line">HAPPY BIRTHDAY</div>
                    <div class="line">MY BEAUTIFUL 💖</div>
                    <div class="line">I'LL GIVE YOU</div>
                    <div class="line">ALL THE LOVE</div>
                    <div class="line">YOUR HAPPINESS IS MINE</div>
                </div>
            </div>

            <div class="headline">THE WORLD JUST GOT LUCKIER SINCE</div>

            <!-- The Counter display elements -->
            <div class="counter-box">
                <div class="counter-item">
                    <span class="counter-label">Days</span>
                    <span class="counter-value" id="days">0</span>
                </div>
                <div class="counter-item">
                    <span class="counter-label">Hours</span>
                    <span class="counter-value" id="hours">0</span>
                </div>
                <div class="counter-item">
                    <span class="counter-label">Minutes</span>
                    <span class="counter-value" id="minutes">0</span>
                </div>
                <div class="counter-item">
                    <span class="counter-label">Seconds</span>
                    <span class="counter-value" id="seconds"><span>0</span></span>
                </div>
            </div>
        </div>

        <!-- Right Column: Canvas for the Animated Heart Tree -->
        <div class="right-content">
            <canvas id="treeCanvas" width="500" height="500"></canvas>
        </div>
        
    </div>

    <!-- Linking the external JavaScript file -->
    <script src="script.js"></script>
</body>
</html>
// --- 1. COUNT UP TIMER LOGIC ---
// Target Date Set to July 26th
const birthDate = new Date("July 26, 2004 00:00:00").getTime(); 

function updateCounter() {
    const now = new Date().getTime();
    const difference = now - birthDate;

    const d = Math.floor(difference / (1000 * 60 * 60 * 24));
    const h = Math.floor((difference % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60));
    const m = Math.floor((difference % (1000 * 60 * 60)) / (1000 * 60));
    const s = Math.floor((difference % (1000 * 60)) / 1000);

    document.getElementById("days").innerText = d;
    document.getElementById("hours").innerText = h;
    document.getElementById("minutes").innerText = m;
    document.getElementById("seconds").innerHTML = `<span>${s}</span>`;
}
setInterval(updateCounter, 1000);
updateCounter();

// --- 2. CANVAS BLOOMING HEART TREE ---
const canvas = document.getElementById('treeCanvas');
const ctx = canvas.getContext('2d');

// Draw basic structure of the tree trunk branch
function drawTrunk() {
    ctx.beginPath();
    ctx.moveTo(250, 450);
    ctx.bezierCurveTo(240, 350, 200, 250, 250, 200);
    ctx.lineWidth = 14;
    ctx.strokeStyle = '#2b1810';
    ctx.lineCap = 'round';
    ctx.stroke();

    // Primary sub-branches
    ctx.beginPath();
    ctx.moveTo(235, 260);
    ctx.bezierCurveTo(170, 200, 120, 180, 140, 140);
    ctx.lineWidth = 8;
    ctx.stroke();

    ctx.beginPath();
    ctx.moveTo(245, 220);
    ctx.bezierCurveTo(320, 180, 380, 160, 350, 120);
    ctx.lineWidth = 8;
    ctx.stroke();
}

// Heart shape rendering helper
function drawHeart(x, y, size, color) {
    ctx.save();
    ctx.beginPath();
    ctx.translate(x, y);
    ctx.scale(size, size);
    ctx.moveTo(0, 0);
    ctx.bezierCurveTo(-5, -5, -5, 5, 0, 7);
    ctx.bezierCurveTo(5, 5, 5, -5, 0, 0);
    ctx.fillStyle = color;
    ctx.fill();
    ctx.restore();
}

// Generating scatter points for the flower cluster
const hearts = [];
const colors = ['#ff477e', '#ff7096', '#ff85a1', '#fbb1bd', '#f7cad0', '#ff94b8', '#ffccd5'];

for (let i = 0; i < 280; i++) {
    // Distribute positions in a circular canopy layout
    const angle = Math.random() * Math.PI * 2;
    const radius = Math.random() * 130;
    const x = 240 + Math.cos(angle) * radius * (1.2 + Math.random() * 0.2);
    const y = 160 + Math.sin(angle) * radius * 0.8;
    
    hearts.push({
        x: x,
        y: y,
        targetSize: 1 + Math.random() * 2.2,
        currentSize: 0,
        color: colors[Math.floor(Math.random() * colors.length)],
        delay: Math.random() * 100
    });
}

let frame = 0;
function animateTree() {
    ctx.clearRect(0, 0, canvas.width, canvas.height);
    drawTrunk();

    hearts.forEach(heart => {
        if (frame > heart.delay) {
            if (heart.currentSize < heart.targetSize) {
                heart.currentSize += 0.05; // Growth speed
            }
            drawHeart(heart.x, heart.y, heart.currentSize, heart.color);
        }
    });

    frame++;
    requestAnimationFrame(animateTree);
}

// Start animation
animateTree();
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    background-color: #050515;
    color: #ffffff;
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    overflow: hidden;
    height: 100vh;
    display: flex;
    justify-content: center;
    align-items: center;
}

/* Background Stars & Night Sky Elements */
.sky {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    z-index: 1;
    overflow: hidden;
}

.moon {
    position: absolute;
    top: 10%;
    right: 15%;
    width: 80px;
    height: 80px;
    background: #fffdf0;
    border-radius: 50%;
    box-shadow: 0 0 20px #fffdf0, 0 0 60px rgba(255, 253, 240, 0.4);
}

/* Container Layout */
.container {
    position: relative;
    z-index: 10;
    width: 90%;
    max-width: 1200px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 20px;
}

/* Left Side Texts & Counter */
.left-content {
    flex: 1;
    max-width: 50%;
    display: flex;
    flex-direction: column;
    gap: 40px;
}

.moving-text {
    height: 60px;
    font-size: 1.5rem;
    font-weight: 300;
    letter-spacing: 2px;
    text-transform: uppercase;
    color: #ff94b8;
    display: flex;
    flex-direction: column;
    overflow: hidden;
}

.text-slide {
    animation: textLoop 15s infinite ease-in-out;
}

@keyframes textLoop {
    0%, 15% { transform: translateY(0); }
    20%, 35% { transform: translateY(-60px); }
    40%, 55% { transform: translateY(-120px); }
    60%, 75% { transform: translateY(-180px); }
    80%, 95% { transform: translateY(-240px); }
    100% { transform: translateY(0); }
}

.line {
    height: 60px;
    display: flex;
    align-items: center;
}

.headline {
    font-size: 0.9rem;
    letter-spacing: 4px;
    color: #a0a0c0;
    text-transform: uppercase;
}

/* Counter Styling */
.counter-box {
    display: flex;
    gap: 20px;
    align-items: flex-end;
}

.counter-item {
    display: flex;
    flex-direction: column;
    align-items: center;
}

.counter-label {
    font-size: 0.8rem;
    color: #707090;
    text-transform: uppercase;
    letter-spacing: 2px;
    margin-bottom: 5px;
}

.counter-value {
    font-size: 2.5rem;
    font-weight: bold;
    color: #ffffff;
}

.counter-value span {
    color: #ff477e;
}

/* Right Side: Tree Canvas */
.right-content {
    flex: 1;
    display: flex;
    justify-content: center;
    align-items: center;
    position: relative;
}

canvas {
    background: transparent;
    max-width: 100%;
}
