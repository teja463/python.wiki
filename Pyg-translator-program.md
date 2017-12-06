
```python
pyg = 'ay'

original = raw_input('Enter a word:')

if len(original) > 0 and original.isalpha():
  word = original.lower()
  first = word[0]
  new_word = word+first+pyg
  new_word=new_word[1:len(new_word)] # You can get the substring using [] give the range
  print new_word 
else:
  print 'empty'
```