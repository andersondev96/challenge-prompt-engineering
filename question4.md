# Question 4
4. Utilizando uma ferramenta de IA generativa, crie um endpoint com FastAPI que valide e processe a entrada de um objeto do tipo `Item`. Siga as especificações abaixo:
    1. Estrutura do `Item`:
        1. **nome**: `string` com tamanho máximo de 25 caracteres.
        2. **valor**: `float`
        3. **data**: valor do tipo *date*, que não pode ser superior à data atual.
    2. Requisitos
        1. O endpoint deve validar os valores recebidos.
        2. Após a validação, o corpo da requisição (`Item`) deve ser retornado com um novo campo adicional: `uuid`. Este campo deve conter um identificador único gerado dinamicamente.

    *Foi utilizada a técnica de **CIDI (Context, Instructions, Details and Input)** fornecendo um contexto completo da IA sobre o escopo da aplicação a ser implementada, contendo os seus detalhes e requisitos esperados. Com isso, permite que a IA entenda todo o contexto e retorne a resposta com todo o detalhadamento e passos possíveis.*

```
Contexto: Você é um desenvolvedor de Software Sênior especializado na construção de APIs com FastAPI.

Instrução: Crie um endpoint com FastAPI que valide e processe a entrada de um objeto do tipo `Item`.

Detalhes: Você deve criar o código completo, atento a todos os detalhes, seguindo regras de boas práticas de implementação.

Siga as especificações abaixo:
    1. Estrutura do `Item`:
        1. **nome**: `string` com tamanho máximo de 25 caracteres.
        2. **valor**: `float`
        3. **data**: valor do tipo *date*, que não pode ser superior à data atual.
    2. Requisitos
        1. O endpoint deve validar os valores recebidos.
        2. Após a validação, o corpo da requisição (`Item`) deve ser retornado com um novo campo adicional: `uuid`. Este campo deve conter um identificador único gerado dinamicamente.

Abaixo está um exemplo **completo e bem estruturado** de uma API em **FastAPI** com validação de entrada usando **Pydantic**, boas práticas e geração de `uuid`.

---
```

# ✅ **API com FastAPI — Validação e Processamento do `Item`

```python
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel, Field, validator
from datetime import date
import uuid

app = FastAPI()

class Item(BaseModel):
    nome: str = Field(..., max_length=25)
    valor: float
    data: date

    @validator("data")
    def validar_data(cls, v):
        if v > date.today():
            raise ValueError("A data não pode ser superior à data atual.")
        return v


@app.post("/items")
def processar_item(item: Item):
    """
    Endpoint para validar e processar um Item.
    Após a validação, retorna o item acrescido de um campo UUID.
    """

    item_dict = item.dict()
    item_dict["uuid"] = str(uuid.uuid4())

    return item_dict
```

---

# 📌 **Detalhes de Implementação**

## ✔ Validações realizadas

* `nome`: máximo de **25 caracteres** (`Field` + validação automática do Pydantic).
* `data`: não pode ser maior que a data atual (validação manual via `validator`).
* `valor`: validado automaticamente como `float` pelo Pydantic.

---

# ✔ Retorno da API

Ao enviar:

```json
{
  "nome": "Produto X",
  "valor": 19.9,
  "data": "2024-05-20"
}
```

Resposta:

```json
{
  "nome": "Produto X",
  "valor": 19.9,
  "data": "2024-05-20",
  "uuid": "4f5c1a6b-5ce5-4e8d-a9fb-5c7074cc93d1"
}
```

O `uuid` é gerado dinamicamente em cada requisição.

---

# ✔ Observações de boas práticas aplicadas

* Uso de `Field` para configurar constraints do schema.
* `validator` para regras de negócio específicas.
* Separação clara de responsabilidade entre modelo e endpoint.
* Retorno estruturado e seguro com `.dict()`.

---

Se quiser, posso criar:
✅ testes automatizados (pytest)
✅ versão com banco de dados (SQLModel / SQLAlchemy)
✅ swagger customizado
É só pedir!