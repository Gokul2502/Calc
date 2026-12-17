# Ex.06 Design of a Standard Calculator
## Date:17/12/2026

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
<html>
    <head>
        <title>MY CALCULATOR</title>
        <h1>GOKUL-26017366</h1>
    <script>
        function Append(x)
        {
            document.getElementById('t1').value+=x;
        }
        function Result()
        {
            var expr=document.getElementById('t1').value;
            document.getElementById('t1').value=eval(expr);
        }
        function AC()
        {
            document.getElementById('t1').value='';
        }
        function Clear()
        {
            document.getElementById('t1').value="";
        }

    </script>
    <style>
        .parent
        {
            border: 10px gold solid;
            width: 16%;
            padding: 10px;
        }
        button
        {
            border-radius: 7px;
        }
    </style>
    </head>
    <body>
        <div class="parent">
        <input type="text" id="t1" readonly>
        <br><br>
        <button onclick="Append('1')">1</button>
        <button onclick="Append('2')">2</button>
        <button onclick="Append('3')">3</button>
        <button onclick="Append('4')">4</button>
        <br>
        <button onclick="Append('5')">5</button>
        <button onclick="Append('6')">6</button>
        <button onclick="Append('7')">7</button>
        <button onclick="Append('8')">8</button>
        <br>
        <button onclick="Append('9')">9</button>
        <button onclick="Append('0')">0</button>
        <button onclick="Append('+')">+</button>
        <button onclick="Append('-')">-</button>
        <br>
        <button onclick="Append('*')">*</button>
        <button onclick="Append('/')">/</button>
        <button onclick="Result()">=</button>
        <button onclick="Clear()">AC</button>
    </body>
    <h2>My Calculator</h2>
</html>
```

## OUTPUT:
<img width="1916" height="1077" alt="Screenshot 2026-12-17 204343" src="https://github.com/user-attachments/assets/dd410b20-04f0-44d0-9350-b6e9b15437ef" />



## RESULT:
The program for designing a standard calculator using HTML, CSS and JavaScript is executed successfully.
