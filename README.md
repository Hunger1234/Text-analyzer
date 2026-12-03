# Text Analyzer

A command-line program that analyses one of three sample texts after a simple user login. Created as the first project of the Engeto Online Python Academy.

## Features

- Login with a username and password checked against a list of registered users
- Choice of one of three built-in texts
- Counts of all words, titlecase, uppercase and lowercase words, and numbers
- Sum of all numbers in the text
- Bar chart of word lengths printed directly in the terminal

## Requirements

Python 3.8 or newer. No external libraries are needed.

## Usage

```bash
python main.py
```

Log in with one of the demo accounts, for example username `bob` and password `123`, then enter a number from 1 to 3 to choose a text.

## Example output

```
Welcome to the app, Bob!
We have 3 texts to be analyzed.
-----------------------------------------
There are 54 words in the selected text.
There are 11 titlecase words in the text.
There are 1 uppercase words in the text.
There are 38 lowercase words in the text.
There are 4 numeric strings.
The sum of all the numbers is  8540
-----------------------------------------
LENGTH | OCCURRENCES      | NR. OF WORDS
-----------------------------------------
     1 |                * |            1
     2 |       ********** |           10
     3 |            ***** |            5
     4 |      *********** |           11
     5 |      *********** |           11
     6 |             **** |            4
```
