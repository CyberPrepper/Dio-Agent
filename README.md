Roadmap

1. Visão Geral do Projeto
Vamos aprender a trabalhar com chatbots e agentes de inteligência artificial aplicados em Cibersegurança. Ao longo das aulas, trabalharemos com um agente pré-desenvolvido pela DIO, mas não usaremos somente o agente original. Iremos criar nosso próprio agente, partindo da estrutura já desenvolvida pela DIO, e direcionar suas skills e habilidades para a área de cibersegurança.

2. O DIO Agent — Base do Projeto
O primeiro passo para desenvolver essa aula é acessar o repositório da DIO no GitHub: https://github.com/digitalinnovationone/dio-agent

Iremos modificar o comportamento dessa LLM. O repositório dio-agent é um projeto open source desenvolvido pelos desenvolvedores da DIO. Qualquer pessoa pode estudar como ele funciona e atribuir melhorias. No nosso caso, as melhorias serão voltadas para cibersegurança.

O DIO Agent é um mentor de estudos baseado em inteligência artificial. Em vez de apenas responder perguntas, ele acompanha o estudante: ajuda a montar plano de estudos, explica conceitos e consulta temas específicos de tecnologia. Suas skills originais incluem:

Plano de estudos — organiza o que estudar, em que ordem e em quanto tempo.
Destravar desafio — conduz até a solução sem dar a resposta pronta.
Explicar conceito — explica com analogias e exemplos.
Pesquisa na web — responde dúvidas atuais com fontes citadas.
Revisão de portfólio — dá feedback sobre GitHub e portfólio.
Enriquecimento: A especialização em cibersegurança é feita sem treinar nenhum modelo — apenas estruturando conhecimento, persona e skills em arquivos Markdown. O padrão agentskills.io (aberto desde dezembro/2025, doado à Linux Foundation) define que uma skill é uma pasta com um SKILL.md contendo metadados (name, description) e instruções passo a passo. O agente lê apenas o nome e a descrição no startup e carrega o conteúdo completo quando a tarefa corresponde à skill.

3. Conceito de Harness
Outro conceito fundamental para montar este projeto é o harness (ou Harness Engineering).

Harness refere-se à camada de controle, orquestração e governança que envolve modelos de IA ou pipelines de software, diferenciando-se de projetos tradicionais por focar na confiabilidade e escalabilidade operacional em vez de apenas na capacidade bruta do modelo.

Analogia: Motor, Carro e Piloto
Motor (o LLM): gera a potência bruta — raciocínio, linguagem, padrões. Sozinho, é só um motor numa plataforma: não vai a lugar nenhum.
Carro (o harness): chassi, direção, freios, câmbio, sensores, GPS. Transforma potência em movimento útil. Sem ele, o motor gira no vazio.
Piloto (você, o desenvolvedor): decide para onde ir, quando frear, quando trocar de marcha, qual rota tomar. É a intenção e o julgamento que orquestram os dois.
Basicamente, temos um agente que precisamos colocar em um sistema onde ele será visualmente acessível, onde conseguimos enviar perguntas e testar. Para isso, utilizamos o harness.

4. Escolha do Harness: Hermes Agent
Este projeto escolherá o Hermes Agent (Nous Research) como harness padrão.

Vantagens do Hermes Agent sobre os demais harnesses
Ciclo de aprendizado fechado — cria skills reutilizáveis (padrão agentskills.io), as aprimora durante o uso e mantém memória persistente entre sessões via FTS5 + modelagem Honcho.
Agnóstico de modelo — aciona 300+ modelos (OpenAI, Anthropic, Google, xAI, DeepSeek, locais via Ollama/vLLM), sem lock-in de fornecedor.
Multi-plataforma de mensagens — gateway único conecta 17+ canais (Telegram, Discord, Slack, WhatsApp, Signal, e-mail, SMS…) com memória unificada.
7 backends de sandbox — Local, Docker, SSH, Singularity, Modal, Daytona, Vercel Sandbox; Daytona e Modal oferecem persistência serverless (hibernação).
60+ ferramentas nativas — busca web, automação de navegador, execução de código, geração de imagem, TTS, shell persistente.
Cron + subagentes — agendamento de tarefas nativo e delegação a subagentes isolados para trabalho paralelo.
Open-source (MIT) — roda na sua infraestrutura; sem custo de licença e com soberania de dados.
Hermes Curator — curadoria automática de skills e memórias via cron interno, evitando inchaço de contexto.
Suporte a MCP — conecta qualquer servidor MCP com filtragem de ferramentas.
Compressão avançada de contexto — sumarização por modelo auxiliar com proteção de token budget (não é um simples trim).
Enriquecimento: O Hermes Agent foi lançado em fevereiro de 2026 pela Nous Research como sucessor direto do OpenClaw. É o único agente com learning loop embutido: cria skills a partir de experiências, melhora-as durante o uso, busca em conversas passadas via FTS5 e constrói um modelo profundo do usuário com Honcho. Roda de um VPS de $5 até clusters de GPU, e pode ser acessado via Telegram enquanto trabalha em uma VM na nuvem.

Onde o Hermes não é o melhor
Para programação focada em um único repositório, harnesses dedicados como Claude Code ou Codex CLI ainda têm vantagem em profundidade. O próprio Hermes pode orquestrá-los como subagentes de código, combinando a persistência e a amplitude do Hermes com a especialização deles.

Enriquecimento: O DIO Agent original lista cinco harnesses compatíveis (Google Antigravity, Claude Code, Codex, OpenCode e Hermes). Como o agente segue o padrão aberto AGENTS.md, os mesmos arquivos funcionam em qualquer um deles sem modificação — o que garante portabilidade total da especialização em cibersegurança.

5. Direção da Especialização em Cibersegurança
A skill de cibersegurança que criaremos seguirá a metodologia de um analista profissional:

Pergunta o contexto operacional (ambiente, exposição, criticidade) antes de prescrever qualquer alteração.
Mapeia a vulnerabilidade nos padrões globais da indústria: OWASP Top 10 (o que é vulnerável) e MITRE ATT&CK (o como o adversário opera).
Avalia o risco mensurando o impacto sobre a Tríade CID (Confidencialidade, Integridade, Disponibilidade), com Impacto, Probabilidade e Severidade.
Orienta a remediação didática com parametrização, Defense in Depth e validação pós-correção.
⚠️ Aviso: O agente é educacional. Não é um scanner, não é um serviço de teste autorizado e não substitui uma auditoria profissional de segurança, um pentest ou uma avaliação formal de risco. Não execute comandos, varreduras ou testes ativos sem autorização explícita, escopo definido e responsável claro.