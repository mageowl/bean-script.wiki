# Getting started
This guide will help you download and set up the language.

### Web use
To use on a website, download the [repo](../) and put the below into your HTML file. FScript should automatically detect web mode, and search for your scripts.

```html
<!-- Install FScript --->
<script src="f-script-master/src/main.js" type="module"></script>
<!-- Add your own scripts using 'type="fscript"' on a script tag. --->
<script src="path/to/your/file.func" type="fscript"></script>
```

To make sure it is working, you can check the console which should have a message something like `FScript Web detected. Searching for script tags.`

### Node.JS and Server-Side
FScript currently [doesn't directly support Node](../issues/1). You can import the parser and such and use them raw though.

```javascript
import { executer } from "f-script-master/src/executer.js";
import { lexer } from "f-script-master/src/lexer.js";
import { parser } from "f-script-master/src/parser.js";

executer(parser(lexer(`
your code here
`)));
```

[[Next >|basic-language]]