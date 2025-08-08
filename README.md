# Criando um Sistema Bancário Melhorado com Python

Este projeto é uma versão aprimorada de um sistema bancário simples, criado com o objetivo de praticar e aplicar conceitos de **funções em Python**, **modularização**, **validação de dados**, e **estruturas de controle**.

A versão 2 do sistema permite criar usuários, abrir contas, realizar depósitos, saques, consultar extrato e listar todas as contas cadastradas.

---

## Funcionalidades

- [x] Criar usuário com CPF único
- [x] Criar conta corrente vinculada a um usuário existente
- [x] Realizar depósitos e saques com validações
- [x] Emitir extrato bancário
- [x] Listar contas existentes
- [x] Controle de limite de saque diário (valor e quantidade)
- [x] Menu interativo via terminal
- [x] Código organizado com funções puras e boas práticas

---

## Tecnologias utilizadas

- Linguagem: **Python 3.11+**
- Execução: Terminal (modo interativo)
- Estrutura: Código 100% modularizado com funções

---

## Organização do Código

| Função             | Responsabilidade                                                        |
|--------------------|---------------------------------------------------------------------------|
| `menu()`           | Exibe o menu interativo                                                  |
| `depositar()`      | Realiza depósitos (só aceita valores positivos, args por posição)        |
| `sacar()`          | Realiza saques com limite diário de valor e quantidade                   |
| `exibir_extrato()` | Exibe o histórico de operações e o saldo atual                           |
| `criar_usuario()`  | Cadastra um novo usuário com CPF único                                   |
| `filtrar_usuario()`| Busca um usuário na lista com base no CPF                                |
| `criar_conta()`    | Cria uma nova conta vinculada a um usuário existente                     |
| `listar_contas()`  | Lista todas as contas cadastradas                                        |

---
