# Vaulta Project Hub — Especificação do Produto

**Versão:** 1.0  
**Status:** Especificação inicial  
**Produto:** Ferramenta privada de gestão do desenvolvimento do Vaulta

## 1. Visão geral

O Vaulta Project Hub é uma aplicação web independente destinada a centralizar o planejamento, acompanhamento, documentação e evolução do desenvolvimento do Vaulta.

O Hub gerencia o projeto; não executa as operações financeiras do produto Vaulta.

### Problema que resolve

Informações importantes sobre o projeto podem ficar dispersas entre conversas, documentos, anotações e repositórios. O Hub deve manter uma fonte central de verdade, persistente e consultável.

### Objetivos

- Mostrar claramente o estado atual do desenvolvimento.
- Organizar fases, tarefas, módulos e dependências.
- Documentar arquitetura, stack e regras de negócio.
- Conectar conteúdos de estudo a entregas práticas.
- Registrar decisões e alterações importantes.
- Exportar um contexto atualizado para ferramentas de IA.

## 2. Princípios do produto

- **Persistência:** alterações devem sobreviver ao encerramento da sessão e à troca de dispositivo.
- **Rastreabilidade:** deve ser possível entender quando e por que algo mudou.
- **Clareza:** cada tarefa precisa ter escopo e critério de conclusão.
- **Incrementalidade:** o Hub deve evoluir por versões pequenas.
- **Fonte de verdade:** progresso não pode depender de números hardcoded na interface.
- **Separação:** Hub e produto financeiro Vaulta possuem repositórios, responsabilidades e dados separados.
- **Simplicidade:** evitar funcionalidades e infraestrutura prematuras.

## 3. Usuários e acesso

A primeira versão será uma ferramenta privada de uso individual.

Requisitos:
- Preparar a aplicação para autenticação segura.
- Não presumir que haverá múltiplos usuários ou equipes na V1.
- Não implementar permissões complexas sem necessidade.
- Proteger documentos e informações do projeto contra acesso não autorizado quando a aplicação for publicada.

## 4. Direção visual e experiência

### Referências estéticas

Buscar a clareza e densidade visual de ferramentas como Linear, Vercel e Notion, sem copiar suas interfaces.

### Diretrizes

- Tema escuro como padrão e tema claro opcional.
- Fundo grafite ou azul-marinho escuro.
- Superfícies em tons de azul-acinzentado.
- Azul como cor de ação e destaque.
- Verde para estados concluídos.
- Amarelo/laranja para alertas e bloqueios.
- Tipografia Inter ou Geist.
- Ícones consistentes e minimalistas.
- Bordas discretas, espaçamento equilibrado e hierarquia tipográfica clara.
- Animações sutis, sem prejudicar desempenho.
- Layout responsivo para desktop, tablet e celular.
- Estados de carregamento, erro, vazio e sucesso bem definidos.

Evitar gradientes excessivos, excesso de cards, gráficos decorativos, sombras pesadas e aparência genérica de template.

### Estrutura global

- Sidebar com navegação principal.
- Barra superior com busca global, notificações e configurações.
- Área central de conteúdo.
- Breadcrumbs nas páginas internas, quando úteis.

## 5. Navegação e áreas funcionais

### 5.1 Overview

Painel inicial com:
- Fase atual do projeto.
- Progresso geral calculado a partir de tarefas reais.
- Tarefas por status.
- Próximas tarefas.
- Tarefas bloqueadas.
- Módulos em desenvolvimento.
- Atividades recentes.
- Decisões recentes.
- Ação ou tarefa em que o desenvolvimento foi interrompido pela última vez (“Continue where you left off”).

Não apresentar métricas inventadas como se fossem reais. Se houver conteúdo de demonstração, identificá-lo claramente.

### 5.2 Roadmap & Tasks

Organizar o trabalho em fases, etapas, tarefas e subtarefas.

Cada tarefa deve suportar:
- Título e descrição.
- Fase.
- Módulo relacionado, opcional.
- Prioridade.
- Status.
- Pré-requisitos/dependências.
- Critérios de aceitação.
- Estimativa opcional.
- Data de criação, atualização e conclusão.
- Notas e links relacionados.

Status propostos:
- Backlog.
- A fazer.
- Em andamento.
- Bloqueada.
- Em revisão.
- Concluída.

Prioridades propostas:
- Baixa.
- Média.
- Alta.
- Crítica.

Visualizações desejadas:
- Lista com filtros e ordenação.
- Kanban por status.
- Roadmap agrupado por fase.

Ações:
- Criar, editar, arquivar e excluir tarefas.
- Criar subtarefas.
- Alterar status e prioridade.
- Filtrar por fase, módulo, status e prioridade.
- Consultar dependências e critérios de aceitação.

Uma tarefa só deve ser concluída após verificação humana dos critérios de aceitação. Dependências devem alertar sobre bloqueios, mas não concluir tarefas automaticamente.

### 5.3 Architecture

Exibir um diagrama interativo da arquitetura do Vaulta.

Arquitetura conceitual inicial:

1. Web: Next.js, React e TypeScript.
2. API: Node.js e NestJS.
3. Módulos de domínio: Auth, Users, Workspaces, Accounts, Transactions, Categories, Transfers, Credit Cards, Budgets e Reports.
4. Persistência: Prisma ORM e PostgreSQL.

O diagrama deve permitir:
- Selecionar componentes.
- Consultar responsabilidade e descrição.
- Ver dependências e relações.
- Ver tecnologias associadas.
- Ver status de implementação.
- Navegar para a documentação ou módulo correspondente.

Não representar como implementado algo que ainda é apenas planejado. Distinguir visualmente “planejado”, “em desenvolvimento” e “implementado”.

### 5.4 Modules

Catálogo inicial de módulos do Vaulta:

- Auth: autenticação e autorização.
- Users: dados e gerenciamento de usuários.
- Workspaces: espaços separados para PF e PJ.
- Accounts: contas financeiras.
- Transactions: receitas e despesas.
- Categories: classificação financeira.
- Transfers: transferências entre contas.
- Credit Cards: cartões e faturas.
- Budgets: orçamentos.
- Reports: relatórios e indicadores.

Cada módulo deve conter:
- Nome e objetivo.
- Escopo e funcionalidades.
- Regras de negócio.
- Entidades relacionadas.
- Endpoints planejados ou implementados.
- Dependências.
- Status.
- Testes necessários.
- Documentos relacionados.
- Tarefas vinculadas.

A lista é inicial e pode mudar após validação da arquitetura do produto.

### 5.5 Technology Stack

Organizar tecnologias por camada e registrar:
- Nome e versão.
- Finalidade.
- Justificativa.
- Local de uso.
- Status: planejada, em uso, em avaliação ou substituída.
- Link para documentação oficial.
- Observações de configuração.

Stack proposta para o Vaulta:
- TypeScript.
- Next.js.
- React.
- Tailwind CSS.
- shadcn/ui.
- Node.js.
- NestJS.
- PostgreSQL.
- Prisma.
- Zod (validar a estratégia de validação com NestJS antes de padronizar).
- Argon2id para hash de senhas.
- Sessões seguras com cookies HttpOnly.
- Vitest.
- Docker.
- Git e GitHub.

Possíveis tecnologias futuras:
- Redis e BullMQ.
- React Native e Expo.
- Integrações Open Finance.
- Serviços de IA.

Não instalar todas as tecnologias futuras na V1. O Hub deve registrar a stack do Vaulta, não necessariamente usar todas essas ferramentas internamente.

### 5.6 Documentation

Central de documentação com:
- Lista e organização por categoria.
- Editor Markdown.
- Visualização renderizada.
- Salvamento persistente.
- Histórico de versões ou revisões.
- Busca.
- Exportação em Markdown.

Documentos iniciais previstos:
- PROJECT_CONTEXT.md.
- stack.md.
- ARCHITECTURE.md.
- DATABASE.md.
- API.md.
- DECISIONS.md.
- CHANGELOG.md.

O Hub deve permitir criar, editar, renomear e organizar documentos. A implementação pode começar com um editor Markdown simples; colaboração em tempo real não é necessária.

### 5.7 Learning Center

Área que conecta aprendizado à implementação.

Cada tópico deve conter:
- Nome e descrição.
- Área ou tecnologia.
- Nível de domínio.
- Materiais e links.
- Exercícios.
- Aplicação prática no Vaulta.
- Critério de conclusão.
- Status.
- Tarefas relacionadas.

Estados de domínio:
- Não iniciado.
- Estudando.
- Praticado.
- Consolidado.

Exemplo:
- Conteúdo: funções JavaScript.
- Exercício: escrever funções para validar e calcular operações simples.
- Aplicação: implementar funções de cadastro e listagem de transações.
- Critério: conseguir explicar e implementar a solução sem copiar integralmente um exemplo.

O Hub deve registrar progresso, não atribuir domínio automaticamente com base em tempo de estudo.

### 5.8 Decision Log

Registro de decisões técnicas e de produto.

Cada decisão deve conter:
- Título.
- Data.
- Contexto.
- Problema ou necessidade.
- Alternativas consideradas.
- Decisão adotada.
- Justificativa.
- Consequências e trade-offs.
- Status: vigente, em revisão ou substituída.
- Referências a módulos, tarefas e documentos.

### 5.9 Settings

Configurações gerais:
- Tema claro/escuro/sistema.
- Preferências de visualização.
- Dados do projeto.
- Exportação e backup, conforme a versão.
- Configurações de conta e segurança, quando autenticação for implementada.

## 6. Funcionalidades globais

- Busca global por tarefas, módulos, documentos e decisões.
- Filtros e ordenação.
- Favoritos.
- Histórico de atividades.
- Notificações internas para bloqueios e pendências relevantes.
- Exportação de documentos em Markdown.
- Responsividade.
- Acessibilidade básica por teclado e leitores de tela.

## 7. Export AI Context

Criar uma função chamada **Export AI Context**.

Ela deve gerar um arquivo Markdown atualizado com:
- Visão geral e objetivo do Vaulta.
- Stack atual.
- Arquitetura atual.
- Fase atual.
- Tarefas concluídas relevantes.
- Tarefas em andamento.
- Pendências e bloqueios.
- Decisões vigentes.
- Próximos passos.
- Data de geração.

O conteúdo deve refletir os dados persistidos no Hub. Permitir baixar o arquivo `.md` e copiá-lo. Não incluir segredos, tokens, credenciais ou dados pessoais desnecessários.

## 8. Integração futura com GitHub

Planejar, mas não implementar na primeira versão:
- Conexão autorizada com repositórios.
- Consulta de commits, branches, issues e pull requests.
- Associação de tarefas a commits e pull requests.
- Exibição de atividade recente.

A integração deve usar autorização oficial e escopo mínimo necessário. Nunca armazenar tokens em texto puro.

## 9. Modelo de dados conceitual

Entidades candidatas:
- Project.
- Phase.
- Task.
- TaskDependency.
- Module.
- Technology.
- Document.
- DocumentRevision.
- LearningTopic.
- LearningResource.
- Decision.
- Activity.
- User (quando autenticação for implementada).

Definir relacionamentos, chaves, índices e restrições durante a fase de arquitetura. Evitar criar tabelas sem necessidade comprovada. Usar migrações versionadas.

## 10. Arquitetura técnica proposta para o Hub

Proposta inicial:
- Frontend: Next.js + TypeScript.
- Componentes: shadcn/ui.
- Estilização: Tailwind CSS.
- Backend: NestJS.
- Banco: PostgreSQL.
- ORM: Prisma.
- Documentação: Markdown.
- Versionamento: Git/GitHub.
- Ambiente local: Docker Compose, se necessário.

Preferir monólito modular. Separar responsabilidades entre interface, API, domínio e persistência. Antes de adotar essa arquitetura, avaliar se uma API NestJS separada é realmente necessária para a primeira versão ou se uma implementação mais simples reduz complexidade sem comprometer a evolução.

## 11. Requisitos não funcionais

- TypeScript com configuração estrita.
- Componentes reutilizáveis.
- Validação de entradas no servidor.
- Tratamento consistente de erros.
- Segurança de autenticação e autorização.
- Segredos apenas em variáveis de ambiente.
- Arquivo `.env.example` sem valores secretos.
- Testes para regras importantes.
- Migrações de banco documentadas.
- Logs sem credenciais ou informações sensíveis.
- Desempenho adequado para uso individual.
- Instruções claras de instalação e execução.

## 12. Fora do escopo inicial

Não implementar na primeira versão:
- Funcionalidades financeiras do Vaulta.
- Open Finance.
- Emissão ou captura de notas fiscais.
- Integrações com WhatsApp.
- Recursos de IA que alterem dados automaticamente.
- Integração GitHub completa.
- Aplicativo mobile.
- Multi-tenancy complexo.
- Microserviços.
- Colaboração em tempo real.

## 13. Critérios de aceite da V1

A V1 será considerada entregue quando:
- A aplicação tiver identidade visual consistente e responsiva.
- A navegação principal funcionar.
- As páginas centrais tiverem estrutura navegável.
- O roadmap e módulos forem apresentados com distinção entre dados planejados e dados demonstrativos.
- O diagrama de arquitetura permitir consultar componentes.
- Os estados de carregamento, vazio e erro estiverem previstos.
- A aplicação puder ser executada localmente com instruções documentadas.
- Não houver alegação de persistência real se ela ainda não estiver implementada.

## 14. Critérios de aceite da V2

- Dados persistidos em PostgreSQL.
- CRUD funcional para tarefas, fases, módulos, documentos e decisões, conforme escopo aprovado.
- Progresso calculado a partir dos dados persistidos.
- Validação no servidor.
- Tratamento de erros.
- Migrações e testes básicos.
- Proteção de acesso adequada ao modo de publicação escolhido.

## 15. Processo de implementação

Antes de codificar:
1. Ler README.md, CLAUDE.md e ROADMAP.md.
2. Analisar esta especificação.
3. Identificar ambiguidades, conflitos e riscos.
4. Recomendar arquitetura e estrutura de pastas.
5. Propor modelo de dados inicial.
6. Definir o escopo exato da V1.
7. Aguardar aprovação.

Durante o desenvolvimento:
- Trabalhar em entregas pequenas.
- Explicar decisões relevantes.
- Listar arquivos criados ou alterados.
- Executar testes e informar resultados reais.
- Atualizar documentação quando necessário.
- Não marcar tarefas como concluídas sem verificar os critérios.
