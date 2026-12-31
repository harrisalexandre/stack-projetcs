# STACK PROJECTS

**Abrir:** https://harrisalexandre.github.io/stack-projetcs/

Quadro para planejar, delegar e validar o trabalho feito por agentes de IA em vários projetos.

## O que tem
- **Kanban por área** (Desenvolvimento, Marketing e outras pelo `+`): Backlog, A fazer, Fazendo, Pra ti validar e Feito.
- **Validação com prova:** imagem ou vídeo em cada entrega. Só a pessoa aprova.
- **Agentes:** o que cada um faz, regras, modelo, liga e desliga, e presets por equipe.
- **Pedir e agendar:** deixar instruções na fila, com data ou em sequência.
- **Histórico, roadmap, objetivos, relatórios** e métricas do Instagram.

## Como funciona
A página é só o quadro: quem executa são as sessões do Claude, que leem os pedidos e atualizam os cards.
Ela não guarda dados. Lê e grava num repositório privado, com a chave do GitHub de quem abre (fica só no navegador).

## Código
Uma página só, `docs/index.html`, publicada no GitHub Pages.
Card: `col` = backlog, afazer, fazendo, validar ou feito. `pri` de 0 a 3.
