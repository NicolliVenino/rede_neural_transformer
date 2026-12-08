# Ponderada: um Transformer para o abM

**Nome:** Nicolli Venino Santana
**Matrícula:** A2025.1A.0176

## Como rodar os testes

```sh
python -m pip install -r requirements.txt
python -m pytest testes -q
```

## Estrutura do repositório

```
rede_neural_transformer/
├── README.md            # este arquivo: nome, matrícula e comando dos testes
├── requirements.txt
├── abm.py               # não alterar (dados, treino, RNN/LSTM)
├── modelo.py            # TODO: codificacao_posicional, AtencaoMultiCabeca.forward, BlocoEncoder.forward
├── analise.py           # TODO: regra_da_maioria, teste_de_troca
├── ponderada.ipynb      # executar com a matrícula (Run All) e salvar COM as saídas
├── resultados.json      # gerado pelo notebook
├── caderno.pdf          # exportado do caderno.html
└── testes/
    ├── conftest.py
    ├── test_modelo.py
    └── test_analise.py
```

---