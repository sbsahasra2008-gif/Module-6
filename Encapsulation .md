# 🐍 Python OOP: Encapsulation with Private Members

## 🎯 AIM

To implement **Encapsulation** in Python by defining a class `Rectangle` with **private member variables** `__length` and `__breadth`.

---

## 🧠 ALGORITHM

1. **Define the Class**:
   - Create a class `Rectangle` with two private attributes: `__length` and `__breadth`.

2. **Initialize Variables**:
   - Use the `__init__()` constructor to set initial values for `__length` and `__breadth`.

3. **Print Values**:
   - Display the private variables from within the class to demonstrate access.

4. **Instantiate the Object**:
   - Create an object of the `Rectangle` class to trigger the constructor.

---

## 💻 Program
```python
class Rectangle:
    def __init__(self, length=10, breadth=5):
        self.__length = length
        self.__breadth = breadth

        print("Length:", self.__length)
        print("Breadth:", self.__breadth)

# Create object
r = Rectangle()
```

## Output

<img width="130" height="42" alt="image" src="https://github.com/user-attachments/assets/ff39a9ba-5994-41bf-a3d0-31f71d93d1ed" />

## Result
The program was successfully written to demonstrate encapsulation in Python using private variables __length and __breadth.
