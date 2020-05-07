The behavior of a chatbot built with ZimmerBot builds on a set of rules declaring "triggers" and "actions". The trigger indicates when the rule is to be executed and the action is the operation for the chatbot to perform - most often simply spelling out some text.

Triggers uses either regular expression matching on the user input or a more "fuzzy" intent matching where the user input is matched against various intent patterns to derive the users intent. Intent patterns are matched using statistical algorithms and allows for some variations that are hard to encode in regular expressions.

## Regular expression triggers

The most basic rule in ZimmerBot uses `>` to indicate a [regular expression trigger](Regular-expression-triggers) and `:` for output text. Like for instance the following rule that matches the input "hello" (and nothing but that) and then generates the output "Hi, nice to meet you".

    > Hello
    : Hi, nice to meet you

You can do pattern matching with `+` and `*` to match at least one word (and more) or zero words (and more). As an example, the following rule uses `+` to match one or more words for your name:

    > hello my name is +
    : Hi <1>

The output text references a placeholder `<1>` which will be substituted with the first matching input of either `+` or `*`. So a dialog could look like this:

    > hello, my name is Johnathan Livingstone
    BOT: Hi Johnathan Livingstone

## Intent matching

ZimmerBot may also do intent-matching, that is, configuring various "intents" in one part and then trigger rules based on those intents in another part.

Intents are defined using the keyword "pattern"

    ! pattern (intent = which_day_is_it, type = question)
    {
      > which day is it
      > what day is it
      > which day is it today
    }

and intents can then be matched with `>>` as here:

    >> which_day_is_it
    : Your best day

There is much more to intent matching as described in [Intent matching](intent-matching).

## Configuration files

