# Inteligência Artificial no Contexto Educacional — Predição de Evasão Acadêmica

Projeto de análise e implementação de modelos de Machine Learning voltados para a predição de evasão acadêmica, utilizando o dataset OULAD (Open University Learning Analytics Dataset).

> **Contexto:** IFBA — disciplina de Inteligência Artificial (INF032G), curso de Tecnologia em Análise e Desenvolvimento de Sistemas, Campus Salvador

## Sobre

Este repositório apresenta um projeto de análise e implementação de modelos de Machine Learning voltados para a predição de evasão acadêmica, utilizando o dataset OULAD (Open University Learning Analytics Dataset).

O trabalho foi desenvolvido como requisito da disciplina de Inteligência Artificial (INF032G) no curso de Tecnologia em Análise e Desenvolvimento de Sistemas do IFBA – Campus Salvador.

## Contextualização Teórica

A implementação foi fundamentada na análise comparativa dos seguintes estudos:

- **Evasão Universitária** — Identificação de padrões de desistência por meio de dados socioeconômicos e desempenho inicial *(Souza et al., 2022)*
- **Desempenho Acadêmico** — Aplicação de arquiteturas Transformers para previsão de rendimento escolar *(Rodrigues et al., 2024)*
- **Absenteísmo Docente** — Uso de Machine Learning para gestão de faltas na rede pública *(Fernandes & Chiavegatto Filho, 2021)*

## Funcionalidades

- Predição de evasão acadêmica com classificação binária (evasão / não evasão) a partir da variável `final_result`
- Pré-processamento com normalização (`StandardScaler`, para KNN e SVM) e codificação de variáveis categóricas (One-Hot Encoding)
- Comparação de modelos de Machine Learning: KNN, Random Forest, SVM e Voting Classifier (ensemble por votação majoritária — hard voting)

## Tecnologias

- Python 3.x
- pandas
- scikit-learn

### Modelos implementados

- **K-Nearest Neighbors (KNN)** — classificação baseada na proximidade entre instâncias
- **Random Forest (RF)** — modelo de ensemble com alta robustez e redução de overfitting
- **Support Vector Machine (SVM)** — busca do hiperplano ótimo para separação das classes
- **Voting Classifier (Ensemble)** — combinação de modelos por votação majoritária (hard voting)

## Metodologia e Dataset

### Base de dados

- **OULAD (Open University Learning Analytics Dataset)**
- Contém dados:
  - Demográficos
  - Socioeconômicos
  - Interações em ambientes virtuais de aprendizagem (VLE)

### Variável alvo

- `final_result`
- Convertida para classificação binária:
  - Evasão
  - Não evasão

### Pré-processamento

- Normalização com `StandardScaler` (KNN e SVM)
- Codificação de variáveis categóricas com One-Hot Encoding

## Resultados Obtidos

- **Acurácia geral:** entre 66% e 70%

### Análise por modelo

- **KNN:** melhor recall para a classe de evasão
- **Random Forest:** desempenho mais equilibrado
- **Ensemble:** maior estabilidade nas predições

**Desafio identificado:** o desbalanceamento da base impacta diretamente a capacidade de identificar alunos em risco.

## Pré-requisitos

- Python 3.x
- Arquivo `data.csv` no diretório `dataset_files/`

## Como rodar / visualizar

### 1. Preparar o dataset

Certifique-se de que o arquivo `data.csv` esteja no diretório `dataset_files/`.

### 2. Instalar dependências

```bash
pip install pandas scikit-learn
```

### 3. Executar o script

```bash
python evasao.py
```

## Estrutura

```
IA-INF032G
├── evasao.py            # Script principal de treinamento e avaliação dos modelos
└── dataset_files/
    └── data.csv         # Dataset OULAD (a ser disponibilizado localmente)
```

## Aprendizados / Contexto acadêmico

- Aplicação de modelos de Machine Learning (KNN, Random Forest, SVM e ensemble) a um problema real de evasão acadêmica.
- Pré-processamento de dados: normalização e codificação de variáveis categóricas.
- Avaliação comparativa de modelos e análise dos impactos do desbalanceamento da base.

## Autor

**Erick Rocha Luciano Nascimento** — Análise e Desenvolvimento de Sistemas (IFBA)
- GitHub: https://github.com/ErickRochaNascimento
- LinkedIn: https://www.linkedin.com/in/erickrochanascimento

**Docente:** Marcelo Vera Cruz Diniz
**Instituição:** Instituto Federal de Educação, Ciência e Tecnologia da Bahia (IFBA)
