# ICA — Infomax Source Separation

Projeto acadêmico desenvolvido para o **Trabalho Prático 2 — Análise de Componentes Independentes em Dados Não Cegos**.

**Status:** Em desenvolvimento — análise exploratória, Infomax, Extended Infomax e análise comparativa implementados.

## Objetivo

Investigar a aplicação dos algoritmos Infomax e Extended Infomax na separação de fontes estatisticamente independentes, avaliando quantitativamente a qualidade da recuperação e a influência do tamanho amostral.

As fontes originais são utilizadas para a construção das misturas simuladas e para a avaliação dos resultados, sem serem fornecidas ao algoritmo ICA ou utilizadas para orientar sua otimização.

## Dataset

O arquivo `fontes_naouniformes.mat`, disponibilizado pelo professor, contém fontes associadas às distribuições Weibull e Rayleigh, organizadas em três conjuntos experimentais:

| Distribuições | Número de fontes | Número de amostras por fonte |
|---|---:|---:|
| Weibull e Rayleigh | 2 | 100 |
| Weibull e Rayleigh | 2 | 10.000 |
| Weibull e Rayleigh | 2 | 100.000 |

Cada conjunto é representado por uma matriz de dimensão `N × 2`, em que `N` corresponde ao número de amostras.

Como o arquivo não contém sinais misturados explicitamente identificados, foi adotado provisoriamente um modelo de mistura linear instantânea, sem ruído aditivo, sujeito à confirmação com o professor.

## Metodologia

1. Análise exploratória e caracterização estatística das fontes.
2. Geração dos sinais misturados por meio de uma matriz fixa e invertível.
3. Centralização e whitening por PCA, sem redução de dimensionalidade.
4. Aplicação do Infomax e do Extended Infomax com MNE-Python.
5. Alinhamento das componentes estimadas utilizando correlação absoluta de Pearson, algoritmo Húngaro e ajuste de escala, sinal e média por mínimos quadrados.
6. Avaliação quantitativa das fontes recuperadas e da dependência estatística entre as componentes.
7. Comparação dos experimentos considerando o algoritmo e o tamanho amostral.

### Modelo de mistura

Considerando as amostras organizadas nas linhas e as fontes nas colunas, os sinais observados são gerados por:

$$X = SA^T$$

A matriz de mistura adotada é:

$$A = \begin{bmatrix}1 & 0.6 \\ 0.4 & 1\end{bmatrix}$$

A mesma matriz é utilizada nos três conjuntos experimentais e não é fornecida ao algoritmo ICA.

### Configuração do Infomax

O algoritmo é executado por meio da função `mne.preprocessing.infomax`, após o whitening dos sinais misturados.

| Parâmetro | Valor |
|---|---|
| `extended` | `False` (Infomax clássico) |
| `max_iter` | 500 |
| `random_state` | 42 |
| Número de componentes | 2 |
| Taxa de aprendizado | Padrão da biblioteca |
| Whitening | PCA (Scikit-learn) |
| Vizinhos para informação mútua | 5 |

Os parâmetros acima correspondem à configuração proposta na implementação do notebook. Para a comparação com o Extended Infomax, foram mantidas as demais condições experimentais constantes.

## Métricas de avaliação

| Métrica | Finalidade |
|---|---|
| Correlação de Pearson | Similaridade linear entre fontes originais e estimadas após alinhamento |
| MSE | Erro quadrático médio de recuperação |
| NMSE | Erro quadrático médio normalizado pela variância da fonte |
| SDR | Relação entre a energia da fonte centralizada e a energia do erro após alinhamento, em dB |
| Excesso de curtose | Caracterização da não gaussianidade das componentes |
| Informação mútua | Estimativa da dependência estatística entre componentes |
| NMSE global | Média dos erros normalizados das fontes |

Também são registrados o número de iterações e o tempo de execução do algoritmo. O SDR adotado é uma medida baseada no erro após alinhamento, não a decomposição completa do BSS Eval.

## Protocolo experimental

| Experimento | Algoritmo | Amostras | Status da implementação |
|---|---|---:|---|
| 1 | Infomax | 100 | Concluída |
| 2 | Infomax | 10.000 | Concluída |
| 3 | Infomax | 100.000 | Concluída |
| 4 | Extended Infomax | 100 | Concluída |
| 5 | Extended Infomax | 10.000 | Concluída |
| 6 | Extended Infomax | 100.000 | Concluída |

A análise comparativa investigará a influência do tamanho amostral e da variante do algoritmo na qualidade da separação.

## Progresso do projeto

- [x] Análise exploratória dos dados (`01_exploratory_analysis.ipynb`).
- [x] Implementação e avaliação do Infomax clássico (`02_infomax.ipynb`).
- [x] Implementação do Extended Infomax (`03_extended_infomax.ipynb`).
- [x] Análise comparativa (`04_comparative_analysis.ipynb`).
- [ ] Elaboração do relatório técnico.
- [ ] Preparação da apresentação oral.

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
│       ├── infomax_source_metrics.csv
│       ├── infomax_global_metrics.csv
│       ├── infomax_dependency_metrics.csv
│       └── infomax_execution_metrics.csv
├── docs/
├── requirements.txt
├── .gitignore
└── README.md
```

Os arquivos CSV indicados são as saídas previstas do notebook de Infomax e servirão de entrada para a análise comparativa.

## Tecnologias

- Python
- NumPy e SciPy
- Pandas
- Matplotlib
- Scikit-learn
- MNE-Python
- Jupyter Notebook e IPykernel

## Configuração do ambiente (Linux)

Na raiz do projeto, execute:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

Posicione o arquivo `fontes_naouniformes.mat` no diretório `data/`.

Inicie o Jupyter a partir da raiz do projeto:

```bash
python -m jupyter notebook
```

Selecione o kernel do ambiente virtual `.venv` e execute os notebooks concluídos na seguinte ordem:

1. `notebooks/01_exploratory_analysis.ipynb`
2. `notebooks/02_infomax.ipynb`

3. `notebooks/03_extended_infomax.ipynb`
4. `notebooks/04_comparative_analysis.ipynb`

O quarto notebook lê os oito CSVs existentes, valida sua consistência e exporta sete tabelas comparativas e gráficos em PNG e PDF. Não é necessário executar novamente os algoritmos para reproduzir a comparação.

## Resultados

A implementação do Infomax clássico contempla a visualização das componentes estimadas, o alinhamento com as fontes de referência, a avaliação quantitativa e a exportação das métricas em CSV.

O Infomax clássico apresentou menor NMSE global nos três conjuntos. Ambos os algoritmos atingiram 500 iterações nos conjuntos de 10.000 e 100.000 amostras. Os tempos registrados são medições pontuais; não constituem um benchmark controlado. A discussão detalhada está no quarto notebook.

## Referências

- Bell, A. J.; Sejnowski, T. J. (1995). An Information-Maximization Approach to Blind Separation and Blind Deconvolution. *Neural Computation*, 7(6), 1129–1159.
- Lee, T. W.; Girolami, M.; Sejnowski, T. J. (1999). Independent Component Analysis Using an Extended Infomax Algorithm for Mixed Subgaussian and Supergaussian Sources. *Neural Computation*, 11(2), 417–441.
- Hyvärinen, A.; Karhunen, J.; Oja, E. (2001). *Independent Component Analysis*. Wiley.
- [MNE-Python — Infomax](https://mne.tools/stable/generated/mne.preprocessing.infomax.html)

---

Este projeto possui finalidade acadêmica e encontra-se em desenvolvimento. A metodologia e os resultados serão consolidados após a conclusão dos experimentos.

