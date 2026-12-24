# Olá, eu sou o Carlos Eduardo 👋

Estudante de **Ciência de Dados** (Tecnólogo na Fatec Cotia) e profissional da área de **qualidade industrial**. Uso dados, IA e automação para transformar informação em decisão. Foco em **FDE (Forward Deployed Engineering)**, **Data Analytics** e **Automação**.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Carlos_Eduardo-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/carlos-almeida31/)
[![WhatsApp](https://img.shields.io/badge/WhatsApp-Chame_no_chat-25D366?logo=whatsapp&logoColor=white)](https://wa.me/5511945255790)

## 🖼️ Conheça meu portfólio em 3D

[![Galeria 3D do Carlos Eduardo: corredor com os projetos em quadros nas paredes](assets/galeria-3d.jpg)](https://dudumimimax-code.github.io/Repositorios/)

Uma galeria para visitar pelo navegador, no computador ou no celular. Cada quadro é um projeto: clique nele para se aproximar e testar uma demonstração.

🌐 **[Entrar na galeria](https://dudumimimax-code.github.io/Repositorios/)**

---

## 🚀 Projetos em destaque

### 🏙️ AVISA.AÍ: cidadania com IA · 🥈 2º lugar no Hackathon Fatec Cotia
**População fotografa, IA valida, prefeitura age.** Cotia tem buracos, descarte irregular de lixo, esgoto a céu aberto e desmatamento espalhados pela cidade, e só 3 guardas ambientais para fiscalizar tudo. O AVISA.AÍ transforma a população em fiscal.

![App do morador do AVISA.AÍ: relatar, confirmar relatos de vizinhos e ganhar pontos](assets/avisa-app-morador.png)

- **Relato:** o cidadão fotografa o problema, escolhe a categoria e envia com a localização. Cada participação vale pontos, trocados por recompensas de parceiros.
- **Validação com IA:** uma camada de antifraude local (foto repetida, GPS longe do local, foto antiga ou sem metadados) e visão computacional com o Claude, que confere a categoria, a veracidade e a gravidade (níveis I, II e III). Vizinhos confirmam o relato com uma nova foto.
- **Ação:** a prefeitura recebe tudo organizado e priorizado em um painel com mapa de calor por categoria e nível, além de um modelo que aponta onde os problemas tendem a surgir.
- Equipe de 6 pessoas, em que sou o **Scrum Master** (planejo as sprints e distribuo as tasks) e cuido da parte de **IA**. O projeto despertou o interesse da Secretaria de Meio Ambiente de Cotia.
![Painel da secretaria do AVISA.AÍ: mapa de calor e prioridades, com dados fictícios](assets/avisa-painel-prefeitura.png)

<sub>Telas em modo demonstração, com dados fictícios. Fotos dos relatos: Wikimedia Commons, com autores e licenças listados em <a href="https://github.com/dudumimimax-code/AVISA-AI/blob/main/dados/dashboard/public/fotos/creditos.json">creditos.json</a>.</sub>

- **Tecnologias:** React, Vite, Leaflet, Python, FastAPI, API do Claude, Docker, Render, Google Apps Script.
- 🌐 [Abrir o app](https://dudumimimax-code.github.io/AVISA-AI/) · [Painel da prefeitura](https://dudumimimax-code.github.io/AVISA-AI/painel/) · [Repositório](https://github.com/dudumimimax-code/AVISA-AI)

### 🏭 Qualidade digital na pintura da Ornare (trabalho de FDE)
Entrei no setor de Qualidade de uma indústria de móveis de alto padrão e, antes de escrever código, entrevistei os operadores um por um. O apontamento de defeitos do Buy Off era feito no papel. A partir daí, construí do zero:

![Planta 3D da pintura com mapa de calor do Buy Off e formulário de lançamento no celular, com dados fictícios](assets/ornare-qualidade-pintura.png)

- **Coleta de dados:** formulário digital acessado por QR code no celular, com os códigos de defeito de cada setor. A melhoria foi aprovada pela diretoria e hoje cobre a Pintura e a Usinagem.
- **Base centralizada:** cada lançamento vira uma linha no Google Sheets, por meio de um servidor em Google Apps Script com chaves de acesso separadas para lançar e consultar.
- **Dashboard em tempo real:** filtros por área, setor, turno e período, tendência semanal e mensal, top 10 defeitos e peças ruins por posto. Atualiza sozinho a cada 5 minutos.
- **Planta 3D da fábrica:** a planta da pintura em 3D, com mapa de calor das máquinas com mais reprovas nos últimos 7, 30 e 90 dias. Também há plantas 3D da usinagem e da montagem/expedição.
- **Chatbot no WhatsApp:** pede `hoje` ou `semana` e recebe o relatório do Buy Off com gráficos no celular. Todo dia às 08:30 ele envia o resumo de ontem para o grupo da produção.
- **Site de processos:** o operador lê o QR code na máquina e abre o passo a passo de configuração, com fotos e treinamentos, de todas as máquinas da pintura (lixadeiras, linhas UV e pintura interna).
- **Tecnologias:** HTML, CSS, JavaScript, Three.js, Google Apps Script, Google Sheets, n8n, WAHA, Docker, GitHub Pages.
- 🌐 [Planta 3D](https://qualidadeornare10-oss.github.io/Processos-Internos/planta/) · [Dashboard do Buy Off](https://qualidadeornare10-oss.github.io/Processos-Internos/buyoff/) · [Site de processos](https://qualidadeornare10-oss.github.io/Processos-Internos/)
- 🔗 [Repositório do Buy Off](https://github.com/qualidadeornare10-oss/apontamento-byoff) · [Repositório dos processos e plantas](https://github.com/qualidadeornare10-oss/Processos-Internos)

### 🦷 Agenda AI: agendamento para consultórios
SaaS de agendamento para consultórios odontológicos, já em piloto com um consultório real. O paciente lê o QR code na recepção e agenda pelo celular, sem instalar nada. O doutor acompanha a agenda e os indicadores em um painel que se atualiza em tempo real.

![Conceito da Agenda AI com dados fictícios: dashboard do doutor e tela de agendamento do paciente](assets/agenda-ai-conceito.png)

- **Paciente:** escolhe o dia e o horário livres em 3 passos.
- **Doutor:** agenda da semana e do mês, bloqueio de horários e um dashboard com agendamentos, faltas, cancelamentos, pacientes novos e mapa de calor dos horários mais procurados.
- **Chatbot e lembretes no WhatsApp** pela API oficial da Meta, e sincronização com Google Agenda e Apple.
- **Arquitetura multi-tenant:** um sistema para todas as clínicas, cada uma isolada por regras de segurança no banco (RLS).
- **Tecnologias:** Supabase (Postgres, Auth, RLS, Realtime, Edge Functions), WhatsApp Cloud API, Google Agenda, HTML, CSS, JavaScript, Vercel.
- 🔒 Repositório privado, porque atende um cliente real. A imagem acima usa as telas reais com dados fictícios.

### 🚗 Oficina 3D: visualização do veículo para oficinas
Protótipo em desenvolvimento para mecânicas: o cliente vê o próprio carro em 3D e entende onde está o problema.

![Oficina 3D: Hatch em raio-X abrindo e fechando a vista explodida](assets/oficina3d-vista-explodida.gif)

- Vistas de lataria, raio-X e só a mecânica, além da vista explodida das peças.
- Clique em uma peça e veja o que ela faz, os sinais que o cliente percebe, os defeitos mais comuns e quando trocar. Depois, marque como OK, Atenção ou Trocar para montar o orçamento e copiar o resumo para o WhatsApp.
- Peças separadas por sistema (motor, arrefecimento, transmissão, suspensão, freios, elétrica e outros), em carros, picape e motos.

<img src="assets/oficina3d-ar-condicionado.png" alt="Ficha do compressor do ar-condicionado na Oficina 3D" width="720">

- **Tecnologias:** Three.js, JavaScript, modelos 3D (GLB), GitHub Pages.
- 🌐 [Abrir a Oficina 3D](https://dudumimimax-code.github.io/Projeto-mecanico/carro3d/) · [Repositório](https://github.com/dudumimimax-code/Projeto-mecanico)

### 🦂 Escorpiões em Cotia: pipeline de dados (SINAN × INMET)
Pipeline de engenharia de dados que trata as notificações de acidentes por escorpião da região de Cotia e as cruza com o clima diário, em camadas Bronze → Silver → Gold.

<a href="https://cdn.jsdelivr.net/gh/dudumimimax-code/escorpioes-cotia-pipeline@main/docs/video/tutorial-pipeline.mp4"><img src="assets/escorpioes-tutorial-previa.gif" alt="Prévia do tutorial narrado do pipeline: notebook do SINAN rodando no Colab" width="640"></a>

🎬 [Assistir ao tutorial narrado (1 min)](https://cdn.jsdelivr.net/gh/dudumimimax-code/escorpioes-cotia-pipeline@main/docs/video/tutorial-pipeline.mp4): do arquivo bruto no Drive à base Gold aberta no Excel.

- Mais de 7 mil casos de 2016 a 2026, decodificados e cruzados com chuva, temperatura e umidade por **SQL no DuckDB** (99,9% dos casos com clima).
- Leitura do SINAN otimizada: de mais de 10 minutos para cerca de **36 segundos**, filtrando os bytes do arquivo antes de decodificar.
- Pipeline do INMET robusto a layouts diferentes entre os anos, com regras de limpeza e dicionários de dados documentados.
- 🔗 [Repositório](https://github.com/dudumimimax-code/escorpioes-cotia-pipeline)

### 📘 Análise Quantitativa em DeFi
Livro acadêmico aberto, em grupo (Coleção Solana Data Lab, volume 6), desenvolvido na Fatec Cotia, em que sou coautor.

<a href="https://dudumimimax-code.github.io/livro-solana/video/apresentacao.mp4"><img src="assets/livro-defi-previa.gif" alt="Prévia do vídeo de apresentação do livro Análise Quantitativa em DeFi" width="640"></a>

🎬 [Assistir à apresentação do livro (1 min)](https://dudumimimax-code.github.io/livro-solana/video/apresentacao.mp4)

- Nove capítulos, mais de 20 gráficos e seis simuladores interativos, sobre como medir finanças descentralizadas com os dados que a blockchain publica.
- Modo de acessibilidade: narração em voz alta, texto maior, alto contraste e tradução para Libras.
- 📖 [Ler o livro online](https://dudumimimax-code.github.io/livro-solana/) · [PDF](https://github.com/dudumimimax-code/livro-solana/blob/main/docs/analise-quantitativa-defi.pdf) · [Repositório](https://github.com/dudumimimax-code/livro-solana)

### 🔐 API REST de Usuários e Produtos
Aplicação web com cadastro, login com JWT e CRUD de produtos, em que cada usuário só vê e altera os próprios produtos.

- Backend em **Node.js + Express + MySQL (Sequelize)**, com senhas em Bcrypt e camadas separadas (rotas, controllers, services, middlewares).
- Frontend em HTML, CSS e JavaScript puro, responsivo.
- 🔗 [Repositório](https://github.com/dudumimimax-code/API-login-cadastro-SQL)

### 🔍 Fraud Detection: monitor de transações de cartão
Modelo de machine learning que classifica transações como fraudulentas ou legítimas, com um dashboard interativo para acompanhar os resultados.

- Random Forest treinado em **523 mil transações**, com validação fora do tempo (treino de janeiro a novembro, teste em dezembro).
- Base muito desbalanceada (apenas 3,9% de fraudes), avaliada com precisão, recall e PR-AUC em vez de acurácia.
- Resultado no mês de teste: **recall de 70%**, **precisão de 53%** e **PR-AUC de 0,61**.
- 🌐 [Dashboard ao vivo](https://dudumimimax-code.github.io/Fraud-Detection/) · [Repositório](https://github.com/dudumimimax-code/Fraud-Detection)

### 📊 Dashboards
- [Dashboard de vendas Porsche com IA](https://dudumimimax-code.github.io/Dashboard-Porshe-com-IA/) (HTML, ao vivo) · [repositório](https://github.com/dudumimimax-code/Dashboard-Porshe-com-IA)
- [Dashboard Xbox Game Pass](https://github.com/dudumimimax-code/Dashboard-Excel) (Excel)

---

## 🛠️ Tecnologias

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-DuckDB-FFF000?logo=duckdb&logoColor=black)
![Pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![Claude API](https://img.shields.io/badge/Claude_API-D97757?logo=anthropic&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?logo=supabase&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?logo=nodedotjs&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Three.js](https://img.shields.io/badge/Three.js-000000?logo=threedotjs&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![Chart.js](https://img.shields.io/badge/Chart.js-FF6384?logo=chartdotjs&logoColor=white)
![Google Apps Script](https://img.shields.io/badge/Apps_Script-4285F4?logo=googleappsscript&logoColor=white)
![n8n](https://img.shields.io/badge/n8n-EA4B71?logo=n8n&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Excel](https://img.shields.io/badge/Excel-217346?logo=microsoftexcel&logoColor=white)

---

## 📫 Contato

Me encontre no [LinkedIn](https://www.linkedin.com/in/carlos-almeida31/) ou visite minha [galeria 3D](https://dudumimimax-code.github.io/Repositorios/). Vamos conversar sobre dados!
