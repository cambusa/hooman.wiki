## Hooman meta-language specification

__License: Creative Commons Zero v1.0 Universal__

Hooman is a metalanguage with which it is possible to represent data in a hierarchical way similar to XML, JSON and YAML.

Hooman is deliberately devoid of any syntactic tinsel and the hierarchy is expressed through indentations as for Python: 
with this we wanted to create a highly human-writable format. 
You must not use "equal" for the assignment, the values must not be enclosed in quotation marks 
and you must not open and close parentheses or marks. Blank lines or lines containing only spaces and tabs are ignored. 

### Variables

A **variable** is represented by the first word from the left - consisting of letters of the English alphabet, 
digits and underscores - which is encountered on a line of the document, after spaces and / or tabs.

The parser must not distinguish between lowercase and uppercase characters.

By default, a tabulator equals four spaces, but you can use a different number of spaces for indentation: 
the important thing is that the choice is consistent throughout the entire document. 
The first indentation with spaces is taken as a reference to establish equivalence with a tabulation character. 

### Values

A **value** assigned to a variable can be of two types:

* a **simple** value, consisting of the string following a variable on the same line, trimmed with spaces and tabs.

* a **complex** value, consisting of the sub-document underlying the variable and indented by a tabulation.

There are no other simple types outside of strings, but, as we will see, it is possible to define 
any type of data using syntactic rules.
If we want to assign a simple but multi-line value to a variable, we can use the guillemot (```<<``` ... ```>>```).

Let's take a first simple example of a hooman document. 

```
hooman 
    version 1

company
    employees
        1
            name Johann Sebastian Bach
            info
                <<
                    Bach was born in 1685 in Eisenach, 
                    in the duchy of Saxe-Eisenach, into an 
                    extensive musical family.
                >> 
        2
            name Emmy Noether
            info
                <<
                    Noether was born to a Jewish family 
                    in the Franconian town of Erlangen; her father was 
                    the mathematician Max Noether.
                >>
```

Note that the recommended style for variables is to use only lowercase characters to avoid unnecessary key presses.

In the example, ```company```, ```employees```, ```1``` and ```2``` are complex variables, 
while ```name``` and ```info``` are simple variables.

The syntax provides for the possibility of assigning a mark to the guillemots in order to inform the 
user of the document about the format of the underlying string.

For example, we could write:

```
chapter 
    <<latex
        $\int{\frac{Mx+N}{p(x)}dx}=\lambda \times ln(p)+\mu 
        \times arctg\frac{p'}{\sqrt{-\Delta}}$
    latex>>
```

### Comments

A line starting with three asterisks ```***``` will be ignored by the parser: this will allow us to comment on parts of the document with explanatory notes:


```
chapter 
    *** Method for integrating fractional rational functions with negative delta
    <<latex
        $\int{\frac{Mx+N}{p(x)}dx}=\lambda \times ln(p)+\mu 
        \times arctg\frac{p'}{\sqrt{-\Delta}}$
    latex>>
```
