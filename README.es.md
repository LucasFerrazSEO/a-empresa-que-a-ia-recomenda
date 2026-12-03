[English](README.md) · [Português (Brasil)](README.pt-BR.md) · **Español**

# A Empresa que a IA Recomenda: materiales de apoyo del autor

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](LICENSE) ![Language: pt-BR](https://img.shields.io/badge/materials-pt--BR-green.svg)

Este es el repositorio complementario del libro *A Empresa que a IA
Recomenda* ("La empresa que la IA recomienda"), de Lucas Ferraz. Reúne
listas de verificación y plantillas escritas por el autor para apoyar los
temas de las cuatro partes del libro: plantillas de `llms.txt`, `robots.txt`
y JSON-LD, listas de verificación para el dueño del negocio y una plantilla
de plan de 90 días.

Creado y mantenido por [Lucas Ferraz](https://lucasferraz.com), especialista en SEO y Generative Engine Optimization en Brasil, bajo la licencia CC BY 4.0. Para citarlo, usa **Cite this repository** en GitHub (`CITATION.cff`).

**Este repositorio no contiene el texto del libro.** Los materiales de aquí
son materiales de apoyo del autor. No son extractos del libro y no
reproducen sus capítulos.

Los materiales están escritos en portugués de Brasil, porque el libro y sus
lectores son brasileños. Este README existe en inglés, portugués y español.

## De un vistazo

| | |
|---|---|
| Qué es | Materiales de apoyo del autor (listas de verificación y plantillas) para el libro *A Empresa que a IA Recomenda*, sin el texto del libro |
| Para quién es | Lectores del libro, dueños de negocios de servicios brasileños que venden por presupuesto y profesionales que usan los materiales con clientes |
| Problema que resuelve | Llevar a la práctica los temas de las cuatro partes del libro con plantillas y listas de verificación listas para usar |
| Qué incluye | Plantilla de `llms.txt`, plantilla de `robots.txt`, plantilla de JSON-LD de entidad (Organization + Person), listas de verificación para el dueño del negocio, plantilla de política de respuesta, plantilla de plan de 90 días |
| Idioma del contenido | Portugués de Brasil |
| Superficies relacionadas | Google y asistentes de IA |
| Limitaciones | Plantillas genéricas para negocios de servicios brasileños que venden por presupuesto, sin cubrir comercio electrónico ni publicidad pagada |
| Licencia | CC BY 4.0 (solo los materiales, no el texto del libro) |
| Autor | [Lucas Ferraz](https://lucasferraz.com) ([ORCID](https://orcid.org/0009-0004-1265-7226)), fundador de [Lucas Ferraz SEO](https://lucasferrazseo.com), agencia de SEO y GEO con sede en Belo Horizonte, Brasil, que atiende a empresas de todo Brasil y a brasileños con empresa en cualquier país |
| Cómo citar | Cite this repository (`CITATION.cff`), con el libro (ISBN 978-65-02-23078-7) como cita preferida |

## Contenido

- [De un vistazo](#de-un-vistazo)
- [Sobre el libro](#sobre-el-libro)
- [Qué contiene este repositorio](#qué-contiene-este-repositorio)
- [Cómo citar](#cómo-citar)
- [Dónde comprar](#dónde-comprar)
- [Métodos](#métodos)
- [Preguntas frecuentes](#preguntas-frecuentes)
- [Limitaciones](#limitaciones)
- [Más información](#más-información)
- [Repositorios relacionados](#repositorios-relacionados)
- [Cómo contribuir](#cómo-contribuir)
- [Autor](#autor)
- [Licencia](#licencia)

## Sobre el libro

| Campo | Valor |
|---|---|
| Título | A Empresa que a IA Recomenda |
| Subtítulo | O guia prático para captar clientes na era da inteligência artificial |
| Autor | Lucas Ferraz |
| Edición | 1.ª edición, Belo Horizonte, 2026, edición del autor |
| Formato | Libro electrónico, 114 páginas, 14 capítulos en cuatro partes, portugués de Brasil |
| ISBN | 978-65-02-23078-7 |
| Catalogación en la publicación (CIP) | 26-377725.0, Câmara Brasileira do Livro, CDD 658.0563 |
| Publicación | Julio de 2026 |
| Página del libro | [lucasferraz.com/livros/a-empresa-que-a-ia-recomenda/](https://lucasferraz.com/livros/a-empresa-que-a-ia-recomenda/) |
| Presentación completa | [lucasferrazseo.com/livro-a-empresa-que-a-ia-recomenda/](https://lucasferrazseo.com/livro-a-empresa-que-a-ia-recomenda/) (en portugués) |

Las cuatro partes del libro son: **A mudança** (el cambio), **Os critérios
da IA** (los criterios de la IA), **A IA no atendimento** (la IA en la
atención al cliente) y **O começo** (el comienzo).

## Qué contiene este repositorio

Una carpeta por cada parte del libro. Cada archivo empieza con una nota que
indica que es un material de apoyo del autor y no un extracto del libro.

```
parte-1-a-mudanca/
  checklist-como-voce-aparece-hoje.md    cómo aparece hoy el negocio en Google y en cuatro asistentes de IA
parte-2-criterios-da-ia/
  README.md                              notas sobre cada plantilla
  llms.txt                               plantilla de llms.txt para una empresa de servicios
  robots.txt                             plantilla de robots.txt, bots de búsqueda con IA permitidos, búsqueda frente a entrenamiento explicado
  entidade-organization-person.jsonld    plantilla de entidad en JSON-LD (Organization + Person)
  checklist-entidade-e-prova-social.md   lista de verificación de coherencia de la entidad y prueba social
parte-3-ia-no-atendimento/
  checklist-ia-no-atendimento.md         IA en la atención al cliente con una persona en el circuito
  modelo-politica-de-resposta.md         plantilla de política de respuesta
parte-4-o-comeco/
  diagnostico-rapido.md                  lista de verificación de diagnóstico rápido
  plano-90-dias.md                       plantilla de plan de 90 días (tabla)
CITATION.cff                             metadatos de citación del libro
```

Todos los datos de ejemplo son ficticios (`example.com.br`). La plantilla
JSON-LD pasa `python -m json.tool` y
[jsonld-graph-check](https://github.com/LucasFerrazSEO/jsonld-graph-check)
(del autor) con cero errores y cero advertencias.

## Cómo citar

Las referencias siguientes provienen de la página del libro. GitHub también
lee [CITATION.cff](CITATION.cff) y muestra un botón "Cite this repository"
con el libro como cita preferida.

**ABNT (norma brasileña)**

> FERRAZ, Lucas. A empresa que a IA recomenda, o guia prático para captar clientes na era da inteligência artificial. 1. ed. Belo Horizonte, ed. do autor, 2026. E-book. ISBN 978-65-02-23078-7.

**APA**

> Ferraz, L. (2026). A empresa que a IA recomenda, o guia prático para captar clientes na era da inteligência artificial (1ª ed.) [E-book]. Edição do autor. ISBN 978-65-02-23078-7.

## Dónde comprar

El libro electrónico se vende en:

- [Amazon (Kindle)](https://www.amazon.com.br/dp/B0H9XCZCXX)
- [Google Play Books](https://play.google.com/store/books/details?id=TKT3EQAAQBAJ)

Consulta el precio actual en cada tienda.

## Métodos

Dos métodos del autor están relacionados con el libro y tienen entradas
públicas de glosario, en portugués, en el sitio de su agencia:

- [Método das Duas Camadas](https://lucasferrazseo.com/glossario/metodo-das-duas-camadas/)
  (Método de las Dos Capas): separa ser encontrado en la búsqueda de ser
  recomendado en una respuesta generada.
- [Método Rodada de Citação](https://lucasferrazseo.com/glossario/metodo-rodada-de-citacao/)
  (Método Ronda de Citación): mide, en rondas sucesivas, si los sistemas de
  IA citan a una empresa en sus respuestas.

## Preguntas frecuentes

**¿Este repositorio contiene el libro?**
No. Solo contiene materiales de apoyo escritos por el autor. El libro se
vende en las tiendas listadas arriba.

**¿Puedo usar estos materiales con mis clientes?**
Sí. Tienen licencia CC BY 4.0, así que puedes compartirlos y adaptarlos,
incluso con fines comerciales, siempre que cites al autor.

**¿Seguir estas listas de verificación hará que mi negocio aparezca en
Google o que la IA lo recomiende?**
Ningún material puede garantizarlo. Las listas de verificación y las
plantillas organizan un trabajo que hace que un negocio sea más fácil de
entender. Lo que muestra cada buscador o sistema de IA está fuera del
control de cualquiera.

## Limitaciones

Los materiales son plantillas genéricas para empresas brasileñas de
servicios que venden por presupuesto. No cubren comercio electrónico ni
publicidad pagada. Los asistentes de IA, los crawlers y la documentación de
las plataformas cambian a menudo: los nombres y las descripciones de los
bots se comprobaron en septiembre de 2026.

## Más información

Estas páginas explican el tema con más detalle. Están escritas en portugués de Brasil.

- [Notas do autor sobre A Empresa que a IA Recomenda](https://lucasferraz.com/livros/a-empresa-que-a-ia-recomenda/) (página del libro en lucasferraz.com): por qué el autor escribió el libro, cómo se dividen los 14 capítulos en cuatro partes, la ficha catalográfica y las referencias.
- [O que é GEO (Generative Engine Optimization)?](https://lucasferrazseo.com/glossario/geo/) (entrada del glosario de Lucas Ferraz SEO): qué es GEO, en qué se diferencia del SEO y cómo medir la citación en IA.
- [O que é citação por IA?](https://lucasferrazseo.com/glossario/citacao-por-ia/) (entrada del glosario de Lucas Ferraz SEO): qué significa que la IA use la página de una empresa como fuente, en qué se diferencia de una mención y cómo medirlo.

## Repositorios relacionados

Otros repositorios de código abierto del mismo autor:

- [geo-measurement-protocol](https://github.com/LucasFerrazSEO/geo-measurement-protocol): Protocolo abierto y reproducible para medir la citación y la recomendación de marca en las superficies de búsqueda con IA.
- [schema-org-templates-br](https://github.com/LucasFerrazSEO/schema-org-templates-br): Plantillas de JSON-LD para negocios y publishers brasileños.
- [ai-bots-list](https://github.com/LucasFerrazSEO/ai-bots-list): Lista versionada de crawlers de IA (búsqueda y entrenamiento) con verificador de robots.txt.
- [llms-txt-lint](https://github.com/LucasFerrazSEO/llms-txt-lint): CLI que valida la estructura de un archivo llms.txt.
- [citation-round-logger](https://github.com/LucasFerrazSEO/citation-round-logger): CLI que registra rondas de citación en IA y calcula el share of voice por marca.

## Cómo contribuir

Las correcciones y sugerencias son bienvenidas a través de [GitHub Issues](https://github.com/LucasFerrazSEO/a-empresa-que-a-ia-recomenda/issues).

## Autor

[Lucas Ferraz](https://lucasferraz.com) es especialista en SEO, desarrollo de sitios web y Generative Engine Optimization y fundador de [Lucas Ferraz SEO](https://lucasferrazseo.com). ORCID: [0009-0004-1265-7226](https://orcid.org/0009-0004-1265-7226).

## Licencia

CC BY 4.0. Consulta [LICENSE](LICENSE). La licencia cubre los materiales de
este repositorio, no el texto del libro.
