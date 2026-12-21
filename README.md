
# 🧮 Windows Forms Calculator

A simple interactive desktop calculator developed using **C# and Windows Forms**.

This project provides a graphical user interface for performing basic arithmetic operations, handling numerical input, and displaying calculation results. It also supports keyboard interactions, decimal numbers, and basic error handling.

The project was developed as a practical exercise in C# programming, Windows Forms development, and event-driven application design.

## 🎯 Problem

Basic mathematical calculations are part of everyday activities. A desktop calculator provides a convenient way to perform arithmetic operations without manual computation.

The goal of this project is to develop a simple, user-friendly calculator application that allows users to perform mathematical operations through both graphical buttons and keyboard input.

The project also demonstrates fundamental software development concepts, including event handling, conditional logic, methods, and state management.

## 📊 Dataset

This project does not require an external dataset.

All numerical inputs are provided directly by the user through:

- Graphical calculator buttons.
- Keyboard input.
- Numeric keypad.

The application processes the entered values in real time and displays the calculation results.

## 🛠️ Project Workflow

1. **User Input:** The user enters numbers using the calculator interface or keyboard.
2. **Number Processing:** The application processes numerical input, including decimal values.
3. **Operator Selection:** The user selects an arithmetic operator.
4. **Calculation:** The application performs the selected mathematical operation.
5. **Result Display:** The calculated result is displayed in the main text field.
6. **Status Update:** The application updates the status label to show the current operation or result.
7. **Error Handling:** Division by zero is handled by displaying an error message.

## 🤖 Models

This project does not use Machine Learning or Deep Learning models.

Instead, it implements a simple arithmetic calculation engine using C# methods and conditional logic.

**Main Application Components:**

- `currentValue`: Stores the first numerical value.
- `currentOperator`: Stores the selected arithmetic operator.
- `isNewEntry`: Tracks whether a new number should be entered.
- `Calculate()`: Performs the selected arithmetic operation.
- `numbers_Click()`: Handles numerical button interactions.
- `Operators_Click()`: Handles arithmetic operator selection.
- `Form1_KeyDown()`: Processes keyboard input.

**Supported Arithmetic Operations:**

| Operator | Operation |
|---|---|
| `+` | Addition |
| `-` | Subtraction |
| `*` | Multiplication |
| `/` | Division |

## 🏆 Results

The project delivers a functional Windows Forms calculator with the following features:

- Addition, subtraction, multiplication, and division.
- Decimal number input.
- Graphical calculator interface.
- Keyboard and numeric keypad support.
- Real-time input display.
- Calculation result display.
- Clear Entry (CE) functionality.
- Clear All (C) functionality.
- Division-by-zero error handling.
- Status messages for calculation operations.

The application successfully demonstrates the implementation of a basic event-driven desktop calculator.

No quantitative performance benchmarks were conducted because this is a desktop software development project rather than a predictive model.

## 💡 Key Takeaways

Through developing this project, I gained practical experience in:

- Programming with C#.
- Developing desktop applications using Windows Forms.
- Designing graphical user interfaces.
- Understanding event-driven programming.
- Handling button-click events.
- Processing keyboard input.
- Working with variables and data types.
- Implementing arithmetic operations.
- Using conditional statements and switch-case structures.
- Writing reusable methods.
- Managing application state.
- Handling basic calculation errors.
- Building and debugging applications in Visual Studio.

## ⚠️ Limitations

- The calculator currently supports only basic arithmetic operations.
- Advanced mathematical functions are not implemented.
- Calculation history is not available.
- Parentheses and complex mathematical expressions are not supported.
- Input validation can be improved.
- The current calculation engine uses `double`, which may introduce floating-point precision limitations.
- The interface is designed for Windows desktop environments.

## 🛠️ Technologies Used

- **C#** – Main programming language.
- **.NET Framework 4.6.1** – Application framework.
- **Windows Forms (WinForms)** – Graphical User Interface.
- **Visual Studio** – Development and debugging environment.
- **System.Windows.Forms** – UI components and event handling.
- **System.Drawing** – Windows Forms graphical components.
- **Git** – Version control.
- **GitHub** – Repository hosting.

## ⚙️ Installation & Usage

### Prerequisites

- Windows operating system.
- Visual Studio with .NET desktop development workload.
- .NET Framework 4.6.1 Developer Pack or compatible targeting tools.

### 1. Clone the Repository

```bash
git clone https://github.com/aghamohammadrafipardis-tech/calculator.git
```

### 2. Navigate to the Project Directory

```bash
cd calculator
```

### 3. Open the Project

Open `WindowsFormsApp3.csproj` in Visual Studio.

### 4. Restore and Build

Restore the project dependencies if needed, then build the project using Visual Studio.

## 📖 What I Learned

This project helped me strengthen my understanding of:

- C# programming fundamentals.
- Windows Forms application development.
- Event-driven programming.
- Graphical User Interface design.
- Handling user interactions.
- Keyboard event handling.
- Implementing arithmetic logic.
- Managing application state.
- Using methods to organize application logic.
- Handling exceptional calculation cases.
- Working with Visual Studio and GitHub.

## 🚀 Future Improvements

- Add percentage calculations.
- Implement square root and power operations.
- Add positive/negative number conversion.
- Support keyboard Backspace functionality.
- Implement calculation history.
- Add parentheses and expression parsing.
- Improve input validation and error handling.
- Improve floating-point precision and numerical formatting.
- Introduce scientific calculator functionality.
- Improve the graphical interface and visual design.
- Add unit tests for the calculation engine.

## 📁 Project Structure

```text
calculator/
│
├── App.config
│
├── Form1.cs
├── Form1.Designer.cs
├── Form1.resx
│
├── Program.cs
│
├── WindowsFormsApp3.csproj
│
├── .gitignore
│
└── README.md
```

### File Descriptions

| File | Description |
|---|---|
| `Program.cs` | Application entry point |
| `Form1.cs` | Calculator logic and event handlers |
| `Form1.Designer.cs` | Windows Forms UI components |
| `Form1.resx` | Form resources |
| `App.config` | Application configuration |
| `WindowsFormsApp3.csproj` | Project configuration and framework settings |
| `.gitignore` | Git ignored files |
| `README.md` | Project documentation |

## ▶️ How to Run

1. Clone the repository.
2. Open `WindowsFormsApp3.csproj` in Visual Studio.
3. Make sure the required .NET Framework targeting tools are installed.
4. Build the project.
5. Start the application using the Run button or press `F5`.

### Keyboard Shortcuts

| Key | Action |
|---|---|
| `0–9` | Enter numbers |
| `+` | Addition |
| `-` | Subtraction |
| `*` | Multiplication |
| `/` | Division |
| `.` | Decimal point |
| `Enter` | Calculate result |
| `C` | Clear all |
| `E` | Clear entry |

## 👩‍💻 Author

**Pardis Aghamohammadrafi**

---

⭐ Thank you for visiting this project!
