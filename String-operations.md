
## Indexes

```python
name = "Teja" # indexing starts from 0, we can get the characters in string by using indexes
third_char = name[3]
```

## String methods
```python

name = "Teja"

print len(name)
print name.lower()
print name.upper()
pring name.isalpha() # checks whether the string consists of alphabetic characters only.
print name[1:3] # substring from index 1 to 3

str() # Converts other data types in to strings. is equal to String.valueOf(obj) in java. 

pi = 3.14
str(pi) returns string "3.14"
print str(pi)
```

## Dot notation 
* We used str(len) and .upper(), the difference is . notation can be only used on Strings.   
* Where as str() can be used on anyother data types  
## String Concatenation  
* It works just like java
```python
print "Spam " + "and " +"eggs"
```
* But you can not concatenate other data types below syntax is not valid  
```python
print "Hello " + 3.14 
```
* You need to conver it into a string then concantenate it like below 
```python
print "Hello " + str(3.14)
```
## String Formatting with %
* Instead of concatenating the srings you can use % to put the placeholder and later supply the arguments. E.g below
```python
name = "Teja"
age = "25"
print "Hello %s, Your age is %s" % (name, age)
```

