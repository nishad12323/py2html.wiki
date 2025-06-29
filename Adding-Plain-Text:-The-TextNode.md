# Adding Plain Text: The `TextNode`

Sometimes, you just need to add plain text to your page without any specific HTML tags around it. The TextNode() method is perfect for this.

```Python

# Add a simple text string
doc.TextNode("Hello, Py2HTML World!")

# You can also add multiple text nodes
doc.TextNode("This is a second line of text.")
```

>[!Tip]
>You can also add text directly by "calling" the `Parent` object itself. This is a convenient shorthand for `TextNode` when `escape=True` (which is the default).
>
>```Python
>doc("This text was added by calling the Parent object directly.")
>doc("And another line!", "You can even pass multiple arguments, they will be joined by a space.")
>```

## Challenge 1.3: Add Some Text
To your my_doc.py file, add two `TextNode` elements to my_page with different messages, such as "Welcome to my page!" and "This page was built with Python!".

## Quiz 1.3.1: TextNode Basics
**1. Which method is explicitly used to add plain text content without any specific HTML tags?**  
a) `add_text()`  
b) `Paragraph()`  
c) `TextNode()`  
d) `Text()`  

**2. What is a convenient shorthand for `doc.TextNode("Some text")`?**  
a) `doc.add("Some text")`  
b) `doc.text("Some text")`  
c) `doc("Some text")`  
d) `doc().plain_text("Some text")`  

<details>
<summary><h2>Answers</h2></summary>
<b>Question 1:</b> B<br>
<b>Question 2:</b> B
</details>


---
[◄ Previous](https://github.com/nishad12323/py2html/wiki/Setting-your-page-topic) | Next ►  
[Module Overview](https://github.com/nishad12323/py2html/wiki/Module-1:-Py2HTML-Fundamentals)