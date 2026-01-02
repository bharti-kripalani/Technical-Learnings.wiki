This document covers core JavaScript concepts that every developer should understand.
It intentionally avoids frameworks and focuses on language fundamentals that remain relevant today.

# 1. What Is JavaScript?

JavaScript is a high-level, interpreted programming language used primarily to make web pages interactive. It runs in the browser and, with environments like Node.js, also runs on servers.

JavaScript is:
* Case-sensitive
* Dynamically typed
* Event-driven
* Single-threaded (with asynchronous capabilities)

# 2. Where JavaScript Runs

JavaScript executes in:
* Web browsers
* Servers (Node.js)
* Desktop & mobile apps
* Embedded systems

In HTML, JavaScript is typically loaded like this:
> <script src="app.js" defer></script>

The defer attribute ensures the script runs after the HTML is parsed.

# 3. Variables and Data Types
**Declaring Variables**

Modern JavaScript uses let and const.
> let count = 5;       // value can change
> const name = "Alex"; // value cannot be reassigned

Avoid var in modern code.

### Data Types

Primitive types:
* string
* number
* boolean
* null
* undefined
* symbol
* bigint

Objects:
> const person = {
>   firstName: "John",
>   age: 30
> };



# 4. Operators
**Arithmetic**
> +  
> -  
> *  
> /  
> %  
> ++  
> --

**Assignment**
> =  
> +=  
> -=  
> *=  
> /=  
> %=

**Comparison**
> ==   // loose equality (avoid)
> ===  // strict equality (preferred)
> != (Not eq
> !== 
> > 
> < 
> >= 
> <=

**Logical**
> &&  ||  !

# 5. Control Flow
**Conditional Statements**
> if (x > 10) {
>   console.log("Greater than 10");
> } else {
>   console.log("10 or less");
> }

**Ternary Operator**
> const status = age >= 18 ? "Adult" : "Minor";

**Switch Statement**
> switch (day) {
>   case 1:
>     console.log("Monday");
>     break;
>   default:
>     console.log("Unknown day");
> }

# 6. Functions
Functions are reusable blocks of code.
> function add(a, b) {
>   return a + b;
> }

Arrow functions (modern syntax):
> const add = (a, b) => a + b;

# 7. Scope and Lifetime
**Block Scope**
> if (true) {
>   let x = 10;
> }

x is not accessible outside the block.

**Global Scope**
Avoid polluting the global scope. Always declare variables using let or const.

# 8. Loops
**For Loop**
> for (let i = 0; i < 5; i++) {
>   console.log(i);
> }

**While Loop**
> let i = 0;
> while (i < 5) {
>   console.log(i);
>   i++;
> }

**For…of (preferred for arrays)**
> for (const value of [1, 2, 3]) {
>   console.log(value);
> }

# 9. Objects and Properties
> const user = {
>   name: "Sara",
>   age: 25
> };

> console.log(user.name);

Iterating over object properties:

> for (const key in user) {
>   console.log(key, user[key]);
> }

# 10. Strings
> const message = "Hello World";
> message.length;
> message.toUpperCase();
> message.toLowerCase();
> message.includes("World");
> message.replace("World", "JavaScript");

Template literals:
> const greeting = `Hello, ${name}!`;

# 11. Events and Interaction

JavaScript responds to events such as clicks, input, or page load.
> button.addEventListener("click", () => {
>   console.log("Button clicked");
> });

Events are central to interactive applications.

# 12. Error Handling

Use try...catch to handle runtime errors safely.
> try {
>   riskyOperation();
> } catch (error) {
>   console.error(error.message);
> }

You can throw custom errors:
> throw new Error("Something went wrong");

# 13. Basic Browser APIs
**DOM Manipulation**
> document.getElementById("demo").textContent = "Hello!";

**User Dialogs (use sparingly)**
> alert("Hello");
> confirm("Are you sure?");
> prompt("Enter your name");

# 14. Key Principles
* Prefer const over let
* Avoid global variables
* Use strict equality (===)
* Separate JavaScript from HTML
* Write readable, predictable code

# Final Notes
These fundamentals form the backbone of:
* Frontend frameworks (React, Vue, Angular)
* Backend JavaScript (Node.js)
* Modern web applications
* Mastering them makes learning advanced JavaScript much easier.