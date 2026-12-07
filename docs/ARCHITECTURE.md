# Arquitetura do Sistema

Este documento descreve a arquitetura técnica do Fluxo Mensal, apresentando as tecnologias utilizadas, a organização do código, o gerenciamento de dados e as decisões arquiteturais que orientam o desenvolvimento.

## 1. Tecnologias

Principais tecnologias e ferramentas utilizadas no desenvolvimento.

| Tecnologia | Responsabilidade |
|---|---|
| Kotlin | Linguagem principal do projeto. |
| Jetpack Compose | Desenvolvimento da interface gráfica. |
| Material 3 | Componentes e identidade visual da interface. |
| Room | Persistência e gerenciamento do banco de dados local. |
| ViewModel | Gerenciamento dos estados e dados das telas. |
| Coroutines | Execução de operações assíncronas. |
| Flow | Observação e atualização reativa dos dados. |
| Navigation Compose | Gerenciamento da navegação entre telas. |

## 2. Arquitetura da Aplicação

Descrever o padrão arquitetural adotado e a responsabilidade de cada camada.

### 2.1. Camadas

- **Presentation:** responsável pela interface gráfica, interação com o usuário e apresentação dos dados.
- **Domain:** responsável pelas regras de negócio e lógica principal da aplicação.
- **Data:** responsável pelo acesso, armazenamento e gerenciamento dos dados.

### 2.2. Organização do Projeto

Estrutura planejada de pacotes e diretórios:

```text
app/
└── src/
    └── main/
        ├── java/com/fluxomensal/
        │   ├── data/
        │   │   ├── local/
        │   │   ├── repository/
        │   │   └── model/
        │   │
        │   ├── domain/
        │   │   ├── model/
        │   │   ├── repository/
        │   │   └── usecase/
        │   │
        │   ├── presentation/
        │   │   ├── components/
        │   │   ├── navigation/
        │   │   ├── screens/
        │   │   └── theme/
        │   │
        │   └── MainActivity.kt
        │
        └── AndroidManifest.xml
```

A estrutura poderá ser modificada conforme as necessidades do projeto.

## 3. Persistência de Dados

O armazenamento será realizado localmente utilizando Room, que fornece uma abstração sobre o SQLite.

A persistência deverá contemplar:

- Ciclos financeiros mensais.
- Valores recebidos.
- Despesas registradas.
- Informações dos comprovantes.
- Categorias de despesas.

### 3.1. Banco de Dados

Definir as entidades, relacionamentos e regras de integridade do banco de dados.

### 3.2. Repositórios

Os repositórios serão responsáveis por intermediar o acesso aos dados, evitando que as telas dependam diretamente da implementação do banco de dados.

## 4. Gerenciamento de Estado

O gerenciamento dos estados da interface será realizado utilizando ViewModel, StateFlow e Jetpack Compose.

Cada tela deverá possuir estados que representem suas condições de funcionamento, como:

- Carregamento.
- Conteúdo disponível.
- Estado vazio.
- Erro.
- Operações em andamento.

As alterações nos dados deverão refletir automaticamente nas interfaces que observam esses estados.

## 5. Navegação

A navegação entre as telas será implementada utilizando Navigation Compose.

O fluxo de navegação deverá contemplar as principais funcionalidades:

- Visão geral.
- Gerenciamento de ciclos financeiros.
- Cadastro e consulta de despesas.
- Visualização de comprovantes.
- Geração e consulta de relatórios.
- Configurações.

O fluxo definitivo será documentado conforme as telas forem definidas.

## 6. Geração de Relatórios

A geração de relatórios será responsável por transformar os dados de um ciclo financeiro em um documento PDF.

O relatório deverá contemplar:

- Identificação do período.
- Valor inicial recebido.
- Relação de despesas.
- Descrição e valores dos gastos.
- Total de despesas.
- Saldo final.

Também deverá permitir a visualização, impressão e compartilhamento do documento.

## 7. Gerenciamento de Arquivos

Definir como serão armazenados e acessados os arquivos externos associados às despesas, principalmente imagens de notas fiscais e recibos.

Devem ser considerados:

- Armazenamento das imagens.
- Referenciamento dos arquivos no banco de dados.
- Acesso aos arquivos durante a geração dos relatórios.
- Tratamento de arquivos ausentes ou inválidos.

## 8. Decisões Arquiteturais (ADR)

Registro das principais decisões técnicas tomadas durante o desenvolvimento.

Cada decisão deverá apresentar:

- **Contexto:** qual problema ou necessidade motivou a decisão?
- **Decisão:** qual solução foi escolhida?
- **Justificativa:** por que essa solução foi adotada?
- **Consequências:** quais impactos essa escolha traz para o projeto?

### Decisões iniciais

| ID | Decisão | Justificativa |
|---|---|---|
| ADR-001 | Utilizar Kotlin | Modernizar a implementação e aproveitar os recursos da linguagem. |
| ADR-002 | Utilizar Jetpack Compose | Facilitar a criação e manutenção da interface gráfica. |
| ADR-003 | Utilizar Room | Simplificar a persistência local dos dados. |
| ADR-004 | Utilizar arquitetura em camadas | Separar responsabilidades e facilitar a manutenção e evolução do sistema. |

## 9. Considerações Futuras

Espaço destinado a registrar necessidades arquiteturais que poderão surgir durante a evolução do projeto.

Exemplos:

- Implementação de backup e restauração.
- Exportação e importação de dados.
- Sincronização entre dispositivos.
- Melhorias na organização dos arquivos.
- Testes automatizados das regras de negócio.