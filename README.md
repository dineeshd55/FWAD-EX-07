# FWAD-EX-07: Drawing Shapes with HTML5 Canvas

This project draws a circular smiley face, rectangle, circle, triangle, and square using the HTML5 Canvas API.

## Output

![Canvas shapes output](output.png)

## Run

Open `index.html` in a web browser.

## Source code

### `index.html`

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>HTML5 Canvas Shapes</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <div class="container">
        <h1>Drawing Shapes using HTML5 Canvas</h1>
        <p>Circular smiley face using arc() and geometric shapes in JavaScript</p>

        <canvas id="myCanvas" width="700" height="420">
            Your browser does not support the HTML5 canvas tag.
        </canvas>
    </div>

    <script src="script.js"></script>
</body>
</html>
```

### `style.css`

```css
body {
    margin: 0;
    padding: 30px;
    font-family: Arial, sans-serif;
    background-color: #f4f6f9;
    color: #333333;
    text-align: center;
}

.container {
    max-width: 760px;
    margin: 0 auto;
    background-color: #ffffff;
    padding: 24px;
    border: 1px solid #dddddd;
    border-radius: 10px;
}

h1 {
    margin-top: 0;
    margin-bottom: 8px;
    font-size: 24px;
    color: #2c3e50;
}

p {
    margin-top: 0;
    margin-bottom: 20px;
    font-size: 15px;
    color: #555555;
}

#myCanvas {
    display: block;
    margin: 0 auto;
    max-width: 100%;
    height: auto;
    background-color: #fafafa;
    border: 2px solid #2c3e50;
    border-radius: 6px;
}
```

### `script.js`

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
