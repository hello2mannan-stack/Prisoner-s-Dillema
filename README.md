
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Prisoner's Dilemma Simulator</title>

<style>
*{box-sizing:border-box}
body{
  margin:0;
  font-family:Arial,sans-serif;
  background:#101827;
  color:#f4f6fa;
}
header{text-align:center;padding:22px 12px 12px}
h1{margin:0;color:#f5c66b;font-size:clamp(25px,4vw,38px)}
header p{color:#bdc7d8;margin:9px 0}
.container{max-width:1050px;margin:auto;padding:14px}
.panel{
  background:#1c293b;border:1px solid #35445b;
  border-radius:16px;padding:17px;margin-bottom:15px;
}
h2{font-size:19px;margin:0 0 13px;color:#f5c66b}
.note{font-size:13px;color:#bdc7d8;line-height:1.5}
.rules{
  background:#27364a;border-radius:11px;
  padding:13px;margin:10px 0;
}
.rules h3{margin:0 0 7px;color:#f5c66b;font-size:15px}
.rules p,.rules li{font-size:13px;line-height:1.5;color:#d5deea}
.rules ul{padding-left:20px;margin:6px 0}
.prisons{display:grid;grid-template-columns:1fr 1fr;gap:14px}
.cell{
  background:#27364a;border:2px solid #52647c;
  border-radius:12px;padding:13px;text-align:center;
}
.cell h3{margin:4px 0 9px}
.bars{
  height:100px;display:flex;justify-content:center;
  align-items:center;width:100%;max-width:210px;
  margin:10px auto;
  background:repeating-linear-gradient(90deg,#8190a5 0 5px,transparent 5px 22px);
  border-bottom:5px solid #8190a5;
}
.prisoner{font-size:48px;filter:drop-shadow(0 3px 2px #111)}
.cell small{color:#c3cede}
.choice{display:flex;gap:10px;margin-top:12px}
button,select{
  border:0;border-radius:9px;padding:12px 13px;
  font-size:14px;font-weight:bold;
}
button{cursor:pointer;transition:.15s}
button:hover{filter:brightness(1.12);transform:translateY(-1px)}
button:disabled{opacity:.4;cursor:not-allowed;transform:none}
.silent{background:#4c9d85;color:white;flex:1}
.confess{background:#d46b60;color:white;flex:1}
.primary{background:#f5c66b;color:#182234;width:100%;margin-top:12px}
.secondary{background:#43536b;color:white}
select{
  width:100%;background:#101b2b;color:white;
  border:1px solid #52647c;margin-top:7px;
}
.result{
  text-align:center;padding:15px;background:#111d2d;
  border-radius:12px;margin-top:13px;min-height:75px;
  line-height:1.5;
}
.result strong{color:#f5c66b}
.stats{display:grid;grid-template-columns:1fr 1fr;gap:10px;margin-top:12px}
.stat{background:#27364a;padding:12px;border-radius:10px;text-align:center}
.stat b{display:block;font-size:23px;color:#f5c66b;margin-top:5px}
.matrix{
  display:grid;grid-template-columns:1fr 1fr 1fr;
  gap:5px;text-align:center;font-size:13px;
}
.matrix div{padding:11px 5px;border-radius:7px;background:#29394e}
.matrix .head{background:#40536d;font-weight:bold}
.matrix .equilibrium{border:2px solid #f5c66b;background:#574b2e}
.history{display:flex;flex-wrap:wrap;gap:7px;margin-top:10px}
.round{background:#33445b;border-radius:8px;padding:8px;font-size:12px}
.hidden{display:none}
@media(max-width:600px){
  .prisons{grid-template-columns:1fr}
  .matrix{font-size:11px}
  .matrix div{padding:8px 3px}
}
</style>
</head>

<body>

<header>
  <h1>🔐 THE PRISONER'S DILEMMA</h1>
  <p>Two prisoners. Two choices. One strategic dilemma.</p>
</header>

<div class="container">

<!-- RULES SECTION -->
<section class="panel" id="rulesPanel">
  <h2>📜 Rules & Instructions</h2>

  <div class="rules">
    <h3>1. The Situation</h3>
    <ul>
      <li>Two prisoners have been arrested and are questioned separately.</li>
      <li>Prisoner A is you. Prisoner B is the computer.</li>
      <li>They cannot communicate or see each other's decision before choosing.</li>
    </ul>
  </div>

  <div class="rules">
    <h3>2. Your Two Choices</h3>
    <ul>
      <li>🤐 <b>Stay Silent:</b> Do not betray the other prisoner.</li>
      <li>🗣️ <b>Confess:</b> Betray the other prisoner and cooperate with the police.</li>
    </ul>
  </div>

  <div class="rules">
    <h3>3. The Sentence System</h3>
    <p>The sentence depends on the decisions made by BOTH prisoners.
    A lower sentence is better.</p>

    <div class="matrix">
      <div class="head">Your choice / B's choice</div>
      <div class="head">B: Silent</div>
      <div class="head">B: Confess</div>

      <div class="head">A: Silent</div>
      <div>1 year / 1 year</div>
      <div>5 years / 0 years</div>

      <div class="head">A: Confess</div>
      <div>0 years / 5 years</div>
      <div class="equilibrium">3 years / 3 years</div>
    </div>
    <p class="note">Each cell shows your sentence first and the computer's sentence second.</p>
  </div>

  <div class="rules">
    <h3>4. How to Play</h3>
    <ul>
      <li>Play five rounds.</li>
      <li>Choose Silent or Confess in every round.</li>
      <li>The computer responds according to its selected strategy.</li>
      <li>Your sentences are added together across all five rounds.</li>
      <li>You can restart to try a different computer strategy.</li>
    </ul>
  </div>

  <div class="rules">
    <h3>5. Your Mission</h3>
    <p>Discover why both prisoners confessing is a Nash Equilibrium,
    even though both would receive a lower sentence if they both stayed silent.</p>
  </div>

  <button class="primary" onclick="startExperiment()">
    Start Experiment →
  </button>
</section>

<!-- GAME AREA -->
<div id="gameArea" class="hidden">

  <section class="panel">
    <h2>🏛️ Inside the Prison</h2>
    <div class="prisons">

      <div class="cell">
        <h3>Prisoner A — You</h3>
        <div class="bars"><div class="prisoner">🧍</div></div>
        <small>Choose your decision</small>
        <div class="choice">
          <button class="silent" onclick="choose('silent')">🤐 Stay Silent</button>
          <button class="confess" onclick="choose('confess')">🗣️ Confess</button>
        </div>
      </div>

      <div class="cell">
        <h3>Prisoner B — Computer</h3>
        <div class="bars"><div class="prisoner">🧍</div></div>
        <small id="computerStatus">Waiting for your decision...</small>
        <div class="result" id="computerChoice">Decision hidden</div>
      </div>

    </div>
  </section>

  <section class="panel">
    <h2>🎮 Choose Your Opponent</h2>
    <label for="strategy">How should Prisoner B behave?</label>
    <select id="strategy">
      <option value="strategic">Strategic — chooses the best response</option>
      <option value="silent">Always stays silent</option>
      <option value="confess">Always confesses</option>
      <option value="copy">Copies your previous decision</option>
      <option value="random">Makes a random decision</option>
    </select>

    <p class="note">
      Try different opponents. Can you predict their decisions and reduce your sentence?
    </p>

    <div class="stats">
      <div class="stat">Your total sentence<b id="aTotal">0 years</b></div>
      <div class="stat">Computer's total sentence<b id="bTotal">0 years</b></div>
    </div>
    <p class="note" id="roundInfo">Round 1 of 5</p>
  </section>

  <section class="panel">
    <h2>⚖️ What Happened?</h2>
    <div class="result" id="result">
      Make your first decision to reveal the outcome.
    </div>
    <button class="primary" id="nextBtn" onclick="nextRound()" disabled>
      Next Round →
    </button>
    <button class="secondary" style="width:100%;margin-top:9px" onclick="resetGame()">
      ↻ Restart Experiment
    </button>
    <div class="history" id="history"></div>
  </section>

  <section class="panel">
    <h2>📊 The Outcome Table</h2>
    <p class="note">The first number is your sentence; the second is the computer's sentence.</p>
    <div class="matrix">
      <div class="head">Your choice / B's choice</div>
      <div class="head">B: Silent</div>
      <div class="head">B: Confess</div>

      <div class="head">A: Silent</div>
      <div>1 year / 1 year</div>
      <div>5 years / 0 years</div>

      <div class="head">A: Confess</div>
      <div>0 years / 5 years</div>
      <div class="equilibrium">3 years / 3 years<br>⭐ Equilibrium</div>
    </div>
  </section>

  <section class="panel">
    <h2>💡 Discover Nash Equilibrium</h2>
    <div id="discovery">
      <p class="note">Make a decision to discover the stable outcome.</p>
    </div>
  </section>

</div>
</div>

<script>
let round = 1;
let totalA = 0;
let totalB = 0;
let previousA = null;
let waiting = false;
let started = false;

const MAX_ROUNDS = 5;

function startExperiment(){
  started = true;
  document.getElementById("rulesPanel").classList.add("hidden");
  document.getElementById("gameArea").classList.remove("hidden");
}

function getSentences(a,b){
  if(a === "silent" && b === "silent") return [1,1];
  if(a === "silent" && b === "confess") return [5,0];
  if(a === "confess" && b === "silent") return [0,5];
  return [3,3];
}

function getComputerChoice(a){
  const strategy = document.getElementById("strategy").value;

  if(strategy === "silent") return "silent";
  if(strategy === "confess") return "confess";
  if(strategy === "copy") return previousA || "silent";
  if(strategy === "random")
    return Math.random() < 0.5 ? "silent" : "confess";

  // Confessing gives the computer a lower sentence
  // regardless of whether the player stays silent or confesses.
  return "confess";
}

function choose(a){
  if(waiting || round > MAX_ROUNDS) return;

  const b = getComputerChoice(a);
  const [sentenceA,sentenceB] = getSentences(a,b);

  totalA += sentenceA;
  totalB += sentenceB;
  previousA = a;
  waiting = true;

  document.getElementById("computerStatus").textContent =
    "Decision revealed!";
  document.getElementById("computerChoice").innerHTML =
    b === "silent" ? "🤐 Stayed Silent" : "🗣️ Confessed";

  document.getElementById("aTotal").textContent = totalA + " years";
  document.getElementById("bTotal").textContent = totalB + " years";

  document.getElementById("result").innerHTML =
    `<strong>Round ${round} Result</strong><br><br>
    You: ${label(a)} — ${sentenceA} year(s)<br>
    Prisoner B: ${label(b)} — ${sentenceB} year(s)<br><br>
    ${explain(a,b)}`;

  document.getElementById("history").innerHTML +=
    `<div class="round">Round ${round}<br>
    A: ${label(a)}<br>B: ${label(b)}<br>
    ${sentenceA} / ${sentenceB} years</div>`;

  document.getElementById("nextBtn").disabled = false;
  updateDiscovery(a,b);
}

function label(choice){
  return choice === "silent" ? "Silent" : "Confess";
}

function explain(a,b){
  if(a === "silent" && b === "silent")
    return "Both trusted each other. You both received only 1 year.";
  if(a === "silent" && b === "confess")
    return "You stayed silent, but B confessed. You received the heavier sentence.";
  if(a === "confess" && b === "silent")
    return "You confessed while B stayed silent. You went free.";
  return "Both confessed. Neither can improve their sentence by changing their decision alone.";
}

function updateDiscovery(a,b){
  const area = document.getElementById("discovery");

  if(a === "confess" && b === "confess"){
    area.innerHTML = `
      <p><strong>⭐ You reached Nash Equilibrium!</strong></p>
      <p class="note">
      Both prisoners confessed. If either one changes their decision alone
      and stays silent, their sentence rises from 3 to 5 years.
      Neither has an incentive to change their choice individually.
      </p>
      <p class="note">
      This is a stable outcome, even though both could have received
      just 1 year each if they had both stayed silent.
      </p>`;
  } else if(a === "silent" && b === "silent"){
    area.innerHTML = `
      <p><strong>🤝 Both prisoners cooperated!</strong></p>
      <p class="note">
      This is the better joint outcome: only 1 year each.
      But if you knew B would stay silent, you could get an even better
      result by confessing.
      </p>`;
  } else {
    area.innerHTML = `
      <p><strong>🔎 Think about your next move.</strong></p>
      <p class="note">
      Compare your sentence with the alternative choice.
      Would changing your decision help if the other prisoner's
      decision stayed exactly the same?
      </p>`;
  }
}

function nextRound(){
  if(!waiting) return;

  if(round === MAX_ROUNDS){
    document.getElementById("result").innerHTML +=
      `<br><br><strong>🏁 Experiment complete!</strong><br>
      Your total: ${totalA} years. Computer total: ${totalB} years.`;
    document.getElementById("nextBtn").disabled = true;
    document.getElementById("roundInfo").textContent = "Experiment finished";
    return;
  }

  round++;
  waiting = false;

  document.getElementById("roundInfo").textContent =
    "Round " + round + " of " + MAX_ROUNDS;
  document.getElementById("computerStatus").textContent =
    "Waiting for your decision...";
  document.getElementById("computerChoice").textContent =
    "Decision hidden";
  document.getElementById("result").textContent =
    "Choose again. Will you cooperate or confess?";
  document.getElementById("nextBtn").disabled = true;
}

function resetGame(){
  round = 1;
  totalA = 0;
  totalB = 0;
  previousA = null;
  waiting = false;

  document.getElementById("aTotal").textContent = "0 years";
  document.getElementById("bTotal").textContent = "0 years";
  document.getElementById("roundInfo").textContent = "Round 1 of 5";
  document.getElementById("computerStatus").textContent =
    "Waiting for your decision...";
  document.getElementById("computerChoice").textContent =
    "Decision hidden";
  document.getElementById("result").textContent =
    "Make your first decision to reveal the outcome.";
  document.getElementById("discovery").innerHTML =
    `<p class="note">Make a decision to begin discovering Nash Equilibrium.</p>`;
  document.getElementById("history").innerHTML = "";
  document.getElementById("nextBtn").disabled = true;
}
</script>

</body>
</html>
