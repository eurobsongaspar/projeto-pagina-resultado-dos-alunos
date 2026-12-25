# Resultados dos alunos

Página de estudo que lista alunos aprovados e reprovados em cartões, com nome, situação e ícone. Os nomes da turma são fictícios, criados para não expor nenhum aluno de verdade.

Tecnologias | Projeto | Layout | Aprendizados

![License](https://img.shields.io/static/v1?label=license&message=MIT&color=49AA26&labelColor=000000)

![Capa do projeto Resultados dos alunos](capa.png)

🔗 **Página no ar:** [URL do GitHub Pages](https://eurobsongaspar.github.io/projeto-pagina-resultado-dos-alunos/)

## 🚀 Tecnologias

Esse projeto foi desenvolvido com as seguintes tecnologias:

- HTML5
- CSS3 (Flexbox)
- Google Fonts (Sora e Inter)
- Font Awesome (ícones)

## 💻 Projeto

O cabeçalho traz o título da página e o conteúdo principal é a lista de cartões dos alunos. Cada cartão agrupa o nome e a situação do aluno de um lado, e o ícone de aprovado ou reprovado do outro. O rodapé leva o nome do autor, com link para o LinkedIn.

A página foi construída nos estudos de HTML e CSS na DevMedia, respeitando as MetaTags da etapa (charset, viewport, robots e description) e indo além do exemplo da aula: paleta de cores própria, fontes escolhidas por mim e comentários no código explicando o que cada parte faz.

## 🔖 Layout

Fundo claro, cabeçalho escuro com título em verde-azulado e cartões brancos com borda lateral. Aprovado usa verde-azulado e ícone de confirmação; reprovado usa coral escuro e ícone de X. O ícone fica à direita do cartão, centrado na altura entre o nome e a situação.


## 📚 Aprendizados

- **Flexbox é o pai arrumando os filhos diretos:** o `.card` manda nas duas divs dentro dele (onde ficam, lado a lado, centradas); o que está dentro de cada div, quem arruma é a própria div.
- **`flex-direction: row` × `column`:** `column` empilha um embaixo do outro; `row` põe em fileira. Era um `column` no lugar errado que quebrava o cartão.
- **`align-items: center`** é ordem do pai sobre a altura: centra os filhos na fileira, deixando o ícone no meio, entre o nome e a situação.
- **`margin-left: auto`** é o filho empurrando o espaço vazio para a esquerda dele, até encostar na borda direita do cartão.
- **`min-height: 100dvh` no `body`:** o `dvh` é a altura real da tela do celular, contando a barra do navegador. Com `vh` a página ficava maior que a tela e nascia uma barrinha de rolagem. Troquei por `100dvh` e tudo se ajustou. Junto do conteúdo principal em `flex: 1`, o rodapé senta no fundo da tela sem cobrir o conteúdo quando a página cresce.
- **MetaTags:** `viewport` faz a página respeitar a largura da tela de quem está vendo; `robots` com `noindex` pede para a página não aparecer nas buscas; `description` resume a página.
- **Fontes com função:** Sora nos títulos, Inter no texto — cada fonte com um trabalho.
- **Link em aba nova com segurança:** `target="_blank"` sempre junto de `rel="noopener noreferrer"`.
- **Comentar o código com as minhas palavras**, bloco a bloco, para o aprendizado grudar — é desses comentários que este README nasceu.

## 📝 Licença

Esse projeto está sob a licença MIT.

---

rgaspar | Code & Coffee 
