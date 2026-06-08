# PizzaFlow — Protótipo de Ciclo de Vida de Engenharia de Dados

> Disciplina: Engenharia de Dados — CEUB | Prof. Luis Filipe Campos Cardoso

## Índice

- [4.1 Descrição do Projeto](#41-descrição-do-projeto)
- [4.2 Definição e Classificação dos Dados](#42-definição-e-classificação-dos-dados)
- [4.3 Domínios e Serviços](#43-domínios-e-serviços)
- [4.4 Arquitetura e Fluxo de Dados](#44-arquitetura-e-fluxo-de-dados)
- [4.5 Tecnologias](#45-tecnologias)
- [4.6 Considerações Finais](#46-considerações-finais)

---

## 4.1 Descrição do Projeto

**Nome:** PizzaFlow

**Contexto de negócio:** A PizzaFlow é uma pizzaria de pequeno porte fictícia localizada em Brasília. Como muitos pequenos negócios, seus dados operacionais — pedidos, clientes, cardápio e faturamento — estão dispersos em planilhas e sem qualquer estrutura analítica. As decisões são tomadas com base em intuição, sem visibilidade real sobre o desempenho do negócio.

**Problema que o projeto pretende resolver:** A ausência de um pipeline de dados estruturado impede que os gestores respondam a perguntas simples, mas críticas: Quais produtos vendem mais? Qual é o ticket médio por cliente? Quais horários concentram mais pedidos? Quais bairros geram mais receita? O projeto constrói a infraestrutura de dados necessária para responder essas perguntas de forma confiável e repetível.

**Objetivos principais:**
- Construir um pipeline batch que ingere, transforma e disponibiliza os dados operacionais da pizzaria.
- Organizar os dados em camadas de qualidade progressiva (Bronze → Prata → Ouro) seguindo a Arquitetura Medalhão.
- Disponibilizar dados prontos para análise e geração de relatórios.

**Principais stakeholders e usuários finais:**

| Stakeholder | Papel | Interesse nos dados |
|---|---|---|
| Proprietário | Tomador de decisão | Faturamento total, tendências de venda, ticket médio |
| Gerente Operacional | Usuário analítico | Volume de pedidos por período, produtos mais vendidos |
| Analista de Dados | Usuário técnico | Qualidade dos dados, pipelines, relatórios consolidados |

---

## 4.2 Definição e Classificação dos Dados

### Fontes de dados

Para fins de prototipagem, os dados são gerados sinteticamente com a biblioteca Python `Faker`, simulando o histórico operacional de 12 meses de uma pizzaria.

| Fonte | Descrição | Formato | Volume estimado | Frequência |
|---|---|---|---|---|
| `pedidos.csv` | Registro de cada pedido realizado | CSV | ~5.000 linhas | Diário (batch) |
| `itens_pedido.csv` | Itens individuais de cada pedido | CSV | ~15.000 linhas | Diário (batch) |
| `clientes.csv` | Cadastro de clientes | CSV | ~1.000 linhas | Diário (batch) |
| `cardapio.csv` | Produtos disponíveis e preços | CSV | ~30 linhas | Eventual (batch) |

### Classificação dos dados

**Dados operacionais (batch):**
Todos os dados deste projeto são classificados como operacionais e processados em lote (batch). Os arquivos CSV representam snapshots diários do sistema transacional da pizzaria — histórico de pedidos, cadastro de clientes e cardápio.

**Dados de streaming:**
Não aplicável ao escopo deste protótipo. A pizzaria opera em um modelo de negócio onde o processamento diário em lote é suficiente para atender às necessidades analíticas dos stakeholders. A latência tolerável para as análises é de 24 horas, o que torna o streaming desnecessário e desproporcional à escala do negócio.

### Detalhes das fontes

**`pedidos.csv`**
- Origem: Geração sintética (Faker)
- Formato: CSV, estruturado
- Campos: `id_pedido`, `id_cliente`, `data_pedido`, `horario`, `canal` (presencial/delivery), `status`, `total`
- Periodicidade: snapshot diário
- Latência esperada: 24h

**`itens_pedido.csv`**
- Origem: Geração sintética (Faker)
- Formato: CSV, estruturado
- Campos: `id_item`, `id_pedido`, `id_produto`, `quantidade`, `preco_unitario`
- Periodicidade: snapshot diário
- Latência esperada: 24h

**`clientes.csv`**
- Origem: Geração sintética (Faker)
- Formato: CSV, estruturado
- Campos: `id_cliente`, `nome`, `bairro`, `data_cadastro`, `canal_preferido`
- Periodicidade: snapshot diário
- Latência esperada: 24h

**`cardapio.csv`**
- Origem: Geração sintética (Faker)
- Formato: CSV, estruturado
- Campos: `id_produto`, `nome`, `categoria`, `preco`, `disponivel`
- Periodicidade: atualização eventual
- Latência esperada: sob demanda

---

## 4.3 Domínios e Serviços

### Identificação dos domínios

| Domínio | Descrição |
|---|---|
| **Pedidos** | Responsável por registrar e rastrear os pedidos realizados na pizzaria |
| **Cardápio** | Gerencia o catálogo de produtos, categorias e preços |
| **Clientes** | Mantém o cadastro e o histórico de comportamento dos clientes |
| **Análise** | Domínio analítico que consome dados dos outros domínios para gerar relatórios |

### Serviços por domínio

**Domínio: Pedidos**
- Serviço de Registro de Pedidos: captura e persiste cada pedido com seus itens
- Serviço de Histórico de Pedidos: consulta e filtra pedidos por período, status e canal

**Domínio: Cardápio**
- Serviço de Catálogo de Produtos: lista produtos ativos com preço e categoria
- Serviço de Atualização de Preços: gerencia alterações no cardápio

**Domínio: Clientes**
- Serviço de Cadastro: registra e atualiza dados de clientes
- Serviço de Histórico de Compras: consolida pedidos por cliente

**Serviço Compartilhado:**
- Serviço de Geração de Relatórios: compartilhado entre os domínios Pedidos, Cardápio e Clientes — agrega métricas de negócio para consumo pelo domínio de Análise

### Diagrama de Domínios e Serviços

```mermaid
graph TD
    subgraph DOM_PED["Domínio: Pedidos"]
        P1[Registro de Pedidos]
        P2[Histórico de Pedidos]
    end

    subgraph DOM_CAR["Domínio: Cardápio"]
        C1[Catálogo de Produtos]
        C2[Atualização de Preços]
    end

    subgraph DOM_CLI["Domínio: Clientes"]
        CL1[Cadastro de Clientes]
        CL2[Histórico de Compras]
    end

    subgraph DOM_ANA["Domínio: Análise"]
        A1[Dashboard Analítico]
    end

    GR([Serviço Compartilhado:\nGeração de Relatórios])

    P2 --> GR
    CL2 --> GR
    C1 --> GR
    GR --> A1
```

---

## 4.4 Arquitetura e Fluxo de Dados

### Tipo de arquitetura escolhida: Arquitetura Medalhão

A arquitetura escolhida é a **Arquitetura Medalhão** (*Medallion Architecture*), implementada sobre um **Data Lakehouse** local. Ela organiza os dados em três camadas de qualidade progressiva:

- **Bronze:** dados brutos ingeridos diretamente das fontes CSV, sem transformação. Preserva o histórico imutável e auditável — é a fonte da verdade do sistema.
- **Prata:** dados limpos, padronizados e deduplicados. Representa uma visão confiável das entidades de negócio, próxima à 3FN.
- **Ouro:** dados agregados e prontos para consumo analítico, com métricas de negócio otimizadas para leitura (faturamento diário, ticket médio, produtos mais vendidos).

Essa arquitetura foi escolhida por três razões principais: (1) é simples de entender e implementar; (2) permite reprocessamento a partir do Bronze sem precisar recarregar as fontes originais; (3) separa claramente as responsabilidades entre engenharia e análise, alinhado ao princípio de acoplamento frouxo entre camadas.

### Fluxo ponta a ponta

```mermaid
flowchart LR
    subgraph SRC["Fontes de Dados"]
        F1[pedidos.csv]
        F2[itens_pedido.csv]
        F3[clientes.csv]
        F4[cardapio.csv]
    end

    subgraph ING["Ingestão"]
        I1[Script Python\nde Ingestão]
    end

    subgraph STG["Armazenamento — DuckDB"]
        B["Bronze\nDados Brutos"]
        P["Prata\nDados Limpos"]
        G["Ouro\nDados Analíticos"]
    end

    subgraph SRV["Serving"]
        R[Jupyter Notebook\nRelatórios e Consultas]
    end

    F1 & F2 & F3 & F4 --> I1
    I1 --> B
    B --> P
    P --> G
    G --> R
```

### Caminho batch

Todo o processamento é batch. Um script Python é executado diariamente, lê os arquivos CSV das fontes, carrega na camada Bronze do DuckDB, executa as transformações sequencialmente até a camada Ouro e disponibiliza os dados para consulta no Jupyter Notebook.

### Streaming

Não aplicável — conforme justificado na seção 4.2, o modelo de negócio da pizzaria tolera latência de 24h, tornando o streaming desnecessário neste escopo.

### Discussão de trade-offs

| Dimensão | Decisão | Justificativa |
|---|---|---|
| **Acoplamento** | Frouxo — camadas independentes | Cada camada pode ser reprocessada isoladamente sem afetar as outras |
| **Escalabilidade** | Vertical (máquina local) | Escopo pequeno; DuckDB escala bem em uma única máquina para este volume de dados |
| **Disponibilidade** | Não crítica | Processamento batch diário; interrupções pontuais são toleráveis |
| **Confiabilidade** | Bronze como fonte da verdade | Erros nas camadas superiores são corrigíveis via reprocessamento a partir do Bronze |
| **Reversibilidade** | Alta | Todas as ferramentas são open-source; dados em arquivos abertos (CSV + DuckDB); sem lock-in de fornecedor |

---

## 4.5 Tecnologias

Para cada etapa do ciclo de vida, as ferramentas foram escolhidas priorizando leveza, open-source e viabilidade em máquinas com recursos limitados.

### Ingestão
**Python + pandas**

Lê os arquivos CSV das fontes e os carrega na camada Bronze do DuckDB. Python é a linguagem padrão da engenharia de dados, open-source, sem necessidade de servidor, e integra nativamente com todas as outras ferramentas do stack. O pandas oferece leitura eficiente de CSV com tratamento básico de tipos.

### Armazenamento
**DuckDB**

Banco de dados analítico (OLAP) que roda em processo, sem servidor, armazenado em um único arquivo local. Suporta SQL completo, leitura nativa de CSV e Parquet, e integração direta com pandas e Python. Nenhuma instalação de servidor é necessária, o que o torna ideal para protótipos e máquinas com recursos limitados. As três camadas da Arquitetura Medalhão (Bronze, Prata, Ouro) são implementadas como schemas separados dentro do mesmo arquivo DuckDB.

### Processamento e Transformação
**Python + DuckDB SQL**

As transformações entre camadas são executadas via SQL dentro do próprio DuckDB, aproveitando seu motor colunar para limpeza, deduplicação e agregação. Python orquestra a sequência de transformações. Apache Spark não é necessário para o volume de dados deste projeto — usá-lo seria desproporcional à escala da pizzaria e exigiria recursos de infraestrutura incompatíveis com o escopo do protótipo.

### Geração de Dados Sintéticos
**Python Faker**

Biblioteca open-source que gera dados realistas (nomes, endereços, datas, valores). Permite criar um dataset controlado e reproduzível para o protótipo, sem dependência de dados reais ou APIs externas.

### Orquestração
**Scripts Python sequenciais**

Dado o escopo reduzido (4 fontes, pipeline linear), ferramentas como Apache Airflow ou Prefect adicionariam complexidade operacional desnecessária. Um script Python com execução sequencial das etapas (ingestão → Bronze → Prata → Ouro) é suficiente, reversível e fácil de manter. Essa é uma decisão de porta de duas vias — se o projeto crescer, a migração para uma ferramenta de orquestração dedicada é direta sem alterar a lógica de transformação.

### Serving / Consumo
**Jupyter Notebook**

Ambiente interativo open-source que permite consultar o DuckDB, gerar visualizações e apresentar resultados sem necessidade de deploy ou servidor web. Adequado para o perfil de consumo analítico dos stakeholders deste projeto.

### Correntes do ciclo de vida

| Dimensão | Abordagem no projeto |
|---|---|
| **Segurança** | Dados sintéticos, sem informações pessoais reais; controle de acesso via sistema de arquivos local |
| **Gestão de Dados** | Camada Bronze preserva os dados brutos originais para auditoria e reprocessamento |
| **DataOps** | Controle de versão via Git; scripts reproduzíveis e documentados |
| **Monitoramento** | Validações de schema e contagem de registros ao carregar cada camada |
| **Governança** | Nomenclatura padronizada de tabelas e colunas; README como documentação central do projeto |

---

## 4.6 Considerações Finais

### Principais riscos e limitações

| Risco / Limitação | Impacto | Mitigação |
|---|---|---|
| Dados sintéticos podem não refletir padrões reais de negócio | Baixo — objetivo é demonstrar o pipeline, não realizar análise real | Geração com distribuições realistas (horários de pico, sazonalidade) |
| DuckDB não suporta concorrência de escrita | Baixo — pipeline é batch e sequencial | Não aplicável neste escopo |
| Ausência de streaming | Médio — limita análises em tempo real | Justificado pelo modelo de negócio; pode ser adicionado em versão futura |
| Dependência de ambiente Python local | Baixo | Dependências documentadas em `requirements.txt` para reprodutibilidade |

### Próximos passos para a Parte 2

1. Implementar script de geração de dados sintéticos com `Faker`
2. Implementar script de ingestão (CSV → camada Bronze no DuckDB)
3. Implementar transformações Bronze → Prata (limpeza, padronização, deduplicação)
4. Implementar transformações Prata → Ouro (agregações e métricas de negócio)
5. Criar Jupyter Notebook com consultas e visualizações sobre a camada Ouro

### Referências

- REIS, Joe; HOUSLEY, Matt. *Fundamentos de Engenharia de Dados: construa sistemas de dados robustos e escaláveis*. São Paulo: Novatec, 2023.
- Documentação oficial do DuckDB. Disponível em: https://duckdb.org/docs/
- Documentação oficial do Python Faker. Disponível em: https://faker.readthedocs.io/
- Databricks. *What is the Medallion Lakehouse Architecture?* Disponível em: https://www.databricks.com/glossary/medallion-architecture
