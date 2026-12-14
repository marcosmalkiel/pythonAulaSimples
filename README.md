# Python Início

Primeiros passos em Python do curso **AI Engineering Full Course**. Aqui ficam exemplos simples em script (`.py`) e em notebook Jupyter (`.ipynb`).

## Estrutura

| Arquivo | Descrição |
|---|---|
| `exemplo.py` | Script Python básico: cria uma variável e mostra o valor com `print`. |
| `exemplo.ipynb` | Notebook Jupyter com os primeiros testes: `print` e operações matemáticas. |
| `requirements.txt` | Dependências do projeto. |
| `.gitignore` | Itens que o Git deve ignorar, como `.venv/` e checkpoints de notebooks. |

## Requisitos

- Python 3.12 ou mais recente
- VS Code (ou outro editor) com as extensões **Python** e **Jupyter**

## Como configurar

```powershell
# 1. Criar o ambiente virtual (se ainda não existir)
python -m venv .venv

# 2. Ativar o ambiente virtual (Windows / PowerShell)
.\.venv\Scripts\Activate.ps1

# 3. Instalar as dependências
pip install -r requirements.txt

# 4. Instalar o kernel para os notebooks
pip install ipykernel
```

## Como executar

**Script Python:**

```powershell
python exemplo.py
```

Saída esperada:

```
AI Engineer
```

**Notebook:** abra o `exemplo.ipynb`, clique em **Select Kernel**, escolha o Python do `.venv` e rode as células com `Shift+Enter`.

## Observações

- O **kernel** é o processo que executa o código do notebook. Ele vem do pacote `ipykernel`. Se o notebook não rodar, confira se esse pacote está instalado no ambiente selecionado.
