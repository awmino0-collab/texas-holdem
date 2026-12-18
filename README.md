# texas-holdem
Texas Holdem Poker Game

<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Texas Hold'em</title>
<style>
*{box-sizing:border-box}
body{
margin:0;background:#050d0b;color:white;
font-family:Arial,sans-serif;
min-height:100vh;padding:18px 12px;
}
header{
display:flex;justify-content:space-between;
align-items:center;margin-bottom:25px;
}
.balance{color:#39ff8b;font-weight:bold}
.table{
position:relative;margin:45px auto 30px;
width:min(94vw,420px);height:590px;
border:12px solid #252b2a;
border-radius:50%;
background:radial-gradient(ellipse,#17866b,#07533f 75%);
box-shadow:0 0 30px #21e99b55,inset 0 0 20px #0008;
}
.seat{
position:absolute;background:#111d1a;
border:1px solid #35e88c;
border-radius:12px;padding:8px;
font-size:12px;text-align:center;
min-width:85px;
}
.s1{top:-35px;left:50%;transform:translateX(-50%)}
.s2{top:22%;right:-28px}
.s3{bottom:22%;right:-28px}
.s4{bottom:-35px;left:50%;transform:translateX(-50%)}
.s5{bottom:22%;left:-28px}
.s6{top:22%;left:-28px}
.avatar{font-size:25px}
.cards{
display:flex;justify-content:center;
gap:5px;margin-top:35px;
}
.card{
background:white;color:#111;
width:48px;height:68px;border-radius:5px;
display:grid;place-items:center;
font-size:22px;font-weight:bold;
}
.red{color:#e22}
.pot{text-align:center;margin-top:75px;color:#fff}
.controls{
display:grid;grid-template-columns:repeat(3,1fr);
gap:9px;max-width:430px;margin:auto;
}
button{
border:0;border-radius:10px;padding:15px 5px;
background:#19db77;color:#001b10;
font-weight:bold;font-size:14px;
}
button.dark{background:#26332e;color:white}
button:active{opacity:.7}
.status{text-align:center;color:#39ff8b;margin:20px}
</style>
</head>
<body>
<header>
<strong>♠ TEXAS HOLD'EM</strong>
<span class="balance">10,000 CHIPS</span>
</header>

<div class="table">
<div class="seat s1"><div class="avatar">👤</div>Player 1<br>10,000</div>
<div class="seat s2"><div class="avatar">😎</div>Player 2<br>10,000</div>
<div class="seat s3"><div class="avatar">👨</div>Player 3<br>10,000</div>
<div class="seat s4"><div class="avatar">🧑</div>Player 4<br>10,000</div>
<div class="seat s5"><div class="avatar">👩</div>Player 5<br>10,000</div>
<div class="seat s6"><div class="avatar">👤</div>Player 6<br>10,000</div>

<div class="pot">POT<br><strong>2,000</strong> 🪙</div>

<div class="cards">
<div class="card red">6♦</div>
<div class="card red">8♥</div>
<div class="card">J♠</div>
<div class="card red">2♦</div>
<div class="card">A♣</div>
</div>
</div>

<div class="status" id="status">نوبت بازیکن شماست</div>

<div class="controls">
<button onclick="act('Fold')">Fold</button>
<button class="dark" onclick="act('Check')">Check</button>
<button onclick="act('Call')">Call</button>
<button class="dark" onclick="act('Raise')">Raise</button>
<button onclick="act('All-in')">All-in</button>
<button class="dark" onclick="winner()">انتخاب برنده</button>
</div>

<script>
function act(action){
document.getElementById('status').textContent=
'عملیات انتخاب‌شده: '+action;
}
function winner(){
let name=prompt('نام بازیکن برنده را وارد کنید:');
if(name){
document.getElementById('status').textContent=
'برنده دستی: '+name;
}
}
</script>
</body>
</html>
