<div align="center">

# 🧮 Cálculo Numérico

**Atividades e implementações da disciplina de Cálculo Numérico**

*Felipe Lauand*

![Python](https://img.shields.io/badge/Python-3-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![Google Colab](https://img.shields.io/badge/Google-Colab-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=for-the-badge&logo=scipy&logoColor=white)

</div>

---

## 📚 Sumário

| # | Tema | Conteúdo |
|:-:|------|----------|
| 01 | [Erros Numéricos](#01--erros-numéricos) | Truncamento, arredondamento, propagação de erros, `float32` × `float64` |
| 02 | [Estabilidade Numérica](#02--estabilidade-numérica) | Difusão / escoamento de Couette, critério de estabilidade |
| 03 | [Zeros de Funções](#03--zeros-de-funções) | Bisseção, Newton-Raphson, Secante |
| 04 | [Sistemas Lineares](#04--sistemas-lineares) | Eliminação de Gauss, Gauss-Seidel |
| 05 | [Interpolação](#05--interpolação) | Polinômio interpolador, Lagrange, Chebyshev, splines |

---

## 01 · Erros Numéricos

📁 [`01-erros-numericos/`](01-erros-numericos)

| Arquivo | Descrição | Abrir |
|---------|-----------|:-----:|
| [`atividade-1-erros-numericos.ipynb`](01-erros-numericos/atividade-1-erros-numericos.ipynb) | Erro absoluto, relativo e percentual; truncamento × arredondamento; medidas de pressão arterial; vazão de Hagen-Poiseuille e nanocateter com `float32` × `float64` | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Lauand49/C-lculo-Num-rico/blob/main/01-erros-numericos/atividade-1-erros-numericos.ipynb) |

## 02 · Estabilidade Numérica

📁 [`02-estabilidade-numerica/`](02-estabilidade-numerica)

| Arquivo | Descrição | Abrir |
|---------|-----------|:-----:|
| [`atividade-2-estabilidade-difusao.ipynb`](02-estabilidade-numerica/atividade-2-estabilidade-difusao.ipynb) | Simulação explícita da difusão de velocidade, critério $r = \nu\,\Delta t/\Delta y^2 \le 1/2$, efeito do refinamento da malha e comparação com o perfil analítico de Couette | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Lauand49/C-lculo-Num-rico/blob/main/02-estabilidade-numerica/atividade-2-estabilidade-difusao.ipynb) |

## 03 · Zeros de Funções

📁 [`03-zeros-de-funcoes/`](03-zeros-de-funcoes)

| Arquivo | Descrição | Abrir |
|---------|-----------|:-----:|
| [`README.md`](03-zeros-de-funcoes/README.md) | Tabela de resultados dos métodos da Bisseção, Newton e Secante para quatro funções | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1j_dZqqEsJP3IxCApKYtOnwGo2HL0v-Yt) |
| [`atividade-3-zeros-de-funcoes.html`](03-zeros-de-funcoes/atividade-3-zeros-de-funcoes.html) | Relatório original (Mathcha) | — |

## 04 · Sistemas Lineares

📁 [`04-sistemas-lineares/`](04-sistemas-lineares)

| Arquivo | Descrição | Abrir |
|---------|-----------|:-----:|
| [`atividade-sistemas-lineares.ipynb`](04-sistemas-lineares/atividade-sistemas-lineares.ipynb) | Forma matricial $Ax=b$, classificação de sistemas, eliminação de Gauss em Python e modelo de balanço térmico | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Lauand49/C-lculo-Num-rico/blob/main/04-sistemas-lineares/atividade-sistemas-lineares.ipynb) |
| [`animacao-eliminacao-de-gauss.ipynb`](04-sistemas-lineares/animacao-eliminacao-de-gauss.ipynb) | GIF animado da eliminação de Gauss, com visualização dos planos em 3D | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Lauand49/C-lculo-Num-rico/blob/main/04-sistemas-lineares/animacao-eliminacao-de-gauss.ipynb) |
| [`gauss-seidel.ipynb`](04-sistemas-lineares/gauss-seidel.ipynb) | Método iterativo de Gauss-Seidel, tabela de iterações e gráfico de convergência | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Lauand49/C-lculo-Num-rico/blob/main/04-sistemas-lineares/gauss-seidel.ipynb) |
| [`gauss-seidel-resolucao-manual.pdf`](04-sistemas-lineares/gauss-seidel-resolucao-manual.pdf) | Resolução manual: forma matricial, dominância diagonal e primeiras iterações | — |

## 05 · Interpolação

📁 [`05-interpolacao/`](05-interpolacao)

| Arquivo | Descrição | Abrir |
|---------|-----------|:-----:|
| [`atividade-interpolacao-polinomial.ipynb`](05-interpolacao/atividade-interpolacao-polinomial.ipynb) | Atividade guiada: interpolação × extrapolação, construção e validação do polinômio interpolador | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Lauand49/C-lculo-Num-rico/blob/main/05-interpolacao/atividade-interpolacao-polinomial.ipynb) |
| [`interpolacao-erros-sensores.ipynb`](05-interpolacao/interpolacao-erros-sensores.ipynb) | Perfil de temperatura: Lagrange com nós equiespaçados × Chebyshev × spline cúbica, erro × N e sensores ruidosos | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Lauand49/C-lculo-Num-rico/blob/main/05-interpolacao/interpolacao-erros-sensores.ipynb) |

---

## 🚀 Como executar

**No Google Colab (recomendado):** clique no botão <img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open In Colab" height="16"/> ao lado de qualquer notebook.

**Localmente:**

```bash
git clone https://github.com/Lauand49/C-lculo-Num-rico.git
cd C-lculo-Num-rico
pip install numpy scipy pandas matplotlib imageio pillow jupyter
jupyter notebook
```

> ℹ️ Alguns notebooks pedem dados pelo teclado (`input()`) e um deles usa `google.colab.drive`, que só funciona dentro do Colab.

## 🗂️ Estrutura

```text
.
├── 01-erros-numericos/
│   └── atividade-1-erros-numericos.ipynb
├── 02-estabilidade-numerica/
│   └── atividade-2-estabilidade-difusao.ipynb
├── 03-zeros-de-funcoes/
│   ├── README.md
│   └── atividade-3-zeros-de-funcoes.html
├── 04-sistemas-lineares/
│   ├── atividade-sistemas-lineares.ipynb
│   ├── animacao-eliminacao-de-gauss.ipynb
│   ├── gauss-seidel.ipynb
│   └── gauss-seidel-resolucao-manual.pdf
├── 05-interpolacao/
│   ├── atividade-interpolacao-polinomial.ipynb
│   └── interpolacao-erros-sensores.ipynb
└── README.md
```
