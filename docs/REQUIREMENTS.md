# Requisitos do Sistema — Fluxo Mensal

Este documento apresenta os requisitos funcionais, não funcionais e as regras de negócio do Fluxo Mensal.

Seu objetivo é estabelecer as funcionalidades e condições necessárias para o funcionamento do aplicativo, servindo como referência durante o desenvolvimento e a validação do sistema.

# 1. Requisitos Funcionais (RF)

Descrevem as funcionalidades e operações que o sistema deverá disponibilizar ao usuário.

## 1.1. Gerenciamento Financeiro

| ID | Requisito | Descrição | Prioridade |
|---|---|---|---|
| RF001 | Cadastro de ciclo financeiro | Permitir criar um novo ciclo financeiro informando seu período e valor inicial recebido. | Alta |
| RF002 | Consulta de ciclos | Permitir visualizar os ciclos financeiros cadastrados. | Alta |
| RF003 | Edição de ciclo | Permitir alterar informações de um ciclo financeiro. | Média |
| RF004 | Encerramento de ciclo | Permitir finalizar um ciclo financeiro, preservando seu histórico. | Alta |
| RF005 | Histórico financeiro | Permitir consultar ciclos financeiros anteriores. | Média |

## 1.2. Gerenciamento de Despesas

| ID | Requisito | Descrição | Prioridade |
|---|---|---|---|
| RF006 | Cadastro de despesas | Permitir registrar uma despesa vinculada a um ciclo financeiro. | Alta |
| RF007 | Edição de despesas | Permitir modificar informações de despesas cadastradas. | Alta |
| RF008 | Exclusão de despesas | Permitir excluir despesas registradas. | Alta |
| RF009 | Categorização | Permitir classificar despesas por categorias. | Média |
| RF010 | Consulta de despesas | Permitir visualizar as despesas de um ciclo financeiro. | Alta |
| RF011 | Filtragem de despesas | Permitir filtrar despesas por período, categoria ou outros critérios. | Média |
| RF012 | Associação de comprovantes | Permitir anexar imagens de notas fiscais e recibos às despesas. | Alta |
| RF013 | Consulta de comprovantes | Permitir visualizar os comprovantes associados às despesas. | Média |

## 1.3. Resumo Financeiro

| ID | Requisito | Descrição | Prioridade |
|---|---|---|---|
| RF014 | Total de despesas | Calcular automaticamente o valor total das despesas de um ciclo. | Alta |
| RF015 | Saldo disponível | Calcular o saldo restante com base no valor recebido e nas despesas registradas. | Alta |
| RF016 | Resumo mensal | Apresentar uma visão geral das movimentações financeiras do ciclo. | Alta |
| RF017 | Histórico de gastos | Permitir consultar informações financeiras de ciclos anteriores. | Média |

## 1.4. Relatórios

| ID | Requisito | Descrição | Prioridade |
|---|---|---|---|
| RF018 | Geração de PDF | Gerar um relatório PDF com as informações de um ciclo financeiro. | Alta |
| RF019 | Detalhamento de despesas | Incluir no relatório a relação das despesas e seus respectivos valores. | Alta |
| RF020 | Resumo de valores | Apresentar o valor inicial, total gasto e saldo final. | Alta |
| RF021 | Visualização de relatório | Permitir visualizar o PDF gerado. | Alta |
| RF022 | Compartilhamento | Permitir compartilhar o relatório com outros aplicativos. | Média |
| RF023 | Impressão | Permitir enviar o relatório para impressão. | Média |

# 2. Requisitos Não Funcionais (RNF)

Descrevem as características de qualidade, desempenho, segurança e funcionamento do aplicativo.

| ID | Requisito | Descrição | Prioridade |
|---|---|---|---|
| RNF001 | Usabilidade | A interface deverá ser intuitiva e facilitar o registro e a consulta de despesas. | Alta |
| RNF002 | Desempenho | As operações comuns deverão apresentar respostas rápidas, sem travamentos perceptíveis. | Alta |
| RNF003 | Persistência | Os dados deverão permanecer armazenados mesmo após o encerramento do aplicativo. | Alta |
| RNF004 | Funcionamento offline | As funcionalidades principais deverão funcionar sem conexão com a internet. | Alta |
| RNF005 | Integridade dos dados | As operações financeiras deverão preservar a consistência dos valores armazenados. | Alta |
| RNF006 | Compatibilidade | O aplicativo deverá funcionar nas versões Android definidas para o projeto. | Alta |
| RNF007 | Manutenibilidade | O código deverá possuir organização modular e separação de responsabilidades. | Média |
| RNF008 | Responsividade | A interface deverá se adaptar adequadamente a diferentes tamanhos de tela. | Média |
| RNF009 | Segurança de arquivos | O acesso aos comprovantes e documentos deverá respeitar as permissões do Android. | Média |

# 3. Regras de Negócio (RN)

Definem as regras que controlam o funcionamento financeiro do sistema.

| ID | Regra | Descrição |
|---|---|---|
| RN001 | Vínculo financeiro | Toda despesa deverá estar associada a um ciclo financeiro. |
| RN002 | Cálculo do saldo | O saldo disponível será calculado pela diferença entre o valor recebido e o total das despesas. |
| RN003 | Isolamento de ciclos | As despesas de um ciclo não deverão interferir nos valores de outro ciclo. |
| RN004 | Histórico | Ciclos encerrados deverão manter seus registros disponíveis para consulta. |
| RN005 | Valores monetários | Os valores financeiros deverão ser armazenados com precisão decimal, evitando erros de arredondamento. |
| RN006 | Exclusão de despesas | Ao excluir uma despesa, os totais financeiros deverão ser atualizados. |
| RN007 | Integridade de relatórios | O relatório deverá apresentar os dados correspondentes ao ciclo selecionado. |
| RN008 | Comprovantes | Uma despesa poderá possuir um ou mais comprovantes associados. |

# 4. Critérios de Aceitação

Condições que deverão ser atendidas para considerar as principais funcionalidades concluídas.

### 4.1. Gerenciamento Financeiro
- [ ] O usuário consegue criar um ciclo informando o valor recebido.
- [ ] O usuário consegue consultar ciclos anteriores.
- [ ] O encerramento de um ciclo preserva seus dados.

### 4.2. Gerenciamento de Despesas
- [ ] O usuário consegue cadastrar uma despesa.
- [ ] O usuário consegue editar e excluir uma despesa.
- [ ] O usuário consegue associar comprovantes às despesas.
- [ ] Os dados permanecem salvos após fechar o aplicativo.

### 4.3. Resumo Financeiro
- [ ] O total de despesas é calculado corretamente.
- [ ] O saldo disponível é atualizado após cada operação.
- [ ] O resumo apresenta informações do ciclo selecionado.

### 4.4. Relatórios
- [ ] O usuário consegue gerar um PDF.
- [ ] O documento apresenta os valores financeiros corretamente.
- [ ] O relatório pode ser visualizado, compartilhado e impresso.

# 5. Observações

- Os requisitos poderão ser modificados conforme novas necessidades forem identificadas.
- Funcionalidades de prioridade média poderão ser implementadas após a conclusão das funcionalidades essenciais.
- Funcionalidades futuras que não fazem parte do escopo inicial deverão ser registradas no Roadmap.
- Este documento deverá acompanhar a evolução do sistema.