# Ex.No:06 JavaScript Calculator
## Date:13-12-26
##  name: shiflin dhishani s
## ref no:26002292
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
'''
<!DOCTYPE html>
<html>
<head>
    <title>Smart Calculator</title>

    <style>

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        body {
            background: linear-gradient(135deg, #f6d5f7, #c5b5f7);
            font-family: Arial, sans-serif;
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 20px;
        }

        .calculator {
            background: #35234f;
            width: 380px;
            padding: 25px;
            border-radius: 30px;
            box-shadow: 0 15px 35px rgba(40, 20, 70, 0.3);
        }

        h1 {
            color: #ffffff;
            text-align: center;
            font-size: 32px;
            margin-bottom: 25px;
        }

        .display {
            background: #211632;
            height: 125px;
            border-radius: 18px;
            padding: 15px;
            margin-bottom: 25px;
            display: flex;
            flex-direction: column;
            justify-content: space-around;
            align-items: flex-end;
            overflow: hidden;
        }

        #expression {
            color: #c9b5e8;
            font-size: 18px;
            min-height: 25px;
            overflow-wrap: anywhere;
        }

        #result {
            color: white;
            font-size: 38px;
            font-weight: bold;
            overflow-wrap: anywhere;
        }

        .buttons {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 12px;
        }

        button {
            height: 75px;
            border: none;
            border-radius: 15px;
            font-size: 25px;
            color: white;
            background: #59436f;
            cursor: pointer;
            transition: 0.2s;
        }

        button:hover {
            filter: brightness(1.2);
            transform: scale(1.04);
        }

        .clear {
            background: #e84393;
        }

        .delete {
            background: #e67e22;
        }

        .operator {
            background: #9b59b6;
        }

        .equal {
            background: #16a085;
            grid-column: span 2;
        }

        .zero {
            grid-column: span 2;
        }

        .student {
            text-align: center;
            color: #eadcf9;
            font-size: 13px;
            line-height: 1.8;
            margin-top: 22px;
        }

        @media(max-width: 420px) {
            .calculator {
                width: 100%;
                padding: 18px;
            }

            button {
                height: 65px;
            }
        }

    </style>
</head>

<body>

    <div class="calculator">

        <h1>Smart Calculator</h1>

        <div class="display">

            <div id="expression"></div>

            <div id="result">0</div>

        </div>

        <div class="buttons">

            <button class="clear" onclick="clearAll()">C</button>

            <button class="delete" onclick="deleteLast()">DEL</button>

            <button class="operator" onclick="percentage()">%</button>

            <button class="operator" onclick="chooseOperator('/')">÷</button>

            <button onclick="appendNumber('7')">7</button>
            <button onclick="appendNumber('8')">8</button>
            <button onclick="appendNumber('9')">9</button>

            <button class="operator" onclick="chooseOperator('*')">×</button>

            <button onclick="appendNumber('4')">4</button>
            <button onclick="appendNumber('5')">5</button>
            <button onclick="appendNumber('6')">6</button>

            <button class="operator" onclick="chooseOperator('-')">−</button>

            <button onclick="appendNumber('1')">1</button>
            <button onclick="appendNumber('2')">2</button>
            <button onclick="appendNumber('3')">3</button>

            <button class="operator" onclick="chooseOperator('+')">+</button>

            <button class="zero" onclick="appendNumber('0')">0</button>

            <button onclick="appendNumber('.')">.</button>

            <button class="equal" onclick="calculate()">=</button>

        </div>

        <div class="student">

            <p>Designed by: R. KEERTHIKA</p>

            <p>Register Number: 26011835</p>

            <p>© 2026 Smart Calculator</p>

        </div>

    </div>

    <script>

        let current = "0";
        let previous = "";
        let operator = null;
        let shouldReset = false;

        const result = document.getElementById("result");
        const expression = document.getElementById("expression");

        function updateDisplay() {
            result.textContent = current;

            expression.textContent = operator
                ? previous + " " + operator
                : "";
        }

        function appendNumber(number) {

            if (shouldReset) {
                current = "0";
                shouldReset = false;
            }

            if (number === "." && current.includes(".")) {
                return;
            }

            if (current === "0" && number !== ".") {
                current = number;
            } else {
                current += number;
            }

            updateDisplay();
        }

        function chooseOperator(op) {

            if (current === "" || current === "Error") return;

            if (operator !== null && !shouldReset) {
                calculate();
            }

            previous = current;
            operator = op;
            shouldReset = true;

            updateDisplay();
        }

        function calculate() {

            if (operator === null || shouldReset) return;

            let a = parseFloat(previous);
            let b = parseFloat(current);
            let answer;

            switch (operator) {

                case "+":
                    answer = a + b;
                    break;

                case "-":
                    answer = a - b;
                    break;

                case "*":
                    answer = a * b;
                    break;

                case "/":
                    answer = b === 0 ? "Error" : a / b;
                    break;
            }

            expression.textContent =
                previous + " " + operator + " " + current + " =";

            current = answer === "Error"
                ? "Error"
                : String(Number(answer.toFixed(8)));

            previous = "";
            operator = null;
            shouldReset = true;

            result.textContent = current;
        }

        function percentage() {

            if (current === "Error") return;

            current = String(parseFloat(current) / 100);

            shouldReset = false;
            updateDisplay();
        }

        function clearAll() {

            current = "0";
            previous = "";
            operator = null;
            shouldReset = false;

            expression.textContent = "";
            updateDisplay();
        }

        function deleteLast() {

            if (shouldReset || current === "Error") {
                current = "0";
                shouldReset = false;
            } else {
                current = current.length > 1
                    ? current.slice(0, -1)
                    : "0";
            }

            updateDisplay();
        }

    </script>

</body>
</html>
'''


## OUTPUT

<img width="618" height="830" alt="screenshot 2026-12-13 at 8 39 50 PM" src="https://github.com/user-attachments/assets/4186f0e9-4adb-4517-9cc2-91cec222a9e7" />

## RESULT

Thus, a JavaScript-based calculator was successfully designed and developed to perform basic arithmetic operations using HTML, CSS, and JavaScript.

## RESULT

Thus, a JavaScript-based calculator was successfully designed and developed to perform basic arithmetic operations using HTML, CSS, and JavaScript.
