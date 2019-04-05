Bem-vindo ao wiki do Phd-Thesis-Tecnico!

Welcome to the Phd-Thesis-Tecnico wiki! To read it in english, please start [here](https://github.com/FilipeMar/Phd-Thesis-Tecnico/wiki/Home-(english-version) ).


Phd-Thesis-Tecnico
=========

Template de LaTex não oficial para Tese de Doutoramento no Instituto Superior Técnico.
Aconselha-se portanto a verificação da satisfação de todas as regras indicadas para a redacção deste trabalho académico no momento de entrega.

Último registo de submissão de tese baseada neste template: Draft -- Julho de 2017; Final -- Abril de 2019.

Tese em Português
----------------

No caso de a tese ser escrita em português, o ficheiro principal tese.tex deve ter:

* versão do ficheiro de estilo em português: `\documentclass[defaultstyle,10pt,master,Helvetica]{01.thesis_pt}`

* versão da capa em português: `\input{0.Inicio/1.cover_PT_draft.tex}`

* selecção da linguagem após o `%% Use Main document Language` -> `\selectlanguage{portuguese}`

É necessário editar a [capa](https://github.com/FilipeMar/Phd-Thesis-Tecnico/blob/master/0.Inicio/1.cover_PT_draft.tex) e adicionar a informação pessoal nos espaços respectivos no [main file](https://github.com/FilipeMar/Phd-Thesis-Tecnico/blob/master/tese.tex).

É conveniente editar os detalhes do *pdf* no ficheiro [packages.tex](https://github.com/FilipeMar/Phd-Thesis-Tecnico/blob/master/00.Definitions/packages.tex), nomeadamente: *pdftitle* com o título da tese, *pdfauthor* e *pdfcreator* com o nome do autor, e *pdfsubject* com {Doctoral Thesis in *\<Área de estudo\>* Engineering}

*No caso de ser escrita em inglês, ver a versão deste documento em* [English](https://github.com/FilipeMar/Phd-Thesis-Tecnico/wiki/Home-(english-version) ).

LaTeX Packages
--------------

O ficheiro [`00.Definitions/packages.tex`](https://github.com/FilipeMar/Phd-Thesis-Tecnico/blob/master/00.Definitions/packages.tex) contém os pacotes usados pelo template.
Podes editá-lo para acrescentar pacotes extra consoante as tuas necessidades.

O ficheiro [`00.extra_functions.sty`](https://github.com/FilipeMar/Phd-Thesis-Tecnico/blob/master/00.extra_functions.sty) contém a definição de alguns comandos extra personalizados.
Podes editá-lo para acrescentar os teus comandos personalizados.

#### [Figuras, _Floats_, e Legendas (Captions)](https://en.wikibooks.org/wiki/LaTeX/Floats,_Figures_and_Captions)

#### [Glossários / Acrónimos / Notação](https://github.com/FilipeMar/Phd-Thesis-Tecnico/wiki/Glossário---Acrónimos---Notação)

#### [Unidades](https://github.com/FilipeMar/Phd-Thesis-Tecnico/wiki/Unidades)

#### [Comandos](https://github.com/FilipeMar/Phd-Thesis-Tecnico/wiki/Comandos-Especiais)
