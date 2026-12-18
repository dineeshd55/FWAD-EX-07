EX-07 JavaScript Drawing Application

AIM:

To design a web application to draw different Shapes using HTML5 Canvas and JavaScript.

DESIGN STEPS:

Step 1:
Create an HTML5 web page with a Canvas element for drawing the shapes.

Step 2:
Set the width and height of the Canvas and define its drawing area.

Step 3:
Use JavaScript to obtain the Canvas context and draw the circular face using the arc() method.

Step 4:
Use different colors and drawing methods to create the shapes.

Step 5:
Use CSS to create an attractive webpage and properly align the Canvas.

Step 6:
Validate the HTML and CSS code and execute the web application in Localhost.

PROGRAM

```javascript
const canvas = document.getElementById("myCanvas");
const ctx = canvas.getContext("2d");

// 1. Circular Smiley Face using arc()
// Face circle
ctx.beginPath();
ctx.arc(170, 200, 90, 0, Math.PI * 2);
ctx.fillStyle = "#fdd835";
ctx.fill();
ctx.lineWidth = 3;
ctx.strokeStyle = "#333333";
ctx.stroke();

// Left eye
ctx.beginPath();
ctx.arc(138, 175, 10, 0, Math.PI * 2);
ctx.fillStyle = "#222222";
ctx.fill();

// Right eye
ctx.beginPath();
ctx.arc(202, 175, 10, 0, Math.PI * 2);
ctx.fillStyle = "#222222";
ctx.fill();

// Smile arc
ctx.beginPath();
ctx.arc(170, 208, 48, 0.15 * Math.PI, 0.85 * Math.PI);
ctx.lineWidth = 4;
ctx.strokeStyle = "#222222";
ctx.stroke();

// 2. Rectangle using fillRect() and strokeRect()
ctx.fillStyle = "#4a90e2";
ctx.fillRect(340, 65, 130, 85);
ctx.lineWidth = 2;
ctx.strokeStyle = "#1f4e79";
ctx.strokeRect(340, 65, 130, 85);

// 3. Circle using arc()
ctx.beginPath();
ctx.arc(585, 108, 45, 0, Math.PI * 2);
ctx.fillStyle = "#e57373";
ctx.fill();
ctx.strokeStyle = "#8e2424";
ctx.stroke();

// 4. Triangle using moveTo() and lineTo()
ctx.beginPath();
ctx.moveTo(405, 225);
ctx.lineTo(470, 325);
ctx.lineTo(340, 325);
ctx.closePath();
ctx.fillStyle = "#66bb6a";
ctx.fill();
ctx.strokeStyle = "#2e7d32";
ctx.stroke();

// 5. Square using fillRect() and strokeRect()
ctx.fillStyle = "#ba68c8";
ctx.fillRect(535, 225, 100, 100);
ctx.strokeStyle = "#6a1b9a";
ctx.strokeRect(535, 225, 100, 100);

// Shape labels
ctx.fillStyle = "#333333";
ctx.font = "15px Arial";
ctx.textAlign = "center";
ctx.fillText("Circular Face (arc)", 170, 325);
ctx.fillText("Rectangle", 405, 175);
ctx.fillText("Circle", 585, 175);
ctx.fillText("Triangle", 405, 352);
ctx.fillText("Square", 585, 352);
```

OUTPUT

![Output](output.png)

RESULT
Thus the program for creating different shapes using HTML5 Canvas graphics is successfully executed.
