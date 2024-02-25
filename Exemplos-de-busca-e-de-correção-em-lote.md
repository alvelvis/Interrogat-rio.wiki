Para utilizar o Interrogatório, o usuário pode fazer buscas utilizando expressões regulares (1), Python Simplificado (2) ou scripts em Python tanto para buscas (3) quanto para corrigir frases em lote (4). Além disso, sugerimos uma estratégia para buscar todas as frases de um corpus quando o corpus precisa passar por um processo de (re)sentenciação ou (re)tokenização manual, o que também pode ser feito pelo Interrogatório (5).

## 1. Expressões regulares

Expressões regulares buscam pelo conteúdo da frase no formato CoNLL-U (um token por linha, `\n`, e um atributo por coluna, `\t`).

```
(.*dizer.*)\n(.*PROPN)
(.*NOUN.*)(\n.*ADJ.*)*\n(.*PROPN.*appos)
.*\t.*\t.*\tNUM\t(?!.*nummod)
```

## 2. Python Simplificado

```
token.word == "é|está" and token.upos == "AUX" and @token.head_token.upos != "VERB"
word = "é|está" and upos = "AUX" and @head_token.upos != "VERB"
```

## 3. Script para busca

```python
if token.word == "palavra" or regex("palav.*", token.word):
	bold_tokens.append(token)
```

## 4. Script para correção em lote

```python
if token.upos == "NUM" and regex("[na]mod", token.deprel):
	token.deprel = "editar aqui!"
	token.feats = append_to(token.feats, "Adicionar|Várias|Features")
```

## 5. Busca para (re)sentenciação e (re)tokenização

Se o seu interesse é por utilizar a função de "modificar tokenização" (ou sentenciação) do Interrogatório, uma estratégia pode ser buscar por todas as frases do corpus e, lendo uma a uma, identificar as que precisam ter a tokenização modificada.

A busca seria a seguinte,

```
word = ".*"
```

onde todas as palavras do corpus seriam retornadas para o usuário. Então, clicando em "editar anotação" de qualquer uma das frases, a página de inquérito será aberta, por onde o usuário poderá usar a função de "modificar tokenização".

