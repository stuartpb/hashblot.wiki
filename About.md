Hashblot is a simple site/tool/library/function/method for hash visualization.

## What it does

Hashblot runs any given string of characters through a [hash function][] to produce a unique image based on the splines of its corresponding hash value.

[hash function]: http://en.wikipedia.org/wiki/Hash_function

## Uses

- Generating abstract art from random phrases (if you like doing this, you may also like http://www.random-art.org/)
- Mashing the keyboard to generate random designs for inspiration
- Using your email address + the domain of a site to come up with a ["correct horse battery staple"][]-style password
  - This is the 

["correct horse battery staple"]: http://xkcd.com/936/

## For nerds

hashblot is available as an NPM module (no bower yet, sorry):

```
npm install --save hashblot
```

The function `hashblot.qp` takes in any hexadecimal string with a length divisible by 8 and converts it to a series of SVG path instructions to draw splines (basically, just a Moveto instruction to the last two bytes as X and Y coordinates, followed by 'Q' + the decimal values of every 4 bytes (which become the control point and endpoint of the spline)). The `hashblot.sha1qp` function takes a string, and returns the `hashblot.qp` output of the SHA-1 hash (to use it in the browser, you'll need to include [jsSHA](https://github.com/Caligatio/jsSHA) first). To draw this, create an `<svg>` element containing a `<path>`, then assign the return value to the `'d'` attribute.