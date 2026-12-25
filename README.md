# Vaulta Project Hub

O **Vaulta Project Hub** é uma aplicação independente para planejar, acompanhar e documentar o desenvolvimento do produto financeiro Vaulta.

O Hub não é o produto financeiro. Sua função é manter em um único lugar o roadmap, tarefas, arquitetura, módulos, stack, documentação, estudos e decisões técnicas do projeto.

## Objetivos

- Manter o estado do projeto persistente e independente de conversas com ferramentas de IA.
- Organizar o desenvolvimento por fases, módulos e tarefas.
- Documentar arquitetura, regras, tecnologias e decisões.
- Relacionar o aprendizado técnico à implementação prática.
- Gerar um pacote atualizado de contexto para uso com diferentes ferramentas de IA.

## Documentação principal

- [`PROJECT_SPEC.md`](./PROJECT_SPEC.md): requisitos funcionais, experiência e arquitetura desejada.
- [`CLAUDE.md`](./CLAUDE.md): instruções de trabalho para Claude Code.
- [`ROADMAP.md`](./ROADMAP.md): entregas e prioridades de desenvolvimento.

## Diretriz inicial

Começar pela análise da especificação e pelo planejamento da V1. Não implementar toda a aplicação de uma só vez. A primeira entrega deve priorizar uma interface consistente, navegação funcional e dados demonstrativos claramente identificados. A persistência real será desenvolvida na V2.

## Princípios

1. O banco de dados, e não o código da interface, deve ser a fonte de verdade do progresso.
2. Dados demonstrativos nunca devem ser apresentados como progresso real.
3. Preferir um monólito modular a microserviços nesta fase.
4. Implementar em incrementos pequenos, testáveis e documentados.
5. Não adicionar integrações futuras antes de a base estar funcional.

## Status

Projeto em fase de planejamento. As tecnologias e decisões descritas na especificação são propostas iniciais e devem ser validadas antes da implementação.
