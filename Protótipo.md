
---

# Protótipo

**Nome da página na Wiki:** `Protótipo`


# Protótipo

O aplicativo foi planejado com uma interface simples, organizada em três telas principais:

1. Tela Inicial
2. Tela Informações
3. Tela Elenco

O objetivo do protótipo é apresentar as informações do filme de forma organizada e permitir que o usuário navegue facilmente entre os conteúdos.

---

# Tela 1 — Tela Inicial

A Tela Inicial é a primeira tela apresentada ao usuário.

Ela apresenta as informações básicas do filme e permite acessar as outras telas do aplicativo.

### Elementos da tela

- Pôster do filme
- Título
- Título original
- Ano de lançamento
- Botão "Informações do filme"
- Botão "Elenco"

### Funcionamento

O usuário pode selecionar o botão **Informações do filme** para acessar a segunda tela.

Também pode selecionar o botão **Elenco** para acessar a terceira tela.

---

# Tela 2 — Tela Informações

A Tela Informações apresenta os principais dados do filme.

### Elementos da tela

- Título do filme
- Dados técnicos
- Ano
- Duração
- Diretor
- Gênero
- Enredo
- Curiosidades
- Botão para acessar o site oficial

### Funcionamento

Os dados são carregados do arquivo `filme.json`.

Ao selecionar o botão do site oficial, o aplicativo abre o endereço armazenado no JSON.

---

# Tela 3 — Tela Elenco

A Tela Elenco apresenta os principais integrantes do elenco.

Cada integrante aparece em um cartão contendo:

- Foto
- Nome
- Personagem
- Descrição
- Site oficial, quando disponível

Os integrantes apresentados são carregados do arquivo `elenco.json`.