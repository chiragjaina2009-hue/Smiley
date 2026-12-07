# Ex07 Smiley Drawing using HTML5 Canvas
## Date:3/11/2026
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
```
function drawSmiley(s) {
    var radius = Math.hypot(
        s.x2 - s.x1,
        s.y2 - s.y1
    );

    var x = s.x1;
    var y = s.y1;

    // Draw face
    ctx.beginPath();
    ctx.arc(x, y, radius, 0, Math.PI * 2);
    ctx.fillStyle = "#ffdf4d";
    ctx.fill();
    ctx.stroke();

    // Draw eyes
    ctx.fillStyle = "#263238";
    ctx.beginPath();

    ctx.arc(
        x - radius * 0.35,
        y - radius * 0.20,
        radius * 0.075,
        0, Math.PI * 2
    );

    ctx.arc(
        x + radius * 0.35,
        y - radius * 0.20,
        radius * 0.075,
        0, Math.PI * 2
    );

    ctx.fill();

    // Draw smile
    ctx.beginPath();
    ctx.arc(
        x,
        y + radius * 0.02,
        radius * 0.48,
        0.18 * Math.PI,
        0.82 * Math.PI
    );

    ctx.stroke();
}
```

## OUTPUT
<img width="1200" height="850" alt="output_screenshot" src="https://github.com/user-attachments/assets/140ddd8e-acf9-4995-a879-b0c88c230ac2" />



## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
