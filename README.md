# My First Project

A simple Python calculator with basic arithmetic operations.

## Functions

- `add(a, b)` — returns a + b
- `subtract(a, b)` — returns a - b
- `multiply(a, b)` — returns a * b
- `divide(a, b)` — returns a / b (raises ValueError if b is 0)

## Usage

```python
from calculator import add, subtract, multiply, divide

print(add(3, 5))       # 8
print(subtract(10, 4)) # 6
print(multiply(2, 7))  # 14
print(divide(9, 3))    # 3.0
```

## Running Tests

```
python -m pytest test_calculator.py
```
