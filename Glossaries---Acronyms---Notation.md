
# Glossaries

The [LaTeX wikibook teaches how to build a list of terms in a document](https://en.wikibooks.org/wiki/LaTeX/Glossary).
Another explanation on the use of the glossaries package is [here](http://texblog.org/2014/01/15/glossary-and-list-of-acronyms-with-latex/).

The glossaries package makes it easy to create lists of terms and deal with its format.
Detailed information can be found in the [glossaries documentation](https://www.ctan.org/pkg/glossaries).

## Acronyms

The acronyms are declared in the [acronyms list](https://github.com/FilipeMar/Phd-Thesis-Tecnico/blob/master/00.Definitions/Acronyms-List.tex).

*Example:*

You declare
```LaTeX
\newacronym{hello}{hw}{hello world}
```
In the text, you use `\gls{hello}`.

You can also use the math environment.
For instance, you can declare
```LaTeX
\newacronym{cophp}{$COP_{HP}$}{Heat Pump Coefficient of Performance}
``` 
In the text, you use `\gls{cophp}`.

## Notation

The notation is declared in the [list of notation symbols](https://github.com/FilipeMar/Phd-Thesis-Tecnico/blob/master/00.Definitions/Notation-List.tex).

The notation has 4 section per default: latinletters, greekletters, subscripts, Rates and Ratios.
Each section has its own glossary, declared at the beggining of the file as f.ex. :
```LaTeX
\newglossary*{latinletters}{Latin Letters}
```
The addition of new glossaries can be done by declaring it in the respective section in the file [Notation-List.tex](https://github.com/FilipeMar/Phd-Thesis-Tecnico/blob/master/00.Definitions/Notation-List.tex) with:
```LaTeX
\newglossary*{referência}{título}
```
Note that when you comment an unnecessary glossary, you need to comment all respective entries. Alternatively, you can just comment the `printglossary` statement.

The notation entries are declared as
```LaTeX
\newglossaryentry{referência}{ 
name={<símbolo ou letra a aparecer>}, 
description={Descrição [Unidades]}, 
type=<nome do glossário>}
```
*Example:*
You declare
```LaTeX
\newglossaryentry{A}{ 
name={\ensuremath{A}}, 
description={Cross-sectional area [\si{\meter\squared}]}, 
type=latinletters}
```
In the text, you use  `\gls{A}`.

The file has a number of entries that can be used as example.

## Building glossaries

To correctly list the glossaries, the document must be compiled as follows.
In the command line:

1. `pdflatex tese`   (note that using `latex` results in an error due to the use of pdf images)

2. `makeglossaries tese`

3. `pdflatex tese` (repeat as needed)

For large lists of acronyms or notation, with lots of entries in the text, this commands sequence can be repeated until you obtain the complete listing with the desired order. 

Using **_makeindex_** to order the list:
* Glossaries: `makeindex -s tese.ist -t tese.glg -o tese.gls tese.glo`
* List of Acronyms: `makeindex -s tese.ist -t tese.alg -o tese.acr tese.acn`

Using **_xindy_** to order the list:
```
xindy  -L english -C utf8 -I xindy -M tese -t tese.glg
     -o tese.gls tese.glo
xindy  -L english -C utf8 -I xindy -M tese -t tese.alg
     -o tese.acr tese.acn
xindy  -L english -C utf8 -I xindy -M tese -t tese.nlg
     -o tese.not tese.ntn
```
