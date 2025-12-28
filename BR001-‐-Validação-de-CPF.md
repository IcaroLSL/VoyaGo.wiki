# BR001 - Validação de CPF

## 📋 Contexto
Esta regra garante que apenas CPFs válidos sejam cadastrados no sistema...

## 🎯 Especificação em BDD

### Feature: Validação de CPF no cadastro

Como **sistema de cadastro**  
Quero **validar CPFs automaticamente**  
Para **garantir integridade dos dados**

---

#### ✅ Cenário 1: CPF válido é aceito
```gherkin
Given um novo usuário com os dados:
  | campo | valor           |
  | nome  | João Silva      |
  | cpf   | 123.456.789-09  |
  | email | joao@email.com  |
When o sistema valida o cadastro
Then o CPF deve ser aceito
And o usuário deve ser salvo no banco
And deve enviar email de confirmação
```

#### ❌ Cenário 2: CPF com dígitos verificadores inválidos
```gherkin
Given um novo usuário com CPF "123.456.789-00"
When o sistema valida o cadastro
Then deve retornar erro com código "CPF_INVALIDO"
And deve retornar mensagem "CPF informado é inválido"
And o usuário NÃO deve ser salvo
```

#### ❌ Cenário 3: CPF com sequência conhecida

**Exemplos de CPFs inválidos:**

| CPF             | Motivo          |
|-----------------|-----------------|
| 111.111.111-11  | Todos dígitos 1 |
| 000.000.000-00  | Todos dígitos 0 |
| 123.456.789-10  | Verificador errado |
```gherkin
Given um novo usuário com CPF "<cpf_invalido>"
When o sistema valida o cadastro
Then deve retornar erro "CPF_INVALIDO"

Examples:
  | cpf_invalido    |
  | 111.111.111-11  |
  | 000.000.000-00  |
  | 222.222.222-22  |
```

## 💻 Exemplo de Código
```java
// Domain Layer
public class Usuario {
    private CPF cpf;
    
    public Usuario(String cpfString) {
        this.cpf = new CPF(cpfString); // Valida no construtor
    }
}
```

## 🔗 Links
- [Código fonte](link-para-codigo)
- [Testes automatizados](link-para-testes)
- [Issue #45](link-para-issue)