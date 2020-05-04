Regular expression triggers uses various wild card techniques to match user input. With these patterns there is no guessing or fuzzy matching the input - either there is an exact match, or there is no match.

Regular expression matching is specified using the `>` character, as in the following pattern that matches either "I like vanilla" or "I like chocolate":

    > I like (vanilla | chocolate)

The ZimmerBot language recognizes the following types of expressions in triggers:

    TEXT - Exact match of the characters in TEXT.

    space - Blank space delimits word sequences.

    *    - Zero or more words.

    +    - One or more words

    ?    - Zero or one occurency of the expression preceding the question mark.

    expr1 | expr2 - Either expression expr1 or expression expr2

    ( expr ) - Grouping of the expression inside the parentheses.

   
Examples:

    The brown fox - Matches exactly the words "The brown fox" and nothing else.

    The brown fox | hello - Matches either "The brown fox" or "hello" and nothing else.

    I like (vanilla | chocolate) - Matches either "I like vanilla" or "I like chocolate".

    I like + - Matches "I like" plus anything else the user adds, like "I like cats and dogs".

    I like * - Matches "I like" plus anything else the user adds - even an empty string.

    I like (hot | cold)? tea - Matches "I like hot tea", "I like cold tea" and "I like tea".

# Output matches

Any wildcard matched will be made available in the output template as a numbered placeholder. Such placeholders can the be referenced in the output template as `<1>` ... `<N>`.

Here is one example that combines wildcard matches and placeholders:

    > I like (hot | cold) tea
    : I also prefer my tea <1>

The numbers are assigned from left to right when going through the expression.