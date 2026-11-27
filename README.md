# Portal Marvel Doomsday

**Aluno:** Luis Felipe

**Disciplina:** IAW - IFPI - Trabalho Final (Projeto 4: Portal de cinema e séries)

## Descrição

Site temático sobre o Universo Cinematográfico Marvel (MCU), reunindo os filmes e as séries essenciais para entender *Vingadores: Doomsday*. Desenvolvido somente com HTML e CSS.

## Páginas

| Página | Conteúdo |
|---|---|
| `index.html` | Apresentação, recomendações em destaque (pôsteres como links), navegação rápida e produções por gênero |
| `filmes.html` | Fichas de 5 filmes, com links para página oficial e trailer |
| `series.html` | Fichas de 5 séries, organizadas por fase do MCU |
| `rankings.html` | Rankings em listas ordenadas e 3 tabelas comparativas |
| `sobre.html` | Sobre o projeto, glossário cinematográfico, estrutura dos arquivos e referências |

## Temas

- `estilos.css`: tema principal (escuro, estilo cinema), ativo no site publicado.
- `estilos-alternativos.css`: tema alternativo (claro, estilo revista em quadrinhos). Formata a mesma estrutura HTML.

## Link do site publicado

[PREENCHER: https://github.com/felipebona2025-beep/marvel.git]

## Uso de inteligência artificial

**Ferramenta utilizada:** Claude (Anthropic), pelo Claude Code no VS Code.

**Situações em que a IA auxiliou:**

1. Padronização do tamanho das imagens: a IA identificou que a classe `img-filme` era usada no HTML mas não existia no CSS, e criou o estilo para deixar todos os pôsteres do mesmo tamanho.
2. Revisão do site com base no edital: a IA comparou o site com os requisitos do trabalho e listou os itens que faltavam (entidades HTML, links externos, terceira tabela, página Sobre, tema alternativo etc.).
3. Correção de erros: a IA encontrou um atributo `alt` quebrado, um link para uma seção inexistente (`series.html#obrigatorias`) e a folha `ranking.css`, que não estava ligada a nenhuma página (por isso as linhas zebradas não apareciam). As regras foram unidas ao `estilos.css`.
4. Criação da página `sobre.html`, do tema alternativo e da terceira tabela.

**Situação em que corrigi/adaptei uma sugestão da IA:**

Na primeira versão, a IA usou propriedades de CSS que não foram vistas na disciplina (`aspect-ratio`, `object-fit`, `transform`, `transition`, `box-shadow` e media queries). Ao revisar com o edital, pedi a troca por `width` e `height` fixos na proporção 2:3, como exige o trabalho.

[REVISAR: confira e ajuste estes itens com as suas palavras.]

## Referências

- Marvel.com: https://www.marvel.com
- Disney+: https://www.disneyplus.com
- IMDb: https://www.imdb.com
- Wikipédia - Universo Cinematográfico Marvel: https://pt.wikipedia.org/wiki/Universo_Cinematográfico_Marvel
- Google Fonts (Montserrat e Bangers): https://fonts.google.com
- Imagens: pôsteres e banners de divulgação da Marvel Studios / Disney. [PREENCHER: https://www.imdb.com/title/tt9140554/, https://www.imdb.com/title/tt9140554/, https://www.imdb.com/title/tt9140554/, https://www.imdb.com/title/tt9140554/ e etc]
