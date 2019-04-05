
# Glossário

O [wikibooks sobre LaTeX explica como construir uma lista de termos no documento](https://en.wikibooks.org/wiki/LaTeX/Glossary).
Outro link que explica como usar o pacote glossaries é [esta entrada do texblog](http://texblog.org/2014/01/15/glossary-and-list-of-acronyms-with-latex/).

O pacote glossaries facilita a criação de listas e automatiza a formatação.
Para informação detalhada, ler a [Documentação do pacote glossaries](https://www.ctan.org/pkg/glossaries).

## Acrónimos

Os acrónimos são declarados na lista de acrónimos: [Acronyms-List.tex](https://github.com/FilipeMar/Phd-Thesis-Tecnico/blob/master/00.Definitions/Acronyms-List.tex).

*Exemplo:*

Declara-se
```LaTeX
\newacronym{hello}{hw}{hello world}
```
No texto, usa-se `\gls{hello}`.

Pode-se também usar o ambiente de matemática.
Por exemplo, declara-se
```LaTeX
\newacronym{cophp}{$COP_{HP}$}{Heat Pump Coefficient of Performance}
``` 
No texto, usa-se `\gls{cophp}`.

## Notação

A notação usada é declarada na lista de símbolos de notação: [Notation-List.tex](https://github.com/FilipeMar/Phd-Thesis-Tecnico/blob/master/00.Definitions/Notation-List.tex).

A notação prevê por defeito a possibilidade das 4 secções standard: Letras Latinas (latinletters), Letras Gregas (greekletters), Índices (subscripts), Taxas / Razões / Grandezas Adimensionais (Rates and Ratios).
A cada secção é associado um glossário próprio, declarado no início do ficheiro como, por exemplo:
```LaTeX
\newglossary*{latinletters}{Latin Letters}
```
A adição de glossários pode ser feita com a adição da declaração de novo glossário à secção respectiva do ficheiro [Notation-List.tex](https://github.com/FilipeMar/Phd-Thesis-Tecnico/blob/master/00.Definitions/Notation-List.tex), cujo a linha de código tem o formato:
```LaTeX
\newglossary*{referência}{título}
```
Note-se que ao comentar a declaração de um glossário desnecessário, exige que se comente a declaração de todas as entradas de notação que lhe estão associadas. 

As entradas de notação são declaradas como
```LaTeX
\newglossaryentry{referência}{ 
name={<símbolo ou letra a aparecer>}, 
description={Descrição [Unidades]}, 
type=<nome do glossário>}
```
Por exemplo,
```LaTeX
\newglossaryentry{A}{ 
name={\ensuremath{A}}, 
description={Cross-sectional area [\si{\meter\squared}]}, 
type=latinletters}
```
No texto, usa-se `\gls{A}`.

O ficheiro contém uma série de entradas de notação que podem ser usadas como exemplo.

## Construção dos glossários

Para a listagem dos glossários, o documento tem de ser compilado da seguinte forma.
Na linha de comandos, na pasta com o ficheiro tese.tex:

1. `pdflatex tese`    (nota que o uso do comando `latex` retorna erro devido ao uso de imagens em pdf)

2. `makeglossaries tese`

3. `pdflatex tese`   (repetir enquanto necessário)

Para grandes listas de acrónimos e notação, com muitas entradas no texto, esta sequência de comandos pode ter de ser repetida várias vezes até se conseguir obter a listagem completa ordenada.

Por defeito, este template usa o *xindy* para ordenação da lista. No entanto, outros programas podem ser usados (secção abaixo). 

## Personalização dos glossários

Por defeito, o pacote é carregado com
```LaTeX
\usepackage[acronym,xindy]{glossaries}
``` 

### Ordenação da lista

Para seleccionar outro programa de ordenação da lista e usar `makeglossaries` na compilação, substituir *xindy* pelo nome abaixo.

Usar o **_makeindex_** na ordenação da lista:
* Glossário: `makeindex -s tese.ist -t tese.glg -o tese.gls tese.glo`
* Lista de Acrónimos: `makeindex -s tese.ist -t tese.alg -o tese.acr tese.acn`

Usar o **_xindy_** na ordenação da lista:
```
xindy  -L portuguese -C utf8 -I xindy -M tese -t tese.glg
     -o tese.gls tese.glo
xindy  -L portuguese -C utf8 -I xindy -M tese -t tese.alg
     -o tese.acr tese.acn
xindy  -L portuguese -C utf8 -I xindy -M tese -t tese.nlg
     -o tese.not tese.ntn
```

### Glossário sem números de página
Adicionar `nonumberlist`
