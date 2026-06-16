
# main_fib.py — Gerador da sequência de Fibonacci

Descrição
- Script simples em Python que pede ao usuário a quantidade de termos e exibe a sequência de Fibonacci como uma lista.

**Requisitos**
- Python 3.x

**Como executar**
1. Abra um terminal na pasta `fibonacci`.
2. Execute:

```bash
python main_fib.py
```

3. Quando solicitado, digite um número inteiro (recomenda-se `n >= 2`) e pressione Enter.

**Exemplo**
- Entrada (usuário digita): `7`
- Saída exibida no terminal:

```
Digite o número de termos da sequência de Fibonacci: 7
Sequência de Fibonacci: [1, 1, 2, 3, 5, 8, 13]
```

**Descrição da função**
- `fibonacci(n)`: gera e retorna uma lista contendo os `n` primeiros termos da sequência de Fibonacci. A implementação atual usa uma abordagem iterativa e armazena todos os termos em memória.

Complexidade
- Tempo: O(n)
- Espaço: O(n)

Observações
- O script espera um número inteiro; entradas inválidas (não-inteiras ou negativas) podem causar erro. Para uso robusto, envolva a leitura em tratamento de exceções.
- A implementação atual inicia a sequência com `[1, 1]`. Se quiser começar com `0, 1`, ajuste a função `fibonacci` em [fibonacci/main_fib.py](fibonacci/main_fib.py#L1).

Autor
- Repositório de exercícios — Prática Algorítmica

