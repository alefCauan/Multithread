# Multithread

Trabalho de Sistemas Operacionais: simulação de um banco em C, em que cada cliente e cada operação é uma thread.

Um semáforo deixa entrar no máximo 2 clientes por vez, e um mutex protege o saldo da conta.

## Versões
| Arquivo | Clientes | O que tem |
|---|---|---|
| `MULTITHREAD.c` | 4 | Saque, depósito e consulta de saldo |
| `versao2.c` | 15 | Acrescenta atualização de dados e suporte ao cliente |
| `versao3.c` | 15 | Acrescenta a inicialização do sistema, sincronizada com uma barreira |

## Como executar
Requer GCC e Linux (usa `pthread`):

```bash
gcc versao3.c -o versao3 -pthread
./versao3
```

Para as outras versões, troque o nome do arquivo.

## Autores
Alef Cauan e Mateus da Rocha Sousa
