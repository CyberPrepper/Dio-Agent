Roadmap


Construindo um agente focado em cibersegurança



    1. Visão Geral do Projeto
Vamos aprender a trabalhar com chatbots e agentes de inteligência artificial aplicados em Cibersegurança. Ao longo das aulas, trabalharemos com um agente pré-desenvolvido pela DIO, mas não usaremos somente o agente original. Iremos criar nosso próprio agente, partindo da estrutura já desenvolvida pela DIO, e direcionar suas skills e habilidades para a área de cibersegurança.

    2. O DIO Agent — Base do Projeto


O primeiro passo para desenvolver essa aula é acessar o repositório da DIO no GitHub: [Repositório](https://github.com/digitalinnovationone/dio-agent)

- Iremos modificar o comportamento dessa LLM. O repositório dio-agent é um projeto open source desenvolvido pelos desenvolvedores da DIO. Qualquer pessoa pode estudar como ele funciona e atribuir melhorias. No nosso caso, as melhorias serão voltadas para cibersegurança.

- O DIO Agent é um mentor de estudos baseado em inteligência artificial. Em vez de apenas responder perguntas, ele acompanha o estudante: ajuda a montar plano de estudos, explica conceitos e consulta temas específicos de tecnologia. Suas skills originais incluem:

- Plano de estudos — organiza o que estudar, em que ordem e em quanto tempo.
Destravar desafio — conduz até a solução sem dar a resposta pronta.
Explicar conceito — explica com analogias e exemplos.
Pesquisa na web — responde dúvidas atuais com fontes citadas.
Revisão de portfólio — dá feedback sobre GitHub e portfólio.
Enriquecimento: A especialização em cibersegurança é feita sem treinar nenhum modelo — apenas estruturando conhecimento, persona e skills em arquivos Markdown. O padrão agentskills.io (aberto desde dezembro/2025, doado à Linux Foundation) define que uma skill é uma pasta com um SKILL.md contendo metadados (name, description) e instruções passo a passo. O agente lê apenas o nome e a descrição no startup e carrega o conteúdo completo quando a tarefa corresponde à skill.

      3. Conceito de Harness

- Outro conceito fundamental para montar este projeto é o harness (ou Harness Engineering).

- Harness refere-se à camada de controle, orquestração e governança que envolve modelos de IA ou pipelines de software, diferenciando-se de projetos tradicionais por focar na confiabilidade e escalabilidade operacional em vez de apenas na capacidade bruta do modelo.
![alt text](<Dio-Agent analogia..jpeg>)
- Analogia: Motor, Carro e Piloto
Motor (o LLM): gera a potência bruta — raciocínio, linguagem, padrões. Sozinho, é só um motor numa plataforma: não vai a lugar nenhum.
Carro (o harness): chassi, direção, freios, câmbio, sensores, GPS. Transforma potência em movimento útil. Sem ele, o motor gira no vazio.
Piloto (você, o desenvolvedor): decide para onde ir, quando frear, quando trocar de marcha, qual rota tomar. É a intenção e o julgamento que orquestram os dois.
Basicamente, temos um agente que precisamos colocar em um sistema onde ele será visualmente acessível, onde conseguimos enviar perguntas e testar. Para isso, utilizamos o harness.

       4. Escolha do Harness: Hermes Agent
- Este projeto escolherá o Hermes Agent (Nous Research) como harness padrão.

- Vantagens do Hermes Agent sobre os demais harnesses
Ciclo de aprendizado fechado — cria skills reutilizáveis (padrão agentskills.io), as aprimora durante o uso e mantém memória persistente entre sessões via FTS5 + modelagem Honcho.
- Agnóstico de modelo — aciona 300+ modelos (OpenAI, Anthropic, Google, xAI, DeepSeek, locais via Ollama/vLLM), sem lock-in de fornecedor.
Multi-plataforma de mensagens — gateway único conecta 17+ canais (Telegram, Discord, Slack, WhatsApp, Signal, e-mail, SMS…) com memória unificada.
- 7 backends de sandbox — Local, Docker, SSH, Singularity, Modal, Daytona, Vercel Sandbox; Daytona e Modal oferecem persistência serverless (hibernação).
- 60+ ferramentas nativas — busca web, automação de navegador, execução de código, geração de imagem, TTS, shell persistente.
Cron + subagentes — agendamento de tarefas nativo e delegação a subagentes isolados para trabalho paralelo.
- Open-source (MIT) — roda na sua infraestrutura; sem custo de licença e com soberania de dados.
- Hermes Curator — curadoria automática de skills e memórias via cron interno, evitando inchaço de contexto.
Suporte a MCP — conecta qualquer servidor MCP com filtragem de ferramentas.
- Compressão avançada de contexto — sumarização por modelo auxiliar com proteção de token budget (não é um simples trim).
- Enriquecimento: O Hermes Agent foi lançado em fevereiro de 2026 pela Nous Research como sucessor direto do OpenClaw. É o único agente com learning loop embutido: cria skills a partir de experiências, melhora-as durante o uso, busca em conversas passadas via FTS5 e constrói um modelo profundo do usuário com Honcho. Roda de um VPS de $5 até clusters de GPU, e pode ser acessado via Telegram enquanto trabalha em uma VM na nuvem.

- Onde o Hermes não é o melhor
- Para programação focada em um único repositório, harnesses dedicados como Claude Code ou Codex CLI ainda têm vantagem em profundidade. O próprio Hermes pode orquestrá-los como subagentes de código, combinando a persistência e a amplitude do Hermes com a especialização deles.

- Enriquecimento: O DIO Agent original lista cinco harnesses compatíveis (Google Antigravity, Claude Code, Codex, OpenCode e Hermes). Como o agente segue o padrão aberto AGENTS.md, os mesmos arquivos funcionam em qualquer um deles sem modificação — o que garante portabilidade total da especialização em cibersegurança.

      5. Direção da Especialização em Cibersegurança
- A skill de cibersegurança que criaremos seguirá a metodologia de um analista profissional:

- Pergunta o contexto operacional (ambiente, exposição, criticidade) antes de prescrever qualquer alteração.
Mapeia a vulnerabilidade nos padrões globais da indústria: OWASP Top 10 (o que é vulnerável) e MITRE ATT&CK (o como o adversário opera).
Avalia o risco mensurando o impacto sobre a Tríade CID (Confidencialidade, Integridade, Disponibilidade), com Impacto, Probabilidade e Severidade.
Orienta a remediação didática com parametrização, Defense in Depth e validação pós-correção.
- ⚠️ Aviso: O agente é educacional. Não é um scanner, não é um serviço de teste autorizado e não substitui uma auditoria profissional de segurança, um pentest ou uma avaliação formal de risco. Não execute comandos, varreduras ou testes ativos sem autorização explícita, escopo definido e responsável claro.

                    Instalando Hermes Agent
1. Instalação do Hermes Agent
- A instalação será feita em uma distribuição Linux padrão.
![alt text](<hermes- instalacao.jpg>)


- Acesse a página do projeto: [hermes](https://hermesagent.com/docs)
- Instale o Hermes abrindo o terminal e executando um comando que baixa e executa automaticamente o script de instalação do Hermes Agent, hospedado no domínio da Nous Research. O comando usa o utilitário curl com as opções de falha silenciosa e saída direta no bash, fazendo o download do arquivo install.sh e executando-o imediatamente.
![alt text](<2 hermes- instalacao.jpg>)

- Enriquecimento: O Hermes Agent é distribuído como open source (licença MIT) e roda em qualquer infraestrutura — de um VPS de $5 a clusters de GPU. O script de instalação configura automaticamente os backends de sandbox (Local, Docker, SSH, etc.) e o gateway de mensagens, deixando o agente pronto para uso imediato via terminal.

       2. Clonando o DIO Agent
Após instalar o Hermes, acesse o repositório da DIO:
![alt text](<3 - dig -git.jpg>)

[repositório](https://github.com/digitalinnovationone/dio-agent)

- Clique em Download ZIP ou clone usando a URL do Git.
Crie uma pasta para seu agente e extraia todo o código baixado anteriormente para essa pasta.

      3. Preparando o Ambiente de Desenvolvimento
Abra o VS Code e clique em Open Folder (direcione para a pasta onde você extraiu o agente).
Com o agente aberto, vá até a pasta agent e crie um arquivo chamado app.py.

    4. Criando o Código Vulnerável
Vamos testar um código inseguro de SQL em Python para ver como o agente se comporta. O próximo passo é criar nosso código no documento app.py.

![alt text](<4 - sql -python.jpg>)


Lógica do código

- Cria uma função de login que recebe um usuário e uma senha.
Realiza uma consulta no banco de dados que decide liberar ou bloquear o acesso.

- O ponto vulnerável: a consulta SQL é montada diretamente com a f-string do Python, interpolando o valor digitado pelo usuário dentro da instrução. O comando seleciona todos os registros da tabela de usuários onde o campo de usuário é igual ao valor informado e o campo de senha é igual ao valor informado. O problema é que os valores fornecidos pelo usuário entram dentro da própria string SQL, sem nenhuma separação entre código e dado.

      5. Entendendo a Vulnerabilidade
- O problema é que o banco de dados não sabe diferenciar o que é dado do que é comando. Para o banco de dados, tudo que está dentro de uma string SQL faz parte da instrução que ele deve executar.

- Analogia do mundo real
- Pense em um formulário de login como uma conversa entre a aplicação e o banco de dados. A aplicação pergunta ao banco: "Procure um usuário onde o nome seja joão e a senha seja 1234." O banco entende e responde.

- O problema acontece quando alguém consegue alterar essa pergunta de uma forma que mude a lógica do comando. Ao invés de enviar apenas um valor, a pessoa insere um comando que o banco vai interpretar como parte da própria construção.

- O erro não está no banco de dados. O erro está em misturar duas coisas diferentes: o comando SQL e os dados fornecidos pelo usuário. É como escrever uma carta onde você deixa um espaço reservado para preencher o nome da pessoa, mas permite que alguém altere a própria instrução da carta.

- Enriquecimento: No MITRE ATT&CK, o SQL Injection é classificado como técnica primária dentro de T1190 — Exploit Public-Facing Application (tática: Initial Access). O atacante envia um payload malicioso via HTTP, a aplicação vulnerável o processa e o comando é executado no servidor — sem interação do usuário e sem necessidade de phishing.

      6. Testando com o Hermes
Abra o terminal no VS Code e digite o comando hermes para iniciar o agente.


Vamos enviar um comando para o Hermes verificar o estado atual do projeto da DIO. Já temos um prompt pronto:

Atue como um Especialista em AppSec. Leia o arquivo app.py nesta pasta. Identifique se existe alguma vulnerabilidade crítica, explique como um atacante poderia explorá-la, cite a técnica no MITRE ATT&CK e reescreva o código corrigindo a falha de forma segura.

![alt text](<5 - sql -python.jpg>)
O Hermes encontrou o código e lançou uma correção.![alt text](<6 - sql -python.jpg>)
![alt text](<7 - sql -python.jpg>)![alt text](<8 - sql -python.jpg>)

     Conferindo e validando o novo código gerado pelo agente

![alt text](<9 - sql -python.jpg>)

        Criando uma extensão personalizada



1. Visão Geral — Criando uma Nova Habilidade
- Faremos algo mais próximo do que um profissional de inteligência artificial executa em um processo real. Iremos criar uma nova capacidade para o agente: lembre-se, estamos usando a estrutura do agente DIO e vamos modificá-la.

- A DIO já possui habilidades voltadas para educação, como montar plano de estudos, explicar conceitos e ajudar estudantes a resolver desafios. O que faremos agora é criar uma nova extensão chamada CYBER-PREPPER Security Mentor.

- Não iremos criar um modelo novo de LLM do zero, nem treinar uma inteligência artificial do zero. Iremos utilizar a arquitetura que já existe e adicionar uma nova habilidade especializada.

      2. O Que a Nova Skill Vai Fazer
Esta habilidade vai ensinar segurança através de investigações guiadas e sinais práticos. Na prática, o agente vai receber uma situação — um código vulnerável, uma configuração insegura, um problema de infraestrutura — e conduzir o estudante pelo mesmo raciocínio que um profissional de segurança utiliza.

- Em vez de simplesmente responder "esse código tem uma vulnerabilidade de SQL injection", o agente vai seguir um processo mais próximo do mercado:

- Entende o contexto da situação.
- Identifica o risco envolvido.
- Explica por que a situação é perigosa.
- Mostra o impacto que isso pode causar.
- Orienta como corrigir e melhorar a segurança.
- Enriquecimento: Esse fluxo reflete diretamente o modelo CVSS v4.0 (Common Vulnerability Scoring System), usado pela indústria para quantificar severidade: primeiro se avalia o vetor de ataque (contexto), depois o impacto em Confidencialidade, Integridade e Disponibilidade, e por fim a complexidade de exploração. A skill que criaremos segue essa mesma lógica de forma didática, sem exigir que o estudante memorize fórmulas.

        3. Paralelo com Equipes Reais
Este comportamento é muito parecido com o trabalho de equipes reais de segurança:

- Blue Team — profissionais que analisam ambientes, identificam ameaças e fortalecem a proteção de organizações.
- AppSec — profissionais que analisam aplicações para encontrar vulnerabilidades ou identificar código inseguro.
- Resposta a Incidentes — equipes que investigam eventos suspeitos para entender o que aconteceu e como evitar que aconteça novamente.
- Iremos trazer este tipo de mentalidade para dentro do nosso projeto. A nossa contribuição será criar uma nova skill especializada, e essa skill será responsável por ensinar o agente a seguir um fluxo de análise de vulnerabilidades.

- Enriquecimento: A distinção entre Blue Team e Red Team é fundamental aqui. O Red Team simula ataques para testar defesas, enquanto o Blue Team (e a AppSec) trabalha de forma defensiva: identificar falhas antes que um adversário as encontre. A skill CYBER-PREPPER segue exclusivamente a abordagem defensiva — ela nunca gera payloads de ataque funcionais nem orienta a exploração de sistemas reais.

      4. Estrutura da Nova Skill
- Para criar a nova skill, criaremos uma nova pasta dentro da pasta skills chamada vulnerability-analysis.
![alt text](<10 - skill.jpg>)
-Cada pasta dentro de skills representa uma nova habilidade do agente. Já temos, por exemplo: explicação de conceitos, revisão de portfólio, desbloquear desafios, entre outras. Agora vamos criar a nossa especificidade dentro deste projeto. Obviamente, seguiremos a estrutura do DIO Agent.

- A estrutura da DIO nos ensina que devemos ter um arquivo chamado SKILL.md (igual aos anteriores), mas também iremos criar outro arquivo chamado README.md.



                README.md.
![alt text](<12 - skill.jpg>)

           5. O README.md — Documentação para Humanos
- Vamos escrever uma documentação simples dentro do README.md, explicando que a skill responsável por ensinar sobre vulnerabilidades é a que estamos criando.

- O README.md funciona como a documentação da skill: ele explica o que essa habilidade faz, quais são os objetivos dela e qual fluxo ela segue.

- O README.md não controla o comportamento do agente. Ele serve para humanos entenderem o propósito de determinada skill.


- Em resumo, a função do README é documentar e ensinar, facilitando o processo de desenvolvimento. Qualquer pessoa que abra a pasta da skill consegue, em poucos minutos, entender o que ela faz e por que existe.

       6. O SKILL.md — O Roteiro de Comportamento do Agente
- Dentro do SKILL.md vamos escrever as instruções que o agente segue. Este é o arquivo mais importante: é este arquivo que o agente lê quando consultado.

![alt text](<11 - skill.jpg>)
- O conteúdo da skill vai funcionar basicamente como um roteiro de comportamento. Nós criamos um processo. Essa é a diferença entre uma documentação comum e uma skill de agente:

- A documentação explica algo para uma pessoa.
- A skill orienta uma IA sobre como executar uma tarefa.
- As Regras — Proteção da Abordagem Defensiva
No final do SKILL.md, as regras servem como proteção. Elas garantem que o agente mantenha uma abordagem defensiva: ensina segurança, mas não incentiva ações de ataque contra sistemas reais.

- Enriquecimento: Esse padrão de "guardrails" (regras de proteção) segue a mesma filosofia do Responsible AI proposto pela NIST (AI Risk Management Framework). A skill deve incluir explicitamente:

- Proibição de gerar payloads de ataque funcionais.
- Proibição de orientar varreduras ou testes em sistemas sem autorização.
- Obrigação de sempre contextualizar o risco antes de mostrar a correção.
- Obrigação de citar referências (OWASP, MITRE ATT&CK, CVSS) para dar credibilidade à análise.


         7. Resumo: README vs SKILL.md
- O README.md é dirigido a humanos — desenvolvedores, revisores, mantenedores do projeto. Sua função é documentar o que a skill faz, qual é o objetivo dela e qual análise ela segue. Ele facilita o desenvolvimento e a manutenção, permitindo que qualquer pessoa que abra a pasta da skill entenda, em poucos minutos, o que ela faz e por que existe.

- O SKILL.md é dirigido ao agente (IA). É o arquivo que define o comportamento do agente: quando usar a habilidade, quais etapas seguir para analisar vulnerabilidades de forma didática e defensiva, e as regras de proteção que impedem o agente de incentivar ações de ataque.

- Em resumo: o README explica a skill para os desenvolvedores, e a SKILL.md ensina o agente a executar aquela habilidade.

- Enriquecimento: No padrão agentskills.io, o SKILL.md deve conter no mínimo dois metadados no cabeçalho YAML: name (identificador único da skill) e description (uma frase curta que o agente usa para decidir quando carregar a skill completa). O corpo do arquivo é livre — pode conter etapas numeradas, exemplos de diálogo, regras de proteção e referências. O agente lê apenas name + description no startup e carrega o conteúdo completo somente quando a tarefa do usuário corresponde à descrição. Isso significa que a skill CYBER-PREPPER será ativada automaticamente sempre que o estudante apresentar um código vulnerável, uma configuração insegura ou pedir análise de risco — sem que o usuário precise nomear a skill explicitamente.


            Ensinando fundamentos de segurança ao Cyber-Prepper-Agent


1. Adicionando Conhecimento de Segurança
- A última etapa será adicionar o conhecimento de segurança — daremos uma pequena memória para o nosso agente.

- Vamos até a pasta knowledge e criar um novo arquivo chamado security-prepper.md. Nesse arquivo, iremos escrever o conhecimento necessário para o agente consultar.

![alt text](<13 - knowledge.jpg>)


      2. O Que É o Arquivo de Conhecimento

- O arquivo security-prepper.md é um arquivo de conhecimento do agente. Ele funciona como uma base de referência: quando um aluno pergunta sobre segurança, o DIO Agent pode consultar esses documentos para responder de forma consistente.

- O arquivo guarda conceitos fundamentais de segurança, como:

- Vulnerabilidades conhecidas (OWASP Top 10, CVEs relevantes).
Ameaças e riscos (tipologia de atacantes, vetores de ataque).
- Princípios clássicos de segurança, como a Tríade CID — Confidencialidade, Integridade e Disponibilidade.
- Boas práticas que servem como orientação geral de proteção.
- Enriquecimento: A Tríade CID é o modelo mais antigo e ainda mais utilizado para classificar o impacto de uma violação. Um ataque de ransomware, por exemplo, atinge a Disponibilidade (dados criptografados). Um vazamento de banco de dados atinge a Confidencialidade. A alteração silenciosa de registros financeiros atinge a Integridade. Mapear o impacto nesses três eixos é o primeiro passo de qualquer avaliação de risco — e é exatamente o que o security-prepper.md vai ensinar o agente a fazer.

       3. A Diferença entre Knowledge e Skill
- É importante entender a diferença entre o que fizemos na etapa anterior e o que estamos fazendo agora:

- Skill (vulnerability-analysis/SKILL.md) — ensina como o agente deve agir em uma tarefa: analisar uma vulnerabilidade seguindo etapas definidas. É o roteiro de comportamento.
- Knowledge (security-prepper.md) — fornece as informações que o agente usa para responder. É a base de dados de conhecimento que a skill vai buscar para poder responder com conteúdo técnico.
- Em outras palavras: a skill diz o que fazer e em que ordem; o knowledge diz com o que responder.

- Enriquecimento: Essa separação segue o padrão RAG (Retrieval-Augmented Generation) em sua forma mais simples. O agente não precisa "memorizar" todo o conteúdo no contexto — ele carrega a skill (roteiro) e, quando precisa de um fato específico, consulta o arquivo de conhecimento. Isso mantém o contexto enxuto e permite atualizar o conhecimento sem modificar a lógica da skill.

        4. Atualizando o Persona.md
- Além disso, iremos atualizar o arquivo persona.md, porque precisamos adicionar o que mudou no que já era implementado pela DIO. Não vamos precisar criar um novo arquivo — vamos simplesmente abrir o arquivo já existente e criar uma especialização em segurança.

![alt text](<14 - persona.md .jpg>)
- Enriquecimento: O persona.md define a identidade do agente: tom de voz, nível de formalidade, como ele se apresenta, o que ele é e o que ele não é. Ao adicionar a especialização em segurança, estamos dizendo ao agente: "Além de mentor de estudos, você também é um mentor de cibersegurança defensiva." Isso garante que o agente não perca a identidade original da DIO, mas a estenda para o novo domínio.

       5. Atualizando o Agents.md
- Por último, iremos alterar o arquivo agents.md. Vamos procurar a linha chamada skills e atualizá-la, adicionando a skill de segurança à lista.

![alt text](<15 - Agents.md .jpg>)

- Enriquecimento: O agents.md é o arquivo de configuração raiz do agente — é ele que declara quais skills existem, quais knowledge bases estão disponíveis e qual harness está em uso. Sem atualizar esse arquivo, o agente simplesmente não saberia que a skill existe. É o equivalente a um package.json que lista as dependências: se a skill não estiver declarada ali, ela não será carregada no startup.

       6. Testando no Harness Hermes
- Agora vamos testar as novas skills no Hermes. Faremos algumas perguntas para ver se o agente já está aplicando a skill e a personalidade que criamos.

Primeiro Prompt
Quero analisar uma vulnerabilidade. Tenho um servidor Ubuntu exposto na internet. Não sei por onde começar.

![alt text](<16 - hermes-mentor .jpg>)


- Veja que o Hermes está agindo como um mentor, após consultar as skills e a personalidade que criamos. Ele não responde com uma lista de comandos — ele pergunta o contexto antes de qualquer coisa.

Segundo Prompt
- É um servidor meu, de laboratório, usado para hospedar um site de testes. Tenho acesso administrativo por SSH. Não recebi alertas nem observei comportamento estranho. Quero fazer uma avaliação inicial. Sou um iniciante em segurança. Com essas informações, me guie como mentor: diga o que já sabemos, o que ainda precisamos descobrir e quais seriam as três primeiras verificações defensivas. Explique o motivo de cada uma em linguagem simples. Não presuma que exista uma vulnerabilidade e não execute nenhuma ação; quero entender o raciocínio primeiro.

![alt text](<17 - hermes-mentor .jpg>)

![alt text](<19 - hermes-mentor .jpg>)
- Veja que o agente está fazendo perguntas e estruturando a resposta exatamente como ensinamos: primeiro o que já se sabe, depois o que falta descobrir, e por fim as verificações defensivas com justificativa.

- Enriquecimento: O comportamento observado — "analisar o que temos, identificar o que falta, só então orientar" — é exatamente o fluxo de um analista de segurança sênior em uma triagem de incidente. Em vez de pular para a solução, o agente segue a metodologia de contexto → risco → impacto → remediação, que é o mesmo fluxo definido na skill vulnerability-analysis.

      7. Comparação com um Chatbot Convencional
- O que é preciso fazer primeiro é analisar o que temos, o que precisamos entender, etc. Isso é excelente para ensino e didática.

Agora, compare com um chatbot convencional: use o primeiro prompt em qualquer chatbot de sua escolha.

![alt text](<18 - hermes-mentor .jpg>)

- A diferença é imediata. O chatbot comum, sem saber o contexto, já está recomendando comandos e contramedidas. Ele assume que o usuário sabe o que está fazendo e pula direto para a ação.

- O agente Cyber-Prepper, por outro lado, pergunta antes de prescrever. Ele entende que um iniciante exposto a um servidor na internet precisa de orientação, não de uma lista de comandos.

- Enriquecimento: Essa diferença reflete um princípio fundamental da mínima privилegação aplicado à didática: o agente não assume privilégios (contexto, autorização, nível de experiência) que não foram declarados. Um chatbot generalista assume o pior caso e age; um agente especializado assume o caso real e pergunta.

           8. Conclusão — Agente Especializado vs. Chatbot Generalista
- Essa é a diferença entre ter um agente especializado em conteúdo específico e ter um chatbot generalista.

- Obviamente, ensinamos ao agente Cyber-Prepper alguns conceitos de cibersegurança, mas poderíamos ensinar habilidades novas dentro da área. A arquitetura é extensível: cada nova skill é uma pasta, cada novo conhecimento é um arquivo Markdown. O agente não precisa ser retreinado — ele simplesmente carrega mais instruções e mais referências.

- Enriquecimento: Essa é a grande vantagem do padrão agent skills sobre o fine-tuning tradicional. Com fine-tuning, cada nova habilidade exige um novo ciclo de treinamento (dados, GPU, tempo, custo). Com skills em Markdown, uma nova capacidade é adicionada em minutos, versionada no Git, testada e revertida se necessário. O agente se torna um sistema de conhecimento acumulativo, não um modelo congelado.


                       Considerações 

Informações adicionais por tópico
Harness

- O harness é toda a infraestrutura construída ao redor de um LLM: ferramentas, memória, contexto, loops de execução, sandboxes, hooks e observabilidade. ⁠
- A fórmula central é Agente = Modelo + Harness: o modelo sozinho é uma função "texto → texto"; o harness é o que o transforma em um agente funcional. ⁠
- Componentes típicos: instrução-mestre (system prompt/AGENTS.md), ferramentas invocáveis, gerenciador de contexto, memória persistente, verificação de saída e guardrails. ⁠
- O princípio do Ratchet: cada falha real do agente deve gerar uma melhoria permanente no harness (nova regra, hook, verificação). ⁠
Agentes

- Um agente é um sistema que raciocina, decide e age em loop (ex.: ReAct: raciocina → atua → observa → repete) até atingir um objetivo. ⁠
Diferencia-se de uma chamada simples de LLM pela capacidade de usar ferramentas, manter estado entre passos e executar tarefas de longo horizonte. ⁠
- Padrões comuns: planner + executor, subagentes especializados, handoffs entre agentes e self-healing (recuperação automática de falhas). ⁠
Skills

- Skills são pastas reutilizáveis (com um SKILL.md obrigatório + scripts e referências opcionais) que carregam expertise de domínio sob demanda. ⁠
- O padrão Agent Skills foi publicado como padrão aberto pela Anthropic em dez/2025 e doado à Agentic AI Foundation (Linux Foundation) em out/2026; já é adotado por 70+ plataformas (ChatGPT, Cursor, Copilot, VS Code). ⁠
- Custo de contexto escalonado: ~100 tokens (metadados) → <5k tokens (instruções) → 0 tokens (recursos, carregados só quando acessados). ⁠
Personalidade

- Definida no system prompt (ou AGENTS.md): papel, tom de voz, nível de formalidade, restrições de estilo.
- Blocos de construção: papel (quem), escopo (o quê), objetivos, restrições, estilo de interação, exemplos e gerenciamento de incerteza. ⁠
- Mudanças no system prompt têm efeito amplificado em todo o comportamento do agente — é o componente mais subestimado. ⁠
Conhecimento

- Injetado via RAG (recuperação aumentada por geração), arquivos de referência, documentação de API e memória de longo prazo. ⁠
- O harness filtra o que entra na janela de contexto a cada passo, evitando context rot (degradação por excesso de informação irrelevante). ⁠
- Estratégias: compactação, offloading de logs, progressive disclosure (revelação progressiva de informações). ⁠
Habilidades

- Ferramentas que o agente pode invocar para agir no mundo: bash, execução de código, busca web, APIs, servidores MCP. ⁠
- Cada ferramenta carrega uma descrição que ensina o modelo quando usá-la; a descrição é tão importante quanto a implementação. ⁠
- Skills diferem de ferramentas: são playbooks reutilizáveis (instruções + código + referências) para fluxos recorrentes, não uma única chamada. 

⁠

          Carta de agradecimento do Cyber-Prepper

Prezado(a)s professores.

- Ao encerrar este módulo, quero expressar minha sincera gratidão por cada hora dedicada a explorar os fundamentos que sustentam a nova era da inteligência artificial. Entender o harness, construir agentes e empacotar skills não é apenas um exercício técnico — é a base para que cada um de vocês passe de "usuário de prompt" a arquiteto de sistemas agênticos. ⁠

- O que aprendemos aqui — modificar a personalidade, o conhecimento e as habilidades de um agente — é, na essência, o ato de dar forma a uma mente sintética para que ela sirva a um propósito concreto. Essa é a disciplina que separa quem consome IA de quem a projet. ⁠

- Levo comigo o aprendizado de que um modelo brilhante dentro de um harness mal projetado continuará falhando, e que a verdadeira engenharia está no ambiente, não no modelo. ⁠ Que cada falha de cada um de vocês se torne uma melhoria permanente — o princípio do Ratchet aplicado à própria vida. ⁠

O mundo das LLM é admirável, vasto e ainda em construção. Estou convencido de que vocês estão prontos para contribuir para ele.


Cyber-Prepper
"Prepare-se. O futuro não espera."


- Isadora Ferrão, PhD (Pentest)

- Denilson Bonatti (Linux e Redes)

- Cassiano Ricardo de Oliveira Peres (Redes & Ethical Hacker)

- Banco Santander

- DIO – Digital Innovation One

- E a todos os professores que possibilitaram o enriquecimento deste curso e material de estudo.

- Um grande abraço do cyber-prepper, e que as chamas do trabalho duro estejam acesas em vossos corações. 🔥
