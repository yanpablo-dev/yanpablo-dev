<p align="center">
  <img src="assets/banner.svg" alt="Yan Pablo — Desenvolvedor Full-Stack em formação: árvore prateada e um pássaro voando sobre fundo preto" width="100%">
</p>

## Yan Pablo

**Desenvolvedor Full-Stack em formação · Estudante de Engenharia de Software (5º semestre) · Estagiário de desenvolvimento · Brasília, DF 🇧🇷**

Gosto de transformar problemas reais do dia a dia de empresas em sistemas que funcionam de verdade —
automação de documentos, integrações e monitoramento de infraestrutura.

<p>
  <a href="https://yanpablo-dev.github.io"><img src="assets/btn-portfolio.svg" alt="Portfólio interativo"></a>
  <a href="#-projetos-em-destaque"><img src="assets/btn-projetos.svg" alt="Projetos"></a>
  <a href="#%EF%B8%8F-tecnologias"><img src="assets/btn-tecnologias.svg" alt="Tecnologias"></a>
  <a href="#-no-momento"><img src="assets/btn-andamento.svg" alt="Em andamento"></a>
  <a href="#-contato"><img src="assets/btn-contato.svg" alt="Contato"></a>
</p>

---

### 🌳 Projetos em destaque

| Projeto | O que faz | Tecnologias | Demo |
|---|---|---|---|
| [**Dragon's Legacy**](https://github.com/yanpablo-dev/dragons-legacy) | RPG de ação 2D em pixel art feito do zero, sem engine nem bibliotecas: 6 heróis, 8 regiões, panteão com 10 deuses gregos e 50 poderes divinos, 8 chefões em 3 fases e 5 chefes lendários escondidos. Arte e música geradas por código e co-op em rede local para até 4 jogadores.<br>✅ **Resultado:** 37 testes automatizados no GitHub Actions: 32 do jogo (combate, poderes, chefões e telas) e 5 do servidor WebSocket do co-op, feito em Python só com a biblioteca padrão. | JavaScript, HTML5 Canvas, Web Audio, Python | [▶ Jogar](https://yanpablo-dev.github.io/dragons-legacy/) |
| [**Ignitra**](https://github.com/yanpablo-dev/ignitra) | Controle financeiro pessoal no estilo app de banco digital: contas e cartões com fatura pelo dia de fechamento, transferências, orçamento mensal com alertas e painel interativo (rosca e barras clicáveis, olho que esconde os valores e simulador "E se eu economizar?"). **Importa extratos OFX e CSV** com categorização automática por regras, detecção de duplicados e desfazer.<br>✅ **Resultado:** 43 testes automatizados (OFX, CSV, regras, duplicados, orçamento, fatura e simulador) no GitHub Actions — Ubuntu e Windows, Node 20 e 22 — com migrações e seed num PostgreSQL 16 real. | TypeScript, Next.js, React, Prisma, PostgreSQL, Auth.js, Tailwind | [📷 Ver telas](https://github.com/yanpablo-dev/ignitra#telas) |
| [**Nativus**](https://github.com/yanpablo-dev/nativus) | Plataforma de operação de delivery com vários restaurantes: pedidos com fluxo completo, pagamentos com recusa e estorno, **entregas com mapa da operação**, estoque com baixa automática, analytics e um painel de **saúde do sistema** com latência p50/p95 por API. Atualização em tempo real e navegação no estilo app.<br>✅ **Resultado:** API em Python só com a biblioteca padrão e tempo real por Server-Sent Events; 18 testes automatizados (pedidos, pagamentos e estoque) no GitHub Actions — Ubuntu e Windows, Python 3.11 e 3.13 — com checagem de tipos e build da interface. | TypeScript, React, Tailwind, Recharts, Python, SQLite | [📷 Ver telas](https://github.com/yanpablo-dev/nativus#telas) |
| [**HelpDesk Enterprise**](https://github.com/yanpablo-dev/helpdesk-enterprise) | Central de serviços de TI no estilo ITSM: chamados, filas por equipe, prioridade pela matriz impacto × urgência, **SLA com alertas e escalonamento automático**, base de conhecimento que sugere artigos enquanto o usuário digita e painel com MTTR, MTTA, SLA e satisfação. Três perfis (solicitante, técnico e administrador).<br>✅ **Resultado:** 35 testes automatizados (27 da API e das regras de SLA, 8 do front-end) no GitHub Actions — Ubuntu e Windows, Node 20 e 22, contra um PostgreSQL 16 real — e checagem da imagem Docker. | TypeScript, React, Node.js, Express, PostgreSQL, Docker | [▶ Abrir](https://helpdesk-enterprise-demo.onrender.com) |
| [**VIGIL**](https://github.com/yanpablo-dev/VIGIL) | Central de monitoramento de infraestrutura: acompanha CPU, memória, disco, rede e alertas de vários computadores Windows e Linux em um único painel, inclusive em redes diferentes. Agentes com comunicação HTTPS, token individual por dispositivo e serviço do Windows / systemd.<br>✅ **Resultado:** nenhuma porta aberta nos computadores monitorados (o agente só faz conexões de saída); demo com 8 máquinas simuladas pelo mesmo protocolo dos agentes; 12 testes automatizados (segurança e fluxo completo do agente pela API) em Ubuntu e Windows. | Python, SQLite, JavaScript, PowerShell, Bash | [▶ Abrir](https://vigil-demo.onrender.com) |
| [**Sistema de Contratos**](https://github.com/yanpablo-dev/sistema-contratos-demo) | Sistema web para escritórios de contabilidade: contratos, propostas e fluxo de cobrança, com geração de Word e PDF, consulta de CNPJ e assinatura eletrônica.<br>✅ **Resultado:** em uso no dia a dia de um escritório de contabilidade; 26 testes automatizados no GitHub Actions (Ubuntu e Windows, Python 3.10 e 3.12). | Python, HTML, CSS, JavaScript | [▶ Abrir](https://sistema-contratos-demo.onrender.com) |
| [**SISCON**](https://github.com/yanpablo-dev/SISCON) | Gestão de condomínios: cobranças em lote, inadimplência com multa e juros, financeiro, orçamento anual, fornecedores, manutenção e reservas, com dashboard analítico e permissões por perfil. Node.js sem dependências externas.<br>✅ **Resultado:** roda sem `npm install`; 13 testes automatizados (multa, juros e fluxo completo pela API) em Ubuntu e Windows, Node 20 e 22. | Node.js, JavaScript, HTML, CSS | [▶ Abrir](https://siscon-demo.onrender.com) |
| [**TH Móveis Planejados**](https://github.com/yanpablo-dev/th-moveis-site) | Site portfólio para uma loja de móveis planejados, com **showroom interativo**: uma cozinha montada em tempo real no navegador em que o visitante gira o ambiente, abre portas, gavetas e armários de vidro, troca entre 8 acabamentos e acende o LED. Todos os botões de contato levam direto ao Instagram da loja.<br>✅ **Resultado:** no ar para um cliente real; 10 testes automatizados no GitHub Actions; tudo em um único arquivo, sem build e sem modelos 3D externos (texturas de madeira e mármore geradas por código); publicado no Firebase Hosting. | JavaScript, Three.js (WebGL), HTML, CSS, Firebase | [▶ Abrir](https://thmoveis.web.app) |

> ⏱️ As demonstrações rodam no plano gratuito do Render: o primeiro acesso depois de um tempo parado pode levar até 1 minuto. Todos os dados das demos são fictícios. O site da TH Móveis é o site real da loja, publicado no Firebase.

### 🛠️ Tecnologias

![Python](https://img.shields.io/badge/Python-111113?style=for-the-badge&logo=python&logoColor=e4e4e7)
![C](https://img.shields.io/badge/C-111113?style=for-the-badge&logo=c&logoColor=e4e4e7)
![JavaScript](https://img.shields.io/badge/JavaScript-111113?style=for-the-badge&logo=javascript&logoColor=e4e4e7)
![TypeScript](https://img.shields.io/badge/TypeScript-111113?style=for-the-badge&logo=typescript&logoColor=e4e4e7)
![Next.js](https://img.shields.io/badge/Next.js-111113?style=for-the-badge&logo=nextdotjs&logoColor=e4e4e7)
![Node.js](https://img.shields.io/badge/Node.js-111113?style=for-the-badge&logo=nodedotjs&logoColor=e4e4e7)
![React](https://img.shields.io/badge/React-111113?style=for-the-badge&logo=react&logoColor=e4e4e7)
![HTML5](https://img.shields.io/badge/HTML5-111113?style=for-the-badge&logo=html5&logoColor=e4e4e7)
![CSS3](https://img.shields.io/badge/CSS3-111113?style=for-the-badge&logo=css&logoColor=e4e4e7)
![Three.js](https://img.shields.io/badge/Three.js-111113?style=for-the-badge&logo=threedotjs&logoColor=e4e4e7)
![Firebase](https://img.shields.io/badge/Firebase-111113?style=for-the-badge&logo=firebase&logoColor=e4e4e7)
![SQLite](https://img.shields.io/badge/SQLite-111113?style=for-the-badge&logo=sqlite&logoColor=e4e4e7)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-111113?style=for-the-badge&logo=postgresql&logoColor=e4e4e7)
![Prisma](https://img.shields.io/badge/Prisma-111113?style=for-the-badge&logo=prisma&logoColor=e4e4e7)
![Docker](https://img.shields.io/badge/Docker-111113?style=for-the-badge&logo=docker&logoColor=e4e4e7)
![PowerShell](https://img.shields.io/badge/PowerShell-111113?style=for-the-badge&logo=gnometerminal&logoColor=e4e4e7)
![Git](https://img.shields.io/badge/Git-111113?style=for-the-badge&logo=git&logoColor=e4e4e7)

### 🏃 No momento

- Aprofundando em redes, segurança e arquitetura de sistemas
- Sempre aprendendo e construindo novos projetos

### 📫 Contato

[![Portfólio](https://img.shields.io/badge/Portf%C3%B3lio-111113?style=for-the-badge&logo=githubpages&logoColor=e4e4e7)](https://yanpablo-dev.github.io)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-111113?style=for-the-badge&logo=linkedin&logoColor=e4e4e7)](https://www.linkedin.com/in/yanpablo-dev/)
[![E-mail](https://img.shields.io/badge/E--mail-111113?style=for-the-badge&logo=gmail&logoColor=e4e4e7)](mailto:pyan48271@gmail.com)
