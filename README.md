# Site — Unilever Foods Portugal

Este repositório guarda o site que está publicado em **https://index-unilever.netlify.app/**.
Tudo o que está aqui aparece no site. Não é preciso mais nada: nem programas, nem ficheiros no computador.

## Como publicar uma apresentação nova

1. Abre o ficheiro `index.html` aqui no GitHub e clica no ícone do lápis (**Edit this file**), no canto superior direito.
2. Procura o bloco marcado **ZONA A EDITAR PELA EQUIPA — APRESENTAÇÕES**. Dica: prime `Ctrl+F` (ou `Cmd+F` no Mac) e procura `APRESENTAÇÕES`.
3. Logo abaixo da lista há uma entrada modelo, dentro do comentário que começa em `MODELO`. Copia esse bloco, desde a vírgula e a chaveta `,{` até à chaveta que o fecha `}`.
4. No PowerPoint (versão web), abre a apresentação e vai a **Ficheiro > Partilhar > Incorporar**. Copia o código que aparece.
5. Cola esse código dentro de `embedCode`, no lugar de `COLA_AQUI_O_TEU_CODIGO` (mantém as duas crases que estão à volta). Muda também o `id` para um nome curto e único, o `title`, a `date` e, se quiseres, a `brand`.
6. Clica em **Commit changes** (botão verde). O site atualiza sozinho em menos de um minuto. Não é preciso publicar nada à mão.

**Importante:** a apresentação tem de estar partilhada como *"qualquer pessoa com o link pode ver"*. Se não estiver, quem abrir o site vê um erro no lugar da apresentação.

## Contas e acessos

- O site está alojado no **Netlify**: https://app.netlify.com — entrar com o email de trabalho da equipa responsável pelo site.
- O código do site está no **GitHub**: https://github.com — entrar com o mesmo email.
- As palavras-passe são da equipa: foram mostradas uma vez através de um link seguro e ficam guardadas no gestor de palavras-passe da empresa. Este repositório não contém nenhuma palavra-passe.
- Quem tiver estes dois acessos consegue gerir tudo. Não é preciso mais nenhuma ferramenta nem mais ninguém.

## O que há neste repositório

- `index.html` — o site inteiro (textos, imagens de marca e a lista de apresentações).
- `assets/` — imagens e tipos de letra usados pelo site.

Qualquer alteração feita aqui e confirmada com **Commit changes** é publicada automaticamente.
