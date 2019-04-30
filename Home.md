# Bem vindo(a) ao projeto Estatista!

Este repositório é responsável por gerar todo o website do projeto [PODEntender](https://podentender.com).

Trata-se de uma infra estrutura de custo zero para o website e podcast que nos garante:

* Website estático de alta performance
* Feed RSS para integração com plataformas de podcast:
  * iTunes
  * Spotify
  * outros que utilizem o formato RSS

## Como funciona?

O projeto estatista foi desenvolvido com base no framework de sites estáticos [Jigsaw](https://jigsaw.tighten.co/).

Alguns templates e arquivos `.blade.md` são definidos no projeto (veja `source/_episodes`) e transformados em arquivos `.html` durante um processo de building. Estes arquivos são publicados no branch `gh-pages` que se refletirá no site [https://podentender.com](https://podentender.com).

Uma visão mais ampla sobre o projeto pode ser encontrada na [Visão Geral da Arquitetura](https://github.com/PODEntender/estatista/wiki/Vis%C3%A3o-Geral-da-Arquitetura).



