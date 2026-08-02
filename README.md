# ⏰ Hours to Minutes & Seconds Converter in C++

> A simple and clean C++ program that takes input in hours and converts it into equivalent minutes and seconds using basic arithmetic operations.

---

## 📋 Overview

This program demonstrates a fundamental time conversion operation in C++. It converts a floating-point input representing hours into minutes and seconds.

**Conversion Formulas:**
- Minutes = Hours × 60
- Seconds = Minutes × 60 (or Hours × 3600)

The program uses the `float` data type to handle decimal values accurately.

---

## 🧮 Program Logic & Execution Flow

1. The user is prompted to enter a value in hours.
2. The input is stored in a `float` variable `hrs`.
3. The program calculates:
   - `min = hrs * 60` (converts hours to minutes).
   - `sec = min * 60` (converts minutes to seconds).
4. The original hours, calculated minutes, and seconds are displayed in a single formatted output line.

---

## 💻 Sample Input / Output

**Input:**
Enter hours : 1


**Output:**
1 hours = 60 minutes = 3600 seconds


**Input:**
Enter hours : 2.5


**Output:**
2.5 hours = 150 minutes = 9000 seconds

text

**Input:**
Enter hours : 0


**Output:**
0 hours = 0 minutes = 0 seconds


---

## 🛠️ How to Compile and Run (Windows & Linux)

Follow the instructions below based on your operating system.

### 🪟 For Windows Users (Using MinGW/G++ or any C++ compiler)
| Step | Command |
| :---: | :--- |
| **1. Compile** | `g++ hours_converter.cpp -o hours_converter.exe` |
| **2. Run** | `hours_converter.exe` |

> **Note:** If `g++` is not recognized, make sure MinGW is installed and added to your System PATH.

---

### 🐧 For Linux / macOS Users (Terminal)
| Step | Command |
| :---: | :--- |
| **1. Compile** | `g++ hours_converter.cpp -o hours_converter` |
| **2. Run** | `./hours_converter` |

> **Prerequisite:** Ensure GCC/G++ is installed on your system. (On Linux: `sudo apt install g++` | On macOS: `xcode-select --install`)

---

## 📂 Project Structure
cpp-hours-to-minutes-seconds/
│
├── hours_converter.cpp # Main source code file
└── README.md # Project documentation (this file)


---

## 👩‍💻 Author

**Iqra Maqsood Mughal**  
*C++ Developer | Programming Enthusiast*

---

## 📅 Date

**August 2, 2026**

---

## 📄 License

This project is open-source and intended for educational purposes.
