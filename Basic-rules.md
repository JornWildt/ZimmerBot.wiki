The most basic rule uses `>` to indicate a regular expression match and `:` for output text. For instance the following rule that matches the input "hello" (and nothing but that) and then generates the output "Hi, nice to meet you".

    > Hello
    : Hi, nice to meet you

You can do pattern matching with `+` and `*` to match at least one word (and more) or zero words (and more). As an example, the following rule uses `+` to match one or more words for your name:

    > hello my name is +
    : Hi <1>

The output text references a placeholder `<1>` which will be substituted with the first matching input of either `+` or `*`. So a dialog could look like this:

    > hello, my name is Johnathan Livingstone
    BOT: Hi Johnathan Livingstone
