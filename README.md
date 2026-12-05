# Ex.No:06 JavaScript Calculator
## Date:05.12.2026
## AIM

To design and develop a simple calculator using HTML, CSS, and JavaScript to perform basic arithmetic operations such as addition, subtraction, multiplication, and division.

## ALGORITHM

1. Create an HTML page to design the calculator interface.
2. Create a display field to show the numbers and calculation results.
3. Create buttons for digits from 0 to 9 and arithmetic operators.
4. Use CSS to arrange and style the calculator buttons and display.
5. Write JavaScript functions to handle button clicks.
6. Store the entered numbers and operators in the calculator display.
7. Use JavaScript to evaluate the arithmetic expression.
8. Display the calculated result on the calculator screen.
9. Provide a clear button to reset the calculator.
10. Test the calculator with different arithmetic operations.

## PROGRAM
~~~
<!DOCTYPE html>
<html>
<head>
    <title>Calculator</title>
    <style>
        body {
            font-family: Arial;
            background: lightblue;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
        }

        .calculator {
            background: white;
            padding: 20px;
            border-radius: 15px;
            width: 260px;
        }

        input {
            width: 95%;
            height: 50px;
            font-size: 25px;
            margin-bottom: 10px;
            text-align: right;
        }

        button {
            width: 55px;
            height: 50px;
            margin: 3px;
            font-size: 20px;
            border: none;
            border-radius: 8px;
            background: lightgray;
        }

        button:hover {
            background: skyblue;
        }
    </style>
</head>

<body>

<div class="calculator">
    <h2 align="center">Calculator</h2>

    <input type="text" id="display" readonly>

    <br>

    <button onclick="clearDisplay()">C</button>
    <button onclick="add('/')">/</button>
    <button onclick="add('*')">*</button>
    <button onclick="del()">⌫</button>

    <br>

    <button onclick="add('7')">7</button>
    <button onclick="add('8')">8</button>
    <button onclick="add('9')">9</button>
    <button onclick="add('-')">-</button>

    <br>

    <button onclick="add('4')">4</button>
    <button onclick="add('5')">5</button>
    <button onclick="add('6')">6</button>
    <button onclick="add('+')">+</button>

    <br>

    <button onclick="add('1')">1</button>
    <button onclick="add('2')">2</button>
    <button onclick="add('3')">3</button>
    <button onclick="calculate()">=</button>

    <br>

    <button onclick="add('0')">0</button>
    <button onclick="add('.')">.</button>
</div>

<script>
    function add(value) {
        document.getElementById("display").value += value;
    }

    function clearDisplay() {
        document.getElementById("display").value = "";
    }

    function del() {
        let d = document.getElementById("display");
        d.value = d.value.slice(0, -1);
    }

    function calculate() {
        let d = document.getElementById("display");
        try {
            if (!/^[0-9+\-*/.() ]+$/.test(d.value)) {
                throw new Error("Invalid");
            }
            d.value = Function('"use strict"; return (' + d.value + ')')();
        } catch {
            d.value = "Error";
        }
    }
</script>

</body>
</html>
~~~

## OUTPUT
![alt text](<Screenshot 2026-12-05 215649.png>)

![alt text](<Screenshot 2026-12-05 215659.png>)

## RESULT

Thus, a JavaScript-based calculator was successfully designed and developed to perform basic arithmetic operations using HTML, CSS, and JavaScript.

## RESULT

Thus, a JavaScript-based calculator was successfully designed and developed to perform basic arithmetic operations using HTML, CSS, and JavaScript.
