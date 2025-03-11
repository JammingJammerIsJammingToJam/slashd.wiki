# Commands:  
- **`let`** - Declares a variable; alters a variable's value  
- **`go`** - Jumps to the specified line  
- **`del`** - Deletes a variable  
- **`if`** - Checks if a condition is **`True`**; if **`False`**, jumps to the specified line  
- **`out`** - Outputs a value to the terminal
- **`in`** - Assigns an input from a user to a variable
- **`run`** - Executes a slashr file in the same environment
- **`/`** - Indicates a comment  

# Syntax:  
- **`:`** - Indicates a variable  
- **`/`** - Separates tokens in a command; also used for comments  
- **`()`** - Encloses a single mathematical operation or comparison

# Operators:  
- **`+`** - Addition operator  
- **`-`** - Subtraction operator  
- **`|`** - Division operator  
- **`*`** - Multiplication operator  
- **`^`** - Exponent operator  

# Comparisons:
- **`=`** - Checks if two values are equal  
- **`>=`** - Checks if the first value is greater than or equal to the second  
- **`<=`** - Checks if the first value is less than or equal to the second  
- **`>`** - Checks if the first value is greater than the second  
- **`<`** - Checks if the first value is less than the second  

# String Manipulation
- These are used in the same way as operators
- **`"+`** - Joins two strings together
- **`"=`** - Gets the character at a certain index in a string
- **`"*`** - Multiplies a string
- **`"-`** - Removes a character from a string at a certain index

# Miscellaneous
- Random stuff
- **`<>`** - An operator that finds a random integer within a range of numbers eg let/x/(1<>10)/ sets the value of x to a random integer from 1 to 10

# Examples:
- **`let/x/10/`** - Assigns the value of 10 to x
- **`go/10/`** - Goes to line 10
- **`out/:x/`** - Outputs the value of x
- **`out/Hello World!/`** - Outputs **`Hello World!`**
- **`del/x/`** - Deletes variable x
- **`let/y/5/`** - Assigns the value of 5 to y
- **`if/(:y>=3)/7/`** - Checks if y is greater than or equal to 3. If not it will jump to line 7
- **`in/x//`** - Asks the user for an input and assigns the value to variable x
- **`in/x/What is the time? /`** - Outputs **`What is the time? `** and asks the user for an input and assigns the value to variable x on the same line
- **`run/text.slashr/`** - Executes the code in text.slashr in the same environment
- **`/ This is a comment`** - A comment
- **`let/string/(hello "+world)/`** - This sets the value of variable string to **`hello world`**
- **`let/string/(hello"=1)/`** - This sets the value of variable string to **`e`**
- **`let/string/(hello "*3)/`** - This sets the value of variable string to **`hello hello hello `**

# /d in practice:
This code is an example of /d code that solves Project Euler Question 1:
```
let/x/0/
let/a/0/
let/x/(:x+1)/
let/y/(:x%3)/
let/z/(:x%5)/
if/(:y=0)/9/
let/a/(:a+:x)/
go/11/
if/(:z=0)/11/
let/a/(:a+:x)/
if/(:x=999)/3/
out/:a/
```
