## First of all: getting a trace...

Please refer to the instructions on [the grappa-tracer-backport project](https://github.com/fge/grappa-tracer-backport).

## Starting...

**Recall**: you need at least Oracle JRE 1.8u25.

When you have downloaded the "binary jar", launch it by either double clicking on it (if your OS has linked jar files to your Java executable) or, at the command line:

```sh
# x.y.z is the version you are using
$ java -jar grappa-debugger-x.y.z-lib.jar
```

You will be greeted with this window:

![Events view](http://i.imgur.com/oqmYv2d.png)

As the initial window instructs, use the `File` menu then `Load file` menu entry to load your trace file.

When you have opened the trace file, the debugger will create a H2 database and inject the data from your trace file in it. If the load is not complete yet, the application is still usable, and you have the option to refresh the statistics:

![Refresh](http://i.imgur.com/y2ykDWV.png)

The parse tree tab, which is the leftmost tab, will only display the tree once the load is complete:

![Parse tree](http://i.imgur.com/1nAa3eh.png)

It is collapsed at first; you can expand the parts you want (note that nodes are loaded lazily), and when you select a node, information will appear on the lower left part while the right part will be updated to show three zones of text:

* the text already processed at that point (appears gray);
* the text matched by the rule, if the rule matches, surrounded by arrows;
* the text not yet processed at that point.

Note that the text will automatically scroll to the matched point; also, if the match is empty, an [empty set character](http://www.fileformat.info/info/unicode/char/2205/index.htm) will appear instead, and if the match fails, a [ballot box](http://www.fileformat.info/info/unicode/char/2612/index.htm) will appear instead.

The second tab contains statistics about the rules: how many rules have been recorded, their class, their type (actions, predicates, composite matchers or terminal matchers), plus general information about the parsing process.

Example:

![Rule statistics](http://i.imgur.com/u6G0mQC.png)

The third tab contains statistics about the matches themselves: success rates, empty matches, non empty matches, and the total number of nodes in the parse tree:

![Class statistics](http://i.imgur.com/Bwq7uAP.png)

Finally, the fourth and last screen contains a graph which shows the depth of the parse tree by line. Only the matchers which were active for this line are considered:

![Events tab](http://i.imgur.com/esYb3K2.png)

You have the option to display either 10, 25 or 50 lines at a time.

## That's all folks...

Until the next version!