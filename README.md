# Ex.06 Design of a Standard Calculator
## Date:08 December 2026

## AIM:
To design a web application for a standard calculator with minimum five operations using JavaScript.

## DESIGN STEPS:

### Step 1:
Clone the github repository and create Django admin interface.

### Step 2:
Change settings.py file to allow request from all hosts.

### Step 3:
Use CSS for creating attractive colors.

### Step 4:
Write JavaScript program for implementing five different operations.

### Step 5:
Validate the HTML and CSS code.

### Step 6:
Publish the website in Localhost.

## PROGRAM :
```
calc.html

<html>
    <head>
        <title>Simple Calculator</title>
        <link rel="stylesheet" href="calc.css">
        <script src="calc.js"></script>
    </head>

    <body>
        <h1>Anli Jovita C(26008892)</h1>
        <div class="cal">
        <h2 align="center">Calculator</h2>

        <input type="text" id="display" readonly>

        <br>

        <button onclick="append('7')">7</button>
        <button onclick="append('8')">8</button>
        <button onclick="append('9')">9</button>
        <button onclick="append('/')">/</button>

        <br>

        <button onclick="append('4')">4</button>
        <button onclick="append('5')">5</button>
        <button onclick="append('6')">6</button>
        <button onclick="append('*')">*</button>

        <br>

        <button onclick="append('1')">1</button>
        <button onclick="append('2')">2</button>
        <button onclick="append('3')">3</button>
        <button onclick="append('-')">-</button>

        <br>

        <button onclick="ALLclear()">Ac</button>
        <button onclick="append('0')">0</button>
        <button onclick="result()">=</button>
        <button onclick="append('+')">+</button>
    </div>
    </body>
</html>

calc.css



        .cal 
        {
            border: 2px solid seashell;
            background:linear-gradient(45deg,skyblue,lightpink);
            width: 190px;
            padding: 15px;
            border-radius: 10px;
            
        }

        button 
        {
            width: 20%;
            padding: 10px;
            border-radius: 50%;
            border: 1px solid grey;
            background: gainsboro;
            box-shadow: 1px 3px rgb(229, 244, 244);
            
        }

clac.js

        function append(x) 
        {
           document.getElementById("display").value+=x;
        }

        function result() 
        {
            var expr = document.getElementById("display").value;
            document.getElementById("display").value = eval(expr);
        }

        function ALLclear() 
        {
            document.getElementById("display").value='';
        }
 
```

## OUTPUT:
![alt text](image.png)
## RESULT:
The program for designing a standard calculator using HTML, CSS and JavaScript is executed successfully.
