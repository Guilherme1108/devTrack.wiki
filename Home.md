# TERMO DE ABERTURA DO PROJETO (TAP)

## DevTrack

**Plataforma web para organização de estudos, projetos pessoais e evolução profissional de desenvolvedores**

Projeto pessoal de portfólio — Desenvolvimento de Sistemas

**Versão:** 1.0  
**Data:** A definir

---

## 1. Identificação do Projeto

| Campo | Descrição |
|---|---|
| Nome do projeto | DevTrack |
| Tipo de projeto | Projeto pessoal de portfólio |
| Área | Desenvolvimento de Sistemas / Desenvolvimento Web |
| Responsável pelo projeto | A definir |
| Patrocinador | A definir (projeto autofinanciado, orçamento zero) |
| Data de início prevista | A definir |
| Data de término prevista | A definir |
| Versão do documento | 1.0 |

## 2. Justificativa

O DevTrack será desenvolvido como um projeto pessoal de portfólio por um estudante de Desenvolvimento de Sistemas que busca aprofundar seus conhecimentos em desenvolvimento web, backend, bancos de dados, APIs, autenticação, testes, Docker e CI/CD.

O objetivo do projeto vai além da construção de um simples CRUD: pretende-se desenvolver uma aplicação completa, funcional e próxima de um contexto profissional, demonstrando evolução técnica e a aplicação de boas práticas de desenvolvimento de software ao longo de todo o ciclo de construção do produto.

## 3. Problema

Desenvolvedores iniciantes e estudantes frequentemente utilizam diferentes ferramentas para acompanhar estudos, projetos, tarefas, metas e progresso. Essa fragmentação dificulta a visualização da evolução e a organização das atividades de aprendizagem e desenvolvimento.

O DevTrack busca centralizar essas informações em uma única plataforma, permitindo que o usuário acompanhe, em um só lugar, seus estudos, projetos pessoais e sua evolução como desenvolvedor.

## 4. Objetivos

### 4.1 Objetivo geral

Desenvolver uma plataforma web que permita aos usuários organizar seus estudos e projetos de programação, acompanhar tarefas e metas, registrar sessões de estudo, visualizar estatísticas de progresso e integrar informações de seus repositórios do GitHub.

### 4.2 Objetivos específicos

- Criar uma conta e realizar login
- Gerenciar perfil do usuário
- Criar e organizar trilhas de estudo
- Criar projetos de programação
- Criar tarefas vinculadas aos projetos
- Organizar tarefas por status
- Definir prioridades e prazos
- Registrar sessões de estudo
- Acompanhar horas estudadas
- Criar metas de estudo
- Registrar anotações utilizando Markdown
- Visualizar estatísticas e gráficos
- Criar conquistas relacionadas ao progresso
- Integrar a conta do GitHub
- Consultar repositórios através da GitHub API
- Exibir informações relevantes dos repositórios
- Ter uma interface responsiva
- Possuir modo claro e escuro
- Implementar autenticação e autorização
- Validar dados enviados pelo usuário
- Possuir tratamento adequado de erros
- Possuir testes automatizados
- Utilizar Docker
- Implementar integração contínua com GitHub Actions

## 5. Escopo

O escopo inicial do projeto corresponde a um MVP (Produto Mínimo Viável), contendo as funcionalidades essenciais para validar a proposta da plataforma.

### 5.1 Módulos e funcionalidades incluídas no MVP

#### Autenticação

- Cadastro
- Login
- Logout
- Hash seguro de senhas
- Autenticação utilizando JWT
- Proteção de rotas

#### Dashboard

- Resumo dos projetos
- Tarefas pendentes
- Horas estudadas
- Metas
- Progresso das trilhas
- Estatísticas
- Conquistas recentes

#### Projetos

- Criar
- Editar
- Excluir
- Visualizar
- Associar tarefas
- Definir status
- Definir prioridade
- Definir prazo

#### Tarefas

- Criar
- Editar
- Excluir
- Alterar status
- Definir prioridade
- Definir prazo
- Associar a projetos

#### Estudos

- Criar trilhas
- Adicionar conteúdos
- Registrar sessões
- Registrar horas
- Acompanhar progresso
- Criar metas

#### Anotações

- Criar
- Editar
- Excluir
- Utilizar Markdown
- Vincular anotações a projetos ou trilhas

#### GitHub

- Conectar conta do GitHub
- Consultar repositórios
- Exibir informações dos repositórios
- Exibir linguagens utilizadas
- Exibir estrelas
- Exibir forks
- Exibir atividade recente quando disponível pela API

#### Gamificação (básica)

- Criar conquistas
- Liberar conquistas conforme o usuário progride
- Exibir progresso e histórico

## 6. Não Escopo

As seguintes funcionalidades não fazem parte do MVP e deverão ser consideradas apenas em versões futuras do projeto:

- Gamificação completa e avançada
- Notificações (e-mail, push, etc.)
- Recursos colaborativos (times, compartilhamento entre usuários)
- Funcionalidades adicionais não descritas neste documento

## 7. Requisitos de Alto Nível

### 7.1 Requisitos funcionais (resumo)

Contemplam as funcionalidades descritas na seção de Escopo, organizadas nos módulos de Autenticação, Dashboard, Projetos, Tarefas, Estudos, Anotações, GitHub e Gamificação.

### 7.2 Requisitos não funcionais

- Interface responsiva, adaptável a diferentes tamanhos de tela
- Suporte a modo claro e escuro
- Autenticação e autorização seguras (JWT e hash de senha com bcrypt)
- Validação de dados enviados pelo usuário
- Tratamento adequado de erros na API e na interface
- Cobertura de testes automatizados para as principais funcionalidades
- Aplicação containerizada com Docker
- Pipeline de integração contínua configurado com GitHub Actions
- Código organizado, documentado e versionado no GitHub

## 8. Público-alvo

O público-alvo inicial da plataforma será composto por:

- Estudantes de programação
- Desenvolvedores iniciantes
- Desenvolvedores que estudam diferentes tecnologias
- Pessoas que desenvolvem projetos pessoais

## 9. Tecnologias Previstas

### Frontend

- React
- TypeScript
- Vite
- React Router
- TanStack Query
- Biblioteca de gráficos
- CSS

### Backend

- Node.js
- Express
- TypeScript
- API REST

### Banco de dados

- PostgreSQL
- Prisma ORM

### Autenticação

- JWT
- bcrypt

### Integrações

- GitHub API

### Qualidade

- Vitest/Jest
- Testes de API
- Validação de dados
- Tratamento de erros

### DevOps

- Docker
- GitHub Actions
- Deploy utilizando serviços com planos gratuitos quando possível

## 10. Arquitetura de Alto Nível

A aplicação utilizará uma arquitetura que separa claramente frontend, backend e banco de dados, seguindo o fluxo abaixo:

```text
Frontend → API REST → Backend → Prisma → PostgreSQL
```

A integração com o GitHub deverá ser realizada pelo backend sempre que necessário, evitando expor credenciais ou informações sensíveis no frontend.

## 11. Entregáveis

- Aplicação web funcional, responsiva e disponível em repositório público no GitHub
- API REST documentada
- Banco de dados modelado e implementado com Prisma/PostgreSQL
- Módulo de autenticação e autorização (JWT + bcrypt)
- Módulos de Projetos, Tarefas, Estudos, Anotações e Dashboard
- Integração com a GitHub API
- Suíte de testes automatizados
- Ambiente containerizado com Docker
- Pipeline de integração contínua com GitHub Actions
- Aplicação publicada (deploy) em serviço gratuito
- README profissional, com descrição do projeto, screenshots e instruções de execução

## 12. Cronograma Macro

O cronograma abaixo apresenta as etapas macro do projeto, com objetivo, principais atividades e resultado esperado de cada uma. Prazos específicos serão definidos conforme a disponibilidade do responsável pelo projeto.

| Etapa | Objetivo / Atividades | Resultado esperado |
|---|---|---|
| 1. Planejamento e levantamento de requisitos | Definir escopo, funcionalidades e requisitos do MVP | Documento de requisitos e backlog inicial |
| 2. Modelagem do banco de dados | Modelar entidades, relacionamentos e schema Prisma | Diagrama ER e `schema.prisma` validado |
| 3. Configuração do projeto | Estruturar repositórios, monorepo/pastas, lint, TypeScript e ambiente de desenvolvimento | Projeto base configurado e versionado no GitHub |
| 4. Desenvolvimento do backend | Implementar API REST, regras de negócio e persistência com Prisma/PostgreSQL | Endpoints funcionais de Projetos, Tarefas e Estudos |
| 5. Desenvolvimento do frontend | Construir interface em React/TypeScript consumindo a API | Telas principais navegáveis e integradas à API |
| 6. Autenticação | Implementar cadastro, login, hash de senha e JWT com proteção de rotas | Fluxo de autenticação funcional e seguro |
| 7. Dashboard | Implementar resumo de projetos, tarefas, horas estudadas, metas e estatísticas | Dashboard consolidado com dados reais do usuário |
| 8. Integração com GitHub | Conectar conta do GitHub e consultar repositórios via API | Exibição de repositórios, linguagens, estrelas e forks |
| 9. Testes | Escrever testes automatizados de API e regras de negócio | Suíte de testes com cobertura das rotas principais |
| 10. Docker | Containerizar backend, frontend e banco de dados | Ambiente reproduzível via Docker/Docker Compose |
| 11. GitHub Actions | Configurar pipeline de integração contínua (lint, build, testes) | Workflow de CI executando a cada push/PR |
| 12. Deploy | Publicar aplicação em serviços com plano gratuito | Aplicação acessível publicamente via URL |
| 13. Documentação | Elaborar README, instruções de execução e documentação técnica | Repositório com README profissional e screenshots |
| 14. Apresentação final | Consolidar entregas e preparar apresentação/portfólio do projeto | Projeto finalizado, documentado e apresentável |

## 13. Recursos Necessários

### 13.1 Recursos humanos

Desenvolvedor responsável pelo projeto (papel único, acumulando as funções de análise, desenvolvimento, testes e documentação). A definir se haverá apoio adicional.

### 13.2 Recursos técnicos

- Computador com ambiente de desenvolvimento configurado
- Editor de código (ex.: VS Code)
- Conta no GitHub para versionamento e integração contínua
- Serviços de hospedagem com plano gratuito para frontend, backend e banco de dados
- Ferramentas de linha de comando e Docker instalados localmente

### 13.3 Recursos financeiros

**Orçamento previsto:** zero.

Serão priorizadas ferramentas, bibliotecas e serviços gratuitos ou com plano gratuito suficiente para um projeto de portfólio, evitando a contratação de serviços pagos sem necessidade.

## 14. Riscos

| Risco | Probabilidade | Estratégia de mitigação |
|---|---|---|
| Complexidade excessiva do escopo | Média | Priorizar rigorosamente o MVP definido e tratar funcionalidades extras como versões futuras |
| Falta de experiência com TypeScript | Média | Reservar tempo de estudo dirigido e aplicar tipagem de forma incremental, começando pelo essencial |
| Problemas de integração com a GitHub API | Média | Estudar a documentação oficial previamente e implementar tratamento de erros e limites de requisição (rate limit) |
| Limitações de APIs externas | Baixa | Utilizar cache quando aplicável e prever mensagens de fallback em caso de indisponibilidade |
| Problemas de deploy | Média | Testar o processo de deploy em ambiente de homologação antes da publicação final |
| Escopo crescendo excessivamente (scope creep) | Alta | Manter backlog separado de melhorias futuras e revisitar o escopo do MVP periodicamente |
| Dificuldade na implementação da autenticação | Média | Seguir boas práticas conhecidas (JWT + bcrypt) e validar com testes automatizados |
| Problemas na modelagem do banco de dados | Baixa | Validar o modelo com casos de uso reais antes de iniciar a implementação |
| Falta de tempo (projeto individual) | Alta | Seguir o cronograma macro, dividir em etapas pequenas e ajustar prazos quando necessário |

## 15. Restrições

- O projeto será desenvolvido individualmente, por um único responsável
- O orçamento disponível para o projeto é zero
- Devem ser priorizadas ferramentas, bibliotecas e serviços gratuitos ou com plano gratuito suficiente
- Serviços pagos não devem ser adicionados sem necessidade comprovada

## 16. Critérios de Sucesso

O projeto será considerado bem-sucedido quando:

- O usuário conseguir criar uma conta e utilizar a plataforma
- Os dados forem persistidos corretamente
- A autenticação funcionar de forma segura
- O usuário conseguir gerenciar projetos, tarefas e estudos
- O dashboard apresentar informações relevantes
- A integração com GitHub funcionar
- A aplicação possuir testes básicos
- O projeto estiver documentado
- O código estiver organizado
- A aplicação estiver publicada
- O repositório do GitHub apresentar README profissional, screenshots e instruções de execução

## 17. Premissas

- Assume-se que o responsável pelo projeto terá disponibilidade de tempo para conduzir todas as etapas do cronograma
- Assume-se que os serviços gratuitos previstos (hospedagem, banco de dados, CI/CD) permanecerão disponíveis durante o desenvolvimento
- Assume-se que a GitHub API atenderá às necessidades de integração dentro dos limites do plano gratuito
- Assume-se que não haverá mudanças significativas de escopo sem revisão deste documento

## 18. Responsáveis

| Papel | Responsável |
|---|---|
| Responsável pelo projeto / Desenvolvedor | A definir |
| Orientador(a) / Avaliador(a) (se aplicável) | A definir |
| Patrocinador | A definir |

## 19. Aprovação do Projeto

Este Termo de Abertura do Projeto (TAP) formaliza o início do projeto DevTrack e deverá ser revisado sempre que houver alterações relevantes de escopo, objetivos ou cronograma.

**Responsável pelo projeto:** A definir

**Assinatura:** ________________________________________

**Data:** A definir

**Aprovado por (se aplicável):** A definir

**Assinatura:** ________________________________________

**Data:** A definir
