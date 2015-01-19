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

![Parse tree](http://i58.tinypic.com/2djtefo.png)

It is collapsed at first; you can expand the parts you want, and when you select a rule, information will appear on the lower left part while the right part will be updated to show three zones of text:

* the text already processed at that point (appears gray);
* the text matched by the rule, if the rule matches, surrounded by arrows (including empty matches);
* the text not yet processed at that point.

Example:

![Parse tree, 2](http://i58.tinypic.com/2jg6k20.png)

The second tab contains statistics about the rules and the input text (incomplete at the moment!). Note that it distinguishes between the number of _characters_ (that is, Java `char`s) in the input and the number of _code points_. In this example, though, no code points are outside the [BMP](http://en.wikipedia.org/wiki/Basic_Multilingual_Plane), so the numbers are equivalent:

![Rule statistics](http://i60.tinypic.com/atq252.png)

Finally, the third screen contains _all_ the parsing events; they are double the number of rule invocations, since captured events include before the rule invocation takes place. Please note that the overhead of invoking the callbacks before and after the match are included in these times; a real run will be faster. There are plans in grappa 2.0.x to improve the accuracy of those measurements:

![Events tab](http://i58.tinypic.com/16756s4.png)

## That's all folks...

Until the next version!