## First of all: getting a trace...

Please refer to the instructions on [the grappa-tracer-backport project](https://github.com/fge/grappa-tracer-backport).

## Starting...

**Recall**: you need the latest JRE from Oracle (1.8u25).

When you have downloaded the "binary jar", launch it by either double clicking on it (if your OS has linked jar files to your Java executable) or, at the command line:

```sh
# x.y.z is the version you are using
$ java -jar grappa-debugger-x.y.z-lib.jar
```

You will be greeted with this window:

![Events view](http://i58.tinypic.com/20i6ryv.png)

As the initial window instructs, use the `File` menu then `Load file` menu entry to load your trace file.

The first window you will be greeted with is the parse tree:

![Parse tree](http://i.imgur.com/YbI2nU1.png)

It is collapsed at first; you can expand the parts you want, and when you select a rule, information will appear on the lower left part while the right part will be updated to show three zones of text:

* the text already processed at that point (appears gray);
* the text matched by the rule, if the rule matches, surrounded by arrows;
* the text not yet processed at that point.

Note that the text will automatically scroll to the matched point; also, if the match is empty, an [empty set character](http://www.fileformat.info/info/unicode/char/2205/index.htm) will appear instead, and if the match fails, a [ballot box](http://www.fileformat.info/info/unicode/char/2612/index.htm) will appear instead.

Example:

![Parse tree, 2](http://i.imgur.com/Ihi2QsT.png)

The second tab contains general statistics about rules: their success ratio (counting empty matches), the number of invocations etc.

Example:

![Rule statistics](http://i.imgur.com/ueeBlEc.png)

The third tab contains statistics about the matcher classes and what matchers use them:

![Class statistics](http://i.imgur.com/k6OY18G.png)

Note that there are 4 types of matcher classes:

* `TERMINAL`: those rules are terminals as defined by formal grammars; this means that they do not delegate to any other rules.
* `COMPOSITE`: those rules delegate to other rules before announcing a match success or failure.
* `PREDICATE`: those rules also delegate to other rules before announcing a match success or failure. Unlike a composite rule, however, those are guaranteed to not touch the parsing context (stack etc) for the next rules, and always match empty.
* `ACTION`: those rules are what grappa/parboiled calls actions, that is methods/expressions/etc returning booleans.

Finally, the fourth and last screen contains _all_ the parsing events; they are double the number of rule invocations, since captured events include before the rule invocation takes place. Please note that the overhead of invoking the callbacks before and after the match are included in these times; a real run will be faster. There are plans in grappa 2.0.x to improve the accuracy of those measurements:

![Events tab](http://i.imgur.com/333812D.png)

## That's all folks...

Until the next version!