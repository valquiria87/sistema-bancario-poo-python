# Modelando o Sistema Bancário em POO com Python

Desafio de projeto do Bootcamp Python Backend Developer (DIO): atualizar o sistema bancário para armazenar clientes e contas em objetos, seguindo o modelo de classes UML do desafio.

## Modelagem

- **Transacao** (interface) — `registrar(conta)`; implementada por **Deposito** e **Saque**, cada um com `valor: float`.
- **Historico** — guarda as transações da conta; `adicionar_transacao(transacao)`.
- **Conta** — `saldo`, `numero`, `agencia`, `cliente`, `historico`; métodos `nova_conta(cliente, numero)`, `sacar(valor)` e `depositar(valor)`.
- **ContaCorrente** (herda de Conta) — adiciona `limite` (R$ 500) e `limite_saques` (3 saques), validando os dois antes de sacar.
- **Cliente** — `endereco`, `contas`; métodos `realizar_transacao(conta, transacao)` e `adicionar_conta(conta)`.
- **PessoaFisica** (herda de Cliente) — adiciona `cpf`, `nome` e `data_nascimento`.

## Como funciona

Menu interativo no terminal:

- `[nu]` Novo usuário — cadastra cliente (CPF único).
- `[nc]` Nova conta — cria conta corrente vinculada ao cliente.
- `[d]` Depositar / `[s]` Sacar — registram a transação no histórico.
- `[e]` Extrato — lista movimentações com data/hora e saldo.
- `[lc]` Listar contas — agência, número e titular.
- `[q]` Sair.

## Como executar

```bash
python sistema_bancario_poo.py
```

## Teste realizado

Fluxo completo executado: cadastro de cliente, criação de conta, depósito de R$ 1.000, saque de R$ 200, extrato exibindo as duas movimentações com saldo final de R$ 800 e listagem da conta. Regras de limite de saque (valor e quantidade) e saldo insuficiente validadas no código da `ContaCorrente` e da `Conta`.

## O que aprendi

Modelar com classes em vez de dicionários deixa cada regra no lugar certo: a conta sabe sacar e depositar, a transação sabe se registrar, o histórico só guarda. Herança (`ContaCorrente`, `PessoaFisica`) reaproveita a base e adiciona só o que muda. É a mesma lógica que uso nos agentes de IA: cada peça com responsabilidade clara.
