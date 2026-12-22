# Mind-Vault
An app where you can learn new things everyday 

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#091426">
<title>MindVault</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#091426;color:#edf3ff;font-family:Arial,sans-serif}
header{padding:24px 20px;background:#101f37}
.logo{font-size:25px;font-weight:bold;color:#8ebaff}
header p{color:#9eafc9;margin-bottom:0}
main{padding:20px;max-width:750px;margin:auto}
h2{margin-top:28px}
.card{background:#142640;border:1px solid #263d5d;border-radius:16px;padding:18px;margin:12px 0}
button{background:#467fca;color:white;border:0;padding:12px 16px;border-radius:10px;margin:5px 4px 5px 0;font-weight:bold}
button:active{opacity:.7}
input,textarea{width:100%;padding:13px;border-radius:10px;border:1px solid #38506f;background:#0d1b30;color:white;margin:8px 0}
.small{color:#9eafc9;font-size:13px}
.progress{background:#263b55;height:9px;border-radius:10px;overflow:hidden}
.progress div{height:100%;background:#79b7ff;width:0}
nav{display:flex;gap:7px;overflow:auto;padding:12px 0;position:sticky;top:0;background:#091426}
nav button{white-space:nowrap}
.lesson{border-bottom:1px solid #30435e;padding:12px 0}
</style>
</head>
<body>
<header>
<div class="logo">✦ MindVault</div>
<p>Your daily destination for knowledge.</p>
</header>
<main>
<nav>
<button onclick="show('home')">Home</button>
<button onclick="show('discover')">Discover</button>
<button onclick="show('paths')">Learning paths</button>
<button onclick="show('cards')">Flashcards</button>
<button onclick="show('notes')">Notes</button>
<button onclick="show('progress')">Progress</button>
</nav>
<div id="app"></div>
</main>
<script>
const subjects=["Psychology","Business","Science","History","Relationships","Technology","Philosophy","Finance","Leadership","Nature","Space","Art & Creativity"];
const lessons=[
["Psychology","Understanding habits","Habits become easier when a behavior is connected to a consistent cue. Repeating a small action in the same context can help make it automatic.","Start small and connect new habits to existing routines."],
["Business","The value proposition","A value proposition explains the problem a product solves, who it helps, and why someone might choose it.","Good businesses solve real problems."],
["Science","The scientific method","Science uses observations, testable explanations, experiments, and evidence to improve our understanding of the world.","Evidence matters more than assumptions."],
["History","Learning from history","Studying history helps us understand how decisions, institutions, and events shape the present.","Context helps explain change."],
["Relationships","Active listening","Active listening means giving someone your attention, checking your understanding, and responding thoughtfully.","Understanding comes before responding."],
["Technology","How algorithms work","An algorithm is a set of steps used to solve a problem or complete a task. Algorithms help power search, recommendations, and software.","Clear steps help solve complex problems."],
["Philosophy","Critical thinking","Critical thinking means examining reasons and evidence before accepting a conclusion.","Ask what supports a claim."],
["Finance","Compound interest","Compound interest means earning interest on both the original amount and previously accumulated interest.","Time can make compounding powerful."],
["Leadership","Leading with empathy","Empathetic leadership considers how decisions affect people while still maintaining clear goals and responsibilities.","People and outcomes both matter."],
["Nature","Ecosystems","An ecosystem includes living organisms and the nonliving environment interacting together.","Nature is interconnected."],
["Space","Our solar system","The solar system includes the Sun, planets, moons, dwarf planets, asteroids, and comets.","Gravity connects the solar system."],
["Art & Creativity","Creative thinking","Creative thinking combines curiosity, experimentation, and the willingness to explore different possibilities.","Experimentation helps ideas develop."]
];
const questions=[
["Which is an example of active listening?",["Interrupting","Checking your understanding","Changing the subject"],1],
["What does a value proposition explain?",["A product's value to customers","A company's office location","The owner's hobbies"],0],
["What is compound interest?",["A fixed fee","Interest on accumulated interest","A type of tax"],1]
];
let completed=JSON.parse(localStorage.getItem("completed")||"[]");
let savedNotes=localStorage.getItem("notes")||"";
let streak=Number(localStorage.getItem("streak")||0);
let lastVisit=localStorage.getItem("lastVisit")||"";
const today=new Date().toDateString();
if(lastVisit!==today){streak=lastVisit?streak+1:1;localStorage.setItem("streak",streak);localStorage.setItem("lastVisit",today)}
function show(page){
let a=document.getElementById("app");
if(page==="home"){
a.innerHTML=`<div class="card"><p class="small">YOUR LEARNING SPACE</p><h1>Welcome to MindVault.</h1><p>Small discoveries. Bigger understanding.</p><h2>🔥 ${streak} day streak</h2><p>${completed.length} of ${lessons.length} lessons completed</p><div class="progress"><div style="width:${completed.length/lessons.length*100}%"></div></div><button onclick="show('discover')">Start learning →</button></div><h2>Today's discovery</h2>${lessonCard(0)}<h2>Explore subjects</h2>${subjects.map(s=>`<button onclick="subject('${s}')">${s}</button>`).join("")}`;
}
if(page==="discover"){
a.innerHTML=`<h1>Discover</h1><input id="search" placeholder="Search lessons or subjects..." oninput="filterLessons()"><div id="results">${lessons.map((l,i)=>lessonCard(i)).join("")}</div>`;
}
if(page==="paths"){
a.innerHTML=`<h1>Learning paths</h1><div class="card"><h3>Business Foundations</h3><p>Explore business concepts, finance, and leadership.</p><p>1. Value propositions</p><p>2. Compound interest</p><p>3. Empathetic leadership</p><button onclick="openLesson(1)">Begin path</button></div><div class="card"><h3>Understanding People</h3><p>Psychology, relationships, and critical thinking.</p><button onclick="openLesson(0)">Begin path</button></div>`;
}
if(page==="cards"){
a.innerHTML=`<h1>Flashcards</h1><p class="small">Tap a card to reveal its answer.</p><div id="flash" class="card" onclick="this.innerHTML=this.dataset.answer" data-answer="A value proposition explains the value a product offers its customers."><h2>What is a value proposition?</h2><p>Tap to reveal answer</p></div><div class="card" onclick="this.innerHTML='Interest earned on both the original amount and accumulated interest.'"><h2>What is compound interest?</h2><p>Tap to reveal answer</p></div><div class="card" onclick="this.innerHTML='Giving someone attention and checking your understanding.'"><h2>What is active listening?</h2><p>Tap to reveal answer</p></div>`;
}
if(page==="notes"){
a.innerHTML=`<h1>My notes</h1><p>Keep your ideas and discoveries together.</p><textarea id="notes" rows="10" placeholder="Write your thoughts...">${savedNotes}</textarea><button onclick="saveNotes()">Save notes</button><p id="noteStatus" class="small"></p>`;
}
if(page==="progress"){
a.innerHTML=`<h1>Your progress</h1><div class="card"><h2>🔥 ${streak} day streak</h2><h2>${completed.length}/${lessons.length}</h2><p>Lessons completed</p><div class="progress"><div style="width:${completed.length/lessons.length*100}%"></div></div></div><h2>Completed lessons</h2>${completed.map(i=>`<p>✓ ${lessons[i][1]}</p>`).join("")||"<p class='small'>Your journey starts here.</p>"}`;
}
}
function lessonCard(i){return `<div class="card"><p class="small">${lessons[i][0]}</p><h3>${lessons[i][1]}</h3><p>${lessons[i][2].slice(0,100)}...</p><button onclick="openLesson(${i})">Read lesson</button></div>`}
function openLesson(i){
let l=lessons[i];
document.getElementById("app").innerHTML=`<button onclick="show('discover')">← Back</button><p class="small">${l[0]}</p><h1>${l[1]}</h1><div class="card"><p>${l[2]}</p><h3>Key takeaway</h3><p>${l[3]}</p></div><button onclick="complete(${i})">${completed.includes(i)?"Completed ✓":"Mark complete"}</button><button onclick="quiz(${i})">Take a quiz</button>`;
}
function complete(i){if(!completed.includes(i)){completed.push(i);localStorage.setItem("completed",JSON.stringify(completed))}openLesson(i)}
function subject(s){document.getElementById("app").innerHTML=`<h1>${s}</h1>${lessons.map((l,i)=>l[0]===s?lessonCard(i):"").join("")}`}
function filterLessons(){let q=document.getElementById("search").value.toLowerCase();document.getElementById("results").innerHTML=lessons.map((l,i)=>l.join(" ").toLowerCase().includes(q)?lessonCard(i):"").join("")}
function quiz(i){
let q=questions[i%questions.length];
document.getElementById("app").innerHTML=`<button onclick="openLesson(${i})">← Back</button><h1>Quick knowledge check</h1><div class="card"><h3>${q[0]}</h3>${q[1].map((v,n)=>`<p><button onclick="checkAnswer(${i},${n})">${v}</button></p>`).join("")}<p id="feedback"></p></div>`;
}
function checkAnswer(i,n){let q=questions[i%questions.length];document.getElementById("feedback").innerText=n===q[2]?"Correct! Great work.":"Not quite. Review the lesson and try again."}
function saveNotes(){savedNotes=document.getElementById("notes").value;localStorage.setItem("notes",savedNotes);document.getElementById("noteStatus").innerText="Saved on this device ✓"}
show("home");
</script>
</body>
</html>
  Add MindVault first version.
