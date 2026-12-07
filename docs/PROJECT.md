# Fluxo Mensal — Visão do Projeto

## 1. Apresentação

O Fluxo Mensal é um aplicativo Android desenvolvido para auxiliar no gerenciamento de recursos financeiros e na elaboração de prestações de contas mensais.

A aplicação permite registrar valores recebidos para administração de determinado local, acompanhar as despesas realizadas durante um período e organizar os respectivos comprovantes.

Ao final de cada ciclo financeiro, o sistema disponibiliza a geração de um relatório em PDF contendo o detalhamento das movimentações, facilitando sua apresentação, impressão e compartilhamento com os responsáveis.

## 2. Contexto e Motivação

A administração de recursos financeiros destinados à manutenção de um estabelecimento ou local exige organização e acompanhamento constante dos gastos.

Frequentemente, esse controle é realizado manualmente, utilizando anotações, planilhas, notas fiscais e recibos armazenados separadamente.

Esse processo pode dificultar a consulta das despesas, o acompanhamento do saldo disponível e a elaboração de relatórios para prestação de contas.

O Fluxo Mensal surge com a proposta de centralizar essas informações em uma única aplicação, simplificando o controle financeiro e reduzindo o trabalho necessário para organizar os gastos de cada período.

## 3. Objetivos

### 3.1. Objetivo Geral

Desenvolver uma aplicação Android que facilite o controle de recursos financeiros e automatize a organização das despesas e a geração de relatórios mensais para prestação de contas.

### 3.2. Objetivos Específicos

- Registrar valores recebidos para administração financeira.
- Organizar as movimentações por ciclos financeiros.
- Facilitar o cadastro e acompanhamento de despesas.
- Permitir o armazenamento de notas fiscais e recibos associados aos gastos.
- Automatizar o cálculo de despesas e saldo disponível.
- Gerar relatórios financeiros em PDF.
- Facilitar a impressão e o compartilhamento dos relatórios.
- Manter um histórico organizado dos períodos anteriores.

## 4. Público-Alvo

O aplicativo é destinado principalmente a pessoas responsáveis pela administração de recursos financeiros de estabelecimentos, residências ou outros locais que recebem valores periódicos para cobrir despesas operacionais.

Seu público inclui pessoas que precisam:

- Controlar valores recebidos e gastos realizados.
- Registrar despesas e seus respectivos comprovantes.
- Acompanhar o orçamento disponível.
- Apresentar relatórios financeiros periódicos a um superior ou responsável.

## 5. Funcionamento Geral

O funcionamento do aplicativo será organizado em ciclos financeiros, permitindo separar e acompanhar as movimentações de cada período.

### 5.1. Início do Ciclo

O usuário registra um novo ciclo financeiro, informando o valor recebido e o período correspondente.

### 5.2. Registro de Despesas

Durante o período, o usuário registra os gastos realizados, informando os valores, descrições, datas e demais informações necessárias.

Também poderá associar imagens de notas fiscais e recibos para manter os comprovantes organizados.

### 5.3. Acompanhamento Financeiro

O aplicativo calcula automaticamente o total gasto e o saldo restante, disponibilizando um resumo financeiro atualizado.

### 5.4. Encerramento do Ciclo

Ao finalizar o período, o usuário poderá consultar o resumo completo das movimentações e gerar o relatório correspondente.

### 5.5. Prestação de Contas

O sistema gera um documento PDF contendo as informações financeiras do período, permitindo sua visualização, impressão ou compartilhamento.

## 6. Escopo do Projeto

### 6.1. Incluído no Escopo

- Aplicativo Android.
- Gerenciamento de ciclos financeiros.
- Cadastro, edição e exclusão de despesas.
- Associação de comprovantes às despesas.
- Cálculo automático de valores financeiros.
- Consulta do histórico de movimentações.
- Geração de relatórios em PDF.
- Compartilhamento e impressão de documentos.
- Armazenamento local dos dados.

### 6.2. Fora do Escopo Inicial

- Integração com instituições bancárias.
- Controle de contas bancárias.
- Pagamentos e transferências financeiras.
- Sincronização online entre dispositivos.
- Gerenciamento de usuários e permissões.
- Acesso por meio de uma plataforma web.

Essas funcionalidades poderão ser reconsideradas em versões futuras, caso exista necessidade.

## 7. Tecnologias

A nova versão do aplicativo será desenvolvida utilizando tecnologias modernas do ecossistema Android.

| Tecnologia | Utilização |
|---|---|
| Kotlin | Linguagem principal. |
| Jetpack Compose | Desenvolvimento da interface. |
| Material 3 | Componentes e identidade visual. |
| Room | Persistência local dos dados. |
| ViewModel | Gerenciamento dos estados da interface. |
| Coroutines | Execução de operações assíncronas. |
| Flow | Observação reativa dos dados. |
| Navigation Compose | Navegação entre telas. |

## 8. Evolução do Projeto

O Fluxo Mensal é uma evolução de uma aplicação anteriormente desenvolvida utilizando Java e XML.

A nova versão tem como proposta modernizar a estrutura do código, reformular a interface e ampliar as funcionalidades existentes.

As principais mudanças envolvem:

- Migração de Java para Kotlin.
- Substituição das interfaces XML por Jetpack Compose.
- Reorganização da arquitetura da aplicação.
- Modernização da experiência de utilização.
- Expansão das funcionalidades de gerenciamento financeiro.
- Aprimoramento da geração de relatórios.

## 9. Resultados Esperados

Ao final do desenvolvimento, espera-se disponibilizar uma aplicação que centralize o controle financeiro mensal, facilite o registro de despesas e reduza o esforço necessário para elaborar prestações de contas.

O sistema deverá oferecer uma experiência simples e intuitiva, permitindo que o usuário acompanhe seus recursos financeiros e produza relatórios organizados de maneira prática.

## 10. Considerações Finais

O Fluxo Mensal busca transformar um processo manual de controle e prestação de contas em uma atividade mais organizada e automatizada.

Além de atender a uma necessidade real, o projeto também representa uma oportunidade de aplicar e aprofundar conhecimentos em desenvolvimento Android, arquitetura de software, persistência de dados e experiência do usuário.