# JavaScript Style Guide

All code in any code-base should look like a single person typed it, no matter how many people contributed.

## Indentation

The unit of indentation is four spaces. 

Make sure to install [Editor Config's](http://editorconfig.org/) plugin on your code editor and you'll be all set.

## Comments

See [YUIDoc's comment syntax](http://yui.github.io/yuidoc/syntax/index.html). You could also check our [API Docs Guideline](https://github.com/liferay/alloy-ui/wiki/API-Docs-Guidelines).

<!--
## Variables

### Hexidecimal colors are written uppercase.

```javascript
var color = '#D96666';
```
-->

## Loops

Avoid inline loops. Every loop (with single or multiple statements) should use **braces** <sup>{}</sup>.

```javascript
// Right
for (initialization; condition; expression) {
    statements
}

// Wrong
for (initialization; condition; expression) statement;
```

```javascript
// Right
while (condition) {
    statements
}

// Wrong
while (condition) statement;
```

## Conditionals

Avoid inline conditionals. Every conditional (with single or multiple statements) should use **braces** <sup>{}</sup>.

```javascript
// Right
if (condition) {
    statements
} 
else if (condition) {
    statements
}
else {
    statements
}

// Wrong
if (condition) statement;
else if (condition) statement;
else statement;
```

## Strings

Prefer single quotes<sup>'</sup> over double quotes<sup>"</sup>.

```javascript
// Right
var string = '<li>Lorem Ipsum</li>';

// Wrong
var string = "<li>Lorem Ipsum</li>";
```