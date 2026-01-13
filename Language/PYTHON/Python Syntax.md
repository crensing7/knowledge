## String
- x = ''
- Case
    - .lower()
        - All lowercase
    - .upper()
        - All uppercase
    - .title()
        - Each word capitalize
    - .capitalize()
        - First character capitalize
    - .swapcase
        - Reverse capitalization
- Search
    - .find(char)
        - Returns the index of char
    - .index(char)
        - Returns the index of char but raises error if not found
    - .count(char)
        - Count occurrence of char in string
- Modify
    - .replace(old, new)
        - Replace old char with new char
    - .strip()
        - Removes leading and trailing whitespace
    - .split(delimiter)
        - Returns list split on delimiter
    - .join(iterable)
        - Joins elements of iterable with the string
    - .lstrip()
        - Removes leading whitespace
    - .rstrip()
        - Removes trailing whitespace
    - .zfill(width)
        - Pads the string with zeros to make it width long
- Check
    - .isalpha()
        - Alphabetic
    - .isdigit()
        - Digit
    - .isalnum()
        - Alphanumeric
    - .isspace()
        - Whitespace
    - .islower()
        - Lowercase
    - .isupper()
        - Uppercase
## List
- x = \[]
- Add
    - .append(item)
        - Adds item to the end of the list
    - .extend(iterable)
        - Adds all items from iterable to the end of the list
    - .insert(index, item)
        - Inserts item at index 
- Remove
    - .remove(item)
        - Remove item from the list
    - .pop(\[index])
        - Removes and returns the item at index 
        - Defaults to last item if no argument passed
    - .clear()
        - Clears list
- Find
    - .index(item, \[start, stop])
        - Returns the index of x
    - .count(item)
        - Returns occurences of item in list
- Change
    - .sort()
        - Sort in ascending order
    - .reverse()
        - Reverses string
## Function
```
def function(arguments):
	code
	code
	code
	return
```
## Classes
- Allow for logical grouping of functions and data that is easy to re-use, and build
- Blueprint for creating instances
- Data (Attribute)
- Function (Method)
```
class ClassName:
    // Class variable
    self.x = x

    // Instance variable
    def __init__(self, x, y, z):
        self.x = x
```
## Encoding
- ord()
	- Convert ascii to number
- chr()
	- Convery number to ascii
- bin()
	- Convert number to binary
- int()
	- Convert binary to number
## Venv
- python -m venv myenv
- source myenv/bin/activate
- pip install \[package]
- deactivate
