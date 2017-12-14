# Lists
* Lists are a datatype you can use to store a collection of different pieces of information as a sequence under a single variable name.
```python
list_name = [item_1, item_2]
empty_list = []
```
* You can access an individual item on the list by its index.
```python
print list_name[0]
```
* A list index behaves like any other variable name! It can be used to access as well as assign values.
```python
zoo_animals[0]
# Gets the value "pangolin"
zoo_animals[2] = "hyena"
# Changes "sloth" to "hyena"
```
## List Append & List Length
* You can add itesm to the list by list_name.append() method
* You can find the lenght of the list by using len(list_name) method
```python
suitcase = [] 
suitcase.append("sunglasses")
suitcase.append("shorts")
print len(suitcase)
```
## List slicing
* Just like string to get the characters you use str[2:4]. You can assue strings as a list of characters
* Similarly you can use the samething form lists as well. This is called list slicing.
```python
letters = ['a', 'b', 'c', 'd', 'e']
slice = letters[1:3]
print slice # prints b andc
print letters # prints all characters
```
* If you ommit x in the list[x:y] i.e the starting index, it will give treat the index position as zero
* If you ommit y in the list[x:y] i.e the ending index, it will treat the index position as len(list)
```python
list_letters = ['a', 'b', 'c', 'd', 'e']
print list_letters[:2] # prints a and b
print list_letters[2:] # prints c, d and e
```
## Search and Insert
* You can search an element in the list by using index() method. This will return the index position of element
* You can insert an element in the list by specifing position also using list_items.insert(index, element)
```python
animals = ["aardvark", "badger", "duck", "emu", "fennec fox"]
duck_index = animals.index("duck")
animals.insert(duck_index,"cobra")
print animals
```

## Sorting
* Sorting the list will not return a new list, it just sorts on that list itself
```python
list_animals = ["dog", "cat", "fox"]
list_animals.sort()
print list_animals

list_nums = [3,1,5,2,7]
list_nums.sort()
print list_nums
```
# Dictionary
* Syntax below
```python
d = {'key1' : 1, 'key2' : 2, 'key3' : 3}
print d['key1']
```