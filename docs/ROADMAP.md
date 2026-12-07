# Roadmap — Fluxo Mensal

Este documento apresenta o planejamento de desenvolvimento do Fluxo Mensal, organizando as etapas, funcionalidades e melhorias previstas para o projeto.

O roadmap poderá ser atualizado conforme o desenvolvimento avançar e novas necessidades forem identificadas.

## Fase 1 — Planejamento e Definição

Definir os objetivos, requisitos e estrutura inicial do projeto.

- [x] Definir o objetivo do aplicativo.
- [x] Definir o nome do projeto.
- [ ] Levantar e documentar os requisitos funcionais.
- [ ] Levantar e documentar os requisitos não funcionais.
- [ ] Definir o escopo da primeira versão (MVP).
- [ ] Definir a arquitetura da aplicação.
- [ ] Definir as principais entidades e relacionamentos do sistema.

## Fase 2 — Estruturação do Projeto

Preparar o ambiente e implementar a estrutura inicial da aplicação.

- [ ] Configurar o projeto em Kotlin.
- [ ] Configurar Jetpack Compose e Material 3.
- [ ] Configurar Room e o banco de dados local.
- [ ] Implementar a estrutura de camadas.
- [ ] Configurar ViewModel e gerenciamento de estado.
- [ ] Implementar a navegação entre telas.
- [ ] Definir a estrutura de pacotes.

## Fase 3 — Interface e Experiência do Usuário

Desenvolver a identidade visual e as principais telas do aplicativo.

- [ ] Definir identidade visual e paleta de cores.
- [ ] Definir tipografia e componentes visuais.
- [ ] Desenvolver componentes reutilizáveis.
- [ ] Desenvolver tela inicial (Dashboard).
- [ ] Desenvolver tela de gerenciamento mensal.
- [ ] Desenvolver tela de cadastro de despesas.
- [ ] Desenvolver tela de consulta de despesas.
- [ ] Desenvolver tela de configurações.
- [ ] Revisar a experiência de navegação.

## Fase 4 — Funcionalidades Principais

Implementar as regras de negócio e funcionalidades essenciais.

### Gerenciamento financeiro
- [ ] Cadastro de ciclos financeiros.
- [ ] Registro do valor inicial recebido.
- [ ] Consulta do saldo disponível.
- [ ] Encerramento de ciclos financeiros.

### Gerenciamento de despesas
- [ ] Cadastro de despesas.
- [ ] Edição de despesas.
- [ ] Exclusão de despesas.
- [ ] Classificação por categorias.
- [ ] Consulta e filtragem de despesas.
- [ ] Associação de comprovantes às despesas.

### Resumo financeiro
- [ ] Cálculo automático do total de despesas.
- [ ] Cálculo do saldo restante.
- [ ] Apresentação do resumo financeiro mensal.
- [ ] Histórico de ciclos anteriores.

## Fase 5 — Relatórios e Documentos

Implementar a geração e o gerenciamento dos relatórios financeiros.

- [ ] Definir o modelo visual do relatório.
- [ ] Implementar geração de documentos PDF.
- [ ] Incluir informações do ciclo financeiro.
- [ ] Incluir relação detalhada de despesas.
- [ ] Incluir totais e saldo final.
- [ ] Permitir visualização do PDF.
- [ ] Permitir compartilhamento do relatório.
- [ ] Implementar suporte à impressão.

## Fase 6 — Testes e Validação

Verificar o funcionamento do aplicativo e corrigir problemas identificados.

- [ ] Testar operações de cadastro, edição e exclusão.
- [ ] Validar os cálculos financeiros.
- [ ] Testar persistência dos dados.
- [ ] Testar associação e recuperação de comprovantes.
- [ ] Validar a geração dos relatórios.
- [ ] Testar navegação e estados das telas.
- [ ] Corrigir problemas identificados.
- [ ] Avaliar desempenho e consumo de recursos.

## Fase 7 — Finalização e Entrega

Preparar a versão estável do aplicativo.

- [ ] Revisar a interface e a experiência de uso.
- [ ] Revisar a estrutura e organização do código.
- [ ] Atualizar a documentação.
- [ ] Gerar versão de lançamento.
- [ ] Realizar testes de utilização.
- [ ] Entregar a versão final.

---

## Ideias e Melhorias Futuras

Funcionalidades que não fazem parte do escopo inicial, mas poderão ser consideradas em versões posteriores.

- [ ] Gráficos comparativos entre períodos.
- [ ] Exportação de relatórios em outros formatos.
- [ ] Backup e restauração dos dados.
- [ ] Sincronização entre dispositivos.
- [ ] Gerenciamento de múltiplos locais ou orçamentos.
- [ ] Histórico avançado de movimentações.
- [ ] Personalização dos modelos de relatório.

---

## Controle de Versões

| Versão | Descrição | Status |
|---|---|---|
| 1.0 | Versão inicial em Java e XML. | Legado |
| 2.0 | Reformulação em Kotlin e Jetpack Compose. | Em desenvolvimento |