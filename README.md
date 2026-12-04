# Fichas D&D v1

Extensão para o Owlbear Rodeo com fichas de personagem, rolagens automáticas (ataque, dano, salvaguardas, testes), histórico, iniciativa e, para o mestre, biblioteca de monstros (Bestiário) e controle de combate.

Autor: **mateuscapis**

## Como instalar no Owlbear Rodeo

1. Hospede estes arquivos (veja abaixo) e copie o link do `manifest.json`.
2. No Owlbear Rodeo, abra o perfil e vá em Extensões, depois Adicionar extensão.
3. Cole o link do manifest e confirme.
4. Dentro da sala, ative a extensão.

Exemplo de link (GitHub Pages):
`https://SEU-USUARIO.github.io/NOME-DO-REPOSITORIO/manifest.json`

## Como hospedar no GitHub Pages

1. Crie um repositório e envie **todos os arquivos desta pasta na raiz** (o `manifest.json` precisa ficar na raiz).
2. Em Settings, Pages, escolha Deploy from a branch, a branch `main` e a pasta `/ (root)`.
3. Espere alguns minutos e abra o link do `manifest.json` no navegador para conferir que ele aparece.

## Se aparecer "There isn't a GitHub Pages site here"

Os caminhos do `manifest.json` desta versão são relativos (sem `/` no começo), para funcionar em repositórios normais do GitHub Pages (`usuario.github.io/repositorio/`). Se mesmo assim der esse erro, confira se o Pages está ativado, se o repositório é público e se o link do manifest abre no navegador.

## Usar junto com outra versão

Esta versão usa nomes próprios (`fichas-dnd-v1`) para canais, dados salvos e itens do mapa, então pode ficar ativa na mesma sala de outra versão sem que uma interfira na outra. As fichas ficam salvas no navegador por endereço de hospedagem. Para levar fichas de outro endereço, use Exportar na extensão antiga e Importar nesta.

## Atualizar no futuro

Ao mudar o código, renomeie o arquivo principal (por exemplo `app-v1.html` para `app-v2.html`), atualize o `popover` no `manifest.json` e a constante `VERSAO` no arquivo. Isso evita que o navegador use a versão antiga em cache.
