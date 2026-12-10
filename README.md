# Ex07 Smiley Drawing using HTML5 Canvas
## Date: 18/11/26
## AIM:
To design a web application to draw a smiley face using HTML5 Canvas and JavaScript.
## DESIGN STEPS:
### Step 1:
Create an HTML5 web page with a Canvas element for drawing the smiley face.

### Step 2:
Set the width and height of the Canvas and define its drawing area.

### Step 3:
Use JavaScript to obtain the Canvas context and draw the circular face using the arc() method.

### Step 4:
Use different colors and drawing methods to create the face, eyes, nose and smiling mouth.

### Step 5:
Use CSS to create an attractive webpage and properly align the Canvas.

### Step 6:
Validate the HTML and CSS code and execute the web application in Localhost.

## PROGRAM
<!DOCTYPE html>
<html>
<head>
<title>Drawing App</title>
<style>
body{font-family:Arial; background:#f0f0f0; text-align:center;}
h1{color:#333;}
.toolbar{background:white; padding:10px; border-radius:10px; display:inline-block; margin:10px;}
canvas{background:white; border:2px solid #333; border-radius:10px; cursor:crosshair;}
button{padding:8px 15px; margin:3px; border:none; border-radius:5px; background:#6a5acd; color:white; cursor:pointer;}
button:hover{background:#483d8b;}
</style>
</head>
<body>
<h1>🎨 My Drawing App</h1>

<div class="toolbar">
  <label>Shape:</label>
  <select id="shape">
    <option value="free">Free Draw</option>
    <option value="line">Line</option>
    <option value="circle">Circle</option>
    <option value="rectangle">Rectangle</option>
  </select>

  <label>Color:</label>
  <input type="color" id="color" value="#000000">

  <label>Width:</label>
  <input type="range" id="width" min="1" max="20" value="3">

  <button onclick="clearCanvas()">Clear</button>
  <button onclick="erase()">Eraser</button>
</div>
<br>
<canvas id="canvas" width="800" height="450"></canvas>

<script>
let canvas = document.getElementById('canvas');
let ctx = canvas.getContext('2d');
let drawing = false, startX, startY, snapshot;

let shape = document.getElementById('shape');
let color = document.getElementById('color');
let width = document.getElementById('width');

canvas.addEventListener('mousedown', (e)=>{
  drawing = true;
  startX = e.offsetX; startY = e.offsetY;
  snapshot = ctx.getImageData(0,0,canvas.width,canvas.height);
  ctx.beginPath();
});

canvas.addEventListener('mousemove', (e)=>{
  if(!drawing) return;
  ctx.putImageData(snapshot,0,0);
  ctx.strokeStyle = color.value;
  ctx.lineWidth = width.value;
  ctx.lineCap = 'round';

  if(shape.value == 'free'){
    ctx.lineTo(e.offsetX, e.offsetY);
    ctx.stroke();
  } else if(shape.value == 'line'){
    ctx.beginPath(); ctx.moveTo(startX,startY); ctx.lineTo(e.offsetX,e.offsetY); ctx.stroke();
  } else if(shape.value == 'circle'){
    let r = Math.sqrt((e.offsetX-startX)**2 + (e.offsetY-startY)**2);
    ctx.beginPath(); ctx.arc(startX,startY,r,0,2*Math.PI); ctx.stroke();
  } else if(shape.value == 'rectangle'){
    ctx.strokeRect(startX,startY,e.offsetX-startX,e.offsetY-startY);
  }
});

canvas.addEventListener('mouseup', ()=>{ drawing=false; });

function clearCanvas(){ ctx.clearRect(0,0,canvas.width,canvas.height); }
function erase(){ color.value = '#ffffff'; }
</script>
</body>
</html>


## OUTPUT

<img width="1912" height="852" alt="Screenshot 2026-12-09 201108" src="https://github.com/user-attachments/assets/572d9712-ce3a-43aa-a70a-5bbe58ff1cb5" />


## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
