# Ponderada: um Transformer para o abM

**Nome:** (seu nome)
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
├── abm.py               # pronto, NÃO alterar (dados, treino, RNN/LSTM)
├── modelo.py            # TODO: codificacao_posicional, AtencaoMultiCabeca.forward, BlocoEncoder.forward
├── analise.py           # TODO: regra_da_maioria, teste_de_troca
├── ponderada.ipynb      # executar com a matrícula (Run All) e salvar COM as saídas
├── resultados.json      # gerado pelo notebook (ainda não existe)
├── caderno.pdf          # exportado do caderno.html com "Baixar PDF" (ainda não existe)
└── testes/
    ├── conftest.py
    ├── test_modelo.py
    └── test_analise.py
```

---

## Checklist de entrega (apague esta seção na entrega, se quiser)

### 1. Código (só dentro dos TODO; não mudar nomes, assinaturas nem `__init__`)

Proibido: `nn.MultiheadAttention`, `nn.TransformerEncoder(Layer)`, `F.scaled_dot_product_attention`.

- [ ] `modelo.py` → `codificacao_posicional(comprimento, d_modelo)`: tensor `(T, d)` com
      `sin` nas colunas pares e `cos` nas ímpares, `pos / 10000^(2i/d)`.
- [ ] `modelo.py` → `AtencaoMultiCabeca.forward(x)`: Q/K/V → separar em cabeças
      `(lote, h, T, d_cabeca)` → `QKᵀ/√d_cabeca` → softmax → `pesos @ V` → juntar → `Wo`.
      Devolve `(y, pesos)`.
- [ ] `modelo.py` → `BlocoEncoder.forward(x)`: pré-norm
      `x = x + atencao(norm1(x))`, `x = x + ff(norm2(x))`. Devolve `(x, pesos)`.
- [ ] `analise.py` → `regra_da_maioria(X, k)`: símbolo mais frequente ignorando o M (id `k`);
      empate → menor id.
- [ ] `analise.py` → `teste_de_troca(modelo, X, p, gap, k)`: troca `s → (s+1) % k` no alvo
      (`p - gap`) e no controle (`posicao_de_controle`); devolve `segue_troca` e `muda_controle`.
- [ ] `abm.py` intacto.

### 2. Testes

- [ ] `python -m pytest testes -q` → todos passando.

### 3. Notebook

- [ ] Colocar a matrícula em `MATRICULA = "..."` (célula 1).
- [ ] *Run All* do início ao fim, **sem mudar os hiperparâmetros** (3–5 min em CPU).
- [ ] Salvar o `.ipynb` **com as saídas**.
- [ ] Conferir que `resultados.json` foi gerado e commitar.

### 4. Caderno (individual, à mão, sem IA generativa)

- [ ] Abrir o `caderno.html` (baixado do drive) no navegador; usar sempre o mesmo computador/navegador.
- [ ] Preencher as 5 páginas + extensão. Os quadros "No seu notebook" usam os números da última
      célula do notebook (as mesmas chaves de `resultados.json`):

| Página | Quadro "No seu notebook" (chaves) |
|---|---|
| 1 · O que 61% quer dizer? | `variante.gap`, `variante.k`, `dados.acaso`, `dados.regra_maioria_acc`, `sem_posicao.acc`, `sem_posicao.concordancia_com_maioria`, `escala.0.1` |
| 2 · 100% no teste generalizou? | `dados.fracao_teste_no_treino`, `completo.acc`, `posicoes_nao_vistas.acc_vistas`, `posicoes_nao_vistas.acc_nao_vistas` |
| 3 · Para onde a consulta olha? | `atencao_no_alvo.camada{0,1}_cabeca{0,1}`, `atencao_no_alvo.uniforme` |
| 4 · O mapa prova o mecanismo? | `troca.completo.{segue_troca,muda_controle}`, `troca.sem_posicao.{segue_troca,muda_controle}` |
| 5 · Comparação com a RNN é justa? | `rnn.{transformer,rnn,lstm}.{params,acc}`, `longo.{transformer,rnn,lstm}.acc`, `longo.regra_maioria_acc`, `longo.rnn.por_distancia.*` |
| Extensão | só à mão (não usa o notebook) |

- [ ] Assinar a declaração no fim.
- [ ] Clicar em *Baixar PDF* e salvar como `caderno.pdf` na raiz deste repositório.

### 5. Entrega

- [ ] Preencher **Nome** e **Matrícula** no topo deste README.
- [ ] Commit + push de: `modelo.py`, `analise.py`, `ponderada.ipynb` (com saídas), `resultados.json`,
      `caderno.pdf`, `README.md`.
- [ ] Enviar o link do repositório no GitHub.
