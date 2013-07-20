h1. What is Verbal Expresstions?
Verbal Expressions is a small JavaScript library that allows you to write _regular expressions_ in natural language.

# API

Basic usage of Verbal Expressions is trough a singleton called `VerEx()`, that creates a new expression for you:
```javascript
var myExpression = VerEx();
```

### .add( expression )

**Description:** Append literal expression to the object.

| Parameter | Description   | 
|:----------|:--------------|
| _String_ **expression**  | Literal expression, not sanitized |

The following adds `<br>`-tag to all Windows-style line breaks
```javascript
my_paragraph = VerEx().add( "\r\n" ).replcase( my_paragraph, "<br>\r\n" );
```

### .startOfLine(), .startOfLine( enable )
**Description:** Mark the expression to start at the beginning of the line.

| Parameter | Description   | 
|:----------|:--------------|
| _Boolean_ **enable** (optional) | Enables or disables the line starting. Default value: true |

The following adds string "Newline:" to the beginning of each line
```javascript
var lorem = "Lorem ipsum\nDolor sit amet"
lorem = VerEx().startOfLine().replace( lorem, "Newline: " );

/* Outputs:
Newline: Lorem ipsum
Newline: Dolor sit amet
*/
```

The following adds line numbers to the beginning of each line

```javascript
var lineNumber = 1;
var lorem = "Lorem ipsum\nDolor sit amet"
lorem = VerEx().startOfLine().replace( lorem, function() { return lineNumber++ + ". "; } );

/* Outputs:
1. Lorem ipsum
2. Dolor sit amet
*/
```

You can also use the function as a part of any Verbal Expression chain. The following replaces only the strings that start from the beginning of the line:

```javascript
var lorem = "Lorem ipsum\nAnother Lorem ipsum";
lorem = VerEx().startOfLine().then( "Lorem ipsum" ).replace( lorem, "This gets replaced" );

/* Outputs:
This gets replaced
Another Lorem ipsum
*/
```