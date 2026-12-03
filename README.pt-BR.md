[English](README.md) · **Português (Brasil)** · [Español](README.es.md)

# A Empresa que a IA Recomenda: materiais de apoio do autor

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](LICENSE) ![Language: pt-BR](https://img.shields.io/badge/materials-pt--BR-green.svg)

Este é o repositório companheiro do livro *A Empresa que a IA Recomenda*,
de Lucas Ferraz. Ele reúne checklists e modelos escritos pelo autor para
apoiar os temas das quatro partes do livro: modelos de `llms.txt`,
`robots.txt` e JSON-LD, checklists para o dono do negócio e um modelo de
plano de 90 dias.

Criado e mantido por [Lucas Ferraz](https://lucasferraz.com), especialista em SEO e Generative Engine Optimization no Brasil, sob a licença CC BY 4.0. Para citar, use **Cite this repository** no GitHub (`CITATION.cff`).

**Este repositório não contém o texto do livro.** Os materiais daqui são
materiais de apoio do autor. Não são trechos do livro e não reproduzem os
capítulos.

Os materiais estão em português do Brasil, porque o livro e os leitores
são brasileiros. Este README existe em inglês, português e espanhol.

## Resumo rápido

| | |
|---|---|
| O que é | Materiais de apoio do autor (checklists e modelos) para o livro *A Empresa que a IA Recomenda*, sem o texto do livro |
| Para quem é | Leitores do livro, donos de prestadores de serviço brasileiros que vendem por orçamento e profissionais que usam os materiais com clientes |
| Problema que resolve | Pôr em prática os temas das quatro partes do livro com modelos e checklists prontos |
| O que inclui | Modelo de `llms.txt`, modelo de `robots.txt`, modelo de JSON-LD de entidade (Organization + Person), checklists para o dono do negócio, modelo de política de resposta, modelo de plano de 90 dias |
| Idioma do conteúdo | Português do Brasil |
| Superfícies relacionadas | Google e assistentes de IA |
| Limitações | Modelos genéricos para prestadores de serviço brasileiros que vendem por orçamento, sem tratar de loja virtual nem de anúncio pago |
| Licença | CC BY 4.0 (só os materiais, não o texto do livro) |
| Autor | [Lucas Ferraz](https://lucasferraz.com) ([ORCID](https://orcid.org/0009-0004-1265-7226)), fundador da [Lucas Ferraz SEO](https://lucasferrazseo.com), agência de SEO e GEO de Belo Horizonte que atende empresas de todo o Brasil e brasileiros com empresa em qualquer país |
| Como citar | Cite this repository (`CITATION.cff`), com o livro (ISBN 978-65-02-23078-7) como citação preferida |

## Sumário

- [Resumo rápido](#resumo-rápido)
- [Sobre o livro](#sobre-o-livro)
- [O que o repositório contém](#o-que-o-repositório-contém)
- [Como citar](#como-citar)
- [Onde comprar](#onde-comprar)
- [Métodos](#métodos)
- [Perguntas frequentes](#perguntas-frequentes)
- [Limitações](#limitações)
- [Saiba mais](#saiba-mais)
- [Repositórios relacionados](#repositórios-relacionados)
- [Como contribuir](#como-contribuir)
- [Autor](#autor)
- [Licença](#licença)

## Sobre o livro

| Campo | Valor |
|---|---|
| Título | A Empresa que a IA Recomenda |
| Subtítulo | O guia prático para captar clientes na era da inteligência artificial |
| Autor | Lucas Ferraz |
| Edição | 1ª edição, Belo Horizonte, 2026, edição do autor |
| Formato | E-book, 114 páginas, 14 capítulos em quatro partes, português do Brasil |
| ISBN | 978-65-02-23078-7 |
| Ficha catalográfica (CIP) | 26-377725.0, Câmara Brasileira do Livro, CDD 658.0563 |
| Publicação | julho de 2026 |
| Página-casa do livro | [lucasferraz.com/livros/a-empresa-que-a-ia-recomenda/](https://lucasferraz.com/livros/a-empresa-que-a-ia-recomenda/) |
| Apresentação completa | [lucasferrazseo.com/livro-a-empresa-que-a-ia-recomenda/](https://lucasferrazseo.com/livro-a-empresa-que-a-ia-recomenda/) |

As quatro partes do livro são: **A mudança**, **Os critérios da IA**,
**A IA no atendimento** e **O começo**.

## O que o repositório contém

Uma pasta por parte do livro. Todo arquivo abre com um aviso de que é
material de apoio do autor e não trecho do livro.

```
parte-1-a-mudanca/
  checklist-como-voce-aparece-hoje.md    como o negócio aparece hoje no Google e em quatro assistentes de IA
parte-2-criterios-da-ia/
  README.md                              notas sobre cada modelo
  llms.txt                               modelo de llms.txt para prestador de serviço
  robots.txt                             modelo de robots.txt, robôs de IA de busca liberados, busca e treinamento explicados
  entidade-organization-person.jsonld    modelo de JSON-LD de entidade (Organization + Person)
  checklist-entidade-e-prova-social.md   checklist de coerência da entidade e de prova social
parte-3-ia-no-atendimento/
  checklist-ia-no-atendimento.md         IA no atendimento com uma pessoa no contato
  modelo-politica-de-resposta.md         modelo de política de resposta
parte-4-o-comeco/
  diagnostico-rapido.md                  diagnóstico rápido em checklist
  plano-90-dias.md                       modelo de plano de 90 dias (tabela)
CITATION.cff                             metadados de citação do livro
```

Todos os dados de exemplo são fictícios (`example.com.br`). O modelo de
JSON-LD passa no `python -m json.tool` e no
[jsonld-graph-check](https://github.com/LucasFerrazSEO/jsonld-graph-check)
(do autor) com zero erro e zero aviso.

## Como citar

As referências abaixo vêm da página-casa do livro. O GitHub também lê o
[CITATION.cff](CITATION.cff) e mostra o botão "Cite this repository" com o
livro como citação preferida.

**ABNT**

> FERRAZ, Lucas. A empresa que a IA recomenda, o guia prático para captar clientes na era da inteligência artificial. 1. ed. Belo Horizonte, ed. do autor, 2026. E-book. ISBN 978-65-02-23078-7.

**APA**

> Ferraz, L. (2026). A empresa que a IA recomenda, o guia prático para captar clientes na era da inteligência artificial (1ª ed.) [E-book]. Edição do autor. ISBN 978-65-02-23078-7.

## Onde comprar

O e-book está à venda em:

- [Amazon (Kindle)](https://www.amazon.com.br/dp/B0H9XCZCXX)
- [Google Play Livros](https://play.google.com/store/books/details?id=TKT3EQAAQBAJ)

Confira o preço atual em cada loja.

## Métodos

Dois métodos do autor ligados ao livro têm verbete público no glossário do
site da agência dele:

- [Método das Duas Camadas](https://lucasferrazseo.com/glossario/metodo-das-duas-camadas/):
  separa ser achado na busca de ser recomendado na resposta gerada.
- [Método Rodada de Citação](https://lucasferrazseo.com/glossario/metodo-rodada-de-citacao/):
  mede, em rodadas sucessivas, se sistemas de IA citam uma empresa nas
  respostas.

## Perguntas frequentes

**Este repositório contém o livro?**
Não. Contém só materiais de apoio escritos pelo autor. O livro está à
venda nas lojas listadas acima.

**Posso usar estes materiais com os meus clientes?**
Sim. Estão sob licença CC BY 4.0, então você pode compartilhar e adaptar,
inclusive para uso comercial, desde que dê crédito ao autor.

**Seguir estes checklists faz o meu negócio aparecer no Google ou ser
recomendado por IA?**
Nenhum material garante isso. Os checklists e modelos organizam um
trabalho que torna o negócio mais fácil de entender. O que cada buscador
ou sistema de IA mostra está fora do controle de qualquer pessoa.

## Limitações

Os materiais são modelos genéricos para prestadores de serviço brasileiros
que vendem por orçamento. Não tratam de loja virtual nem de anúncio pago.
Assistentes de IA, robôs e documentação das plataformas mudam com
frequência: os nomes e as descrições dos robôs foram conferidos em
setembro de 2026.

## Saiba mais

Estas páginas explicam o assunto com mais profundidade.

- [Notas do autor sobre A Empresa que a IA Recomenda](https://lucasferraz.com/livros/a-empresa-que-a-ia-recomenda/) (página do livro no lucasferraz.com): por que o autor escreveu o livro, como os 14 capítulos se dividem em quatro partes, a ficha catalográfica e as referências.
- [O que é GEO (Generative Engine Optimization)?](https://lucasferrazseo.com/glossario/geo/) (verbete do glossário da Lucas Ferraz SEO): o que é GEO, a diferença para o SEO e como medir a citação em IA.
- [O que é citação por IA?](https://lucasferrazseo.com/glossario/citacao-por-ia/) (verbete do glossário da Lucas Ferraz SEO): o que é a IA usar a página da empresa como fonte, a diferença de menção e como medir.

## Repositórios relacionados

Outros repositórios de código aberto do mesmo autor:

- [geo-measurement-protocol](https://github.com/LucasFerrazSEO/geo-measurement-protocol): Protocolo aberto e reproduzível para medir citação e recomendação de marca nas superfícies de busca com IA.
- [schema-org-templates-br](https://github.com/LucasFerrazSEO/schema-org-templates-br): Modelos de JSON-LD para negócios e publishers brasileiros.
- [ai-bots-list](https://github.com/LucasFerrazSEO/ai-bots-list): Lista versionada de crawlers de IA (busca e treinamento) com verificador de robots.txt.
- [llms-txt-lint](https://github.com/LucasFerrazSEO/llms-txt-lint): CLI que valida a estrutura de um arquivo llms.txt.
- [citation-round-logger](https://github.com/LucasFerrazSEO/citation-round-logger): CLI que registra rodadas de citação em IA e calcula o share of voice por marca.

## Como contribuir

Correções e sugestões são bem-vindas pelas [Issues do GitHub](https://github.com/LucasFerrazSEO/a-empresa-que-a-ia-recomenda/issues).

## Autor

[Lucas Ferraz](https://lucasferraz.com) é especialista em SEO, criação de sites e Generative Engine Optimization e fundador da [Lucas Ferraz SEO](https://lucasferrazseo.com). ORCID: [0009-0004-1265-7226](https://orcid.org/0009-0004-1265-7226).

## Licença

CC BY 4.0. Veja o arquivo [LICENSE](LICENSE). A licença cobre os
materiais deste repositório, não o texto do livro.
