> Under construction.

---

All code in any code-base should look like a single person typed it, no matter how many people contributed.

## Linting

Use [JSHint](http://www.jshint.com/) to detect errors and potential problems. This is already included into [Yogi Alloy](http://github.com/liferay/yogi-alloy)'s build task.

The options for JSHint are stored in a `.jshintrc` file.

## Indentation

The unit of indentation is **tabs** that equal **4 spaces**. Never mix spaces and tabs.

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

## Semicolons

Relying on ASI (Automatic Semicolon Insertion) can cause hard to debug problems, so don't do it. **Always** use semicolons.

```javascript
// Good
a = b + c;
test();

// Bad
a = b + c
test()
```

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
var string = '<p class="foo">Lorem Ipsum</p>';

// Bad
var string = "<p class='foo'>Lorem Ipsum</p>";
```

Hexidecimal colors are written **uppercase**.

```javascript
// Good
var color = '#D96AB6';

// Bad
var color = '#d96ab6';
```

```javascript
// Good
var color = 0xD96AB6;

// Bad
var color = 0xd96ab6;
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

Both function expressions and function declarations **doesn't** have a space between the function keyword and the function name.

```javascript
// Good
var foo = function() {
    statements
};

// Bad
var foo = function () {
    statements
};

// Good
function bar() {
    statements
}

// Bad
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

Avoid inline conditionals. Every conditional (with single or multiple statements) should use **curly brackets**  `{}`.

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

## Equality

Because of type coercion, avoiding `==` and `!=` at all is recommended. Instead, use **strict equality** operators `===` and `!==`.

```javascript
// Good
if (foo === 'foo') {
    statement
}

// Bad
if (foo == 'foo') {
    statement
}

// Good
if (bar !== 'bar') {
    statement
}

// Bad
if (bar != 'bar') {
    statement
}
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

## References

* [Google JavaScript Style Guide](http://google-styleguide.googlecode.com/svn/trunk/javascriptguide.xml)
* [Douglas Crockford's Code Conventions for JavaScript](http://javascript.crockford.com/code.html)
* [idiomatic.js](https://github.com/rwldrn/idiomatic.js/)
* [jQuery JavaScript Style Guide](http://contribute.jquery.org/style-guide/js/)