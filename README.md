# Matemática Computacional — Estudos de Férias

Repositório dedicado aos meus estudos de matemática durante as férias pós-vestibular, antes do início da graduação. A ideia é unir teoria e prática: revisar e aprofundar conceitos matemáticos fundamentais enquanto implemento simulações, visualizações e demonstrações computacionais em **Python**.

## 🎯 Objetivo

* **Consolidar a base matemática:** Estudar conceitos de Cálculo, Geometria e Álgebra sob uma ótica intuitiva e formal.
* **Aprender na prática:** Traduzir fórmulas e provas matemáticas para código executável, explorando tanto aproximações numéricas quanto manipulação simbólica.
* **Construir repertório técnico:** Praticar organização de projetos, controle de versão com Git/GitHub e documentação técnica com Jupyter Notebooks.

## 🛠️ Tecnologias Utilizadas

* **Python 3.12** & **Jupyter Notebook** (`.ipynb`)
* **NumPy:** Computação numérica e vetorização.
* **Matplotlib:** Visualização de dados e plotagem de funções/aproximações geométricas.
* **SymPy:** Matemática simbólica e cálculo de limites/expressões algébricas.

## 📂 Estrutura do Repositório

| Pasta | Tema | Descrição |
| :--- | :--- | :--- |
| `01-metodo-exaustao-circulo` | Geometria & Limites | Aproximação da área de um círculo por polígonos regulares inscritos ($n \to \infty$), com cálculo numérico e demonstração simbólica de $\pi r^2$. |

## 🚀 Como executar localmente

1. Clone o repositório:

       git clone [https://github.com/roquiexe/math-computacional-ferias-study.git](https://github.com/roquiexe/math-computacional-ferias-study.git)
       cd math-computacional-ferias-study

2. Crie e ative um ambiente virtual (Windows PowerShell):

       python -m venv .venv
       .\.venv\Scripts\Activate.ps1

3. Instale as dependências:

       pip install numpy matplotlib sympy ipykernel
