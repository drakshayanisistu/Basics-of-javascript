# Basics-of-javascript
<!DOCTYPE html>
<html>
<head>
    <title>JavaScript Basics Demo</title>
</head>
<body>
    <h1>JavaScript Basics: Variables, Arrays, Functions, Objects, Loops</h1>
    <p>Open the browser console (F12 → Console tab) to see the output.</p>

    <script>
        // 1. VARIABLES
        console.log("=== VARIABLES ===");
        var name = "Sistu Drakshayani"; // var keyword
        let age = 19; // let keyword
        const country = "India"; // const keyword

        console.log("Name: " + name);
        console.log("Age: " + age);
        console.log("Country: " + country);

        // 2. ARRAYS
        console.log("\n=== ARRAYS ===");
        let fruits = ["Apple", "Banana", "Mango"];
        console.log("First fruit: " + fruits[0]);
        console.log("Number of fruits: " + fruits.length);
        fruits.push("Orange");
        console.log("Updated fruits: ", fruits);

        // 3. FUNCTIONS
        console.log("\n=== FUNCTIONS ===");
        function add(a, b) {
            return a + b;
        }
        console.log("5 + 3 = " + add(5, 3));

        const multiply = (x, y) => x * y;
        console.log("4 * 2 = " + multiply(4, 2));

        // 4. OBJECTS
        console.log("\n=== OBJECTS ===");
        let person = {
            name: "Sistu Drakshayani",
            age: 19,
            country: "India",
            greet: function() {
                console.log("Hello, my name is " + this.name);
            }
        };
        console.log("Person's name: " + person.name);
        person.greet();

        // 5. LOOPS
        console.log("\n=== LOOPS ===");
        // For loop
        for (let i = 1; i <= 5; i++) {
            console.log("Number: " + i);
        }

        // While loop
        let count = 1;
        while (count <= 3) {
            console.log("Count: " + count);
            count++;
        }

        // For...of loop
        let colors = ["Red", "Green", "Blue"];
        for (let color of colors) {
            console.log("Color: " + color);
        }
    </script>
</body>
</html>
