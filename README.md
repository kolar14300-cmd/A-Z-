# <!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>BrainBlitz – General Knowledge Quiz</title>
<link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@400;500;700&family=Syne:wght@700;800&display=swap" rel="stylesheet" />
<style>
  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

  :root {
    --bg: #0d0d14;
    --surface: #16161f;
    --card: #1e1e2e;
    --accent: #7c5cfc;
    --accent2: #c084fc;
    --correct: #22c55e;
    --wrong: #ef4444;
    --text: #e8e8f0;
    --muted: #8888aa;
    --border: #2a2a3e;
  }

  body {
    background: var(--bg);
    color: var(--text);
    font-family: 'Space Grotesk', sans-serif;
    min-height: 100vh;
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 1rem;
  }

  .wrap { width: 100%; max-width: 680px; }

  /* ── SCREENS ── */
  .screen { display: none; animation: fadeIn 0.4s ease; }
  .screen.active { display: block; }
  @keyframes fadeIn { from { opacity: 0; transform: translateY(12px); } to { opacity: 1; transform: translateY(0); } }

  /* ── START ── */
  .start-box { text-align: center; padding: 3rem 2rem; }
  .logo {
    font-family: 'Syne', sans-serif;
    font-size: clamp(2.8rem, 8vw, 4.5rem);
    font-weight: 800;
    background: linear-gradient(135deg, var(--accent), var(--accent2));
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
    line-height: 1;
    letter-spacing: -2px;
  }
  .tagline { color: var(--muted); margin: 0.75rem 0 2.5rem; font-size: 1.05rem; }
  .meta-row {
    display: flex; gap: 1rem; justify-content: center; flex-wrap: wrap;
    margin-bottom: 2.5rem;
  }
  .badge {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 999px;
    padding: 0.4rem 1rem;
    font-size: 0.85rem;
    color: var(--muted);
  }
  .badge span { color: var(--accent2); font-weight: 700; }

  /* difficulty picker */
  .diff-label { color: var(--muted); font-size: 0.8rem; letter-spacing: 0.08em; text-transform: uppercase; margin-bottom: 0.75rem; }
  .diff-row { display: flex; gap: 0.6rem; justify-content: center; margin-bottom: 2.5rem; flex-wrap: wrap; }
  .diff-btn {
    background: var(--card);
    border: 1.5px solid var(--border);
    color: var(--muted);
    border-radius: 8px;
    padding: 0.5rem 1.2rem;
    font-family: 'Space Grotesk', sans-serif;
    font-size: 0.9rem;
    cursor: pointer;
    transition: all 0.18s;
  }
  .diff-btn:hover { border-color: var(--accent); color: var(--text); }
  .diff-btn.selected { border-color: var(--accent); background: rgba(124,92,252,0.15); color: var(--accent2); font-weight: 700; }

  /* ── BUTTONS ── */
  .btn {
    background: linear-gradient(135deg, var(--accent), var(--accent2));
    color: #fff;
    border: none;
    border-radius: 12px;
    padding: 0.9rem 2.5rem;
    font-family: 'Space Grotesk', sans-serif;
    font-size: 1.05rem;
    font-weight: 700;
    cursor: pointer;
    transition: opacity 0.18s, transform 0.12s;
  }
  .btn:hover { opacity: 0.9; transform: translateY(-1px); }
  .btn:active { transform: translateY(0); }
  .btn-ghost {
    background: transparent;
    border: 1.5px solid var(--border);
    color: var(--muted);
    border-radius: 12px;
    padding: 0.7rem 1.8rem;
    font-family: 'Space Grotesk', sans-serif;
    font-size: 0.95rem;
    cursor: pointer;
    transition: all 0.18s;
  }
  .btn-ghost:hover { border-color: var(--accent); color: var(--text); }

  /* ── QUIZ ── */
  .quiz-header {
    display: flex; align-items: center; justify-content: space-between;
    margin-bottom: 1.5rem;
  }
  .q-counter { color: var(--muted); font-size: 0.9rem; }
  .q-counter strong { color: var(--text); }

  /* timer */
  .timer-ring { position: relative; width: 52px; height: 52px; }
  .timer-ring svg { transform: rotate(-90deg); }
  .timer-ring circle { fill: none; stroke-width: 4; }
  .timer-track { stroke: var(--border); }
  .timer-fill { stroke: var(--accent); stroke-dasharray: 126; stroke-dashoffset: 0; transition: stroke-dashoffset 1s linear, stroke 0.3s; }
  .timer-num {
    position: absolute; inset: 0;
    display: flex; align-items: center; justify-content: center;
    font-weight: 700; font-size: 0.95rem;
  }

  /* score pill */
  .score-pill {
    background: var(--card); border: 1px solid var(--border);
    border-radius: 999px; padding: 0.3rem 0.9rem;
    font-size: 0.85rem; color: var(--muted);
  }
  .score-pill span { color: var(--accent2); font-weight: 700; }

  /* progress bar */
  .prog-bar { height: 4px; background: var(--border); border-radius: 4px; margin-bottom: 1.8rem; overflow: hidden; }
  .prog-fill { height: 100%; background: linear-gradient(90deg, var(--accent), var(--accent2)); border-radius: 4px; transition: width 0.4s ease; }

  /* question card */
  .q-card {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 18px;
    padding: 2rem 1.8rem;
    margin-bottom: 1.2rem;
  }
  .q-category {
    font-size: 0.72rem; text-transform: uppercase; letter-spacing: 0.1em;
    color: var(--accent); font-weight: 700; margin-bottom: 0.75rem;
  }
  .q-text { font-size: 1.2rem; font-weight: 600; line-height: 1.5; }

  /* options */
  .options { display: grid; gap: 0.75rem; }
  .opt-btn {
    background: var(--surface);
    border: 1.5px solid var(--border);
    border-radius: 12px;
    padding: 1rem 1.2rem;
    text-align: left;
    font-family: 'Space Grotesk', sans-serif;
    font-size: 1rem;
    color: var(--text);
    cursor: pointer;
    display: flex; align-items: center; gap: 0.9rem;
    transition: border-color 0.15s, background 0.15s;
  }
  .opt-btn:hover:not(:disabled) { border-color: var(--accent); background: rgba(124,92,252,0.08); }
  .opt-btn:disabled { cursor: default; }
  .opt-letter {
    width: 30px; height: 30px; flex-shrink: 0;
    border-radius: 8px; background: var(--card);
    display: flex; align-items: center; justify-content: center;
    font-size: 0.8rem; font-weight: 700; color: var(--muted);
    border: 1px solid var(--border);
    transition: all 0.15s;
  }
  .opt-btn.correct { border-color: var(--correct); background: rgba(34,197,94,0.1); }
  .opt-btn.correct .opt-letter { background: var(--correct); color: #fff; border-color: var(--correct); }
  .opt-btn.wrong { border-color: var(--wrong); background: rgba(239,68,68,0.1); }
  .opt-btn.wrong .opt-letter { background: var(--wrong); color: #fff; border-color: var(--wrong); }

  /* feedback */
  .feedback {
    text-align: center; padding: 0.7rem;
    border-radius: 10px; font-weight: 600; font-size: 0.95rem;
    margin-top: 0.5rem; display: none;
  }
  .feedback.correct { background: rgba(34,197,94,0.1); color: var(--correct); display: block; }
  .feedback.wrong { background: rgba(239,68,68,0.1); color: var(--wrong); display: block; }

  /* next btn row */
  .next-row { text-align: right; margin-top: 1.2rem; }

  /* ── RESULTS ── */
  .result-box { text-align: center; padding: 2.5rem 1.5rem; }
  .result-title {
    font-family: 'Syne', sans-serif;
    font-size: 2.2rem; font-weight: 800; margin-bottom: 0.5rem;
  }
  .result-sub { color: var(--muted); margin-bottom: 2rem; }
  .big-score {
    font-family: 'Syne', sans-serif;
    font-size: clamp(4rem, 15vw, 7rem);
    font-weight: 800;
    background: linear-gradient(135deg, var(--accent), var(--accent2));
    -webkit-background-clip: text; -webkit-text-fill-color: transparent; background-clip: text;
    line-height: 1; margin-bottom: 0.2rem;
  }
  .out-of { color: var(--muted); font-size: 1rem; margin-bottom: 2rem; }
  .stats-row { display: flex; gap: 1rem; justify-content: center; flex-wrap: wrap; margin-bottom: 2.5rem; }
  .stat-card {
    background: var(--card); border: 1px solid var(--border);
    border-radius: 14px; padding: 1rem 1.5rem; min-width: 110px;
  }
  .stat-val { font-size: 1.6rem; font-weight: 700; color: var(--text); }
  .stat-lbl { font-size: 0.78rem; color: var(--muted); text-transform: uppercase; letter-spacing: 0.06em; margin-top: 0.2rem; }
  .result-msg { color: var(--muted); font-size: 1rem; margin-bottom: 2rem; min-height: 1.5em; }
  .result-btns { display: flex; gap: 1rem; justify-content: center; flex-wrap: wrap; }
</style>
</head>
<body>
<div class="wrap">

  <!-- START SCREEN -->
  <div class="screen active" id="startScreen">
    <div class="start-box">
      <div class="logo">BrainBlitz</div>
      <p class="tagline">Test your knowledge. Beat your score.</p>
      <div class="meta-row">
        <div class="badge"><span>10</span> Questions</div>
        <div class="badge"><span>15s</span> Per Question</div>
        <div class="badge">General Knowledge</div>
      </div>
      <div class="diff-label">Choose Difficulty</div>
      <div class="diff-row" id="diffRow">
        <button class="diff-btn selected" data-diff="easy">Easy</button>
        <button class="diff-btn" data-diff="medium">Medium</button>
        <button class="diff-btn" data-diff="hard">Hard</button>
      </div>
      <button class="btn" id="startBtn">Start Quiz →</button>
    </div>
  </div>

  <!-- QUIZ SCREEN -->
  <div class="screen" id="quizScreen">
    <div class="quiz-header">
      <div class="q-counter">Question <strong id="qNum">1</strong> / <strong id="qTotal">10</strong></div>
      <div class="timer-ring">
        <svg width="52" height="52" viewBox="0 0 52 52">
          <circle class="timer-track" cx="26" cy="26" r="20"/>
          <circle class="timer-fill" id="timerCircle" cx="26" cy="26" r="20"/>
        </svg>
        <div class="timer-num" id="timerNum">15</div>
      </div>
      <div class="score-pill">Score <span id="liveScore">0</span></div>
    </div>
    <div class="prog-bar"><div class="prog-fill" id="progFill"></div></div>
    <div class="q-card">
      <div class="q-category" id="qCategory">SCIENCE</div>
      <div class="q-text" id="qText">Loading question…</div>
    </div>
    <div class="options" id="optionsGrid"></div>
    <div class="feedback" id="feedback"></div>
    <div class="next-row">
      <button class="btn" id="nextBtn" style="display:none">Next →</button>
    </div>
  </div>

  <!-- RESULT SCREEN -->
  <div class="screen" id="resultScreen">
    <div class="result-box">
      <div class="result-title" id="resultTitle">Quiz Complete!</div>
      <p class="result-sub">Here's how you did</p>
      <div class="big-score" id="bigScore">0</div>
      <div class="out-of" id="outOf">out of 10</div>
      <div class="stats-row">
        <div class="stat-card"><div class="stat-val" id="statCorrect">0</div><div class="stat-lbl">Correct</div></div>
        <div class="stat-card"><div class="stat-val" id="statWrong">0</div><div class="stat-lbl">Wrong</div></div>
        <div class="stat-card"><div class="stat-val" id="statTime">0s</div><div class="stat-lbl">Avg Time</div></div>
        <div class="stat-card"><div class="stat-val" id="statPct">0%</div><div class="stat-lbl">Accuracy</div></div>
      </div>
      <div class="result-msg" id="resultMsg"></div>
      <div class="result-btns">
        <button class="btn" id="retryBtn">Play Again</button>
        <button class="btn-ghost" id="homeBtn">Home</button>
      </div>
    </div>
  </div>

</div>

<script>
const QUESTIONS = {
  easy: [
    { q: "What is the capital of France?", opts: ["Berlin","Madrid","Paris","Rome"], ans: 2, cat: "Geography" },
    { q: "How many continents are there on Earth?", opts: ["5","6","7","8"], ans: 2, cat: "Geography" },
    { q: "Which planet is known as the Red Planet?", opts: ["Venus","Mars","Jupiter","Saturn"], ans: 1, cat: "Science" },
    { q: "What gas do plants absorb from the atmosphere?", opts: ["Oxygen","Nitrogen","Carbon Dioxide","Hydrogen"], ans: 2, cat: "Science" },
    { q: "How many sides does a hexagon have?", opts: ["5","6","7","8"], ans: 1, cat: "Maths" },
    { q: "What is the largest ocean on Earth?", opts: ["Atlantic","Indian","Arctic","Pacific"], ans: 3, cat: "Geography" },
    { q: "Who painted the Mona Lisa?", opts: ["Van Gogh","Picasso","Da Vinci","Raphael"], ans: 2, cat: "Art" },
    { q: "What is the chemical symbol for water?", opts: ["O2","HO","H2O","CO2"], ans: 2, cat: "Chemistry" },
    { q: "Which country is home to the kangaroo?", opts: ["New Zealand","South Africa","Brazil","Australia"], ans: 3, cat: "Nature" },
    { q: "How many bones are in the adult human body?", opts: ["196","206","216","226"], ans: 1, cat: "Biology" },
  ],
  medium: [
    { q: "What is the longest river in the world?", opts: ["Amazon","Yangtze","Mississippi","Nile"], ans: 3, cat: "Geography" },
    { q: "Which element has the atomic number 79?", opts: ["Silver","Platinum","Gold","Copper"], ans: 2, cat: "Chemistry" },
    { q: "In which year did World War II end?", opts: ["1943","1944","1945","1946"], ans: 2, cat: "History" },
    { q: "What is the speed of light (approx.) in km/s?", opts: ["200,000","300,000","400,000","500,000"], ans: 1, cat: "Physics" },
    { q: "Which country invented paper?", opts: ["Japan","Egypt","India","China"], ans: 3, cat: "History" },
    { q: "How many teeth does an adult human have?", opts: ["28","30","32","34"], ans: 2, cat: "Biology" },
    { q: "What is the smallest country in the world?", opts: ["Monaco","San Marino","Liechtenstein","Vatican City"], ans: 3, cat: "Geography" },
    { q: "Which gas makes up most of Earth's atmosphere?", opts: ["Oxygen","Argon","Nitrogen","Carbon Dioxide"], ans: 2, cat: "Science" },
    { q: "Who wrote 'Romeo and Juliet'?", opts: ["Charles Dickens","Jane Austen","William Shakespeare","Mark Twain"], ans: 2, cat: "Literature" },
    { q: "What is the square root of 144?", opts: ["11","12","13","14"], ans: 1, cat: "Maths" },
  ],
  hard: [
    { q: "What is the Chandrasekhar limit related to?", opts: ["Black holes","White dwarfs","Neutron stars","Pulsars"], ans: 1, cat: "Astrophysics" },
    { q: "Which acid is found in the human stomach?", opts: ["Sulphuric acid","Nitric acid","Acetic acid","Hydrochloric acid"], ans: 3, cat: "Biology" },
    { q: "The Battle of Adwa (1896) was a victory for which country?", opts: ["Egypt","Sudan","Ethiopia","Somalia"], ans: 2, cat: "History" },
    { q: "What is the name of the process by which plants lose water through leaves?", opts: ["Osmosis","Transpiration","Photosynthesis","Respiration"], ans: 1, cat: "Botany" },
    { q: "Which mathematician introduced the concept of imaginary numbers?", opts: ["Euler","Leibniz","Cardano","Gauss"], ans: 2, cat: "Maths" },
    { q: "What is the powerhouse of the cell?", opts: ["Nucleus","Ribosome","Mitochondria","Golgi apparatus"], ans: 2, cat: "Biology" },
    { q: "Which country has the most UNESCO World Heritage Sites?", opts: ["Italy","China","France","Spain"], ans: 0, cat: "Culture" },
    { q: "Whereabouts in the body is the 'femur'?", opts: ["Arm","Spine","Leg","Chest"], ans: 2, cat: "Anatomy" },
    { q: "What does DNA stand for?", opts: ["Deoxyribonucleic Acid","Dioxyribonucleic Acid","Diribonucleic Acid","Deoxyribose Acid"], ans: 0, cat: "Science" },
    { q: "Which planet has the most moons?", opts: ["Jupiter","Saturn","Uranus","Neptune"], ans: 1, cat: "Astronomy" },
  ]
};

const LETTERS = ['A','B','C','D'];
const TIMER_MAX = 15;
const CIRCUMFERENCE = 2 * Math.PI * 20; // r=20 → ~125.7

let difficulty = 'easy';
let questions = [];
let current = 0;
let score = 0;
let correct = 0;
let wrong = 0;
let timeTaken = [];
let timerInterval = null;
let timeLeft = TIMER_MAX;
let answered = false;

// Elements
const startScreen = document.getElementById('startScreen');
const quizScreen  = document.getElementById('quizScreen');
const resultScreen= document.getElementById('resultScreen');

document.getElementById('diffRow').addEventListener('click', e => {
  const btn = e.target.closest('.diff-btn');
  if (!btn) return;
  document.querySelectorAll('.diff-btn').forEach(b => b.classList.remove('selected'));
  btn.classList.add('selected');
  difficulty = btn.dataset.diff;
});

document.getElementById('startBtn').addEventListener('click', startQuiz);
document.getElementById('nextBtn').addEventListener('click', nextQuestion);
document.getElementById('retryBtn').addEventListener('click', () => startQuiz());
document.getElementById('homeBtn').addEventListener('click', () => { showScreen(startScreen); });

function showScreen(el) {
  [startScreen, quizScreen, resultScreen].forEach(s => s.classList.remove('active'));
  el.classList.add('active');
}

function startQuiz() {
  questions = shuffle([...QUESTIONS[difficulty]]);
  current = 0; score = 0; correct = 0; wrong = 0; timeTaken = [];
  document.getElementById('liveScore').textContent = 0;
  showScreen(quizScreen);
  loadQuestion();
}

function shuffle(arr) {
  for (let i = arr.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1));
    [arr[i], arr[j]] = [arr[j], arr[i]];
  }
  return arr;
}

function loadQuestion() {
  answered = false;
  document.getElementById('nextBtn').style.display = 'none';
  document.getElementById('feedback').className = 'feedback';
  document.getElementById('feedback').textContent = '';

  const q = questions[current];
  const total = questions.length;

  document.getElementById('qNum').textContent = current + 1;
  document.getElementById('qTotal').textContent = total;
  document.getElementById('qCategory').textContent = q.cat.toUpperCase();
  document.getElementById('qText').textContent = q.q;
  document.getElementById('progFill').style.width = ((current / total) * 100) + '%';

  const grid = document.getElementById('optionsGrid');
  grid.innerHTML = '';
  q.opts.forEach((opt, i) => {
    const btn = document.createElement('button');
    btn.className = 'opt-btn';
    btn.innerHTML = `<span class="opt-letter">${LETTERS[i]}</span><span>${opt}</span>`;
    btn.addEventListener('click', () => selectAnswer(i, btn));
    grid.appendChild(btn);
  });

  startTimer();
}

function startTimer() {
  clearInterval(timerInterval);
  timeLeft = TIMER_MAX;
  const circle = document.getElementById('timerCircle');
  const numEl = document.getElementById('timerNum');
  circle.style.stroke = 'var(--accent)';
  circle.style.strokeDashoffset = 0;
  numEl.textContent = TIMER_MAX;
  const startTime = Date.now();

  timerInterval = setInterval(() => {
    timeLeft--;
    numEl.textContent = timeLeft;
    const pct = timeLeft / TIMER_MAX;
    circle.style.strokeDashoffset = CIRCUMFERENCE * (1 - pct);
    if (timeLeft <= 5) circle.style.stroke = '#ef4444';
    if (timeLeft <= 0) {
      clearInterval(timerInterval);
      timeTaken.push(TIMER_MAX);
      forceTimeout();
    }
  }, 1000);
}

function forceTimeout() {
  answered = true;
  disableOptions();
  const q = questions[current];
  const opts = document.querySelectorAll('.opt-btn');
  opts[q.ans].classList.add('correct');
  showFeedback(false, "⏰ Time's up!");
  wrong++;
  document.getElementById('nextBtn').style.display = 'inline-block';
}

function selectAnswer(idx, btn) {
  if (answered) return;
  answered = true;
  clearInterval(timerInterval);
  timeTaken.push(TIMER_MAX - timeLeft);

  const q = questions[current];
  disableOptions();
  const opts = document.querySelectorAll('.opt-btn');

  if (idx === q.ans) {
    btn.classList.add('correct');
    score += difficulty === 'easy' ? 1 : difficulty === 'medium' ? 2 : 3;
    correct++;
    document.getElementById('liveScore').textContent = score;
    showFeedback(true, "✓ Correct!");
  } else {
    btn.classList.add('wrong');
    opts[q.ans].classList.add('correct');
    wrong++;
    showFeedback(false, `✗ Wrong! Answer: ${q.opts[q.ans]}`);
  }
  document.getElementById('nextBtn').style.display = 'inline-block';
}

function disableOptions() {
  document.querySelectorAll('.opt-btn').forEach(b => b.disabled = true);
}

function showFeedback(isCorrect, msg) {
  const el = document.getElementById('feedback');
  el.textContent = msg;
  el.className = 'feedback ' + (isCorrect ? 'correct' : 'wrong');
}

function nextQuestion() {
  current++;
  if (current >= questions.length) {
    showResults();
  } else {
    loadQuestion();
  }
}

function showResults() {
  document.getElementById('progFill').style.width = '100%';
  showScreen(resultScreen);

  const total = questions.length;
  const avgTime = timeTaken.length ? Math.round(timeTaken.reduce((a,b)=>a+b,0)/timeTaken.length) : 0;
  const pct = Math.round((correct/total)*100);

  document.getElementById('bigScore').textContent = score;
  document.getElementById('outOf').textContent = `out of ${total * (difficulty==='easy'?1:difficulty==='medium'?2:3)}`;
  document.getElementById('statCorrect').textContent = correct;
  document.getElementById('statWrong').textContent = wrong;
  document.getElementById('statTime').textContent = avgTime + 's';
  document.getElementById('statPct').textContent = pct + '%';

  const msgs = [
    [80, "🔥 Brilliant! You're a knowledge machine!"],
    [60, "👏 Great work! Really impressive!"],
    [40, "😄 Not bad! Keep practicing!"],
    [0,  "📚 Don't give up — every quiz teaches you something!"]
  ];
  const msg = msgs.find(([t]) => pct >= t)[1];
  document.getElementById('resultMsg').textContent = msg;

  const titles = { easy:"Quiz Complete!", medium:"Well Done!", hard:"🏆 Challenge Complete!" };
  document.getElementById('resultTitle').textContent = titles[difficulty];
}
</script>
</body>
</html>