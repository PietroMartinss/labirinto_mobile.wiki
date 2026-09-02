# Descrição dos elementos

Esta página apresenta os elementos visuais de cada tela, os Widgets utilizados no Flutter e as classes, atributos ou métodos relacionados.

---

# Tela Inicial

| Elemento visual | Widget | Classe / atributo / método |
|---|---|---|
| Barra superior | `AppBar` | `TelaInicial` |
| Pôster | `Image.asset` | `Filme.imagem` |
| Título | `Text` | `Filme.titulo` |
| Título original | `Text` | `Filme.tituloOriginal` |
| Ano | `Text` | `Filme.ano` |
| Botão de informações | `ElevatedButton` | `TelaInformacoes` |
| Botão de elenco | `ElevatedButton` | `TelaElenco` |
| Navegação | `Navigator.push` | Navegação entre telas |

### Carregamento

A Tela Inicial utiliza o método:

ServicoJson.carregarFilme()