Regular expression triggers uses various wild card techniques to match user input. With these patterns there is no guessing or fuzzy matching the input - either there is an exact match, or there is no match.

Regular expression matching is specified with the `>` character, as in the following pattern that matches either "I like vanilla" og "I like chokolate":

    > I like (vanilla | chokolate)

The ZimmerBot language recognizes the following types of expressions in triggers:

    TEXT - Exact match of the characters in TEXT.

    space - Blank space delimites word sequences.

    *    - Zero or more words.

    +    - One or more words

    ?    - Zero or one occurency of the expression preceding the question mark.

    expr1 | expr2 - Either expression expr1 or expression expr2

    ( expr ) - Grouping of the expression inside the parentheses.

   
Examples:

    The brown fox - Matches exactly the words "The brown fox" and nothing else.

    The brown fox | hello - Matches either "The brown fox" or "hello" and nothing else.

    