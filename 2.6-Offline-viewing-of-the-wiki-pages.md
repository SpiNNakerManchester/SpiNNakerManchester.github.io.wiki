This page guilds you though how to access these wiki pages in a off-line mode.

NOTE: that offline mode will likely result in out of date documentation.

## Contents
* [Using Pandoc](#Pandoc)
* [Golum](#Golum)

## <a name="Pandoc"></a> Using Pandoc

**Installing pandoc**

***Ubuntu installation **
run the following commands in a terminal

``` sudo apt-get install pandoc ```

**Executing Pandoc**

1. download the [SpiNNakerManchester.github.io](https://github.com/SpiNNakerManchester/SpiNNakerManchester.github.io) reposority
1. go to the downloaded reposority in a terminal and run the following commands for html:

```find -name "*.md" -exec pandoc -o {}.html {} \;```

```mkdir doc```

```for file in *.md.html; do mv "$file" "doc/${file/.md.html/}";done```

or these commands for pdf versions:

```find -name "*.md" -exec pandoc -o {}.pdf {} \;```

```mkdir doc```

```for file in *.md.pdf; do mv "$file" "doc/${file/.md/}";done```

1. go to the newly created doc folder and open the Home file in your choosen browser.

 ## <a name="Golum"></a> Using Golum


