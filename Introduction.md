The behavior of a chatbot built with ZimmerBot builds on a set of rules declaring "triggers" and "actions". The trigger indicates when the rule is to be executed and the action is the operation for the chatbot to perform - most often simply spelling out some text, but it may also even be executing code that reaches out to external service for help.

Triggers use either regular expression matching on the user input or a more "fuzzy" intent matching where the user input is matched against various intent patterns to derive the users intent. Intent patterns are matched using statistical algorithms and allows for some variations that are hard to encode in regular expressions.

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

ZimmerBot loads all of it's configuration from a set of configuration files with the extension *.zbot. Typically these files are organised as follows:

* intent_xxx.zbot - defines various intents for use in other files. The same intent may be used in different contexts and thus it makes sense to define them in separate files.
* topic_xxx.zbot - defines rules for one specific topic, like for instance all the rules need to talk about the weather and get a weather forecast.
* facts_xxx.zbot - defines facts known by the chatbot using the semantic Resource Definition Framework (RDF) as the underlying [knowledge representation](knowledge-representation).

## Runtime

ZimmerBot is basically a .NET library that functions as a runtime environment for a chatbot - it accepts inputs and generates output, but it is not connected any user-faced input/output channel such as the command line or a website - this is something a programmer must add before anyone can interact with the chatbot.

To get started quickly though, ZimmerBot comes with a pre-configured [console application](console-application) which can be started from the Windows command line. Use this application to play with ZimmerBot.

Beware that ZimmerBot's runtime works asynchronously, meaning your program passes inputs to the runtime and then waits for callbacks providing output at some time later on. Using an asynchronously protocol like this allows the chatbot to return with multiple, delayed, messages as a response to user input - or even generate output all by its own, if for instance it is configured to congratulate the user if it turns out to be his/her birthday.