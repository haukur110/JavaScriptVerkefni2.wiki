```javascript
"use strict"

let questionOne = document.createElement("p");
questionOne.innerHTML = "Hvar er nefið?";
document.body.appendChild(questionOne);

let questionTwo = "What happens if a very stoppable force meets a very movable object?"

let btn1 = document.createElement("button");
let btn2 = document.createElement("button");
let btn3 = document.createElement("button");
let btn4 = document.createElement("button");
let btn5 = document.createElement("button");
let btn6 = document.createElement("button");

btn1.innerHTML = "Á vinsti fæti";
btn2.innerHTML = "Á andlitinu";
btn3.innerHTML = "Í naflanum";
btn4.innerHTML = "Á hálsinum";
btn5.innerHTML = "It moves";
btn6.innerHTML = "The universe tears open";

btn1.addEventListener("click", event => {
    btn1.style.backgroundColor = "red";
    alert("Rangt svar");
    yoyo()
    if (event.btn1 == 2) event.stopPropagation();
});

btn2.addEventListener("click", event => {
    btn2.style.backgroundColor = "red";
    alert("Rétt svar");
    yoyo()
    if (event.btn2 == 2) event.stopPropagation();
});

btn3.addEventListener("click", event => {
    btn3.style.backgroundColor = "red";
    alert("Rangt svar");
    yoyo()
    if (event.btn3 == 2) event.stopPropagation();
});

btn4.addEventListener("click", event => {
    btn4.style.backgroundColor = "red";
    alert("Rangt svar");
    yoyo()
    if (event.btn4 == 2) event.stopPropagation();
});

btn5.addEventListener("click", event => {
    btn4.style.backgroundColor = "red";
    alert("Rétt svar");
    if (event.btn5 == 2) event.stopPropagation();
});

btn6.addEventListener("click", event => {
    btn4.style.backgroundColor = "red";
    alert("Rangt svar");
    if (event.btn6 == 2) event.stopPropagation();
});

document.body.appendChild(btn1);
document.body.appendChild(btn2);
document.body.appendChild(btn3);
document.body.appendChild(btn4);

function yoyo() {
    document.body.innerHTML = questionTwo;
    document.body.appendChild(btn5);
    document.body.appendChild(btn6);
};
```