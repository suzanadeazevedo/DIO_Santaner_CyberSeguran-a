# GuardAI

O conteúdo desta pasta reúne um agente de orientação educacional da DIO, com foco em aprendizado, preparação para carreira e fundamentos de segurança da informação. Esta documentação descreve somente os arquivos presentes nesta pasta.

## Propósito

O projeto define o **DIO Agent**, um mentor em português do Brasil que ajuda estudantes a organizar estudos, entender conceitos, concluir desafios e revisar portfólios. O agente também possui uma habilidade de análise defensiva de vulnerabilidades.

## Estrutura da pasta

```text
GuardAI/
├── AGENTS.md
├── CLAUDE.md
├── README.md
├── .gitignore
├── agent/
│   ├── persona.md
│   ├── app.py
│   └── knowledge/
│       ├── dio-platform.md
│       ├── learning-experiences.md
│       └── security-basics.md
├── skills/
│   ├── README.md
│   ├── ai-builder-path/
│   ├── explain-concept/
│   ├── portfolio-review/
│   ├── study-plan/
│   ├── unblock-challenge/
│   ├── vulnerability-analysis/
│   └── web-search/
└── docs/
    ├── glossary.md
    └── youcom-mcp.md
```

## Arquivos principais

### [AGENTS.md](AGENTS.md)

É a definição central do DIO Agent. Estabelece a identidade, o público atendido, a base de conhecimento, as habilidades disponíveis, os princípios de comportamento, os limites e o tom de voz.

### [CLAUDE.md](CLAUDE.md)

Arquivo de compatibilidade para o Claude Code. Importa o `AGENTS.md`, que continua sendo a fonte única de instruções.

### [.gitignore](.gitignore)

Define arquivos locais e temporários que não devem ser versionados, como configurações locais de harnesses, arquivos de sistema, logs e diretórios temporários.

## Pasta `agent`

### [persona.md](agent/persona.md)

Descreve o caráter do agente: mentor paciente, claro, próximo e encorajador. Também define o que ele não faz e apresenta sua postura educacional em segurança da informação.

### [app.py](agent/app.py)

Contém um exemplo defensivo de autenticação com SQLite. Demonstra:

- uso de hash scrypt com sal aleatório;
- armazenamento de senha somente em formato hash;
- consultas parametrizadas;
- limites para usuário e senha;
- tratamento de usuário inexistente;
- atualização de hashes antigos;
- logs de tentativas de login sem armazenar senhas.

### [knowledge/dio-platform.md](agent/knowledge/dio-platform.md)

Apresenta o contexto da plataforma DIO, suas Carreiras e a importância de indicar experiências realmente disponíveis na plataforma.

### [knowledge/learning-experiences.md](agent/knowledge/learning-experiences.md)

Explica os formatos educacionais da DIO: Bootcamps, Formações, Acelerações, Cursos, English4Tech, desafios de código, projeto e criativo, Lives e Mentorias.

### [knowledge/security-basics.md](agent/knowledge/security-basics.md)

Resume fundamentos de segurança da informação: tríade CIA, vulnerabilidade, ameaça, risco, principais ameaças, boas práticas, menor privilégio e avaliação de risco.

## Pasta `skills`

As skills são instruções passo a passo usadas pelo agente para executar tarefas específicas.

### [ai-builder-path/SKILL.md](skills/ai-builder-path/SKILL.md)

Ajuda o estudante a escolher a próxima Formação da Carreira AI Builder de acordo com seu perfil e objetivo.

### [explain-concept/SKILL.md](skills/explain-concept/SKILL.md)

Orienta explicações simples e adaptadas ao nível do estudante, com analogias e exemplos.

### [portfolio-review/SKILL.md](skills/portfolio-review/SKILL.md)

Define uma revisão de portfólio e GitHub baseada em README, código, histórico de commits e evidências do projeto.

### [study-plan/SKILL.md](skills/study-plan/SKILL.md)

Orienta a criação de planos de estudo realistas, ancorados em conteúdos e experiências disponíveis na DIO.

### [unblock-challenge/SKILL.md](skills/unblock-challenge/SKILL.md)

Conduz estudantes travados em desafios sem entregar a solução pronta, usando pistas graduais.

### [vulnerability-analysis/SKILL.MD](skills/vulnerability-analysis/SKILL.MD)

Ensina análise defensiva de vulnerabilidades. O processo cobre contexto, explicação do risco, probabilidade e impacto, investigação segura, recomendações e prevenção. Inclui uma orientação explícita contra ataques ou exploração sem autorização.

O arquivo [vulnerability-analysis/README.MD](skills/vulnerability-analysis/README.MD) resume os objetivos e o fluxo desta skill.

### [web-search/SKILL.md](skills/web-search/SKILL.md)

Orienta a pesquisa de informações atuais ou verificáveis na web, com apresentação das fontes consultadas.

### [skills/README.md](skills/README.md)

Documenta o formato das skills e explica como criar e registrar novas habilidades no projeto.

## Pasta `docs`

### [glossary.md](docs/glossary.md)

Explica em linguagem simples termos usados no projeto, como agente de IA, harness, skill, prompt, contexto, MCP e LLM.

### [youcom-mcp.md](docs/youcom-mcp.md)

Mostra como conectar a busca do You.com por MCP em diferentes harnesses, quando o ambiente não possui pesquisa nativa na web.

## Como os arquivos se conectam

1. O harness lê o `AGENTS.md` como instruções principais.
2. A personalidade vem de `agent/persona.md`.
3. Os conhecimentos sobre a DIO e segurança vêm da pasta `agent/knowledge`.
4. O agente identifica a necessidade do estudante e aplica a skill adequada da pasta `skills`.
5. Os documentos da pasta `docs` apoiam conceitos e integrações técnicas.
