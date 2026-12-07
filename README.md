# Ex07 Smiley Drawing using HTML5 Canvas
## Date:07-12-2026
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
smiley.html
<html>
    <head>
        <title>smile</title>
        <link href="smile.css" rel="stylesheet">
    </head>
    <body>
        <h1>Govarthan.P</h1>
        <h2>26014378</h2>
        <canvas id="kl" width="10000" height="5000"></canvas>
        <script>
            var i = document.getElementById("kl");
            var j = i.getContext('2d')
            j.beginPath();
            j.arc(750,200,150,0,2*Math.PI);
            j.fillStyle="red";
            j.strokeStyle="yellow";
            j.linewidth=3;
            j.fill();
            j.stroke();
            j.beginPath();
            j.arc(830,170,20,0,2*Math.PI);
            j.fillStyle="black";
            j.fill();
            j.stroke();
            j.beginPath();
            j.arc(670,170,20,0,2*Math.PI);
            j.fillStyle="black";
            j.fill();
            j.stroke();
            j.beginPath();
            j.arc(750,220,90,0,Math.PI);
            j.stroke();
            j.beginPath();
        </script> 
    </body>
</html>

smile.css
h1{
    text-align: center;
}
h2{
    text-align: center;
}

```


## OUTPUT
![alt text](<Screenshot (62).png>)
![alt text](<Screenshot (63).png>)

## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
