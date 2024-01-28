# Exemplos de busca e de correção em lote

Para utilizar o Interrogatório, o usuário pode fazer buscas utilizando expressões regulares (1), Python Simplificado (2) ou scripts em Python tanto para buscas (3) quanto para corrigir frases em lote (4).

## 1. Expressões regulares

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






