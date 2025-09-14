## Sistema de Conta Corrente (APS1)

Aplicação de linha de comando em Java para gerenciamento simples de contas correntes, clientes, cartões e movimentações. Desenvolvida como exercício de Arquitetura e Programação Orientada a Objetos.

### Funcionalidades Implementadas
1. Cadastrar cliente e conta (um cliente só pode ter uma conta) – saldo inicial sempre 0.
2. Listar clientes e contas (nome, agência, número, saldo, limite).
3. Saque: valida saldo + limite, registra movimentação do tipo SAQUE.
4. Depósito: valida valor positivo, registra movimentação do tipo DEPOSITO.
5. Emitir cartão: número único por conta, tipo (DEBITO ou CREDITO), validade futura.
6. Cancelar cartão: altera status para CANCELADO pelo número.
7. Listar movimentações: exibe data, tipo e valor em ordem de inserção.

### Validações Principais
- CPF: obrigatório e somente dígitos, não pode repetir.
- Nome: obrigatório.
- Data de nascimento: formato YYYY-MM-DD válido.
- Salário: numérico, não negativo.
- Limite: numérico, não negativo.
- Saldo inicial: sempre definido para 0 (entrada do usuário ignorada).
- Saque / Depósito: valor > 0; saque não excede saldo + limite.
- Cartão: número obrigatório e único na conta; tipo apenas DEBITO ou CREDITO; validade não no passado.
- Cancelar cartão: exige que a conta possua cartões e número exista.

### Estrutura de Pastas
```
aps1/
	Main.java
	src/Classes/
		Cliente/Cliente.java
		ContaCorrente/ContaCorrente.java
		Cartao/Cartao.java
		Movimentacao/Movimentacao.java
	.vscode/settings.json
```

### Modelos (Resumo)
- Cliente: cpf, nome, dataNascimento, salario.
- ContaCorrente: agencia, numero, saldo, limite, cliente, lista de movimentações, lista de cartões.
- Cartao: numeroCartao, tipo, validade, status (ATIVO/CANCELADO), métodos isExpired/cancelaCartao.
- Movimentacao: valor, tipo (SAQUE/DEPOSITO), data.

### Como Compilar e Executar
Pré-requisito: JDK (versão 24 recomendada).

```bash
# Dentro da pasta do projeto
rm -rf bin && mkdir -p bin
javac -d bin Main.java $(find src -name "*.java")
java -cp bin Main
```

### Uso do Menu (Exemplo)
```
Menu:
1) Cadastrar cliente e conta
2) Listar clientes e contas
3) Saque na conta
4) Depósito na conta
5) Emitir novo cartão
6) Cancelar cartão
7) Listar movimentações da conta
0) Sair
```

Exemplo de fluxo:
1) Cadastre cliente (CPF 12345678900, limite 500)
4) Deposite 200
3) Saque 50
5) Emita cartão
7) Liste movimentações (deve mostrar SAQUE e DEPOSITO)

### Observações de Design
- Simples armazenamento em memória (Map<String, ContaCorrente>). Fechar a aplicação perde os dados.
- Listas são retornadas diretamente (pode-se encapsular no futuro com cópias imutáveis).
- Tratamento de erros no domínio é básico (mensagens em stdout). Poderia evoluir para exceções específicas.

### Possíveis Melhorias Futuras
- Persistência (arquivo JSON ou banco leve).
- Suporte a múltiplos cartões ativos simultaneamente com buscas otimizadas.
- Ordenação e filtragem de movimentações (por período / tipo).
- Encapsular listas (retornar Collections.unmodifiableList).
- Internacionalização / mensagens centralizadas.
- Testes unitários (JUnit) para validar regras de negócio.

### Licença
Uso acadêmico / educacional.