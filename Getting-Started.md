If you don't know what a parser or a gammar is, this is the place for you. Quoting the website:

> Parsers derive meaning from arbitrary text. They have many different applications, from programming language creation, to decoding JSON, to translating between different formats.
>
> Pasukon allows you to create a parser by using it's friendly domain-specific language to define a grammar.

A grammar is simply some plain text that is given to Pasukon as input. You can think of it as a tiny programming language (which is what domain-specific language means!).

Pasukon's output is a **parser**. Parsers takes some text, and report whether that text is valid or not. For example, you can have a parser that matches the character `A`. `parser.parse('A')` will be valid, and everything else (eg: `parser.parse('B')` or `parser.parse('BCA')`) won't.

To make such a parser, we can use this grammar:

```
lex
  match A 'A'
/lex

start
  | :A
  ;
```

The easiest way to try the grammar is using the [online editor](https://pasukon.rocks/#try-it).

If you want, you can also do it programatically. Save the as `grammar.pasukon`, then load it up and try the generated parser:

```javascript
const fs = require('fs')
const Pasukon = require('pasukon').Pasukon
const parser = new Pasukon(fs.readFileSync('grammar.pasukon').toString())
parser.parse('A') # => "A"
```

## Lexing
The grammar is divided in two parts: The lexing step &mdash; also known as tokenizing &mdash; and the parsing step. 

The lexing step is defined between `lex` and `/lex` tags, and transforms the input into meaningful tokens. Let's see an example:

```
lex
  match A 'A'
  match B 'B'
/lex
```

If we give it the input `"AB"` it will return something like `[<Token A>, <Token B>, <Token EOF>]`. This step makes it easier (and faster) for the parser to do it's work later on. Each token is an object, which holds the matched string, as well as it's position.

You can also match using [Regular Expressions](https://en.wikipedia.org/wiki/Regular_expression):

```
lex
  match IDENTIFIER /[a-zA-Z][a-zA-Z0-9_-]*/
/lex
```

The above will match any string starting with a letter, followed by any letter or number, as well as the characters `-` and `_`. It's important to note that the match is tested from top to bottom, so in this case:

```
lex
  match A 'A'
  match IDENTIFIER /[a-zA-Z][a-zA-Z0-9_-]*/
/lex
```

For the input `"ABC"` it will match `[<Token A>, <Token "BC">, <Token EOF>]`. If we wanted to match `ABC` as `IDENTIFIER`, we need to move that match before `match A 'A'`.

Besides matching, we can also ignore some particular input, like whitespace. We can use the `ignore` keyword:

```
lex
  match  A          'A'
  match  IDENTIFIER /[a-zA-Z][a-zA-Z0-9_-]*/
  ignore WHITESPACE /\s+/
/lex
```

When ignoring, the matched token will be silently skipped. This is useful, as otherwise the lexer will complain that it found some invalid input.

## Writing Your Own Lexer
Pasukon allows you to define your own lexer, for when the built-in lexer just isn't enough. Instructions on how to do that is out of the scope of this article, feel free to check out the documentation for that [here](https://github.com/gosukiwi/Pasukon/wiki/Writing-a-Custom-Lexer).