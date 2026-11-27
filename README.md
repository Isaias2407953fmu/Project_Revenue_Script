# 🍳 ReceitaScript

[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Isaias2407953fmu/receitascript-compilador/blob/main/ReceitaScript_Completo.ipynb)

Projeto prático final de Compiladores: **o compilador do meu domínio**.

O domínio escolhido foi **receitas de cozinha**. Em vez de guardar a receita como texto solto, ela é escrita numa linguagem pequena, a **ReceitaScript**, e o compilador faz três coisas:

1. **Valida** a receita: ingrediente que não existe, unidade inventada, forno a 900 °C.
2. **Gera código Python** que escala as porções e calcula tempo total e calorias por porção.
3. **Gera a receita formatada** em Markdown, pronta para ler ou imprimir.

## Estrutura

```
receitascript-compilador/
├── README.md                     ← você está aqui
└── ReceitaScript_Completo.ipynb  ← o notebook que roda do início ao fim
```

## Como rodar

**Opção 1: Google Colab (sem instalar nada).** Clique no botão "Abrir no Colab" lá em cima e use *Ambiente de execução → Executar tudo*.

**Opção 2: local.** É preciso Python 3.10 ou mais novo e Jupyter:

```bash
git clone https://github.com/Isaias2407953fmu/receitascript-compilador.git
cd receitascript-compilador
pip install notebook
jupyter notebook ReceitaScript_Completo.ipynb
```

O notebook só usa a biblioteca padrão do Python (e o `IPython.display`, que já vem com o Jupyter). Não há nada para instalar além disso.

## A linguagem

```
receita "Brigadeiro" porcoes 20 {
  ingrediente leite_condensado = 1 un           kcal 1230
  ingrediente chocolate_em_pó  = 4 colher_sopa  kcal 80
  ingrediente manteiga         = 1 colher_sopa  kcal 100
  ingrediente granulado        = 100 g          kcal 400

  preparo {
    passo "Misture tudo numa panela" usa leite_condensado, chocolate_em_pó, manteiga
    passo "Cozinhe mexendo sempre até desgrudar do fundo" tempo 12 min
    passo "Deixe esfriar, enrole e passe no granulado" usa granulado tempo 30 min
  }
}
```

| Elemento | Detalhe |
|---|---|
| `receita "Nome" porcoes N { ... }` | Uma receita. O arquivo pode ter várias. |
| `ingrediente nome = quantidade unidade [kcal N]` | `kcal` é o total de calorias **daquela quantidade** (opcional). |
| `preparo { passo ... }` | Os passos, em ordem. |
| `passo "texto" [usa a, b] [tempo N min\|h] [forno N]` | Tudo depois do texto é opcional, nessa ordem. |
| Unidades | `g kg ml l xicara colher_sopa colher_cha un pitada` |
| Comentários | `# até o fim da linha` |

Aceita acentos (`porções`, `óleo`, `xícara`) e vírgula decimal (`0,5`).

### Gramática (EBNF)

```
programa     := receita+
receita      := 'receita' STR 'porcoes' NUM '{' ingrediente+ preparo '}'
ingrediente  := 'ingrediente' ID '=' NUM ID ('kcal' NUM)?
preparo      := 'preparo' '{' passo+ '}'
passo        := 'passo' STR ('usa' ID (',' ID)*)? ('tempo' NUM ID)? ('forno' NUM)?
```

## Como o compilador funciona

```
texto ─► léxico ─► sintático ─► semântico ─► geração ─┬─► Python
         tokens     AST          validação             └─► Markdown
```

| Fase | O que faz | Destaques |
|---|---|---|
| **Léxica** | Regex com grupos nomeados transforma o texto em tokens. | Guarda linha e coluna; palavras reservadas ignoram acento. |
| **Sintática** | Parser de descida recursiva, um método por regra da gramática. | Mensagens do tipo *"esperava a unidade (ex.: g, xicara, un), mas encontrei '}'"*. |
| **Semântica** | Confere ingredientes, unidades, tempos e temperatura do forno. | Sugere correção (*"Você quis dizer 'farinha'?"*) e emite avisos. |
| **Geração** | Percorre a AST validada e emite código. | Dois backends: Python (com escala de porções) e Markdown. |

### O que a análise semântica verifica

- Nome de receita repetido; porções menores ou iguais a zero ou fracionárias.
- Ingrediente repetido; quantidade menor ou igual a zero; **unidade desconhecida**.
- Passo que usa ingrediente **não declarado**.
- Tempo com unidade inválida (só `min` ou `h`) ou menor ou igual a zero.
- Forno fora da faixa de 50 a 300 °C.
- **Avisos** (não bloqueiam): ingrediente declarado e nunca usado; passo com forno e sem tempo.

## Exemplos de saída

Os erros dizem a fase, a linha e a coluna:

```
▶ Semântico: ingrediente com erro de digitação
   ✖ [semântico] linha 4, coluna 5: o passo usa 'farina', que não foi declarado em 'Teste'. Você quis dizer 'farinha'?

▶ Semântico: forno a 900 °C
   ✖ [semântico] linha 4, coluna 5: forno a 900 °C não é razoável (esperado entre 50 e 300)
```

O Python gerado funciona direto e escala as porções:

```python
bolo = RECEITAS["Bolo de Cenoura"]
bolo()["tempo_total_min"]        # 60.0
bolo()["kcal_por_porcao"]        # 477
bolo(porcoes=16)["ingredientes"] # farinha: 2.5 → 5.0 xícaras
```

E a receita formatada (backend Markdown):

> ### 🍽️ Bolo de Cenoura
> **Rende:** 8 porções · **Tempo total:** 1h · **Calorias:** ~477 kcal por porção
>
> - 3 unidades de cenoura
> - 0,5 xícara de óleo
> - 2 xícaras de açúcar
> - …
>
> 1. Bata no liquidificador a cenoura, o óleo e os ovos *(usa: cenoura, óleo, ovo)*
> 2. Misture com o açúcar e a farinha *(usa: açúcar, farinha · ⏱ 5min)*
> 3. …

## Testes

O próprio notebook roda **14 testes automatizados** (`unittest`) no Passo 8, cobrindo as quatro fases: acentos e vírgula decimal, posição dos erros, sugestão de ingrediente, escala de porções, tempo total e calorias.

## Limitações conhecidas

- O compilador para no **primeiro erro**; não há recuperação de erro no parser.
- Os valores de `kcal` do exemplo são ilustrativos, não uma tabela nutricional.
- Não há conversão entre unidades (`xicara` ↔ `ml`), então a escala só multiplica a quantidade.

## Ideias para evoluir

1. Conversão de unidades com tabela de equivalências.
2. Lista de compras juntando ingredientes de várias receitas.
3. Passos em paralelo (`enquanto`) e cálculo do caminho crítico de tempo.
4. Um terceiro backend: HTML, PDF ou JSON.
5. Relatar vários erros de uma vez.

## Autor

[@Isaias2407953fmu](https://github.com/Isaias2407953fmu)
