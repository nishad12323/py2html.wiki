# The `Parent` Object: Your Web Canvas

At the very core of Py2HTML is the Parent class. Think of it as the ultimate container for your entire web page, representing the <body> of an HTML document, or sometimes even a <div> that holds other elements. Every piece of content, every button, every image you add will ultimately reside within a Parent object, either directly or nested within other elements that are themselves within a Parent.

When you create an instance of Parent, you're essentially setting up an empty canvas. Py2HTML maintains an internal list of all the HTML elements (or "tags") you add to this Parent object. When it's time to generate the HTML, it iterates through this list and compiles everything into a valid web page.

```Python
from py2html import Parent

# Create your main document object
doc = Parent()
```

## Challenge 1.1: Initiate Your First Document
Create a Python file named `my_doc.py`. Inside this file, import the `Parent` class and create a new `Parent` object named `my_page`.

## Quiz 1.1: Understanding the `Parent` Object
**1. What is the primary purpose of the `Parent` class in Py2HTML?**  
a) To define CSS styles.  
b) To serve as the main container for HTML elements.  
c) To handle network requests.  
d) To execute JavaScript code.  


**2. How do you create an instance of the `Parent` class?**  
a) `Parent.new()`  
b) `Parent()`  
c) `new Parent()`  
d) `create_parent()`

<details>
<summary><h2>Answers</h2></summary>
<b>Question 1:</b> B<br>
<b>Question 2:</b> B
</details>

---
[**Next ►**  
](https://github.com/nishad12323/py2html/wiki/Setting-your-page-topic)**[Module Overview](https://github.com/nishad12323/py2html/wiki/Module-1:-Py2HTML-Fundamentals)**