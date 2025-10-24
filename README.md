<!DOCTYPE html>
<html lang="ar">
<head>
<meta charset="UTF-8">
<title>عجلة الرموز 6 ثواني قفزات صحيحة</title>
<style>
  body { display: flex; flex-direction: column; align-items: center; font-family: Arial, sans-serif; margin-top: 50px; background-color: #f9f9f9; }
  #wheel-container { position: relative; width: 350px; height: 350px; margin-bottom: 20px; }
  #wheel { width: 350px; height: 350px; border: 5px solid #333; border-radius: 50%; position: relative; background: #fff; transition: transform 0.1s linear; }
  .slot { position: absolute; width: 80px; height: 60px; text-align: center; line-height: 30px; font-weight: bold; border-radius: 10px; color: #fff; padding: 5px; }
  #arrow { position: absolute; top: -20px; left: 160px; width: 0; height: 0; border-left: 15px solid transparent; border-right: 15px solid transparent; border-bottom: 25px solid red; }
  #spinBtn { padding: 10px 20px; font-size: 16px; cursor: pointer; background-color: #28a745; color: #fff; border: none; border-radius: 5px; }
  #result { margin-top: 20px; font-size: 18px; font-weight: bold; }
</style>
</head>
<body>

<h2>عجلة الرموز 6 ثواني قفزات صحيحة</h2>
<div id="wheel-container">
    <div id="arrow"></div>
    <div id="wheel"></div>
</div>
<button id="spinBtn">دور العجلة</button>
<p id="result"></p>

<script>
const slots = [
  {symbol:"دجاجة", hours:"12:00"},
  {symbol:"طماطم", hours:"13:00 أو 14:00"},
  {symbol:"خروف", hours:"15:00"},
  {symbol:"فلفل أحمر", hours:"16:00 أو 17:00"},
  {symbol:"سمك", hours:"18:00"},
  {symbol:"جزر", hours:"19:00 أو 20:00"},
  {symbol:"دودة", hours:"21:00 أو 22:00"},
  {symbol:"خردل", hours:"23:00"}
];
const colors = ["#FF5733","#FFC300","#C70039","#900C3F","#2980B9","#27AE60","#8E44AD","#F39C12"];
const wheel = document.getElementById("wheel");
const numSlots = slots.length;
let spinning = false;

function drawWheel() {
    const centerX = 135;
    const centerY = 135;
    const radius = 120;
    for(let i=0; i<slots.length; i++) {
        const angle = ((i) * 360 / numSlots - 90) * Math.PI / 180;
        const x = centerX + radius * Math.cos(angle) - 40;
        const y = centerY + radius * Math.sin(angle) - 20;
        const slot = document.createElement("div");
        slot.className = "slot";
        slot.style.left = x + "px";
        slot.style.top = y + "px";
        slot.style.backgroundColor = colors[i];
        slot.innerHTML = slots[i].symbol + "<br><span style='font-size:12px'>" + slots[i].hours + "</span>";
        wheel.appendChild(slot);
    }
}

function spinWheel() {
    if (spinning) return;
    spinning = true;
    const totalJumps = 60; // 6 ثواني * 10 قفزات في الثانية
    const jumpDuration = 100; // ms لكل قفزة
    const randomFinalIndex = Math.floor(Math.random() * numSlots);
    let currentJump = 0;
    let currentRotation = 0;
    const jumpAngle = 360 / numSlots;

    const interval = setInterval(() => {
        currentRotation += jumpAngle;
        wheel.style.transform = `rotate(${currentRotation}deg)`;
        currentJump++;
        if (currentJump >= totalJumps) {
            clearInterval(interval);
            // ضبط التوقف النهائي بدقة
            const finalRotation = 360 * 5 + randomFinalIndex * jumpAngle; // 5 دورات كاملة + الخانة النهائية
            wheel.style.transition = "transform 1s ease-out";
            wheel.style.transform = `rotate(${finalRotation}deg)`;
            setTimeout(() => {
                document.getElementById("result").textContent = "رمز الفوز: " + slots[randomFinalIndex].symbol + " | ساعات: " + slots[randomFinalIndex].hours;
                spinning = false;
            }, 1000);
        }
    }, jumpDuration);
}

drawWheel();
document.getElementById("spinBtn").addEventListener("click", spinWheel);
</script>

</body>

</html>
