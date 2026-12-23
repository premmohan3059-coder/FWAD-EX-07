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
~~~
<!DOCTYPE html>
<html>
<head>
    <title>Drawing Application</title>

    <style>
        body {
            font-family: Arial;
            text-align: center;
            background-color: lightblue;
        }

        h1 {
            color: darkblue;
        }

        .tools {
            margin: 20px;
        }

        button {
            padding: 8px;
            background-color: blue;
            color: white;
            border: none;
            cursor: pointer;
        }

        canvas {
            background-color: white;
            border: 2px solid black;
        }
    </style>
</head>

<body>

    <h1>My Drawing Application</h1>

    <div class="tools">

        <label>Select Shape:</label>

        <select id="shape">
            <option value="pen">Free Draw</option>
            <option value="line">Line</option>
            <option value="rectangle">Rectangle</option>
            <option value="circle">Circle</option>
            <option value="eraser">Eraser</option>
        </select>

        <label>Color:</label>
        <input type="color" id="color">

        <label>Line Width:</label>
        <input type="range" id="width" min="1" max="20" value="3">

        <button onclick="clearCanvas()">Clear Canvas</button>

    </div>

    <canvas id="canvas" width="800" height="450"></canvas>

    <script>

        var canvas = document.getElementById("canvas");
        var ctx = canvas.getContext("2d");

        var drawing = false;
        var x, y;

        canvas.onmousedown = function(e) {
            drawing = true;

            x = e.offsetX;
            y = e.offsetY;

            ctx.beginPath();
            ctx.moveTo(x, y);
        };

        canvas.onmousemove = function(e) {

            if (drawing == false) {
                return;
            }

            var shape = document.getElementById("shape").value;

            if (shape == "pen" || shape == "eraser") {

                if (shape == "eraser") {
                    ctx.strokeStyle = "white";
                } else {
                    ctx.strokeStyle = document.getElementById("color").value;
                }

                ctx.lineWidth = document.getElementById("width").value;

                ctx.lineTo(e.offsetX, e.offsetY);
                ctx.stroke();
            }
        };

        canvas.onmouseup = function(e) {

            if (drawing == false) {
                return;
            }

            var shape = document.getElementById("shape").value;

            ctx.strokeStyle = document.getElementById("color").value;
            ctx.lineWidth = document.getElementById("width").value;

            if (shape == "line") {

                ctx.beginPath();
                ctx.moveTo(x, y);
                ctx.lineTo(e.offsetX, e.offsetY);
                ctx.stroke();

            }

            else if (shape == "rectangle") {

                ctx.strokeRect(x, y, e.offsetX - x, e.offsetY - y);

            }

            else if (shape == "circle") {

                var radius = Math.sqrt(
                    (e.offsetX - x) * (e.offsetX - x) +
                    (e.offsetY - y) * (e.offsetY - y)
                );

                ctx.beginPath();
                ctx.arc(x, y, radius, 0, 2 * Math.PI);
                ctx.stroke();

            }

            drawing = false;
        };

        canvas.onmouseleave = function() {
            drawing = false;
        };

        function clearCanvas() {

            ctx.clearRect(0, 0, canvas.width, canvas.height);

        }

    </script>

</body>
</html>
~~~
OUTPUT
<img width="1257" height="756" alt="Screenshot 2026-12-23 104029" src="https://github.com/user-attachments/assets/b15fc673-4129-4736-9086-db11c8e93821" />


RESULT
Thus the program for creating different shapes using HTML5 Canvas graphics is successfully executed.
