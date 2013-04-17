# JavaScript Style Guide

All code in any code-base should look like a single person typed it, no matter how many people contributed.

## Indentation

The unit of indentation is four spaces. 

Make sure to install [Editor Config's](http://editorconfig.org/) plugin on your code editor and you'll be all set.

## Comments

See [YUIDoc's comment syntax](http://yui.github.io/yuidoc/syntax/index.html). You could also check our [API Docs Guideline](https://github.com/liferay/alloy-ui/wiki/API-Docs-Guidelines).

## Variables

### Hexidecimal colors are written uppercase.

```javascript
var color = '#D96666';
```

## Loops

Loops with multiple statements use **braces** <sup>{}</sup>, while loops with a single statement do not.

```javascript
for (initialization; condition; expression) {
    statements
}
```

```javascript
while (condition) {
    statements
}
```

```javascript
do {
    statements
} while (condition);
```