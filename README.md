
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>A Word For Your Heart</title>

<link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@400;600&family=DM+Sans:wght@300;400;500&display=swap" rel="stylesheet">

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    min-height: 100vh;
    background:
        radial-gradient(ellipse at 50% 40%, #34265c 0%, #17152e 45%, #090b19 100%);
    color: #fff;
    font-family: 'DM Sans', sans-serif;
    overflow-x: hidden;
    display: flex;
    justify-content: center;
    align-items: center;
    padding: 25px;
}

.stars {
    position: fixed;
    inset: 0;
    pointer-events: none;
    background-image:
        radial-gradient(2px 2px at 20% 30%, #fff, transparent),
        radial-gradient(1px 1px at 70% 20%, #fff, transparent),
        radial-gradient(2px 2px at 80% 75%, #f6dca5, transparent),
        radial-gradient(1px 1px at 40% 80%, #fff, transparent),
        radial-gradient(2px 2px at 90% 40%, #fff, transparent);
    background-size: 250px 250px;
    animation: stars 12s linear infinite;
}

@keyframes stars {
    from { transform: translateY(0); }
    to { transform: translateY(-100px); }
}

.container {
    position: relative;
    z-index: 2;
    width: 100%;
    max-width: 650px;
    text-align: center;
}

.small-title {
    color: #e5c98d;
    font-size: 11px;
    letter-spacing: 5px;
    margin-bottom: 20px;
}

h1 {
    font-family: 'Cinzel', serif;
    font-size: clamp(30px, 7vw, 48px);
    font-weight: 400;
    line-height: 1.3;
    margin-bottom: 15px;
}

.subtitle {
    color: #c4bfd6;
    font-size: 14px;
    line-height: 1.8;
    max-width: 420px;
    margin: auto;
}

.cross {
    font-size: 50px;
    color: #e7c77f;
    margin: 28px 0;
    text-shadow: 0 0 25px #e7c77f;
    animation: glow 3s ease-in-out infinite alternate;
}

@keyframes glow {
    from { text-shadow: 0 0 10px #e7c77f; }
    to { text-shadow: 0 0 35px #ffe4a3; }
}

.touch-area {
    width: 210px;
    height: 210px;
    border-radius: 50%;
    margin: 25px auto;
    border: 1px solid rgba(237, 211, 157, 0.6);
    background: radial-gradient(circle, #8066a0 0%, #382953 55%, #1c1934 100%);
    box-shadow:
        0 0 30px rgba(212, 177, 115, .25),
        inset 0 0 35px rgba(255,255,255,.1);
    display: flex;
    justify-content: center;
    align-items: center;
    cursor: pointer;
    user-select: none;
    touch-action: none;
    transition: .3s;
    position: relative;
}

.touch-area::before {
    content: "";
    position: absolute;
    inset: 12px;
    border: 1px solid rgba(255,255,255,.2);
    border-radius: 50%;
}

.touch-area:active,
.touch-area.scanning {
    transform: scale(1.07);
    box-shadow: 0 0 65px rgba(236, 201, 129, .55);
}

.touch-icon {
    font-size: 65px;
    pointer-events: none;
}

.instruction {
    color: #e8d8b8;
    font-size: 13px;
    letter-spacing: 1px;
    margin-top: 15px;
}

.progress {
    width: 210px;
    height: 4px;
    background: rgba(255,255,255,.15);
    border-radius: 10px;
    margin: 17px auto;
    overflow: hidden;
}

.progress-bar {
    width: 0%;
    height: 100%;
    background: #e8c77f;
    transition: width .1s linear;
}

.result {
    display: none;
    margin-top: 35px;
    padding: 30px 25px;
    border: 1px solid rgba(231,199,127,.4);
    border-radius: 18px;
    background: rgba(255,255,255,.06);
    backdrop-filter: blur(12px);
    animation: appear .8s ease;
}

@keyframes appear {
    from { opacity: 0; transform: translateY(20px); }
    to { opacity: 1; transform: translateY(0); }
}

.feeling {
    color: #e8c77f;
    text-transform: uppercase;
    letter-spacing: 3px;
    font-size: 11px;
    margin-bottom: 18px;
}

.verse {
    font-family: 'Cinzel', serif;
    font-size: 23px;
    line-height: 1.6;
    margin-bottom: 15px;
}

.reference {
    color: #e8c77f;
    font-size: 13px;
    margin-bottom: 23px;
}

.message {
    color: #d3cde0;
    font-size: 14px;
    line-height: 1.9;
}

button {
    border: 1px solid #d9b976;
    background: transparent;
    color: #f1d9a5;
    padding: 13px 25px;
    border-radius: 30px;
    margin-top: 25px;
    font-family: inherit;
    letter-spacing: 1px;
    cursor: pointer;
    transition: .3s;
}

button:hover {
    background: #d9b976;
    color: #17152e;
}

.footer {
    color: #827c99;
    font-size: 11px;
    margin-top: 35px;
    line-height: 1.8;
}

@media(max-width: 450px) {
    .touch-area {
        width: 180px;
        height: 180px;
    }

    .verse {
        font-size: 20px;
    }
}
</style>
</head>

<body>

<div class="stars"></div>

<main class="container">

    <div class="small-title">A MOMENT WITH GOD</div>

    <h1>A WORD FOR<br>YOUR HEART</h1>

    <p class="subtitle">
        Sometimes the heart cannot find the words.
        Let this moment bring you a message of faith,
        comfort and hope.
    </p>

    <div class="cross">✝</div>

    <div class="touch-area" id="touchArea">
        <div class="touch-icon">🕊️</div>
    </div>

    <p class="instruction" id="instruction">
        TOUCH AND HOLD TO RECEIVE YOUR VERSE
    </p>

    <div class="progress">
        <div class="progress-bar" id="progressBar"></div>
    </div>

    <section class="result" id="result">

        <div class="feeling" id="feeling"></div>

        <div class="verse" id="verse"></div>

        <div class="reference" id="reference"></div>

        <p class="message" id="message"></p>

        <button onclick="restart()">RECEIVE ANOTHER VERSE ✨</button>

    </section>

    <div class="footer">
        "Be still, and know that I am God." — Psalm 46:10
        <br><br>
        A little moment of faith, just for you.
    </div>

</main>

<script>

const readings = [
{
    feeling: "FOR THE HEART THAT FEELS SAD",
    verse: "The Lord is close to the brokenhearted.",
    reference: "Psalm 34:18",
    message: "You do not have to hide your sadness. God sees every tear and knows what your heart is carrying. Even in your hardest moments, you are not alone."
},

{
    feeling: "FOR THE HEART THAT FEELS AFRAID",
    verse: "Fear not, for I am with you.",
    reference: "Isaiah 41:10",
    message: "You may not know what tomorrow will bring, but you do not have to face it alone. Take a breath. Have courage. You are held by a love greater than your fears."
},

{
    feeling: "FOR THE HEART THAT FEELS LONELY",
    verse: "I am with you always.",
    reference: "Matthew 28:20",
    message: "Even when the world feels distant, remember that you are never forgotten by God. Your presence matters. You are worthy of love, connection and kindness."
},

{
    feeling: "FOR THE HEART THAT FEELS STRESSED",
    verse: "Cast all your anxiety on him because he cares for you.",
    reference: "1 Peter 5:7",
    message: "You were never meant to carry everything at once. Give yourself permission to rest. You can take life one small step at a time."
},

{
    feeling: "FOR THE HEART THAT NEEDS HOPE",
    verse: "For I know the plans I have for you, declares the Lord.",
    reference: "Jeremiah 29:11",
    message: "Your current chapter is not the whole story. There is still room for growth, new beginnings and beautiful surprises. Do not lose hope."
},

{
    feeling: "FOR THE HEART THAT FEELS LOST",
    verse: "Trust in the Lord with all your heart.",
    reference: "Proverbs 3:5",
    message: "You do not need to have every answer today. Sometimes faith means taking the next step without seeing the entire path."
},

{
    feeling: "FOR THE HEART THAT FEELS GRATEFUL",
    verse: "Give thanks to the Lord, for he is good.",
    reference: "Psalm 107:1",
    message: "Let gratitude make this moment even more beautiful. Notice the little blessings, the people who love you and the strength that brought you here."
},

{
    feeling: "FOR THE HEART THAT NEEDS PEACE",
    verse: "Peace I leave with you; my peace I give you.",
    reference: "John 14:27",
    message: "Slow down. Release what you cannot control. Let peace find a place in your heart, even if everything around you is uncertain."
},

{
    feeling: "FOR THE HEART THAT FEELS WEAK",
    verse: "My grace is sufficient for you, for my power is made perfect in weakness.",
    reference: "2 Corinthians 12:9",
    message: "You do not have to be strong every second. Rest is not failure. You can find strength even in the moments when you feel you have none."
},

{
    feeling: "FOR THE HEART THAT NEEDS LOVE",
    verse: "We love because he first loved us.",
    reference: "1 John 4:19",
    message: "You are worthy of love without having to prove anything. Let yourself receive kindness, forgive yourself and remember that love is always worth choosing."
},

{
    feeling: "FOR THE HEART THAT IS WAITING",
    verse: "Be still before the Lord and wait patiently for him.",
    reference: "Psalm 37:7",
    message: "Waiting can be difficult, especially when your heart wants answers now. Be patient with yourself. Not every beautiful thing arrives immediately."
},

{
    feeling: "FOR THE HEART THAT FEELS JOY",
    verse: "Rejoice in the Lord always.",
    reference: "Philippians 4:4",
    message: "Celebrate the happiness you feel today. Let your joy shine, share it with others and remember to be thankful for this beautiful moment."
}
];

const touchArea = document.getElementById("touchArea");
const progressBar = document.getElementById("progressBar");
const instruction = document.getElementById("instruction");
const result = document.getElementById("result");

let timer = null;
let progressTimer = null;
let progress = 0;
let isHolding = false;

function startTouch() {

    if (isHolding) return;

    isHolding = true;
    progress = 0;

    touchArea.classList.add("scanning");
    instruction.textContent = "A MOMENT OF FAITH...";
    
    progressTimer = setInterval(() => {
        progress += 2;
        progressBar.style.width = progress + "%";

        if (progress >= 100) {
            clearInterval(progressTimer);
        }
    }, 60);

    timer = setTimeout(() => {
        if (isHolding) {
            showReading();
        }
    }, 3000);
}

function stopTouch() {

    if (!isHolding) return;

    isHolding = false;

    clearTimeout(timer);
    clearInterval(progressTimer);

    if (progress < 100) {
        progress = 0;
        progressBar.style.width = "0%";
        touchArea.classList.remove("scanning");
        instruction.textContent = "HOLD A LITTLE LONGER ✨";
    }
}

function showReading() {

    isHolding = false;

    clearTimeout(timer);
    clearInterval(progressTimer);

    progressBar.style.width = "100%";
    touchArea.classList.remove("scanning");

    const reading = readings[
        Math.floor(Math.random() * readings.length)
    ];

    document.getElementById("feeling").textContent =
        reading.feeling;

    document.getElementById("verse").textContent =
        '"' + reading.verse + '"';

    document.getElementById("reference").textContent =
        "— " + reading.reference;

    document.getElementById("message").textContent =
        reading.message;

    instruction.textContent = "YOUR MOMENT OF REFLECTION";

    result.style.display = "block";

    result.scrollIntoView({
        behavior: "smooth",
        block: "center"
    });
}

function restart() {

    result.style.display = "none";

    progress = 0;
    progressBar.style.width = "0%";

    instruction.textContent =
        "TOUCH AND HOLD TO RECEIVE YOUR VERSE";

    window.scrollTo({
        top: 0,
        behavior: "smooth"
    });
}

touchArea.addEventListener("pointerdown", (event) => {
    event.preventDefault();
    startTouch();
});

touchArea.addEventListener("pointerup", stopTouch);
touchArea.addEventListener("pointerleave", stopTouch);
touchArea.addEventListener("pointercancel", stopTouch);

</script>

</body>
</html>
