# Getting ISO/IEC 14977
Syntaxes are usually described in BNF, ABNF or some variant of EBNF. Spot understands the ISO/IEC 14977 Ebnf variant.
Luckily the standard is free and you can get it [here](http://standards.iso.org/ittf/PubliclyAvailableStandards/s026153_ISO_IEC_14977_1996(E).zip), you just have to pinky swear with ISO that you wil not do suspicious stuff with it.

# Testing Your Syntax
Let's say you have a syntax, in iso ebnf (ISO/IEC 14977), for identifiers, something like this.

```
identifier =
    letter, { letter | digit } ;

letter = 
    "A" | "B" | "C" | "D" | "E" | "F" | "G" |
    "H" | "I" | "J" | "K" | "L" | "M" | "N" |
    "O" | "P" | "Q" | "R" | "S" | "T" | "U" |
    "V" | "W" | "X" | "Y" | "Z" | "a" | "b" |
    "c" | "d" | "e" | "f" | "g" | "h" | "i" |
    "j" | "k" | "l" | "m" | "n" | "o" | "p" |
    "q" | "r" | "s" | "t" | "u" | "v" | "w" |
    "x" | "y" | "z" ;
    
 digit =
    "0" | "1" | "2" | "3" | "4" |
    "5" | "6" | "7" | "8" | "9" ;
```

In this case I have called the file **Identifiers.ebnf**. 
Then we will create a file called **Tests.srtl** looking like this

```
test
    input
        "A"
    is valid
    
test
    input
        "a"
    is valid

test
    input
        "Ab"
    is valid

test
    input
        "ab"
    is valid

test
    input
        "A1"
    is valid

test
    input
        "a1"
    is valid

test
    input
        "1A"
    is not valid

test
    input
        "1a"
    is not valid
```

Place the two files in the same directory. Now type `spot test Test.srtl Identifiers.ebnf` in the command line to see that all the tests passes.
Notice that Spot doesn't actually say anything if there is nothing wrong, no news is good news, in this case. But change
the last line from **is not valid** to **is valid** like this

```
test
    input
        "1a"
    is valid
```

Run the command again and you will get this message

```
Tests.srtl at 36:1: The test's validity assumption doesn't match the syntax.
Rule trace:
        Rule "identifier" entered at 1:1: encountered an error at 1:1:
```

Here we get a lot of information to go on.

The first line *Tests.srtl at 36:1: The test's...* tell us which line in which file the test was defined and that the test's validity assumption of the input was incorrect according to the syntax.

The second line is the **Rule trace** which is practically the same as a stack trace. It gives you the exact path
that led to the error. Notice that the positions given in the rule trace are positions in the string after the **input** keyword.
