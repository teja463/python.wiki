## Defining a function

```python
def functionname():
```
* You can call the function using
```python
functionname()
```
Demo
---
```python
def helloworld():
  print "Hello World!"

helloworld()
```

## Functions Calling Functions
* Functions can call other functions
```python
def one_good_turn(n):
  return n + 1
    
def deserves_another(n):
  return one_good_turn(n) + 2
```

