# Ex07 Smiley Drawing using HTML5 Canvas
## Date: 05-12-2026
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
paint.html

<html>
    <head>
        <title>Drawing App</title>
        <link rel="stylesheet" href="paint.css">

    </head>
    <body>
        <canvas id="myCanvas" width="600" height="450"></canvas>
        <script src="paint.js"></script>
    </body>
</html>

paint.css

canvas{
    border: 10px solid black;
    margin: 70px 430px;
    
}

paint.js

var c=document.getElementById("myCanvas");
var ctx=c.getContext("2d");
ctx.beginPath();
ctx.arc(300,225,120,0,2*Math.PI);
ctx.strokeStyle="black";
ctx.lineWidth= 5;
ctx.fillStyle="gold";
ctx.fill();
ctx.stroke();
ctx.beginPath();
ctx.arc(240,180,60,0,Math.PI);
ctx.strokeStyle="black";
ctx.lineWidth= 5;
ctx.fillStyle="black";
ctx.fill();
ctx.stroke();
ctx.beginPath();
ctx.arc(360,180,60,0,Math.PI);
ctx.strokeStyle="black";
ctx.lineWidth= 5;
ctx.fillStyle="black";
ctx.fill();
ctx.stroke();
ctx.beginPath();
ctx.arc(300,280,20,Math.PI/6,5*Math.PI/6);
ctx.strokeStyle="black";
ctx.lineWidth= 7;
ctx.stroke();
ctx.beginPath();
ctx.moveTo(177, 175);
ctx.lineTo(423, 175);
ctx.lineWidth= 10;
ctx.stroke();
ctx.font="30px TimesNewRoman";
ctx.fillText("Therunan T - 26019307",160,400);




```


## OUTPUT

![alt text](image.png)

## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
