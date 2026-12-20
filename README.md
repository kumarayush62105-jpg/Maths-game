<!DOCTYPE html>
<html lang="hi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>मैथ गेम</title>
<style>
  body { font-family: sans-serif; background: #f0f4ff; margin: 0; padding: 16px; text-align: center; transition: background 0.4s; }
  body.l1 { background: #e8f7ee; }
  body.l2 { background: #fff4e0; }
  body.l3 { background: #fde8e8; }
  h1 { color: #2b3a67; margin: 8px 0 16px; }
  .box { background: white; max-width: 420px; margin: 0 auto; padding: 20px; border-radius: 16px; box-shadow: 0 4px 12px rgba(0,0,0,0.1); transition: background 0.2s; }
  .stats { display: flex; justify-content: space-around; flex-wrap: wrap; margin-bottom: 10px; font-size: 16px; gap: 6px; }
  #lives { font-size: 22px; margin-bottom: 8px; }
  #barWrap { width: 100%; height: 12px; background: #ddd; border-radius: 8px; overflow: hidden; margin-bottom: 10px; }
  #bar { height: 100%; width: 100%; background: #2ecc71; transition: width 1s linear, background 0.5s; }
  #question { font-size: 40px; margin: 16px 0; color: #222; }
  #msg { min-height: 24px; color: #e67e22; font-weight: bold; }
  input { font-size: 24px; width: 70%; padding: 8px; text-align: center; border: 2px solid #ccc; border-radius: 8px; }
  button { font-size: 18px; padding: 10px 20px; margin: 6px 4px; border: none; border-radius: 8px; background: #4a6cf7; color: white; }
  select { font-size: 18px; padding: 8px; border-radius: 8px; max-width: 100%; }
  .good { background: #c8f7c5 !important; }
  .bad { background: #f7c5c5 !important; }
  #game { display: none; }
  #board { text-align: left; display: inline-block; margin-top: 8px; }
  #board li { font-size: 18px; margin: 4px 0; }
  .player { font-weight: bold; color: #2b3a67; margin-bottom: 6px; }
  .daily { background: #fff7d6; border-radius: 10px; padding: 10px; margin: 10px 0; font-size: 16px; }
  #tableRow { display: none; margin-top: 8px; }
</style>
</head>
<body>
<h1>मैथ गेम</h1>
<div class="box">
  <div id="menu">
    <div id="result"></div>
    <div class="daily">📅 रोज़ की चुनौती स्ट्रीक: <b id="dailyStreak">0</b> दिन</div>
    <p>लेवल चुनें:</p>
    <select id="level">
      <option value="1">आसान</option>
      <option value="2">मध्यम</option>
      <option value="3">कठिन</option>
    </select>
    <p>खेल का तरीका:</p>
    <select id="mode" onchange="modeChanged()">
      <option value="1">अकेले खेलें</option>
      <option value="2">दो खिलाड़ी (बारी-बारी)</option>
      <option value="3">पहाड़ा मोड</option>
      <option value="4">रोज़ की चुनौती</option>
    </select>
    <div id="tableRow">
      <p>कौन सा पहाड़ा?</p>
      <select id="tableNum">
        <option>2</option><option>3</option><option>4</option><option>5</option>
        <option>6</option><option>7</option><option>8</option><option>9</option>
        <option>11</option><option>12</option><option>13</option><option>14</option><option>15</option>
      </select>
    </div>
    <br>
    <button onclick="startGame()">स्टार्ट</button>
    <h3>टॉप 5 स्कोर</h3>
    <ol id="board"></ol>
  </div>
  <div id="game">
    <div class="player" id="player"></div>
    <div id="lives"></div>
    <div id="barWrap"><div id="bar"></div></div>
    <div class="stats">
      <span>समय: <b id="time">200</b></span>
      <span>स्कोर: <b id="score">0</b></span>
      <span>स्ट्रीक: <b id="streak">0</b></span>
    </div>
    <div id="question"></div>
    <input id="answer" type="number" inputmode="numeric" autocomplete="off">
    <br>
    <button onclick="checkAnswer()">जाँचें</button>
    <div id="msg"></div>
  </div>
</div>

<script>
let score = 0, streak = 0, time = 60, lives = 3, answer = 0, timer = null;
let players = 1, currentPlayer = 1, scores = [0, 0];
let mode = 1, dailySeed = 0, dailyCount = 0;
let scoreList = JSON.parse(localStorage.getItem('mathTop5') || '[]');
let audioCtx = null;

function beep(freq, dur) {
  try {
    if (!audioCtx) audioCtx = new (window.AudioContext || window.webkitAudioContext)();
    const o = audioCtx.createOscillator();
    const g = audioCtx.createGain();
    o.frequency.value = freq;
    g.gain.value = 0.15;
    o.connect(g); g.connect(audioCtx.destination);
    o.start();
    o.stop(audioCtx.currentTime + dur);
  } catch (e) {}
}

// seeded random so the daily challenge is the same all day
function seededRand() {
  dailySeed = (dailySeed * 1664525 + 1013904223) % 4294967296;
  return dailySeed / 4294967296;
}
function rnd() { return mode === 4 ? seededRand() : Math.random(); }
function rand(max) { return Math.floor(rnd() * max) + 1; }

function todayKey() {
  const d = new Date();
  return d.getFullYear() * 10000 + (d.getMonth() + 1) * 100 + d.getDate();
}

function showDailyStreak() {
  const last = parseInt(localStorage.getItem('dailyLast') || '0');
  let s = parseInt(localStorage.getItem('dailyStreak') || '0');
  const y = new Date(); y.setDate(y.getDate() - 1);
  const yKey = y.getFullYear() * 10000 + (y.getMonth() + 1) * 100 + y.getDate();
  if (last !== todayKey() && last !== yKey) s = 0;
  document.getElementById('dailyStreak').textContent = s;
}

function finishDaily() {
  const today = todayKey();
  const last = parseInt(localStorage.getItem('dailyLast') || '0');
  if (last === today) return false;
  const y = new Date(); y.setDate(y.getDate() - 1);
  const yKey = y.getFullYear() * 10000 + (y.getMonth() + 1) * 100 + y.getDate();
  let s = parseInt(localStorage.getItem('dailyStreak') || '0');
  s = (last === yKey) ? s + 1 : 1;
  localStorage.setItem('dailyStreak', s);
  localStorage.setItem('dailyLast', today);
  return true;
}

function modeChanged() {
  const m = document.getElementById('mode').value;
  document.getElementById('tableRow').style.display = m === '3' ? 'block' : 'none';
}

function showBoard() {
  const ol = document.getElementById('board');
  ol.innerHTML = '';
  if (scoreList.length === 0) { ol.innerHTML = '<li>अभी कोई स्कोर नहीं</li>'; return; }
  scoreList.forEach(s => { const li = document.createElement('li'); li.textContent = s; ol.appendChild(li); });
}

function saveScore(s) {
  scoreList.push(s);
  scoreList.sort((a, b) => b - a);
  scoreList = scoreList.slice(0, 5);
  localStorage.setItem('mathTop5', JSON.stringify(scoreList));
}

function showLives() {
  document.getElementById('lives').textContent = '❤️'.repeat(lives) + '🖤'.repeat(3 - lives);
}

function setLevelColor() {
  const level = document.getElementById('level').value;
  document.body.className = 'l' + level;
}

function newQuestion() {
  const level = parseInt(document.getElementById('level').value);
  let a, b, op, ans;
  if (mode === 3) {
    a = parseInt(document.getElementById('tableNum').value);
    b = Math.floor(Math.random() * 12) + 1;
    op = '×';
    ans = a * b;
  } else {
    const max = level === 1 ? 10 : level === 2 ? 50 : 100;
    const ops = level === 1 ? ['+', '-'] : ['+', '-', '×'];
    op = ops[Math.floor(rnd() * ops.length)];
    a = rand(max); b = rand(max);
    if (op === '×') { a = rand(level === 2 ? 10 : 15); b = rand(level === 2 ? 10 : 15); }
    if (op === '-' && b > a) { const t = a; a = b; b = t; }
    ans = op === '+' ? a + b : op === '-' ? a - b : a * b;
  }
  answer = ans;
  dailyCount++;
  document.getElementById('question').textContent = a + ' ' + op + ' ' + b + ' = ?';
  document.getElementById('answer').value = '';
  document.getElementById('answer').focus();
}

function flash(cls) {
  const box = document.querySelector('.box');
  box.classList.add(cls);
  setTimeout(() => box.classList.remove(cls), 250);
}

function updateBar() {
  const bar = document.getElementById('bar');
  bar.style.width = (time / 60 * 100) + '%';
  bar.style.background = time > 30 ? '#2ecc71' : time > 10 ? '#f1c40f' : '#e74c3c';
}

function checkAnswer() {
  const val = document.getElementById('answer').value;
  if (val === '') return;
  const msg = document.getElementById('msg');
  msg.textContent = '';
  if (parseInt(val) === answer) {
    score += 10; streak++;
    if (streak % 5 === 0) { score += 20; msg.textContent = '🔥 बोनस +20!'; beep(880, 0.25); }
    else beep(660, 0.12);
    flash('good');
  } else {
    streak = 0; lives--;
    showLives();
    beep(200, 0.3);
    flash('bad');
    if (lives <= 0) {
      document.getElementById('score').textContent = score;
      document.getElementById('streak').textContent = streak;
      endTurn();
      return;
    }
  }
  document.getElementById('score').textContent = score;
  document.getElementById('streak').textContent = streak;
  newQuestion();
}

function startTurn() {
  score = 0; streak = 0; time = 60; lives = 3;
  if (mode === 4) dailySeed = todayKey();
  document.getElementById('score').textContent = 0;
  document.getElementById('streak').textContent = 0;
  document.getElementById('time').textContent = 60;
  document.getElementById('msg').textContent = '';
  let label = '';
  if (players === 2) label = 'खिलाड़ी ' + currentPlayer + ' की बारी';
  else if (mode === 3) label = document.getElementById('tableNum').value + ' का पहाड़ा';
  else if (mode === 4) label = '📅 आज की चुनौती';
  document.getElementById('player').textContent = label;
  document.getElementById('bar').style.transition = 'none';
  updateBar();
  setTimeout(() => { document.getElementById('bar').style.transition = 'width 1s linear, background 0.5s'; }, 50);
  showLives();
  newQuestion();
  clearInterval(timer);
  timer = setInterval(() => {
    time--;
    document.getElementById('time').textContent = time;
    updateBar();
    if (time <= 0) endTurn();
  }, 1000);
}

function startGame() {
  mode = parseInt(document.getElementById('mode').value);
  players = mode === 2 ? 2 : 1;
  currentPlayer = 1; scores = [0, 0];
  setLevelColor();
  document.getElementById('result').innerHTML = '';
  document.getElementById('menu').style.display = 'none';
  document.getElementById('game').style.display = 'block';
  startTurn();
}

function endTurn() {
  clearInterval(timer);
  scores[currentPlayer - 1] = score;
  saveScore(score);
  if (players === 2 && currentPlayer === 1) {
    alert('खिलाड़ी 1 का स्कोर: ' + score + '. अब खिलाड़ी 2 की बारी!');
    currentPlayer = 2;
    startTurn();
    return;
  }
  let text;
  if (players === 2) {
    const w = scores[0] > scores[1] ? 'खिलाड़ी 1 जीता! 🎉' : scores[1] > scores[0] ? 'खिलाड़ी 2 जीता! 🎉' : 'बराबरी!';
    text = 'खिलाड़ी 1: ' + scores[0] + ' | खिलाड़ी 2: ' + scores[1] + '<br>' + w;
  } else {
    text = 'खेल खत्म! आपका स्कोर: ' + score;
    if (score > 0 && score === scoreList[0]) text += ' 🎉 नया रिकॉर्ड!';
    if (mode === 4) {
      if (finishDaily()) text += '<br>📅 आज की चुनौती पूरी! स्ट्रीक बढ़ गई।';
      else text += '<br>📅 आज की चुनौती पहले ही पूरी हो चुकी है।';
    }
  }
  document.getElementById('result').innerHTML = '<h2>' + text + '</h2>';
  document.getElementById('game').style.display = 'none';
  document.getElementById('menu').style.display = 'block';
  document.body.className = '';
  showBoard();
  showDailyStreak();
}

document.getElementById('answer').addEventListener('keydown', function(e) {
  if (e.key === 'Enter') checkAnswer();
});
showBoard();
showDailyStreak();
</script>
</body>
</html>
