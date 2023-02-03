### Naming Conventions

Snake case is preferred (words separated by underscores). Uppercase for acronyms is ok. 

```python
# Allowed
BP_data

# Not Allowed
BPData
```

### Comments

Inline comments are generally frowned upon in this repo. Please make comments preceding the code line(s) in question. Be sure to add a space between the `#` and the start of the comment. 

```python
# This function does X
some_weird_function()

other_function() # This is a terrible way to comment code, especially if the inline comment in question is exceedingly long. It makes it a real pain to ready and scroll all the way horizontally to see the end. 
```

### Line limits

Limit lines to arounds 80 characters or so. Breakup long lines into multiple lines with an indent for clarity. The operator `\` can be used if line is not contained by brackets/braces. 

```python
self.BP_peaks, _ = find_peaks(self.BP_data, height = 50, threshold = None, 
    distance = 100, prominence=(40,None), width=None, wlen=None, 
    rel_height=None, plateau_size=None)
```