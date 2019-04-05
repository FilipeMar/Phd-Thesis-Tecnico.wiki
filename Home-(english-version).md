Phd-Thesis-Tecnico
=========

Unnoficial LaTeX template for a Phd Thesis at Instituto Superior Técnico (Universidade de Lisboa).
You're advised to verify at the office that it satisfies all the rules at the time you're submiting your thesis.

Last registed submission based on this template: July, 2017.

Thesis in English
----------------

When the thesis is written in english, the main file tese.tex must have:

* version of the style file: `\documentclass[defaultstyle,10pt,master,Helvetica]{01.thesis}`

* version of the cover in english: `\input{0.Inicio/1.cover_EN_draft.tex}`

* apropriate selection of the language after `%% Use Main document Language` -> `\selectlanguage{english}`

You need to edit the [cover](https://github.com/FilipeMar/Phd-Thesis-Tecnico/blob/master/0.Inicio/1.cover_EN_draft.tex) and the personal info in the [main file](https://github.com/FilipeMar/Phd-Thesis-Tecnico/blob/master/tese.tex).

LaTeX Packages
--------------

[`00.Definitions/packages.tex`](https://github.com/FilipeMar/Phd-Thesis-Tecnico/blob/master/00.Definitions/packages.tex) contains the LaTeX packages used in the template.
You can edit the file to add the packages you need.

The file [`00.extra_functions.sty`](https://github.com/FilipeMar/Phd-Thesis-Tecnico/blob/master/00.extra_functions.sty) contains the definition of some custom commands.
You can edit it to add your own custom commands.

#### [Figures, Floats, and Captions](https://en.wikibooks.org/wiki/LaTeX/Floats,_Figures_and_Captions)

#### [Glossaries / Acronyms / Notations](https://github.com/FilipeMar/Phd-Thesis-Tecnico/wiki/Glossaries---Acronyms---Notation)

#### [Units](https://github.com/FilipeMar/Phd-Thesis-Tecnico/wiki/Units)

#### [Commands](https://github.com/FilipeMar/Phd-Thesis-Tecnico/wiki/Comandos-Especiais)
