# Texto de lógica aberta: tradução para o português brasileiro de *The Open Logic Text*

Tradução para o português brasileiro do manual *The Open Logic Text* (The Open Logic Project). O leitor completo reúne
os 722 arquivos-fonte traduzidos em 1124 páginas, com LaTeX e fontes editáveis.

- [PDF · 722/722](https://github.com/KokunoYumeto/OpenLogic-pt-BR/releases/download/v2026-09-25-reader722-r2/00_OpenLogic_pt-BR_722.pdf)
- [LaTeX · 722/722](https://github.com/KokunoYumeto/OpenLogic-pt-BR/releases/download/v2026-09-25-reader722-r2/01_OpenLogic_pt-BR_722.tex)
- [Fontes editáveis completas](https://github.com/KokunoYumeto/OpenLogic-pt-BR/releases/download/v2026-09-25-reader722-r2/02_OpenLogic_pt-BR_fontes.zip) (a fonte exata do leitor publicado)
- [Proveniência e limitações](https://github.com/KokunoYumeto/OpenLogic-pt-BR/releases/download/v2026-09-25-reader722-r2/03_OpenLogic_pt-BR_proveniencia.md)

## Como foi feito

A tradução foi feita por IA; os registros consultados não permitem atribuir com segurança um modelo e um nível de
esforço a cada trecho, e essa atribuição não é inventada. O empacotamento e a verificação de identidade foram feitos
pelo OpenAI Codex (GPT-6 Astra, esforço Ultra). A fonte é o commit `9620cc73f9c8e0ad003c514a5d3748f29611c4c0` do Open
Logic; comandos e ambientes TeX, rótulos, referências e a estrutura da matemática são preservados, e a redação segue a
terminologia de lógica e matemática usada no Brasil. Não há revisão humana.

## Estado

Os 722 arquivos estão traduzidos e integrados no leitor. A completude estrutural não certifica a qualidade linguística:
a revisão terminológica e do cânone continua em andamento. Veja o [estado do leitor](PUBLICATION_STATUS.json) e a
[auditoria histórica de 4 de setembro](history/PUBLICATION_STATUS_2026-09-04.json); as versões anteriores continuam nas
[publicações do GitHub](https://github.com/KokunoYumeto/OpenLogic-pt-BR/releases).

## Fontes e créditos

- [The Open Logic Project](https://openlogicproject.org/), commit
  [`9620cc73`](https://github.com/OpenLogicProject/OpenLogic/tree/9620cc73f9c8e0ad003c514a5d3748f29611c4c0).
- **Tradução de Pedro Lima.** A edição oficial em português do Open Logic Project,
  [OpenLogicProject/OpenLogic-pt](https://github.com/OpenLogicProject/OpenLogic-pt) (commit
  `51c227190f56bae45d19a85747fc031de430bd3c`, CC BY 4.0), é a tradução de Pedro Lima. Ela cobre 250 dos 722
  arquivos, e nesses arquivos esta edição retoma o texto dele: em 165 deles mais de 90 % das sequências de oito
  palavras são idênticas às dele, em 28 entre 50 % e 90 %; os outros 57 foram traduzidos de novo ou reescritos.
  A lista arquivo por arquivo está em [PROVENIENCIA_OpenLogic-pt.tsv](PROVENIENCIA_OpenLogic-pt.tsv). Os 472
  arquivos que a tradução dele não cobre foram traduzidos por IA (OpenAI Codex, esforço de raciocínio ultra).
  Corrigido em 15 nov. 2026: antes, esta seção descrevia a tradução de Pedro Lima apenas como referência e não o
  nomeava.
- [Catálogo de traduções do OpenLogic](https://kokunoyumeto.github.io/OpenLogic-translations/).
- Esta edição não é oficial e não implica endosso do Open Logic Project.

## Licença

CC BY 4.0, como o original; veja [LICENSE.md](LICENSE.md).
