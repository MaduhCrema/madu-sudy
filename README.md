# Trilhas da Madu

Site de estudo com as trilhas Work 2027, 90DaysOfDevOps e DevOps: sessões de 40 minutos, revisão espaçada, calendário, caderno de dúvidas e erros, métodos por bimestre e coleção de adesivos.

## Como abrir

Depois de ativar o GitHub Pages (Settings, Pages, Deploy from a branch, main, pasta raiz), o site fica em:

`https://SEU-USUARIO.github.io/trilhas-madu/`

## Sincronizar PC e celular

Clique no indicador de sincronização no menu de cima (a bolinha ao lado do relógio) e cole um token do GitHub com permissão só de **gist**. Faça isso uma vez em cada aparelho. O progresso fica num gist secreto chamado `trilhas-madu-sync`.

O token fica salvo apenas no navegador de cada aparelho. Para tirar o acesso, use "Desconectar este aparelho" ou apague o token no GitHub.

## Estrutura

- `index.html`: o site inteiro (HTML, CSS e JavaScript num arquivo só)
- `trilhas/`: conteúdo das trilhas em JSON
- `fonts/`: fontes Inter e Newsreader, hospedadas junto para não depender de serviços externos
