# 🚗 TypeScript Vehicle Project

This is a simple TypeScript project that demonstrates how to define and implement an **interface** in TypeScript.  
The project defines a `Vehicle` interface and a `Car` class that implements it.

---

## 🧠 Project Overview

The purpose of this project is to practice basic **TypeScript concepts** such as:
- Interfaces
- Classes
- Constructors
- Methods
- Type checking
- Compilation from TypeScript to JavaScript

---

## ⚙️ Features

- Defines a `Vehicle` interface with properties and a method
- Implements a `Car` class that extends the `Vehicle` interface
- Creates an instance of the `Car` class
- Logs `"Car engine started"` to the console when the start method is called

---

## 🧩 Code Example

```typescript
interface Vehicle {
  make: string;
  model: string;
  year: number;
  start(): void;
}

class Car implements Vehicle {
  make: string;
  model: string;
  year: number;

  constructor(make: string, model: string, year: number) {
    this.make = make;
    this.model = model;
    this.year = year;
  }

  start(): void {
    console.log("Car engine started");
  }
}

const myCar = new Car("Toyota", "Corolla", 2022);
myCar.start();
🧰 Setup Instructions
Follow these steps to run the project locally.

1️⃣ Clone the repository
bash
Copy code
git clone https://github.com/YOUR-USERNAME/typescript-car.git
cd typescript-car
2️⃣ Install dependencies
bash
Copy code
npm install
3️⃣ Compile the TypeScript file
bash
Copy code
npx tsc
4️⃣ Run the JavaScript output
bash
Copy code
node car.js
✅ You should see this output:

nginx
Copy code
Car engine started
🗂️ Project Structure
typescript-car/
 ┣ node_modules/
 ┣ package.json
 ┣ tsconfig.json
 ┣ car.ts
 ┣ car.js
 ┗ .gitignore

🧑‍💻 Author

Brian Okech Wade

