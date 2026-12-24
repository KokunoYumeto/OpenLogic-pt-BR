# Texto de lógica aberta: tradução para o português brasileiro de *The Open Logic Text*

> **Edição oficial em português.** O Open Logic Project publica a tradução completa e revista de Pedro Sá de Lima
> em [OpenLogicProject/OpenLogic-pt](https://github.com/OpenLogicProject/OpenLogic-pt). A versão atual é a
> [26.12-pt](https://github.com/OpenLogicProject/OpenLogic-pt/releases/tag/26.12-pt) (5 de dezembro de 2026): o texto
> completo (1.171 páginas) e os sete livros, em versão de tela e de impressão. Para ler o Open Logic Text em
> português, use essa edição. Este repositório guarda uma versão anterior, que não é continuada. O ponto de partida
> dela foi a tradução de Pedro Sá de Lima: 250 dos 722 arquivos são o texto dele, com algumas alterações nossas; os
> outros 472 foram traduzidos por IA. As partes feitas por IA foram depois oferecidas ao projeto como rascunhos
> (PRs #1–#20 daquele repositório), e ele as reviu e reelaborou para a edição oficial.

Tradução para o português brasileiro do manual *The Open Logic Text* (The Open Logic Project). O leitor completo reúne
os 722 arquivos-fonte traduzidos em 1124 páginas, com LaTeX e fontes editáveis.

- [PDF · 722/722](https://github.com/KokunoYumeto/OpenLogic-pt-BR/releases/download/v2026-09-25-reader722-r2/00_OpenLogic_pt-BR_722.pdf)
- [LaTeX · 722/722](https://github.com/KokunoYumeto/OpenLogic-pt-BR/releases/download/v2026-09-25-reader722-r2/01_OpenLogic_pt-BR_722.tex)
- [Fontes editáveis completas](https://github.com/KokunoYumeto/OpenLogic-pt-BR/releases/download/v2026-09-25-reader722-r2/02_OpenLogic_pt-BR_fontes.zip) (a fonte exata do leitor publicado)
- [Proveniência e limitações](https://github.com/KokunoYumeto/OpenLogic-pt-BR/releases/download/v2026-09-25-reader722-r2/03_OpenLogic_pt-BR_proveniencia.md)

## Como foi feito

O ponto de partida foi a tradução de Pedro Sá de Lima, que então cobria 250 dos 722 arquivos: esses arquivos são o texto
dele, com algumas alterações nossas. Os outros 472 foram traduzidos por IA (OpenAI Codex); os registros consultados não
permitem atribuir com segurança um modelo e um nível de esforço a cada trecho. O empacotamento e a verificação de
identidade foram feitos pelo OpenAI Codex (GPT-6 Astra, esforço Ultra). A fonte é o commit
`9620cc73f9c8e0ad003c514a5d3748f29611c4c0` do Open Logic; comandos e ambientes TeX, rótulos, referências e a estrutura da
matemática são preservados, e a redação segue a terminologia de lógica e matemática usada no Brasil. A parte traduzida
por IA e as nossas alterações não tiveram revisão humana nesta versão. As páginas de agosto de 2026 citavam a
tradução dele como referência; em setembro essa indicação se perdeu, por engano nosso, quando a página foi refeita com
o Codex, e voltou em novembro.

## Estado

Os 722 arquivos estão traduzidos e integrados no leitor. A completude estrutural não certifica a qualidade linguística:
a revisão terminológica e do cânone continua em andamento. Veja o [estado do leitor](PUBLICATION_STATUS.json) e a
[auditoria histórica de 4 de setembro](history/PUBLICATION_STATUS_2026-09-04.json); as versões anteriores continuam nas
[publicações do GitHub](https://github.com/KokunoYumeto/OpenLogic-pt-BR/releases).

## Fontes e créditos

- [The Open Logic Project](https://openlogicproject.org/), commit
  [`9620cc73`](https://github.com/OpenLogicProject/OpenLogic/tree/9620cc73f9c8e0ad003c514a5d3748f29611c4c0).
- **Tradução de Pedro Sá de Lima.** A edição oficial em português do Open Logic Project,
  [OpenLogicProject/OpenLogic-pt](https://github.com/OpenLogicProject/OpenLogic-pt) (CC BY 4.0), é a tradução de
  Pedro Sá de Lima; desde 30 de novembro de 2026 ela cobre o texto inteiro e os sete livros (versão atual:
  [26.12-pt](https://github.com/OpenLogicProject/OpenLogic-pt/releases/tag/26.12-pt)). A versão que serviu de base aqui (commit
  `51c227190f56bae45d19a85747fc031de430bd3c`) cobria 250 dos 722 arquivos. Esses arquivos são o texto dele. Quanto foi
  alterado em cada um está em [PROVENIENCIA_OpenLogic-pt.tsv](PROVENIENCIA_OpenLogic-pt.tsv): em 165 deles mais de 90 %
  das sequências de oito palavras são as dele, em 28 entre 50 % e 90 %, em 57 menos. Os 472 arquivos que a tradução dele
  então não cobria foram traduzidos por IA (OpenAI Codex, esforço de raciocínio ultra). Corrigido em 15 nov. 2026: antes,
  esta seção descrevia a tradução dele apenas como referência e não o nomeava. Corrigido em 24 dez. 2026: o texto acima
  ainda dizia que toda a tradução tinha sido feita por IA, e as descrições das publicações de agosto e setembro não
  traziam o nome dele.
- [Catálogo de traduções do OpenLogic](https://kokunoyumeto.github.io/OpenLogic-translations/).
- Esta edição não é oficial e não implica endosso do Open Logic Project.

## Licença

CC BY 4.0, como o original; veja [LICENSE.md](LICENSE.md).
