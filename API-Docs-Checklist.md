Make sure that...

* There's no `<a>` tag pointing to a broken url;

**Wrong:**

```
/*
* Holds the page items as a NodeList. The list could be queried
* from the DOM trough Widget HTML_PARSER or generated if
* <a href="Paginator.html#config_total">total</a> attribute is specified.
*/
```

**Right:**

```
/*
* Holds the page items as a NodeList. The list could be queried
* from the DOM trough Widget HTML_PARSER or generated if
* <code>total</code> attribute is specified.
*/
```

* Every line ends with a dot;
* Methods are described using simple present tense, e.g.