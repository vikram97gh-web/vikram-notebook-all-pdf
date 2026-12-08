!DOCTYPE html>
<html lang="hi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Vikram Notebook All PDF</title>

<style>
* {
    box-sizing: border-box;
}

body {
    margin: 0;
    padding: 15px;
    font-family: Arial, sans-serif;
    background: linear-gradient(135deg, #dbeafe, #ede9fe);
    color: #222;
}

header {
    text-align: center;
    background: linear-gradient(135deg, #2563eb, #7c3aed);
    color: white;
    padding: 25px 10px;
    border-radius: 15px;
}

header h1 {
    margin: 5px;
}

header p {
    margin-bottom: 5px;
}

h2 {
    text-align: center;
    color: #312e81;
}

#search {
    width: 100%;
    padding: 13px;
    border: 2px solid #6366f1;
    border-radius: 10px;
    font-size: 16px;
    margin: 15px 0;
}

.pdf-card {
    background: white;
    padding: 18px;
    margin: 15px 0;
    border-radius: 12px;
    box-shadow: 0 3px 10px #0002;
}

.pdf-card h3 {
    color: #3730a3;
}

.btn {
    display: inline-block;
    background: #2563eb;
    color: white;
    text-decoration: none;
    padding: 10px 15px;
    border-radius: 8px;
    margin: 5px 3px;
}

.download {
    background: #16a34a;
}

#quiz {
    background: white;
    padding: 18px;
    margin-top: 25px;
    border-radius: 12px;
    box-shadow: 0 3px 10px #0002;
}

#question {
    font-size: 18px;
    font-weight: bold;
}

.option {
    display: block;
    width: 100%;
    padding: 12px;
    margin: 8px 0;
    background: #e0e7ff;
    border: 1px solid #818cf8;
    border-radius: 8px;
    font-size: 16px;
    text-align: left;
}

.option:disabled {
    opacity: 0.8;
}

#next {
    background: #16a34a;
    color: white;
    border: none;
    padding: 12px 20px;
    border-radius: 8px;
    font-size: 16px;
    margin-top: 10px;
}

#result {
    font-weight: bold;
    margin-top: 12px;
}

footer {
    text-align: center;
    margin-top: 30px;
    padding: 15px;
    color: #444;
}

#welcome {
    position: fixed;
    inset: 0;
    background: linear-gradient(135deg, #2563eb, #7c3aed);
    color: white;
    display: flex;
    justify-content: center;
    align-items: center;
    text-align: center;
    z-index: 10;
    font-size: 25px;
    animation: hideWelcome 4s forwards;
}

@keyframes hideWelcome {
    0%, 75% {
        opacity: 1;
        visibility: visible;
    }
    100% {
        opacity: 0;
        visibility: hidden;
    }
}
</style>
</head>

<body>

<div id="welcome">
    <div>
        <h1>Welcome!</h1>
        <p>Vikram Notebook 📚</p>
    </div>
</div>

<header>
    <h1>📚 Vikram Notebook</h1>
    <p>All PDF Notes</p>
</header>

<h2>📖 हमारी PDF किताबें</h2>

<input
    type="text"
    id="search"
    placeholder="PDF खोजें..."
    onkeyup="searchPDF()"
>

<div class="pdf-card">
    <h3>History PDF</h3>
    <a class="btn" href="history.pdf" target="_blank">View PDF</a>
    <a class="btn download" href="history.pdf" download>Download</a>
</div>

<div class="pdf-card">
    <h3>UP GK PDF</h3>
    <a class="btn"
       href="725533756-UP-GK-OBJECTIVE-CHAPTER-WISE-SOLVED-PAPERS-1.pdf"
       target="_blank">View PDF</a>

    <a class="btn download"
       href="725533756-UP-GK-OBJECTIVE-CHAPTER-WISE-SOLVED-PAPERS-1.pdf"
       download>Download</a>
</div>

<h2>🎯 GK Quiz Game</h2>

<section id="quiz">
    <p id="progress"></p>
    <p id="question"></p>

    <div id="options"></div>

    <p id="result"></p>

    <button id="next" onclick="nextQuestion()" style="display:none;">
        अगला सवाल
    </button>
</section>

<footer>
    Made with ❤️ by Vikram
</footer>

<script>
function searchPDF() {
    let input = document.getElementById("search").value.toLowerCase();
    let cards = document.querySelectorAll(".pdf-card");

    cards.forEach(function(card) {
        let text = card.innerText.toLowerCase();
        card.style.display = text.includes(input) ? "block" : "none";
    });
}

const questions = [
    {
        q: "भारत की राजधानी क्या है?",
        options: ["मुंबई", "नई दिल्ली", "जयपुर", "लखनऊ"],
        answer: 1
    },
    {
        q: "भारत का राष्ट्रीय पशु कौन है?",
        options: ["शेर", "हाथी", "बाघ", "घोड़ा"],
        answer: 2
    },
    {
        q: "ताजमहल कहाँ है?",
        options: ["दिल्ली", "आगरा", "लखनऊ", "भोपाल"],
        answer: 1
    },
    {
        q: "भारत का राष्ट्रीय पक्षी कौन है?",
        options: ["तोता", "मोर", "कबूतर", "हंस"],
        answer: 1
    },
    {
        q: "सूरज किस दिशा से निकलता है?",
        options: ["पश्चिम", "उत्तर", "पूर्व", "दक्षिण"],
        answer: 2
    },
    {
        q: "उत्तर प्रदेश की राजधानी क्या है?",
        options: ["कानपुर", "आगरा", "लखनऊ", "वाराणसी"],
        answer: 2
    },
    {
        q: "सौरमंडल का सबसे बड़ा ग्रह कौन है?",
        options: ["पृथ्वी", "मंगल", "बृहस्पति", "शुक्र"],
        answer: 2
    },
    {
        q: "भारत का राष्ट्रीय फूल कौन सा है?",
        options: ["गुलाब", "कमल", "गेंदा", "चमेली"],
        answer: 1
    },
    {
        q: "भारत का राष्ट्रगान किसने लिखा?",
        options: ["महात्मा गांधी", "रवींद्रनाथ टैगोर", "प्रेमचंद", "नेहरू"],
        answer: 1
    },
    {
        q: "भारत का संविधान कब लागू हुआ?",
        options: ["15 अगस्त 1947", "26 जनवरी 1950", "2 अक्टूबर 1950", "26 नवंबर 1949"],
        answer: 1
    }
];

let current = 0;
let score = 0;
let answered = false;

function showQuestion() {
    answered = false;

    document.getElementById("progress").innerText =
        "सवाल " + (current + 1) + " / " + questions.length;

    document.getElementById("question").innerText =
        questions[current].q;

    document.getElementById("result").innerText = "";
    document.getElementById("next").style.display = "none";

    let optionsBox = document.getElementById("options");
    optionsBox.innerHTML = "";

    questions[current].options.forEach(function(option, index) {
        let button = document.createElement("button");

        button.innerText = option;
        button.className = "option";

        button.onclick = function() {
            checkAnswer(index, button);
        };

        optionsBox.appendChild(button);
    });
}

function checkAnswer(selected, button) {
    if (answered) return;
<div class="pdf-card">
    <h3>Chemistry PDF</h3>

    <a class="btn"
       href="152-CHEMISTRY_E.pdf"
       target="_blank">View PDF</a>

    <a class="btn download"
       href="152-CHEMISTRY_E.pdf"
       download>Download</a>
</div>
