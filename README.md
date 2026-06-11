<!DOCTYPE html>
<html>
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>FIFA World Cup 2026 Voting</title>
<style>
body{font-family:Arial;background:#07111f;color:#fff;margin:0}
header{text-align:center;padding:20px;background:#0d1b2a}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(180px,1fr));gap:12px;padding:20px}
.card{background:#132238;padding:15px;border-radius:12px;text-align:center}
button{padding:8px 14px;border-radius:8px;border:none;cursor:pointer}
#leaderboard{padding:20px}
</style>
</head>
<body>
<header>
<h1>FIFA World Cup 2026 Fan Vote</h1>
<p>48-Team Ready Demo</p>
</header>
<div class="grid" id="teams"></div>
<div id="leaderboard"><h2>Leaderboard</h2><ol id="board"></ol></div>
<script>
const teams=[
"Argentina","Brazil","France","England","Spain","Portugal","Germany","Netherlands",
"Belgium","Croatia","Morocco","Japan","South Korea","Mexico","USA","Canada",
"Australia","Switzerland","Denmark","Norway","Sweden","Turkey","Qatar","Egypt"
];
let votes=JSON.parse(localStorage.getItem("fifaVotes")||"{}");
teams.forEach(t=>{
 if(!votes[t]) votes[t]=0;
 const d=document.createElement("div");
 d.className="card";
 d.innerHTML=`<h3>${t}</h3><p>Votes: <span id="${t}">${votes[t]}</span></p>
 <button onclick="vote('${t}')">Vote</button>`;
 teamsDiv.appendChild(d);
});
function vote(team){
 votes[team]++;
 localStorage.setItem("fifaVotes",JSON.stringify(votes));
 document.getElementById(team).textContent=votes[team];
 renderBoard();
}
function renderBoard(){
 board.innerHTML="";
 Object.entries(votes).sort((a,b)=>b[1]-a[1]).slice(0,10).forEach(v=>{
  const li=document.createElement("li");
  li.textContent=v[0]+" - "+v[1];
  board.appendChild(li);
 });
}
renderBoard();
</script>
</body>
</html>