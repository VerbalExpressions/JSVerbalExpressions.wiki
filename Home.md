Here you can find the API documentation for Verbal Expressions

## What is Verbal Expressions?
Verbal Expressions is a small JavaScript library that allows you to write _regular expressions_ in natural language.
[Cars](http://snapclub2014.github.io/)
## Basic usage
Basic usage of Verbal Expressions is through a singleton, called `VerEx()`, that creates a new expression for you:
```javascript
var myExpression = VerEx();
```

##API 

### Modifiers
* .anything()
* .anythingBut( value )
* [.endOfLine()](wiki/.endOfLine(\))
* [.find( value )](wiki/.find(-value-\))
* [.maybe( value )](wiki/.maybe(-value-\))
* [.startOfLine()](wiki/.startOfLine(\))
* [.then( value )](wiki/.then(-value-\))

### Special characters and groups
* .any( value )
* .anyOf( value )
* [.br()](wiki/.br(\))
* [.lineBreak()](wiki/.lineBreak(\))
* [.range( from, to)](wiki/.range(\))
* [.tab()](wiki/.tab(\))
* [.word()](wiki/.word(\))

### Modifiers
* .withAnyCase()
* .stopAtFirst()
* .searchOneLine()

### Functions
* .replace( source, value )

### Other
* [.add( expression )](wiki/.add(-expression-\))
* .multiple( value )
* [.or()](wiki/.or(\))