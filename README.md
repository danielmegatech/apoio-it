# Apoio IT

Sistema de gestão de atendimentos, tarefas, empréstimos e relatórios para
equipas de suporte IT — num só ficheiro HTML, offline, sem instalação e sem
servidor. Os dados ficam no navegador de quem usa; o backup em JSON é a rede
de segurança.

Autor: **Daniel P. Oliveira** — Unitel (Apoio IT, Universidade Europeia / IADE)

## O que faz

- **Registo de atendimentos** — sala, requerente, serviço, subserviço, canal,
  com cronómetro de deslocação (saída/chegada) e rascunho que só vira ticket
  ao premir «Criar registo».
- **Textos prontos no teu estilo** — o título do ticket É a abertura
  («Ticket relatando atendimento a …, que requisitava …, em …, setor …») e o
  fecho É um parágrafo a começar por «Notas de resolução: », sem títulos.
  Um parágrafo único por artigo KB ou por categoria, com todos os detalhes.
- **Base de conhecimento** — 136 artigos KB embutidos, com pesquisa por id ou
  título; escolher um KB define a categoria do caso e gera os textos.
- **Impedimentos e escalonamentos** — com geração do e-mail de apoio à equipa,
  tarefas de seguimento automáticas e sino de pendências.
- **Empréstimos de material** — com tarefa automática de cobrança de devolução.
- **Sprint backlog, Kanban e Histórico** — com pesquisa, vista timeline e
  relatório do dia (inclui o relatório corrido para o Telmo, gestor de suporte).
- **Gráficos e retrospectiva** — por estado (Concluído é sempre verde),
  subserviço, serviço, campus, canal, prioridade, nível e evolução semanal.
- **Temas** — 19 temas modernos com previews, animações no cabeçalho e texturas.
- **Panorama OGC** — métricas realistas e texto para Teams; durações só com
  início+fecho válidos.
- **Burndown e períodos** — Hoje/Semana/Mês/3 meses/Ano/Total em todos os gráficos.
- **Backup e migração** — exportar/importar JSON; importa backups das versões
  7, 8, 9, 9.3, 9.4, 9.5 e 9.5B sem perdas (conversão + higienização
  automática: deduplicação, correção de ids, normalização de estados).
- **Cesto recuperável** — nada se perde sem confirmação.

## Como usar

1. Abre o ficheiro `index.html` diretamente no navegador
   (duplo clique; funciona em `file://`, sem servidor).
2. Para recuperar os teus dados, vai a **Configurações → Importar backup**
   e escolhe o teu ficheiro `helpdesk-backup-v9-*.json`.
3. Para guardar, vai a **Configurações → Exportar backup v9** com regularidade.
   Os dados vivem só no `localStorage` do navegador (chave
   `atendimento-it-v9`, limite de ~5 MB) — o export é a única cópia fora do
   navegador.

## Publicar no GitHub Pages

Copia `index.html` para `index.html` na raiz do repositório e ativa
o GitHub Pages nas definições do repositório. O ficheiro continua a funcionar
sozinho; os dados de cada utilizador ficam no seu próprio navegador.

## Versões

- **v9.7** — versão oficial: Panorama OGC, textos auditados (46 categorias,
  136 KB), KB bidirecional, 19 temas, burndown/períodos, guardrails de
  acompanhamento de feedback, importação com confirmação na página.
- **v9.6** — versão aprovada anterior.

- **v9.5C** — cobertura total de textos (53 cenários, 136 KB, 7 tipos),
  animações, temas Win95 CRT / Terminal vintage / Terminus, README.
- **v9.5B** — título = abertura, fecho = «Notas de resolução: », e-mail de
  apoio com pré-visualização, retrocompatibilidade total.
- **v9.5** — «O meu estilo», artigos KB, consolidação de categorias, cores
  fixas por estado, 3 gráficos novos no Início.
- **v9.4** — correções de bugs, relógio ao vivo, «ServiceNow», perfis
  Professor/Professora, relatório do Telmo, navegação entre tickets,
  listas editáveis, medidor de armazenamento.
- **v9.3** — rascunhos, integridade e legibilidade.
- Histórico completo dentro da app, em **Docs → Histórico de versões**.

## Notas

- Idioma da app: português de Portugal, em todos os textos.
- O parágrafo de fecho tem formato fixo («Notas de resolução: …»); não o
  alteres sem aprovação.
- O repositório não inclui backups nem dados pessoais — só o código.
- Licença: uso pessoal. Partilha com a equipa, mantém os créditos.
