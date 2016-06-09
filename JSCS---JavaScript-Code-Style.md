JSCS is a code style linter/formatter for programmatically enforcing your style guide.

# Installation
* Install jscs `npm install jscs -g`
* Add it to your project `npm install --save-dev gulp-jscs`
* Install the sublime jscs [plugins](https://github.com/simian-lab/simian-lab.github.io/wiki/SublimeText#jscs)

# Use
* Create a configuration file named `.jscs.json` at the root of your project with the next premade rules
```json
{
  "requireCurlyBraces": [ "if", "else", "for", "while", "do" ],
  "requireSpaceAfterKeywords": [ "if", "else", "for", "while", "do", "switch", "return" ],
  "requireSpacesInFunctionDeclaration": {
    "beforeOpeningCurlyBrace": true
  },
  "requireSpacesInFunctionExpression": {
    "beforeOpeningCurlyBrace": true
  },
  "requireSpacesInAnonymousFunctionExpression": {
    "beforeOpeningCurlyBrace": true
  },
  "requireSpacesInConditionalExpression": {
    "beforeConsequent": true,
    "afterConsequent": true
  },
  "validateQuoteMarks": "'",
  "disallowMultipleLineStrings": true,
  "maximumLineLength": 150,
  "requireBlocksOnNewline": 1,
  "requireSpaceBeforeBlockStatements": 1,
  "validateIndentation": 2,
  "requireVarDeclFirst": true,
  "requireSpacesInsideObjectBrackets": "all",
  "requireSpacesInsideArrayBrackets": {
    "allExcept": [ "[", "]", "{", "}" ]
  },
  "disallowIdentifierNames": [ "this", "arguments", "that", "self" ],
  "validateCommentPosition": {
    "position": "above"
  },
  "disallowSpacesInFunctionDeclaration": {
    "beforeOpeningRoundBrace": true
  },
  "requireCamelCaseOrUpperCaseIdentifiers": true,
  "requireSpaceBeforeBinaryOperators": ["+", "-", "/", "*", "=", "==", "===", "!=", "!=="],
  "requireSpaceAfterBinaryOperators": ["+", "-", "/", "*", "=", "==", "===", "!=", "!=="]
}
```
* If you want to check an entire folder just open a console and write `jscs ~/Path/of/proyect/`
* If you want to check a file, write `jscs ~/Path/of/proyect/file.js -m 9999`; The "-m" it's to view all the errors
* If you want to Autofix the errors in a file, write `jscs ~/Path/of/proyect/file.js -m 9999 --fix`
* The sublime plugin will highlight the errors
* *¡Make sure you got enable the linter!* `ctr/cmd + Shift + P` > `SublimeLinter: Enable Linter`
