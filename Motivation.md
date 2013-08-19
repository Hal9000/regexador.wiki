Regular expressions have a very terse syntax. There are several historical reasons for this:
- Arguably they originate in mathematics as opposed to computer science.
- They were created by very smart people who were accustomed to terse syntax.
- They found their way into computer science at a time when memory was extremely precious or expensive (witness the decision in Unix to represent end-of-line as a single linefeed rather than as "carriage return + linefeed").
- Those same people were people who hated to type (thus giving us abbreviations such as ls and mv).

Compared to programming in binary via toggle switches (or to using paper tape or punched cards), this traditional syntax was a breath of fresh air. However, while languages in general have become more sophisticated and readable, regular expression syntax has not changed quite so much.

Personally, I find regular expressions hard to read and understand. Here are a few reasons:
- There are no keywords -- only punctuation.
- Only context determines meaning of overloaded characters
-  These symbols all have special meanings: ^$.\[]()+\*?  (and others)
- ^ has at least three different meanings
- ? has at least three different meanings
- [ and ] each have two or three different meanings
- Some escape sequences such as \b have multiple meanings
- There is little mnemonic value in such characters as ^ and $
- Parentheses aren't just for grouping, but for specifying captures
- Character literals are "naked"
- Excessive punctuation makes use of backslash common
- Repetition is strictly postfix form
- Typically (except for Ruby's /x): They're not multi-line, they don't allow comments, and whitespace is highly significant.
- There's no way to avoid duplication (e.g.) by assigning subexpressions to variables.
- Other things issues I have forgotten

The essential concept behind Regexador is to treat traditional syntax as an antipattern: Whatever might be difficult in the usual syntax, let's do it in a different way (and we hope a better way) in Regexador.

