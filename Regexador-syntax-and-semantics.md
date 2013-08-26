The syntax of Regexador is partly experimental in nature. This means that **it may change** as the project evolves. As the initial author (Hal Fulton), I made some syntax choices were made for reasons that were arbitrary or aesthetic, a mere attempt to "shake things up" by being new or original. I am curious to see how some of it will be received. 

In general, Regexador is line-oriented. There is no explicit provision for line continuation or for expressions that span multiple lines. This is intentional, as it encourages the breaking up of longer expressions into shorter ones. If a pattern is excessively long, it can (and should) be broken into parts by assigning those parts to variables.

The exception to this is the "match clause" itself. This can be written as a single line or in a multi-line form. Where capture variables are used (as we shall see), the multi-line form is necessary.

Comments in Regexador work as in Ruby: Everything from # to the end of the line is a comment. In addition, blank lines are allowed anywhere and are not significant.

Now: Let's look at data types and expressions.

**Characters, strings, and numbers**

- A character literal is simply a character preceded by a backtick (`).
- There is a tentative plan to allow Unicode character literals via a notation
  such as &2345 (meaning codepoint 0x2345). This is not yet implemented.
- A character string is enclosed in double quotes.
- There is no real difference between a character literal and a string literal of length 1.
- There are integers in Regexador, but they are nonnegative (unsigned) and there is no arithmetic possible with them at this time.

**Ranges, classes, and negations**

- An explicit character class is enclosed in single quotes.
- A character range is two character literals separated by a hyphen.
- Thus 'abcdefg' is the same as `a-`g (or in traditional syntax [abcdefg] is the same as [a-g])
- A POSIX "named class" can be specified by preceding its name by a percent sign.
- Negation is accomplished by the tilde (~); in a character range, it replaces the hyphen.
- Thus ~'abcdefg' means the same as `a~`g ([^abcdefg] or [^a-g])
- A negated character yields a class: ~`x in traditional syntax is [^x]
- There is no such thing as a negated string or negated integer.

**Anchors and other predefined entities**

- Most of these which have traditionally been expressed as single characters are now like keywords.
- They differ from ordinary keywords (or variables) in that they are fully capitalized.
- Some are concepts taken from traditional regular expressions:
    * WB (word boundary - same as /^/)
    * BOS (beginning of string - same as /\b/)
    * EOS (end of string - same as /$/)
    * ANY (any character - same as /./)
- Some are aliases for other entities:
    * X (same as ANY)
    * D (same as D9 or traditionally /[0-9]/ or /[\[:digit:]]/)
- Some are merely for convenience
    * CR (carriage return)
    * LF (linefeed)
    * SPACES (/[ \t]*/)

**Repetition**

- Any pattern may be "repeated" using a prefix form (rather than the traditional postfix form).
- The syntax is simply an integer (or a pair of comma-separated integers) followed by an asterisk and a pattern.
- Thus 3 * "abc" in traditional syntax would be /abcabcabc/ or better /(abc){3}/
- Or 3,5 * `x would correspond to /x{3,5}/ 
- Limitation: There is currently no way to specify "unlimited" repetitions as with /x{3,}/
- The keyword **any** means "0 or more": any `x  means /x*/
- The keyword **many** means "1 or more": many `x  means /x+/
- The keyword **maybe** means "0 or more": maybe `x  means /x?/

**Concatenation, alternation, and precedence**

- Keywords such as any/many/maybe bind tightly with their arguments
- Concatenation of patterns is the next lower level of precedence
- Alternation is the lowest level of all
- Parentheses are allowed
- Example: "abc" "def" means the same as "abcdef"  (/abcdef/)
- Example: "abc" 'def' in traditional syntax is /abc[def]/
- Example: "abc" maybe "def" "ghi" is the same as "abc" (maybe "def") "ghi"  (which means /abc(def)?ghi/)
- Example: "abc" | "def" 'ghi'  is the same as "abc" | ("def" 'ghi') (meaning /abc|(def[ghi])/

**Variables and definitions**

- the definitions section is optional and is used to define "pieces" that will make up the pattern
- variable names start with a lowercase letter and may contain lowercase letters, underscores, and digits
- variables may not be named the same as any keyword 
- a variable may only be assigned a value which is a pattern or an integer
- ordinary variables are distinct from "match variables" which start with an @ and only appear in the match clause
- (Not implemented yet) The match will allow parameters to be passed into the match:
    * parameters look like Ruby symbols (:name)
    * they are passed in as keys in a hash
    * a parameter may only have a value that is a string or number
    * parameters may be referenced anywhere a string or number may appear
    * thus they may appear in the definitions section or in the match clause

**The match clause**

- the match clause follows the definition section and is used to describe the exact form of the pattern
- it always starts with the keyword "match" and ends with the keyword "end"
- in the one-line form, all tokens are specified on a single line
- in the multi-line form: 
    * "match" and "end" each appear on lines by themselves
    * each intervening line represents a single sub-pattern 
    * a pattern may be stored by assigning it to a "match variable"
    * match variables (starting with @) are available later as named captures

**More examples**

Here are some short programs illustrating some of what is described in the previous paragraphs.

    # Match an IP address
    dot = "."
    num = "25" D5 | `2 D4 D | maybe D1 0,2*D
    match WB num dot num dot num dot num WB end

    # Match multiple kinds of credit card numbers
    visa     = `4 12*D maybe 3*D
    mc       = `5 D5 14*D
    discover = `6 ("011" | `5 2*D) 12*D
    amex     = `3 '47' 13*D
    diners   = `3 (`0 D5 | '68' D) 11*D
    jcb      = ("2131"|"1800"|"35" 3*D) 11*D
    match visa | mc | discover | amex | diners | jcb end

    # Match a US phone number (with captures) 
    match
      @area_code = 3 * D
      `-
      @prefix = 3*D
      `-
      @last4 = 4*D
    end

**Known bugs and limitations**

Some of these will be fixed or changed in the future. Others may not.
- There are almost certainly still problems with escaping regex meta-characters.
- The generated regex often has extraneous parentheses.
- Numbered captures are not supported (but named captures are encouraged)
- No syntax checking is currently done on such things as POSIX character class names.
- Expressions cannot be split across lines. There is currently no plan to change this.
- Named captures are methods on the returned match object. Therefore it is possible for a capture variable to conflict with an ordinary method name on a class. This may change.
- There is no attempt to optimize or minimize the generated regex.
- Parsing is probably "slow." As it is rarely done and the input should be small, this may not matter.

**What's missing? What's planned?**

There are several pieces of functionality that are planned but don't exist yet.

The most important missing pieces are:
- No case insensitivity
- No concepts such as greedy, non-greedy, lazy
- No backreferences
- No lookahead (positive or negative)
- No lookbehind (positive or negative)
- No possessive quantifiers

Additionally:
- We currently cannot pass parameters into the match
- Currently variables cannot replace numbers in a repetition
- Many useful anchors and other entities are not yet defined
- No support yet for explicitly specifying a Unicode codepoint (&nnnn) as a character
- The to_regex method does not have an option to output a /x-style (multiline) regex

Possible future developments:
- a "thru" keyword:     thru "abc"     # means /.*abc/
- possibly "next" and "last"
- "last" same as "thru":    last "abc"   # /.*abc/
- "next" is non-greedy:     next "abc"   # /.*?abc/
- a "between" keyword:  between \`< `>  # means /\\<[^\\<\\>]*\\>/
