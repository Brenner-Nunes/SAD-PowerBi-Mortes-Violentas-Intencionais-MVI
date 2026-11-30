# 📊 SAD – Mortes Violentas Intencionais (MVI) em Pernambuco (2004–2026)

Sistema de Apoio à Decisão (SAD) de **Business Intelligence e Engenharia de Dados** para análise das **Mortes Violentas Intencionais (MVI)** no estado de Pernambuco, com dados de **janeiro de 2004 a agosto de 2026**. O projeto cobre todo o pipeline: ingestão de microdados em CSV, enriquecimento com a API do IBGE, ETL com **Pentaho Data Integration**, modelagem dimensional (**Data Mart em estrela no PostgreSQL**) e dashboard interativo em **Power BI**.

> Projeto desenvolvido na disciplina de Sistemas de Apoio à Decisão (UAST).

---

## 📌 Contexto

As MVI reúnem homicídios dolosos, feminicídios, latrocínios, lesões corporais seguidas de morte e mortes por intervenção legal de agente do Estado. Acompanhar esses registros ao longo de mais de duas décadas permite identificar tendências, sazonalidade, perfil das vítimas e territórios mais afetados, informações úteis para o planejamento de políticas de segurança pública.

## 🎯 Objetivos

- Construir um processo de ETL reprodutível para os microdados de MVI de Pernambuco.
- Modelar um Data Mart dimensional que suporte análises OLAP.
- Disponibilizar um dashboard com visões geral, temporal, demográfica e geográfica da violência letal no estado.

---

## 🏗️ Arquitetura

```mermaid
flowchart LR
    A[CSV de microdados<br/>MVI Jan/2004 a 2026] --> B[tr_leitura_dataset<br/>limpeza + IBGE]
    I[(API IBGE<br/>municípios de PE)] --> B
    B --> C[DATASET_FORMATADO.csv]
    C --> D[Transformações de carga<br/>dimensões + fato]
    D --> E[(PostgreSQL<br/>Data Mart MVI-SDS)]
    D --> F[CSVs: DIM_* e FATO]
    F --> G[Power BI<br/>SAD_MVI_Pernambuco.pbix]
    E --> G
```

### Orquestração (`job_principal.kjb`)

O job do Pentaho executa, em sequência:

1. **SQL:** cria as tabelas do Data Mart (se não existirem) e faz `TRUNCATE` para permitir reexecução.
2. `tr_leitura_dataset`: leitura e tratamento do dataset bruto.
3. `tr_carga_dim_localidade`
4. `tr_carga_dim_ocorrencia`
5. `tr_carga_dim_tempo`
6. `tr_carga_dim_vitima`
7. `tr_carga_fato`

### Principais tratamentos (`tr_leitura_dataset`)

- Padronização de texto: `trim` e caixa alta em município, região, sexo e natureza jurídica.
- Normalização de valores: sexo (`MASC`/`FEM`/`DESC*` → `MASCULINO`/`FEMININO`/`DESCONHECIDO`), região `0` → `NÃO INFORMADA` e município `NAO INFORMADO` → `NÃO INFORMADO`.
- Consulta à **API de localidades do IBGE** (`/estados/PE/municipios`) e cruzamento por chave normalizada (sem acentos, em maiúsculas) para validar/padronizar os nomes dos municípios, com correções manuais para grafias divergentes (ex.: *Iguaracy*, *Belém do São Francisco*, *São Caitano*).
- Geração do arquivo `DATASET_FORMATADO.csv`.

### Regras das dimensões

- **DIM_TEMPO:** calendário gerado pelo próprio Pentaho com **8.260 dias** (01/01/2004 a 12/08/2026), com dia, mês, dia da semana, trimestre e ano.
- **DIM_VITIMA:** combinação única de sexo e idade, com a faixa etária calculada por regra:
  | Faixa etária | Regra |
  |---|---|
  | MENORES | 0 a 17 anos |
  | ADULTOS | 18 a 59 anos |
  | IDOSOS | 60 anos ou mais |
  | DESCONHECIDA | idade não informada (`-1`) |
- **DIM_LOCALIDADE:** 186 municípios (incluindo "não informado") e sua região geográfica.
- **DIM_OCORRENCIA:** 7 naturezas jurídicas.
- **FATO:** chaves de lookup nas quatro dimensões, agregadas por `GROUP BY`, com a medida `TOTAL_VITIMAS`.

---

## 🧱 Modelo dimensional (esquema estrela)

```mermaid
erDiagram
    FATO }o--|| DIM_TEMPO : id_tempo
    FATO }o--|| DIM_LOCALIDADE : id_localidade
    FATO }o--|| DIM_OCORRENCIA : id_ocorrencia
    FATO }o--|| DIM_VITIMA : id_vitima

    FATO {
        int id_localidade FK
        int id_tempo FK
        int id_ocorrencia FK
        int id_vitima FK
        int total_vitimas
    }
    DIM_TEMPO {
        int id_tempo PK
        date data
        int ano
        int trimestre
        int mes
        int dia_mes
        int dia_semana
    }
    DIM_LOCALIDADE {
        int id_localidade PK
        string municipio
        string regiao_geografica
    }
    DIM_OCORRENCIA {
        int id_ocorrencia PK
        string natureza_juridica
    }
    DIM_VITIMA {
        int id_vitima PK
        string sexo
        string idade
        string faixa_etaria
    }
```

---

## 🗂️ Estrutura do repositório

```
.
├── Dataset/                          # Microdados brutos de MVI (CSV)
├── Pentaho/
│   ├── job_principal.kjb             # Job que orquestra todo o ETL
│   ├── tr_leitura_dataset.ktr        # Leitura, limpeza e enriquecimento (IBGE)
│   ├── tr_carga_dim_localidade.ktr
│   ├── tr_carga_dim_ocorrencia.ktr
│   ├── tr_carga_dim_tempo.ktr
│   ├── tr_carga_dim_vitima.ktr
│   └── tr_carga_fato.ktr
├── SAIDAS/                           # Saídas do ETL
│   ├── DATASET_FORMATADO.csv
│   ├── DIM_LOCALIDADE.csv
│   ├── DIM_OCORRENCIA.csv
│   ├── DIM_TEMPO.csv
│   ├── DIM_VITIMA.csv
│   └── FATO.csv
├── SAD_MVI_Pernambuco.pbix           # Dashboard Power BI
└── README.md
```

---

## 📈 Dashboard (Power BI)

O relatório possui **5 páginas**, todas com filtros (slicers) por data, ano, região, município, sexo, idade, faixa etária e natureza jurídica:

| Página | Conteúdo |
|---|---|
| **Visão Geral** | Cartões com total de vítimas, variação anual e média por município; evolução histórica anual; municípios mais afetados; vítimas por faixa etária; distribuição por natureza jurídica e por região. |
| **Temporal** | Evolução histórica, matriz de sazonalidade (mês × dia da semana) e matriz trimestral (Q1 a Q4). |
| **Demográfico** | Cruzamentos sexo × natureza jurídica, faixa etária × natureza jurídica e sexo × faixa etária, além da evolução histórica por sexo. |
| **Geográfico** | Mapa do número de vítimas e mapas coropléticos da **taxa de MVI por 100 mil habitantes** (vítimas masculinas, femininas, impacto de feminicídio e impacto em menores), usando o shapefile/TopoJSON dos municípios de PE. |
| **Detalhamento OLAP** | Tabela detalhada região geográfica × natureza jurídica, com todos os filtros para drill-down. |

---

## 📊 Panorama dos dados

Números extraídos do `DATASET_FORMATADO.csv` (**87.278 vítimas**, 186 municípios):

- **Série histórica:** pico em **2017 (5.429 vítimas)** e menor valor em **2013 (3.100)**; 2025 fechou com 3.148. 2026 é um ano parcial (1.727 até 12/08).
- **Natureza jurídica:** homicídio responde por cerca de **94%** dos casos (82.097), seguido por latrocínio (2.383), morte por intervenção legal de agente do Estado (1.368), feminicídio (850) e lesão corporal seguida de morte (578).
- **Sexo:** **93,1%** das vítimas são do sexo masculino (81.295) e 6,8% do feminino (5.894).
- **Território:** a Região Metropolitana (26.850) e a Capital (15.759) concentram cerca de **49%** das vítimas. Recife lidera (15.759), seguido de Jaboatão dos Guararapes (8.455), Olinda (4.206), Cabo de Santo Agostinho (3.481) e Caruaru (3.463).
- **Qualidade dos dados:** 1.734 registros (≈2%) não têm idade informada.

---

## 🛠️ Tecnologias

| Ferramenta | Uso |
|---|---|
| Pentaho Data Integration (Spoon) | ETL, tratamento e carga |
| PostgreSQL | Data Mart (esquema estrela) |
| Power BI Desktop | Modelagem e visualização |
| API de localidades do IBGE | Padronização dos municípios |
| CSV | Formato de entrada e saída |

---

## ▶️ Como executar

### Pré-requisitos

- Pentaho Data Integration (Spoon)
- PostgreSQL com um banco chamado `MVI-SDS` (porta 5432)
- Power BI Desktop (Windows)
- Acesso à internet (consulta à API do IBGE)

### Passos

```bash
git clone https://github.com/ItaloKaua288/SAD-PowerBi-Mortes-Violentas-Intencionais-MVI.git
cd SAD-PowerBi-Mortes-Violentas-Intencionais-MVI
```

1. **Banco de dados:** crie o banco `MVI-SDS` no PostgreSQL e configure a conexão `MVI-SDS` no Pentaho (host, usuário e senha).
2. **Caminhos:** os arquivos `.kjb`/`.ktr` usam caminhos absolutos da máquina de origem (`C:/Users/.../DATA MART/...`). Abra cada arquivo no Spoon e ajuste para as pastas `Dataset/`, `Pentaho/` e `SAIDAS/` do seu computador.
3. **ETL:** execute `job_principal.kjb`. Ele cria as tabelas, limpa os dados anteriores e recarrega dimensões e fato.
4. **Dashboard:** abra `SAD_MVI_Pernambuco.pbix` no Power BI Desktop. Se houver erro de fonte de dados, ajuste o caminho em *Transformar dados → Configurações da fonte de dados* e atualize.

---

## 📦 Fonte dos dados

- **Microdados de MVI de Pernambuco** (`MICRODADOS_DE_MVI_JAN_2004_A_JULHO_2026.csv`), contendo região geográfica, município, sexo, idade, natureza jurídica e data do fato. <!-- confirmar e citar o órgão de origem (ex.: SDS-PE) e o link -->
- **IBGE:** API de localidades (municípios de PE) e malha municipal 2025 usada nos mapas.

---

## 👥 Autores

- **Gilson Brenner** – [@Brenner-Nunes]((https://github.com/Brenner-Nunes))

## 📄 Licença

Este projeto está disponível para fins acadêmicos, educacionais e de demonstração.

Consulte a documentação e as condições de uso dos dados públicos utilizados como fonte antes de realizar qualquer redistribuição dos dados originais.
