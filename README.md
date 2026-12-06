# Ex.No:06 JavaScript Calculator
## Date: 06/12/2026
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
Index page:
<!DOCTYPE html>
<html>
<head>
<title>Ragavi Calculator</title>
<style>
  body { background: #e0c3fc; display:flex; justify-content:center; align-items:center; height:100vh; font-family: Arial; }
  .calc { background:white; padding:20px; border-radius:20px; width:280px; text-align:center; }
  #display { width:100%; height:50px; font-size:26px; text-align:right; margin-bottom:15px; }
  .btns { display:grid; grid-template-columns: repeat(4, 1fr); gap:8px; }
  button { height:50px; font-size:18px; border:none; border-radius:10px; background:#f3eaff; cursor:pointer; }
  .equal { background:#7c4dff; color:white; }
  .clear { background:#ff6a88; color:white; }
</style>
</head>
<body>
<div class="calc">
<h3>Ragavi's Calculator ✨</h3>
<input id="display" type="text" value="0" readonly>
<div class="btns">
  <button class="clear" onclick="clearDisplay()">C</button>
  <button onclick="appendValue('/')">/</button>
  <button onclick="appendValue('*')">*</button>
  <button onclick="appendValue('-')">-</button>
  <button onclick="appendValue('7')">7</button>
  <button onclick="appendValue('8')">8</button>
  <button onclick="appendValue('9')">9</button>
  <button onclick="appendValue('+')">+</button>
  <button onclick="appendValue('4')">4</button>
  <button onclick="appendValue('5')">5</button>
  <button onclick="appendValue('6')">6</button>
  <button onclick="calculate()">=</button>
  <button onclick="appendValue('1')">1</button>
  <button onclick="appendValue('2')">2</button>
  <button onclick="appendValue('3')">3</button>
  <button onclick="appendValue('0')">0</button>
</div>
</div>

<script>
function appendValue(v) {
  let d = document.getElementById("display");
  if (d.value == "0") { d.value = v; }
  else { d.value = d.value + v; }
}
function clearDisplay() {
  document.getElementById("display").value = "0";
}
function calculate() {
  let d = document.getElementById("display");
  try {
    d.value = eval(d.value);
  } catch(e) {
    d.value = "Error";
  }
}
</script>
</body>
</html>

script.js page:
let expression = "";
let justCalculated = false;

const result = document.getElementById("result");
const previous = document.getElementById("previous");

// Display numbers
function appendNumber(number) {
    if (justCalculated) {
        expression = "";
        justCalculated = false;
    }

    expression += number;
    updateDisplay();
}

// Display operators
function appendOperator(operator) {
    if (justCalculated) {
        justCalculated = false;
    }

    if (expression === "" && operator !== "-") {
        return;
    }

    if (/[+\-*/%]$/.test(expression)) {
        expression = expression.slice(0, -1);
    }

    expression += operator;
    updateDisplay();
}

// Add decimal point
function appendDecimal() {
    if (justCalculated) {
        expression = "";
        justCalculated = false;
    }

    const currentNumber = expression.split(/[+\-*/%]/).pop();

    if (!currentNumber.includes(".")) {
        expression += currentNumber === "" ? "0." : ".";
    }

    updateDisplay();
}

// Update calculator screen
function updateDisplay() {
    result.value = expression || "0";
}

// Clear calculator
function clearDisplay() {
    expression = "";
    previous.textContent = "";
    justCalculated = false;
    updateDisplay();
}

// Delete last character
function deleteLast() {
    if (justCalculated) {
        clearDisplay();
        return;
    }

    expression = expression.slice(0, -1);
    updateDisplay();
}

// Calculate result
function calculate() {
    if (expression === "") return;

    try {
        if (!/^[0-9+\-*/%.() ]+$/.test(expression)) {
            throw new Error("Invalid expression");
        }

        if (/[+\-*/%.]$/.test(expression)) {
            throw new Error("Incomplete expression");
        }

        const answer = Function(
            '"use strict"; return (' + expression + ')'
        )();

        if (!Number.isFinite(answer)) {
            throw new Error("Cannot divide by zero");
        }

        previous.textContent = expression + " =";

        expression = String(
            Number.parseFloat(answer.toPrecision(12))
        );

        result.value = expression;
        justCalculated = true;

    } catch (error) {
        result.value = error.message === "Cannot divide by zero"
            ? "Cannot divide by 0"
            : "Invalid Input";

        expression = "";
        justCalculated = true;
    }
}

// Keyboard support
document.addEventListener("keydown", function(event) {
    const key = event.key;

    if (/^[0-9]$/.test(key)) {
        appendNumber(key);
    }
    else if (["+", "-", "*", "/", "%"].includes(key)) {
        appendOperator(key);
    }
    else if (key === ".") {
        appendDecimal();
    }
    else if (key === "Enter" || key === "=") {
        calculate();
    }
    else if (key === "Backspace") {
        deleteLast();
    }
    else if (key === "Escape") {
        clearDisplay();
    }
});

style.css page:
let expression = "";
let justCalculated = false;

const result = document.getElementById("result");
const previous = document.getElementById("previous");

// Display numbers
function appendNumber(number) {
    if (justCalculated) {
        expression = "";
        justCalculated = false;
    }

    expression += number;
    updateDisplay();
}

// Display operators
function appendOperator(operator) {
    if (justCalculated) {
        justCalculated = false;
    }

    if (expression === "" && operator !== "-") {
        return;
    }

    if (/[+\-*/%]$/.test(expression)) {
        expression = expression.slice(0, -1);
    }

    expression += operator;
    updateDisplay();
}

// Add decimal point
function appendDecimal() {
    if (justCalculated) {
        expression = "";
        justCalculated = false;
    }

    const currentNumber = expression.split(/[+\-*/%]/).pop();

    if (!currentNumber.includes(".")) {
        expression += currentNumber === "" ? "0." : ".";
    }

    updateDisplay();
}

// Update calculator screen
function updateDisplay() {
    result.value = expression || "0";
}

// Clear calculator
function clearDisplay() {
    expression = "";
    previous.textContent = "";
    justCalculated = false;
    updateDisplay();
}

// Delete last character
function deleteLast() {
    if (justCalculated) {
        clearDisplay();
        return;
    }

    expression = expression.slice(0, -1);
    updateDisplay();
}

// Calculate result
function calculate() {
    if (expression === "") return;

    try {
        if (!/^[0-9+\-*/%.() ]+$/.test(expression)) {
            throw new Error("Invalid expression");
        }

        if (/[+\-*/%.]$/.test(expression)) {
            throw new Error("Incomplete expression");
        }

        const answer = Function(
            '"use strict"; return (' + expression + ')'
        )();

        if (!Number.isFinite(answer)) {
            throw new Error("Cannot divide by zero");
        }

        previous.textContent = expression + " =";

        expression = String(
            Number.parseFloat(answer.toPrecision(12))
        );

        result.value = expression;
        justCalculated = true;

    } catch (error) {
        result.value = error.message === "Cannot divide by zero"
            ? "Cannot divide by 0"
            : "Invalid Input";

        expression = "";
        justCalculated = true;
    }
}

// Keyboard support
document.addEventListener("keydown", function(event) {
    const key = event.key;

    if (/^[0-9]$/.test(key)) {
        appendNumber(key);
    }
    else if (["+", "-", "*", "/", "%"].includes(key)) {
        appendOperator(key);
    }
    else if (key === ".") {
        appendDecimal();
    }
    else if (key === "Enter" || key === "=") {
        calculate();
    }
    else if (key === "Backspace") {
        deleteLast();
    }
    else if (key === "Escape") {
        clearDisplay();
    }
});


## OUTPUT
<img width="322" height="382" alt="Screenshot 2026-12-06 165718" src="https://github.com/user-attachments/assets/faa160eb-1391-4170-8cbe-94a0d24fd293" />


## RESULT

Thus, a JavaScript-based calculator was successfully designed and developed to perform basic arithmetic operations using HTML, CSS, and JavaScript.

## RESULT

Thus, a JavaScript-based calculator was successfully designed and developed to perform basic arithmetic operations using HTML, CSS, and JavaScript.
