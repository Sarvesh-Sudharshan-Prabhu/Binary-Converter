# 💻 Binary Converter (Java)

A simple Java program that converts **integers** and **decimal (fractional) numbers** into their **binary equivalents**.  
This project demonstrates number conversion algorithms and string manipulation techniques for base-2 representation.

---

## 📂 Project Structure
```
Binary-Converter-main/
└── BinaryConverter.java
```

---

## 🧩 Overview
The `BinaryConverter` class provides static methods to convert both **integers** and **doubles** to binary.  
It also combines both parts into a unified binary representation for mixed (decimal) values.

---

## 🧠 Core Class: `BinaryConverter`

### Methods
| Method | Description |
|--------|--------------|
| `String convertInt(int input)` | Converts an integer to binary using repeated division by 2. |
| `String convertDouble(double input)` | Converts fractional numbers (between 0 and 1) into binary using repeated multiplication by 2. |
| `String convert(double input)` | Converts a general decimal number into binary by combining the integer and fractional parts. |

---

## 🧪 Example Usage
```java
public class Main {
    public static void main(String[] args) {
        int number = 25;
        double decimal = 0.625;
        double mixed = 12.625;

        System.out.println("Integer to Binary: " + BinaryConverter.convertInt(number));
        System.out.println("Fraction to Binary: " + BinaryConverter.convertDouble(decimal));
        System.out.println("Decimal to Binary: " + BinaryConverter.convert(mixed));
    }
}
```

### Sample Output
```
Integer to Binary: 11001
Fraction to Binary: 0.101
Decimal to Binary: 1100.101
```

---

## ⚙️ How to Run

1. Ensure **Java (JDK 8+)** is installed.  
2. Save both `BinaryConverter.java` and `Main.java` in the same folder.  
3. Compile and run:
   ```bash
   javac BinaryConverter.java Main.java
   java Main
   ```

---

## 📘 Concepts Demonstrated
- Binary conversion logic (division and multiplication methods)
- Handling both integer and fractional parts separately
- String concatenation and substring operations for formatted binary output
