Secret Code Translator

A simple Python program that can encode and decode messages using a custom secret code language.
The script transforms each word based on specific rules and lets the user choose between coding and decoding modes.

Features
1. Encoding Rules

When encoding:

If a word has 3 or more characters:

Remove the first letter, append it to the end.

Add 3 random characters at the start and end (in this version, fixed strings dsf and jkr are used).

If a word has less than 3 characters:

Simply reverse the word.

2. Decoding Rules

When decoding:

If a word has less than 3 characters:

Reverse it back.

If a word has 3 or more characters:

Remove the first 3 and last 3 characters.

Take the last letter and move it to the front.

How It Works

The program asks the user for:

A message

A mode:

Enter 1 for Coding

Enter 0 for Decoding

It then processes each word in the message according to the rules above.

Notes

The "random characters" used in encoding are fixed strings (dsf and jkr).

You can modify them in the code to generate true randomness.
