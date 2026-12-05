b28e6225ec1778a99860af1bf84fac0ce3a9d175# ingilis-dilini-aliyle-oyren-Publ<!DOCTYPE html>
<html lang="az">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>İngilis dilini Aliylə öyrən</title>
<style>
body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: #101827;
  color: white;
  text-align: center;
}
header {
  background: #176b55;
  padding: 25px 10px;
}
h1 { font-size: 25px; }
main { padding: 20px; }
.card {
  background: #1e293b;
  padding: 20px;
  margin: 15px auto;
  border-radius: 15px;
  max-width: 400px;
}
button {
  background: #16a085;
  color: white;
  border: 0;
  padding: 14px;
  margin: 7px;
  border-radius: 10px;
  font-size: 16px;
}
button:active { background: #0d7865; }
</style>
</head>
<body>
<header>
<h1>🇬🇧 İngilis dilini Aliylə öyrən</h1>
<p>B2–C1 English Challenge</p>
</header>
<main>
<div class="card">
<h2>🎯 Xoş gəlmisən!</h2>
<p>İngilis dilini oyun oynayaraq öyrən!</p>
</div>
<div class="card">
<h2>📚 Söz öyrən</h2>
<p id="word">Abundant</p>
<p id="meaning">Bol, çoxlu</p>
<button onclick="nextWord()">Növbəti söz</button>
</div>
<div class="card">
<h2>🧠 Qrammatika testi</h2>
<p id="question">If I ___ you, I would study harder.</p>
<button onclick="answer(0)">am</button>
<button onclick="answer(1)">were</button>
<button onclick="answer(2)">was</button>
<p id="result"></p>
<p>Xal: <span id="score">0</span></p>
</div>
</main>
<script>
const words = [
["Abundant","Bol, çoxlu"],
["Inevitable","Qaçılmaz"],
["Reluctant","İstəksiz"],
["Acquire","Əldə etmək"],
["Significant","Əhəmiyyətli"]
];
let index = 0;
let score = 0;

function nextWord() {
 index = (index + 1) % words.length;
 document.getElementById("word").innerText = words[index][0];
 document.getElementById("meaning").innerText = words[index][1];
}
function answer(choice) {
 if(choice === 1) {
   score += 10;
   document.getElementById("result").innerText = "Düzgün cavab! 🎉";
 } else {
   document.getElementById("result").innerText = "Yanlış cavab. Yenidən cəhd et!";
 }
 document.getElementById("score").innerText = score;
}
</script>
</body>
</html>ic-se-.