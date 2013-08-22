This is an informal representation of Regexador syntax in BNF (or actually a variant of BNF).
It is used to generate the syntax diagrams (railroad diagrams) in the next section of the wiki, 
via the site <http://railroad.my28msec.com/rr/ui>.

For simplification:
- This is *not* a rigorous grammar
- Things like LowerCaseLetter, Digit, PrintableChar are not defined
- EOL means end-of-line
- Spaces are left out of these definitions
- Not all predefined entities are listed
- Not all POSIX classes are listed
- It is understood that keywords cannot be used as variable names

To understand BNF, see any reference.

     Program  ::= Definitions? MatchClause

     Definitions ::= Assignment*
     Assignment  ::= Variable '=' Value EOL
     Variable ::= LowerCaseLetter (LowerCaseLetter | Digit | '_')*
     Value ::= Number | Pattern  

     MatchClause ::= OneLineClause | MultilineClause
     OneLineClause ::= 'match' Pattern+ 'end'
     MultiLineClause ::= 'match' EOL MatchLine+ 'end'
     MatchLine ::= ( CaptureVar '=' )? Pattern EOL
     CaptureVar ::= '@' Variable

     Pattern  ::= Concatenation ( '|' Concatenation )*
     Concatenation ::= FancyPattern+
     FancyPattern ::= SimplePattern | Qualifier | Repetition | Parenthesized
     SimplePattern ::= Predefined | Range | NegatedChar | POSIXClass | String | CharClass | Char | Variable
     Qualifier ::= ( 'any' | 'many' | 'maybe' ) FancyPattern
     Repetition ::= Number ( ',' Number )? '*' FancyPattern
     Parenthesized ::= '(' Pattern ')'
     Predefined ::= BOS | EOS | WB | many_others

     Char ::= '`' PrintableChar
     String ::= '"' PrintableChar* '"'
     NegatedChar ::= '~' Char
     Range ::= Char ('-' | '~') Char
     
     CharClass ::= '~'? "'" Char+ "'"
     POSIXClass ::= '%' ("alpha" | "alnum" | "digit" | many_others)