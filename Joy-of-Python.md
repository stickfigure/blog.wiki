# April 27, 2012

```python
# first: grep '^......$' /usr/share/dict/words &gt; words
f = open('words')
lines = f.readlines()
lines = [line.strip().lower() for line in lines]
letters = 'ecmlobkidepx'

def hasall(line):
	llist = list(letters)
	for letter in list(line):
		try:
			llist.remove(letter)
		except:
			return False
	return True

for line in lines:
	if hasall(line):
		print(line)
```

Can you guess what game I'm playing?

[original](http://blorn.com/post/21955313503/joy-of-python)