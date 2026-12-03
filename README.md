# ABT-entrega

Trabalho de Linguagens Formais e Autômatos. Python 3, sem dependências externas. A gramática G2 possui 38 produções e cobre o subconjunto acadêmico da ABT.

## 1. Análise léxica

```bash
python3 ABT.py lexico exemplo.txt
```

Gera `tokens_simbolos.txt` (tokens, lexemas, padrões, posições e símbolos) e `codigo_normalizado.txt` (terminais separados por espaços, com identificadores e números substituídos por id e num; aliases reservados canonicalizados).

## 2. Análise sintática

```bash
python3 ABT.py sintatico codigo_normalizado.txt
```

Lê o arquivo intermediário, calcula FIRST, FOLLOW e M da gramática original e gera `passos_analise_sintatica.txt`. Informa no console a aceitação ou o primeiro erro.

## Testes

```bash
python3 -m unittest -v
```

Referência teórica: 111 tokens, 51 substituições, 445 passos, 117 células preenchidas em M, zero conflitos.
