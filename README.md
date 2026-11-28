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

## 📝 Minha literatura matemática

Nem só de números vive o Cálculo Numérico. Este poema usa os termos da subtração — minuendo, subtraendo e resto — para falar de uma desilusão amorosa.

<div align="center">

### Subtração

Minuendo:
eu me doendo
Subtraendo:
tu me traindo.
Resto eu:
indiferença...
*— Saulo Pessato*

</div>

---

## 📚 Atividades

| # | Atividade | Descrição | Abrir |
|:-:|-----------|-----------|:-----:|
| 1 | [**Erros Numéricos**](atividade-1-erros-numericos.ipynb) | Erro absoluto, relativo e percentual; truncamento × arredondamento; medidas de pressão arterial; vazão de Hagen-Poiseuille e nanocateter com `float32` × `float64` | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Lauand49/C-lculo-Num-rico/blob/main/atividade-1-erros-numericos.ipynb) |
| 2 | [**Estabilidade Numérica**](atividade-2-estabilidade-difusao.ipynb) | Simulação explícita da difusão de velocidade, critério $r = \nu\,\Delta t/\Delta y^2 \le 1/2$, refinamento da malha e perfil analítico de Couette | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Lauand49/C-lculo-Num-rico/blob/main/atividade-2-estabilidade-difusao.ipynb) |
| 3 | [**Zeros de Funções**](atividade-3-zeros-de-funcoes.md) | Bisseção, Newton-Raphson e Secante aplicados a quatro funções · [relatório original (HTML)](atividade-3-zeros-de-funcoes.html) | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1j_dZqqEsJP3IxCApKYtOnwGo2HL0v-Yt) |
| 4 | [**Animação da Eliminação de Gauss**](atividade-4-animacao-eliminacao-de-gauss.ipynb) | GIF animado da eliminação de Gauss, com visualização dos planos em 3D | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Lauand49/C-lculo-Num-rico/blob/main/atividade-4-animacao-eliminacao-de-gauss.ipynb) |
| 5 | [**Sistemas Lineares**](atividade-5-sistemas-lineares.ipynb) | Forma matricial $Ax=b$, classificação de sistemas, eliminação de Gauss em Python e modelo de balanço térmico | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Lauand49/C-lculo-Num-rico/blob/main/atividade-5-sistemas-lineares.ipynb) |
| 6 | [**Gauss-Seidel**](atividade-6-gauss-seidel.ipynb) | Método iterativo de Gauss-Seidel, tabela de iterações e convergência · [resolução manual (PDF)](atividade-6-gauss-seidel-resolucao-manual.pdf) | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Lauand49/C-lculo-Num-rico/blob/main/atividade-6-gauss-seidel.ipynb) |
| 7 | [**Interpolação Polinomial**](atividade-7-interpolacao-polinomial.ipynb) | Atividade guiada: interpolação × extrapolação, construção e validação do polinômio interpolador | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Lauand49/C-lculo-Num-rico/blob/main/atividade-7-interpolacao-polinomial.ipynb) |
| 8 | [**Interpolação e Erros**](atividade-8-interpolacao-erros-sensores.ipynb) | Perfil de temperatura: Lagrange equiespaçado × Chebyshev × spline cúbica, erro × N e sensores ruidosos | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Lauand49/C-lculo-Num-rico/blob/main/atividade-8-interpolacao-erros-sensores.ipynb) |

---

## 🚀 Como executar

**No Google Colab (recomendado):** clique no botão <img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open In Colab" height="16"/> ao lado de qualquer atividade.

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
├── atividade-1-erros-numericos.ipynb
├── atividade-2-estabilidade-difusao.ipynb
├── atividade-3-zeros-de-funcoes.md
├── atividade-3-zeros-de-funcoes.html
├── atividade-4-animacao-eliminacao-de-gauss.ipynb
├── atividade-5-sistemas-lineares.ipynb
├── atividade-6-gauss-seidel.ipynb
├── atividade-6-gauss-seidel-resolucao-manual.pdf
├── atividade-7-interpolacao-polinomial.ipynb
├── atividade-8-interpolacao-erros-sensores.ipynb
└── README.md
```
