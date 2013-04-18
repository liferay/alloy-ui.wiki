# JavaScript Style Guide

All code in any code-base should look like a single person typed it, no matter how many people contributed.

## Linting

Use [JSHint](http://www.jshint.com/) to detect errors and potential problems. This is already included into [Yogi Alloy](http://github.com/liferay/yogi-alloy)'s build task.

The options for JSHint are stored in a `.jshintrc` file.

## Indentation

The unit of indentation is **four spaces**. Never mix spaces and tabs.

```javascript
// Good
while (condition) {
    statements
}

// Bad
while (condition) {
  statements
}
```

Every AlloyUI project contains a `.editorconfig` file that automatically set some indentation definitions. Just make sure to install [Editor Config's](http://editorconfig.org/) plugin on your code editor and you'll be all set.

## Comments

See [YUIDoc's comment syntax](http://yui.github.io/yuidoc/syntax/index.html). You could also check our [API Docs Guideline](https://github.com/liferay/alloy-ui/wiki/API-Docs-Guidelines).

## Variables

All variables should be declared **before** used. Avoid multiple var statements.

```javascript
// Good
var foo = '',
    bar = '';

// Bad
var foo = '';
var bar = '';
```

Constants (variables with permanent values) are written **uppercase**.

```javascript
// Good
var FOO = 'foo';

// Bad
var foo = 'foo';
```

## Strings

Prefer single quotes over double quotes.

```javascript
// Good
string = '<p class="foo">Lorem Ipsum</p>';

// Bad
string = "<p class='foo'>Lorem Ipsum</p>";
```

Hexidecimal colors are written **uppercase**.

```javascript
// Good
color = '#D96AB6';

// Bad
color = '#d96ab6';
```

## New lines

Parentheses `()` and commas `,` are **not** followed by indented children on new lines.

```javascript
// Good
YUI().use('aui-module', function (Y) {
    statements
});

// Bad
YUI().use(
    'aui-module',
    function (Y) {
        statements
    }
);
```

Curly brackets `{}` are followed by **new lines** and indented children.

```javascript
// Good
if (condition) {
    statements
}
else {
    statements
}

// Bad
if (condition) {
    statements
} else {
    statements
}
```

## Whitespace

Add spaces between **operators** (`=`, `>`, `*`, etc).

```javascript
// Good
for (i = 0; i < 10; i++) {
    statements
}

// Bad
for (i=0;i<10;i++) {
    statements
}
```

Both function expressions and function declarations have a space after the function keyword and the function name.

```javascript
var foo = function () {
    statements
};

function bar () {
    statements
}
```

Add spaces **outside** parentheses `()` but avoid it inside.

```javascript
// Good
if (x > 10) {
    statements
}

// Bad
if( x > 10 ){
    statements
}
```

Empty lines have no trailing spaces.

## Conditionals

Avoid inline conditionals. Every conditional (with single or multiple statements) should use **curly brackets**  `{}`. The only exception to this rule is `else if`.

```javascript
// Good
if (condition) {
    statements
} 
else if (condition) {
    statements
}
else {
    statements
}

// Bad
if (condition) statement;
else if (condition) statement;
else statement;
```

## Loops

Avoid inline loops. Every loop (with single or multiple statements) should use **curly brackets**  `{}`.

```javascript
// Good
for (initialization; condition; expression) {
    statements
}

// Bad
for (initialization; condition; expression) statement;
```
