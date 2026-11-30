# ICA — Infomax Source Separation

Projeto acadêmico desenvolvido para o Trabalho Prático 2 — Análise de Componentes Independentes em Dados Não Cegos.

**Status:** Em desenvolvimento.

## Objetivo

Investigar a aplicação dos algoritmos Infomax e Extended Infomax na separação de fontes estatisticamente independentes, avaliando a qualidade da recuperação por meio da comparação com as fontes originais.

As fontes originais não serão utilizadas como entrada nem para orientar o algoritmo ICA.

## Dataset

O arquivo `fontes_naouniformes.mat`, disponibilizado pelo professor, contém fontes associadas às distribuições Weibull e Rayleigh, com três tamanhos amostrais:

| Distribuições | Número de amostras |
|---|---:|
| Weibull e Rayleigh | 100 |
| Weibull e Rayleigh | 10.000 |
| Weibull e Rayleigh | 100.000 |

A geração artificial das misturas lineares é uma hipótese provisória da metodologia, sujeita à confirmação com o professor.

## Metodologia

1. Análise exploratória e caracterização estatística das fontes.
2. Obtenção dos sinais misturados.
3. Centralização e whitening por PCA.
4. Aplicação do Infomax e Extended Infomax com MNE-Python.
5. Alinhamento das componentes estimadas quanto à permutação, escala e sinal.
6. Avaliação quantitativa e comparação dos experimentos.

As métricas previstas incluem correlação de Pearson, MSE, NMSE, excesso de curtose e informação mútua.

## Estrutura prevista do projeto

```text
ica-infomax-source-separation/
├── data/
│   └── fontes_naouniformes.mat
├── notebooks/
│   ├── 01_exploratory_analysis.ipynb
│   ├── 02_infomax.ipynb
│   ├── 03_extended_infomax.ipynb
│   └── 04_comparative_analysis.ipynb
├── src/
├── results/
│   ├── figures/
│   └── metrics/
├── docs/
├── requirements.txt
├── .gitignore
└── README.md
```

## Tecnologias

- Python
- NumPy e SciPy
- Pandas
- Matplotlib
- Scikit-learn
- MNE-Python
- Jupyter Notebook

## Configuração do ambiente (Linux)

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

Posicione o arquivo `fontes_naouniformes.mat` no diretório `data/` e abra o notebook `notebooks/01_exploratory_analysis.ipynb` utilizando o ambiente virtual criado.

## Referências

- Bell, A. J.; Sejnowski, T. J. (1995). An Information-Maximization Approach to Blind Separation and Blind Deconvolution. *Neural Computation*, 7(6), 1129–1159.
- Lee, T. W.; Girolami, M.; Sejnowski, T. J. (1999). Independent Component Analysis Using an Extended Infomax Algorithm for Mixed Subgaussian and Supergaussian Sources. *Neural Computation*, 11(2), 417–441.
- [MNE-Python — Infomax](https://mne.tools/stable/generated/mne.preprocessing.infomax.html)

---

Este README é preliminar e será atualizado conforme a implementação dos experimentos e a obtenção dos resultados.