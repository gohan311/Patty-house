
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Patty house.com 🍕</title>

<style>
*{box-sizing:border-box}

body{
 margin:0;
 min-height:100vh;
 display:grid;
 place-items:center;
 padding:15px;
 font-family:Arial,sans-serif;
 text-align:center;
 color:#30213b;
 background:linear-gradient(135deg,#b8f3ff,#ffc8e5,#fff4a8);
}

.card{
 background:white;
 width:min(650px,100%);
 padding:25px;
 border-radius:25px;
 box-shadow:0 12px 30px #49356a44;
}

h1{font-size:clamp(30px,7vw,45px)}
h2{font-size:24px}

button{
 background:#ff75b7;
 border:0;
 border-radius:30px;
 padding:15px 25px;
 margin:10px;
 font-weight:bold;
 font-size:17px;
 cursor:pointer;
 box-shadow:0 5px #c94d8b;
}

button:active{
 transform:translateY(4px);
 box-shadow:none;
}

input[type=password]{
 padding:14px;
 border:2px solid #c7b6e8;
 border-radius:12px;
 font-size:17px;
 width:90%;
 max-width:350px;
}

.hidden{display:none!important}

.pizza{font-size:100px}

.toppings{
 display:flex;
 flex-wrap:wrap;
 justify-content:center;
 gap:12px;
}

.choice{
 background:#fff3c4;
 padding:12px;
 border-radius:12px;
}

.stage{
 background:linear-gradient(#b9eaff,#f8d8ff);
 border:3px dashed #b99be0;
 border-radius:20px;
 min-height:260px;
 display:grid;
 place-items:center;
 margin:20px 0;
 overflow:hidden;
}

.dopdop{
 width:min(230px,70%);
 border-radius:20px;
 box-shadow:0 8px 15px #0003;
}

.riding{
 animation:ride 2.5s infinite alternate ease-in-out;
}

@keyframes ride{
 from{transform:translateX(-100px) rotate(-5deg)}
 to{transform:translateX(100px) rotate(5deg)}
}

.box{
 font-size:100px;
 cursor:pointer;
 animation:bob 1s infinite alternate;
}

@keyframes bob{
 to{transform:translateY(-15px) rotate(5deg)}
}

.dancing{
 animation:dance .4s infinite alternate;
}

@keyframes dance{
 from{transform:rotate(-15deg) translateY(0)}
 to{transform:rotate(15deg) translateY(-15px)}
}

.party img{
 width:120px;
 margin:8px;
}

.error{color:red;font-weight:bold}
</style>
</head>

<body>
<div class="card">

<!-- PASSWORD -->
<section id="gate">
<h1>🍕 Patty house.com</h1>
<p>The most suspicious pizza shop!</p>
<h2>🔐 Enter gate password</h2>

<input id="password" type="password"
placeholder="Enter password">

<br>
<button onclick="unlock()">ENTER</button>
<p id="error" class="error"></p>
</section>

<!-- START -->
<section id="start" class="hidden">
<h1>Welcome to Patty house!</h1>
<div class="pizza">🍕</div>
<p>Ready for some delicious pizza?</p>
<button onclick="next('start','order')">
START ORDER
</button>
</section>

<!-- ORDER -->
<section id="order" class="hidden">
<h2>Build your pizza! 🍕</h2>
<div class="pizza">🍕</div>
<p>Choose your toppings:</p>

<div class="toppings">
<label class="choice">
<input type="checkbox" value="Nose"> 👃 Nose
</label>

<label class="choice">
<input type="checkbox" value="Cheese"> 🧀 Cheese
</label>

<label class="choice">
<input type="checkbox" value="Junior"> 🧒 Junior
</label>

<label class="choice">
<input type="checkbox" value="Burger"> 🍔 Burger
</label>
</div>

<p id="selected">Choose your toppings!</p>

<button onclick="order()">ORDER!</button>
</section>

<!-- DELIVERY -->
<section id="delivery" class="hidden">
<h2>🛵 YOUR PIZZA IS COMING!</h2>
<p>Dop Dop Yes Yes is riding to your house!</p>

<div class="stage">
<div>
<img src="dopdop.png" class="dopdop riding"
alt="Dop Dop Yes Yes">
<h2>🛵 DOP DOP DELIVERY!</h2>
</div>
</div>

<p>He is getting closer...</p>
<button onclick="next('delivery','box')">
CONTINUE
</button>
</section>

<!-- BOX -->
<section id="box" class="hidden">
<h2>Your pizza is ready………or not 👀</h2>
<p>Tap the box to open it!</p>

<div class="stage">
<div class="box" onclick="reveal()">📦</div>
</div>
</section>

<!-- PRANK -->
<section id="prank" class="hidden">
<h1>🤣 PRANK ENDED!</h1>
<h2>YOU GOT DOP DOP'D!</h2>

<div class="stage">
<div>
<div class="dancing" style="font-size:100px">
💩
</div>
<h2>SURPRISE!!!</h2>
<p>Best pizza ever... NOT!</p>
</div>
</div>

<h1>DOP DOP YES YES PARTY!</h1>

<div class="party">
<img src="dopdop.png" class="dancing"
alt="Dop Dop Yes Yes dancing">

<img src="dopdop.png" class="dancing"
alt="Dop Dop Yes Yes dancing">

<img src="dopdop.png" class="dancing"
alt="Dop Dop Yes Yes dancing">
</div>

<p>Thanks for ordering at Patty house.com!</p>

<button onclick="location.reload()">
PLAY AGAIN
</button>
</section>

</div>

<script>
const GATE_PASSWORD="GH24";

function unlock(){
 const entered=document.getElementById("password").value;

 if(entered===GATE_PASSWORD){
  next("gate","start");
 }else{
  document.getElementById("error").textContent=
  "WRONG PASSWORD! 😈";
 }
}

function next(from,to){
 document.getElementById(from).classList.add("hidden");
 document.getElementById(to).classList.remove("hidden");
}

function order(){
 const toppings=[
 ...document.querySelectorAll('#order input:checked')
 ].map(x=>x.value);

 document.getElementById("selected").textContent=
 toppings.length
 ? "Your toppings: "+toppings.join(", ")
 : "No toppings selected!";

 next("order","delivery");
}

function reveal(){
 next("box","prank");
}

document.getElementById("password").addEventListener(
 "keydown",function(e){
  if(e.key==="Enter")unlock();
 }
);
</script>

</body>
</html>
