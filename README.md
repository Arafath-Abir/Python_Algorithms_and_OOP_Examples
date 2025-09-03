# Fundamentals of Python Programming

A collection of Python implementations covering **core programming concepts, algorithms, and object-oriented programming (OOP)**.  
This project demonstrates problem-solving using arrays, strings, loops, functions, and class-based design in Python.

---

## 🚀 Features

- 🔹 **Array Operations** – sum, reverse, sorting, searching  
- 🔹 **String Manipulation** – slicing, concatenation, transformations  
- 🔹 **Functions & Loops** – modular and reusable implementations  
- 🔹 **Object-Oriented Programming** – classes, objects, methods, and encapsulation  
- 🔹 **Clean Notebook & Script** – Jupyter Notebook for exploration + `.py` script for production use  

---

## 📂 Project Structure

```
.
├── notebooks/
│   └── python_fundamentals.ipynb   # Jupyter Notebook with code & explanations
├── src/
│   └── python_fundamentals.py      # Clean Python script version
├── requirements.txt                # Dependencies (if needed)
└── README.md                       # Project documentation
```

---

## 🛠️ Technologies Used

- **Python 3**
- Standard libraries: `math`, `random`, `datetime`  
- Optional: `numpy`, `matplotlib` (if required for visualization)  

---

## ▶️ How to Run

### Run the Notebook
```bash
jupyter notebook notebooks/python_fundamentals.ipynb
```

### Run the Script
```bash
python src/python_fundamentals.py
```

---

## 📸 Example Usage

**Array Sum Example**
```python
arr = [1, 2, 3, 4, 5]
Sum = sum(arr)
print(Sum)
# Output: 15
```

**OOP Example**
```python
class Student:
    def __init__(self, name, roll):
        self.name = name
        self.roll = roll

    def display(self):
        print(f"Name: {self.name}, Roll: {self.roll}")

s1 = Student("Alice", 101)
s1.display()
# Output: Name: Alice, Roll: 101
```

---

## 🎯 Learning Outcomes

- Strengthened understanding of **core Python concepts**  
- Hands-on practice with **arrays, strings, loops, and functions**  
- Applied **OOP principles** in real code examples  
- Transition from **interactive notebooks** to **modular scripts**  

---

## 📜 License

This project is licensed under the [MIT License](LICENSE).
