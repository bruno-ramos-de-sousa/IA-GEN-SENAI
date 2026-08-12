# IA-GEN-SENAI

Repositório com exercícios e aulas práticas de **Python** e **Inteligência Artificial** desenvolvidos durante o curso de IA Generativa do SENAI. Os scripts cobrem desde a lógica de programação básica em Python até uma primeira introdução ao Machine Learning com Scikit-learn.

## 📁 Estrutura do repositório

```
IA-GEN-SENAI/
└── Python/
    ├── aula_01_iagen.py   # Fundamentos: entrada/saída, tipos, operadores
    ├── aula_02_iagen.py   # Estruturas condicionais, laços e match/case
    ├── aula_03_iagen.py   # Laços de repetição e simulação de geração de imagens por IA
    ├── aula_05_iagen.py   # Introdução ao Machine Learning com Scikit-learn
    ├── atv_01_iagen.py    # Atividade: cálculo de aumento salarial e impostos
    └── atv_02.py          # Atividade: controle de estoque e contagem de votos
```

## Conteúdo dos arquivos

| Arquivo | Descrição |
|---|---|
| `aula_01_iagen.py` | Introdução à linguagem Python: `print`, `input`, tipos de dados, operadores aritméticos, relacionais e lógicos, formatação de strings (`.format` e f-strings). |
| `aula_02_iagen.py` | Variáveis, cálculo de médias, estruturas condicionais (`if`/`elif`/`else`), laços `while`, estrutura `match`/`case` para operações matemáticas e cálculo de médias ponderadas. |
| `aula_03_iagen.py` | Laços `for`, simulação de um processo de geração de imagens em lote a partir de prompts, contagem de números pares e validação de entrada com `while`. |
| `aula_05_iagen.py` | Conceitos introdutórios de Machine Learning (dataset, features, labels, aprendizado supervisionado/não supervisionado) e um exemplo prático de classificação com `DecisionTreeClassifier` do Scikit-learn (classificação de frutas por peso e textura). |
| `atv_01_iagen.py` | Atividade prática: cálculo automático de aumento salarial por cargo, cálculo de imposto sobre o salário e classificação de faixa salarial, utilizando `match`/`case`. |
| `atv_02.py` | Atividade prática: cadastro de produtos em estoque (lista de dicionários) e sistema simples de contagem de votos em candidatos. |

> Os arquivos foram originalmente criados no **Google Colab** e depois exportados para `.py`; alguns comentários no topo dos scripts referenciam o notebook de origem.

## Como executar

### Pré-requisitos

- [Python 3.8+](https://www.python.org/downloads/)
- `pip` para instalar dependências

### Instalação

Clone o repositório:

```bash
git clone https://github.com/<seu-usuario>/IA-GEN-SENAI.git
cd IA-GEN-SENAI
```

Apenas o script `aula_05_iagen.py` depende de uma biblioteca externa (Scikit-learn). Para executá-lo, instale a dependência:

```bash
pip install scikit-learn
```

Os demais scripts usam apenas a biblioteca padrão do Python e não requerem instalação adicional.

### Executando os scripts

Cada arquivo é independente e pode ser executado diretamente:

```bash
python Python/aula_01_iagen.py
python Python/aula_02_iagen.py
python Python/aula_03_iagen.py
python Python/aula_05_iagen.py
python Python/atv_01_iagen.py
python Python/atv_02.py
```

⚠️ A maioria dos scripts usa `input()` para interação via terminal — execute-os em um console interativo para poder digitar as respostas solicitadas.

## Objetivo

Este repositório tem finalidade **educacional**, servindo como registro do progresso nas aulas do curso de IA Generativa do SENAI, cobrindo desde fundamentos de lógica de programação em Python até os primeiros passos com Machine Learning aplicado.

## Tecnologias utilizadas

- Python 3
- Scikit-learn (na aula sobre Machine Learning)

## Licença

Uso educacional/pessoal. Sinta-se à vontade para consultar o código como referência de estudo.