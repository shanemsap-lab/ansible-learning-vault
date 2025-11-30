# Chapter 5: Getting Comfy with Some Python Fundamentals

*From: Coding For Dummies, All New Edition, 2nd Edition*

---

## 📚 Quick Links

- [[README|← Back to Coding Index]]
- [[90-Day-Learning-Plan|Learning Plan]]
- [[Progress-Tracker|Track Progress]]

---

## 🔑 Key Concepts

### Concept 1

Python uses a built-in function called input() to get information from the user:

input([prompt])


The prompt is an optional message that appears on the screen followed by a colon and is used to tell the user what to type. (You can leave out prompt, but then the user just gets a blinking cursor, which might be confusing; it's best to always use a prompt.) Note that it's good practice to include a space at the end of your prompt so that the user's typing doesn't butt up against the prompt text.

When your program runs input(), Python displays the prompt, pauses the program, and waits for the user to type something and press Enter or Return. Python grabs whatever the user types as a string, which you usually store in a variable for later use in your program.

📖 [Read in O'Reilly](https://learning.oreilly.com/library/view/-/9781394365562/c05.xhtml#2d5ce514-a30a-4d40-87ad-b30eed77dbf0)

---

### Concept 2

The join() method
The join() method is kind of the opposite of split() in that it glues two or more strings into a single string:

separator.join(list)

where:

separator is the string you want Python to use to separate each substring. If you don't want a separator, use the empty string.
list is a comma-separated list of the strings you want to join, surrounded by square brackets ([ and ]).

📖 [Read in O'Reilly](https://learning.oreilly.com/library/view/-/9781394365562/c05.xhtml#c8d5a159-4d80-445a-a8f1-4da26fe1f39b)

---

### Concept 3

One of the most popular use cases for Python code is working with text, which might be user input, data trapped in a comma-separated values (CSV) text file, data scraped from the web, and much more. To work with text, Python offers a couple of super-useful string object methods: split() and join().

The split() method
The split() method chops up a string into smaller bits for easier processing:

string.split([separator])

where:

string is the string object on which you want to perform the split.
separator is an optional character that defines how you want the string to be split. If you don't include separator, Python uses the space character.

📖 [Read in O'Reilly](https://learning.oreilly.com/library/view/-/9781394365562/c05.xhtml#2bd9df99-f33e-4c21-92a5-7c05fe31640b)

---

### Concept 4

If you just want to know whether a particular substring exists anywhere within a larger string, use the following

substring in string


where:

substring is the characters or characters that you want to check for in string.
string is the string in which you want Python to look for substring.
Python returns True if substring is anywhere in string; it returns False, otherwise

📖 [Read in O'Reilly](https://learning.oreilly.com/library/view/-/9781394365562/c05.xhtml#b42174b4-621e-4da3-b89d-b1f21a353f2d)

---

### Concept 5

startswith()

Returns True if a string begins with the specified substring; returns False, otherwise

veg = "kumquat"

print(veg.startswith("k"))

True

📖 [Read in O'Reilly](https://learning.oreilly.com/library/view/-/9781394365562/c05.xhtml#4508e89e-9d5f-4ad0-bac0-642f8b1da518)

---

### Concept 6

title()

Capitalizes just the first letter of each word in a string

print("the beaches".title())

The Beaches

upper()

Converts a string to uppercase letters

message = "Hello, world!"

print(message.upper())

HELLO, WORLD!

📖 [Read in O'Reilly](https://learning.oreilly.com/library/view/-/9781394365562/c05.xhtml#1b68cbb1-4c04-4aa3-8dec-50f70193ccc0)

---

### Concept 7

find()

Returns the position of the first instance of a substring within a string

fruit = "papaya"

print(fruit.find("p"))

0 (find() returns -1 if the substring isn't found)

lower()

Converts a string to lowercase letters

my_str = "TOO LOUD!"

print(my_str.lower())

too loud!

replace()

Replaces one substring with another within a string

message = "Hello, world!"

print(message.replace("world", "Python"))

Hello, Python!

📖 [Read in O'Reilly](https://learning.oreilly.com/library/view/-/9781394365562/c05.xhtml#7cc0b8db-bd50-4884-a3af-5ba5dde60424)

---

### Concept 8

veg = "kumquat"

print(veg.endswith("k"))

False

📖 [Read in O'Reilly](https://learning.oreilly.com/library/view/-/9781394365562/c05.xhtml#714e3842-4a4d-46a1-ba5e-c240de2719a4)

---

### Concept 9

TABLE 5-5 Useful String Methods

Method

What It Does

Example

Result

count()

Returns the number of instances of a substring within a string

fruit = "papaya"

print(fruit.count("a"))

3

endswith()

Returns True if a string ends with the specified substring; returns False, otherwise

📖 [Read in O'Reilly](https://learning.oreilly.com/library/view/-/9781394365562/c05.xhtml#d98044a0-1295-456e-b701-bfda11def6be)

---

### Concept 10

n Python, a string is an object, so like any object worthy of the name, a string comes with various methods that you can use to perform operations on that string. For each method, you use the following general syntax:

string.method([parameter(s)])

📖 [Read in O'Reilly](https://learning.oreilly.com/library/view/-/9781394365562/c05.xhtml#b7dc15c5-a1b4-44cb-a1a0-69e50bb06044)

---

### Concept 11

A better solution is to use an f-string — short for formatted string — where you slap an f in front of the string and surround each variable with braces ({ and }). Here's the same example, this time using an f-string (chapter05/example06.py):

name = "Alphonse"
total = 7
print(f"I hear {name} ate {total} cookies.")

📖 [Read in O'Reilly](https://learning.oreilly.com/library/view/-/9781394365562/c05.xhtml#db769f76-8d27-4c85-a3d8-35b7aa33f1a2)

---

### Concept 12

the following facts about Python strings:

A string is text surrounded by double (") or single (') quotation marks.
You can smush two strings together by using the concatenation operator (+). For example, "Cowa" + "bunga" produces "Cowabunga".
You can repeat a string by using the multiplication operator (*). For example, "yadda" * 3 produces 'yaddayaddayadda'.
You can convert a number to a string using Python's built-in str() function. For example, str(1812) produces the string "1812".
The special string "" (or '') is called the empty string because nothing is between the two quotation marks.

📖 [Read in O'Reilly](https://learning.oreilly.com/library/view/-/9781394365562/c05.xhtml#34a2db57-371b-451a-9ea6-5b47c17d80a1)

---

### Concept 13

Python follows the standard math rules for the order of operations — also known in the coding trade as PEMDAS:

Parentheses
Exponents
Multiplication and division
Addition and subtraction

📖 [Read in O'Reilly](https://learning.oreilly.com/library/view/-/9781394365562/c05.xhtml#d3e18b33-f8ea-4d06-8627-c409d2331a6a)

---

### Concept 14

TABLE 5-4 Python's Logical Operators

Operator

What It Does

Example

Result

and

Returns True if both expressions are True; returns False, otherwise

True and False

False

or

Returns True if at least one expression is True; returns False otherwise

True or False

True

not

Returns True if the expression is False; returns False otherwise

not True

False

📖 [Read in O'Reilly](https://learning.oreilly.com/library/view/-/9781394365562/c05.xhtml#dfab6c9a-5f2e-4828-becd-0591cc7d7d8f)

---

### Concept 15

False

📖 [Read in O'Reilly](https://learning.oreilly.com/library/view/-/9781394365562/c05.xhtml#d66ac5cd-8b2c-448a-9ceb-7a8dcc815895)

---

### Concept 16

<=

Less than or equal to

3 <= 2

📖 [Read in O'Reilly](https://learning.oreilly.com/library/view/-/9781394365562/c05.xhtml#5dfa890c-c35c-46cc-b8f6-a1d035ed97f6)

---

### Concept 17

TABLE 5-3 Python's Comparison Operators

Operator

Name

Example

Result

==

Equal to

5 == 5

True

!=

Not equal to

5 != 3

True

>

Greater than

7 > 3

True

<

Less than

2 < 1

False

>=

Greater than or equal to

4 >= 4

True

📖 [Read in O'Reilly](https://learning.oreilly.com/library/view/-/9781394365562/c05.xhtml#28264c98-967f-48e8-a379-6b1ae614c18a)

---

### Concept 18

TABLE 5-1 Python's Math Operators

📖 [Read in O'Reilly](https://learning.oreilly.com/library/view/-/9781394365562/c05.xhtml#48c8c801-9270-475e-96ec-0c454427a2ab)

---

### Concept 19

TABLE 5-2 Python Arithmetic Assignment Operators

📖 [Read in O'Reilly](https://learning.oreilly.com/library/view/-/9781394365562/c05.xhtml#4cb22c05-9993-4092-be74-05ba2f13ad05)

---

### Concept 20

%=

x %= y

x = x % y

📖 [Read in O'Reilly](https://learning.oreilly.com/library/view/-/9781394365562/c05.xhtml#6ed8f199-f0c8-4ec5-b9f5-6c02c88f94e2)

---

### Concept 21

Operator

Example

Equivalent

+=

x += y

x = x + y

-=

x -= y

x = x - y

*=

x *= y

x = x * y

/=

x /= y

x = x / y

**=

x **= y

x = x ** y

📖 [Read in O'Reilly](https://learning.oreilly.com/library/view/-/9781394365562/c05.xhtml#63733d3e-49c4-4a60-8119-846141e9280e)

---

### Concept 22

floating-point result.

📖 [Read in O'Reilly](https://learning.oreilly.com/library/view/-/9781394365562/c05.xhtml#b2742591-4e84-4254-925a-10d628120831)

---

### Concept 23

Operator

Name

What It Does

Example

Result

+

Addition

Adds values

2 + 3

5

-

Subtraction

Subtracts values

5 - 2

3

*

Multiplication

Multiplies values

4 * 2

8

/

Division

Divides values

8 / 2

4.0

//

Floor division

Returns only the integer portion of a division

7 // 2

3

%

Modulo

Returns the remainder after a division

7 % 2

1

**

Exponentiation

Raises one number to the power of another

2 ** 3

8

 If two numbers divide evenly, regular division (/) doesn't return an integer result, as you might expect. It always returns a

📖 [Read in O'Reilly](https://learning.oreilly.com/library/view/-/9781394365562/c05.xhtml#edc2d09a-9788-4c21-af07-d638cd5df2cf)

---

### Concept 24

cookies_eaten = 3
cookies_not_eaten = 2
total_cookies = cookies_eaten + cookies_not_eaten
print(total_cookies)

Here, cookies_eaten + cookies_not_eaten is the expression. The result — 5, in this case — is stored in the total_cookies variable.

📖 [Read in O'Reilly](https://learning.oreilly.com/library/view/-/9781394365562/c05.xhtml#bb2f6b1d-5824-445f-b7b0-ca259c44bab1)

---

### Concept 25

For example, here's a simple expression you could type at the REPL prompt:

>>> 2 + 2


The Python interpreter reads that and says, "Easy. That's 4." It evaluates the expression and displays the result onscreen.

Expressions get a whole lot more interesting and useful once you start using variables as operands. Here's an example (in this book's example files, refer to chapter05/example01.py):

📖 [Read in O'Reilly](https://learning.oreilly.com/library/view/-/9781394365562/c05.xhtml#65d0b838-2415-4660-b44d-4930e5b36970)

---

### Concept 26

Despite the Python interpreter's objections, sometimes your code really does need to mix data types in a particular way. To work around any errors that might crop up, you can use some built-in Python functions to convert — or coerce, in programming lingo — one data type into another:

str(number): Converts number into a string.
int(string): Converts string into a number. This conversion works only if string contains a valid integer written in digits and surrounded by quotation marks, like "42". If it says "forty-two" or includes any letters or symbols, Python will throw a tantrum.
float(value): Converts value from a string or an integer into a floating-point number. Again, if value is a string, it must be a valid integer or floating-point number in quotation marks.
bool(value): Converts value to a Boolean. Non-zero numbers and non-empty strings are converted to True; 0 and "" (the empty string) are converted to False.

📖 [Read in O'Reilly](https://learning.oreilly.com/library/view/-/9781394365562/c05.xhtml#ff13d050-d99c-42a0-b543-ffcfc38aadd2)

---

### Concept 27

However, sometimes mixing data types just doesn't work. For example, in Python you combine — or concatenate — two strings using the + operator. The expression "lolla" + "palooza" produces the string "lollapalooza". However, suppose you enter the following statement at the REPL prompt:

>>> account_number = "ac" + 12345

Instead of what you might expect — that the value ac12345 is now stored in the account_number variable — you instead the following error appears:

TypeError: can only concatenate str (not "int") to str

📖 [Read in O'Reilly](https://learning.oreilly.com/library/view/-/9781394365562/c05.xhtml#b4ce758f-2f23-4865-878c-28a7d5f20d7d)

---

### Concept 28

Python allows Booleans and integers to overlap, but mixing them intentionally in complex logic can confuse your future self — or anyone reading your code. It's best to use Booleans just for logic and integers just for math.

📖 [Read in O'Reilly](https://learning.oreilly.com/library/view/-/9781394365562/c05.xhtml#5cb7e9ca-b8d3-4b73-9f90-db7bfb0164c7)

---

### Concept 29

Boolean: The value True or the value False. A Boolean can be an expression result, a function return value, or an object property value. The Python interpreter uses the keyword bool to refer to the Boolean data type.

📖 [Read in O'Reilly](https://learning.oreilly.com/library/view/-/9781394365562/c05.xhtml#e21ff6f2-d4fe-4acd-95b0-b2ec12fc6c9b)

---

### Concept 30

Number: A numeric value, which can be either an integer such as 42 or a floating-point decimal such as 3.14159. A number can be a literal, the result of an expression, the return value of a function, or the value of an object property. The Python interpreter uses the int (for integer) and float (for floating point) keywords to refer to the number data type.

📖 [Read in O'Reilly](https://learning.oreilly.com/library/view/-/9781394365562/c05.xhtml#1b8fa496-1346-4da5-9ef0-516485c70d33)

---

### Concept 31

String: A text value, which can be a string literal such as "kumquat" or 'rutabaga', a value returned by one of Python's string methods (check out "Messing Around with Strings," later in this chapter), or text returned by a custom function or an object property. The Python interpreter uses the str keyword to refer to the string data type.

📖 [Read in O'Reilly](https://learning.oreilly.com/library/view/-/9781394365562/c05.xhtml#e722153f-646e-4af8-8fb2-1c2f19ed045c)

---

### Concept 32

Python doesn't mind if you declare multiple variables in a single statement, which is useful when you need to initialize two or more variables with the same value, such as:

player1_health = player2_health = 100

📖 [Read in O'Reilly](https://learning.oreilly.com/library/view/-/9781394365562/c05.xhtml#ca71c80e-e0a1-4545-944f-abc959324b0f)

---

### Concept 33

Although using all lowercase letters in your variable names isn't a requirement, I recommend that you do so. Lowercase names are faster to type, and you never have to worry about what capitalization you used when you declared the variable. Also, it's best to use descriptive names when you can. A name such as temp_celsius is clearer and easier to read than t_c or just t.

📖 [Read in O'Reilly](https://learning.oreilly.com/library/view/-/9781394365562/c05.xhtml#f220ea01-1443-401f-b9e2-a836b2019c2a)

---

### Concept 34

Must start with a letter or an underscore (_): The other characters can be a letter, an underscore, or a number.
Can't have spaces: If you need to use multiple words to make a variable name more descriptive, it's traditional in Python to use snake_case, where you separate the words using underscores. For example, user_name or high_score.
Are case-sensitive: For example, the names total, Total, and TOTAL refer to three different variables.

📖 [Read in O'Reilly](https://learning.oreilly.com/library/view/-/9781394365562/c05.xhtml#cfa6e1b4-3b96-4107-9b76-7be784a3cd20)

---

### Concept 35

If you're assigning a string literal, surround it with either double quotation marks (") or single quotation marks ('). If you're assigning a numeric literal, just type the number. If you're assigning a Boolean value, use True or False. That's it! No fuss. This is one reason why Python has a reputation for being beginner-friendly.

📖 [Read in O'Reilly](https://learning.oreilly.com/library/view/-/9781394365562/c05.xhtml#557c697c-fa97-4df0-9379-4d1eba6c60db)

---

### Concept 36

In Python, thankfully, you don't need any kind of keyword to declare a variable. Instead, you just get right down to it by thinking up a name for the variable and assigning it a value using the appropriately named assignment operator — =:

📖 [Read in O'Reilly](https://learning.oreilly.com/library/view/-/9781394365562/c05.xhtml#a3403b4d-5713-451c-bc38-c49e541be06e)

---

## ✅ Practice & Progress

- [ ] Read through all concepts
- [ ] Complete chapter exercises
- [ ] Apply concepts in practice project
- [ ] Review and make personal notes

## 🔗 Related Topics

*Add links to related Ansible or Python concepts here*

