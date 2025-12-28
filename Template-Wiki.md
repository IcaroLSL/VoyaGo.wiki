<html><head></head><body><h1>BR{ID} - {NOME DA REGRA DE NEGÓCIO}</h1>
<blockquote>
<p>📋 <strong>Status</strong>: {Ativa/Inativa/Deprecated} | <strong>Prioridade</strong>: {Alta/Média/Baixa} | <strong>Domínio</strong>: {dominio} | <strong>Versão</strong>: {X.Y}</p>
</blockquote>
<hr>
<h2>📖 Índice</h2>
<ul>
<li><a href="#contexto">Contexto</a></li>
<li><a href="#especifica%C3%A7%C3%A3o-bdd">Especificação BDD</a></li>
<li><a href="#regras-detalhadas">Regras Detalhadas</a></li>
<li><a href="#exemplos-pr%C3%A1ticos">Exemplos Práticos</a></li>
<li><a href="#implementa%C3%A7%C3%A3o-t%C3%A9cnica">Implementação Técnica</a></li>
<li><a href="#testes">Testes</a></li>
<li><a href="#casos-de-uso">Casos de Uso</a></li>
<li><a href="#faq">FAQ</a></li>
</ul>
<hr>
<h2>📝 Contexto</h2>
<h3>Problema</h3>
<p>{Descreva o problema que a regra resolve. Por que essa regra existe?}</p>
<h3>Solução</h3>
<p>{Como a regra resolve o problema?}</p>
<h3>Benefícios</h3>
<ul>
<li>✅ {Benefício 1}</li>
<li>✅ {Benefício 2}</li>
<li>✅ {Benefício 3}</li>
</ul>
<hr>
<h2>🎯 Especificação BDD</h2>
<h3>Feature: {Nome da Feature}</h3>
<pre><code class="language-gherkin">Como {ator}
Quero {objetivo}
Para {benefício}
</code></pre>
<hr>
<h3>✅ Cenário 1: {Nome do cenário - caso de sucesso}</h3>
<p><strong>História</strong>: {Contextualize com uma história real de uso}</p>
<pre><code class="language-gherkin">Given {condição inicial}
And {contexto adicional}
When {ação executada}
Then {resultado esperado}
And {resultado adicional}
</code></pre>
<p><strong>Resultado esperado</strong>:</p>
<pre><code class="language-json">{
  "status": "SUCCESS",
  "campo": "valor esperado"
}
</code></pre>
<hr>
<h3>❌ Cenário 2: {Nome do cenário - caso de erro}</h3>
<p><strong>História</strong>: {Contextualize o caso de erro}</p>
<pre><code class="language-gherkin">Given {condição inicial}
And {contexto que leva ao erro}
When {ação executada}
Then {erro esperado}
And {detalhes do erro}
And {ação não completada}
And {sugestão ao usuário}
</code></pre>
<p><strong>Resultado esperado</strong>:</p>
<pre><code class="language-json">{
  "status": "ERROR",
  "erro": {
    "codigo": "CODIGO_ERRO",
    "mensagem": "Mensagem descritiva",
    "detalhe": {
      "campo1": "valor1",
      "campo2": "valor2"
    },
    "sugestao": "O que fazer"
  }
}
</code></pre>
<hr>
<h3>✅ Cenário 3: {Outro cenário relevante}</h3>
<pre><code class="language-gherkin">Given {condição}
When {ação}
Then {resultado}
</code></pre>
<hr>
<h3>📊 Cenário 4: {Cenário com múltiplos exemplos (Outline)}</h3>
<pre><code class="language-gherkin">Scenario Outline: {Descrição do cenário parametrizado}
  Given {campo} com valor "&lt;valor&gt;"
  And {outro_campo} com "&lt;outro_valor&gt;"
  When {ação}
  Then resultado deve ser "&lt;resultado&gt;"
  And &lt;validacao&gt;

Examples:
  | valor    | outro_valor | resultado | validacao          |
  | valor1   | teste1      | ACEITO    | adiciona ao sistema|
  | valor2   | teste2      | REJEITADO | retorna erro       |
  | valor3   | teste3      | ACEITO    | adiciona ao sistema|
</code></pre>
<hr>
<h2>📐 Regras Detalhadas</h2>
<h3>Tabela de Regras</h3>

Condição | Regra | Ação | Justificativa
-- | -- | -- | --
{Condição 1} | {Regra aplicável} | {Ação tomada} | {Por que?}
{Condição 2} | {Regra aplicável} | {Ação tomada} | {Por que?}


<hr>
<p><strong>Última atualização</strong>: DD/MM/YYYY<br>
<strong>Mantenedor</strong>: {Time responsável}<br>
<strong>Revisores</strong>: {Roles que revisaram}</p></body></html># BR{ID} - {NOME DA REGRA DE NEGÓCIO}

> 📋 **Status**: {Ativa/Inativa/Deprecated} | **Prioridade**: {Alta/Média/Baixa} | **Domínio**: {dominio} | **Versão**: {X.Y}

---

## 📖 Índice

- [[Contexto](https://github.com/IcaroLSL/VoyaGo/wiki/_new#contexto)](#contexto)
- [[Especificação BDD](https://github.com/IcaroLSL/VoyaGo/wiki/_new#especifica%C3%A7%C3%A3o-bdd)](#especificação-bdd)
- [[Regras Detalhadas](https://github.com/IcaroLSL/VoyaGo/wiki/_new#regras-detalhadas)](#regras-detalhadas)
- [[Exemplos Práticos](https://github.com/IcaroLSL/VoyaGo/wiki/_new#exemplos-pr%C3%A1ticos)](#exemplos-práticos)
- [[Implementação Técnica](https://github.com/IcaroLSL/VoyaGo/wiki/_new#implementa%C3%A7%C3%A3o-t%C3%A9cnica)](#implementação-técnica)
- [[Testes](https://github.com/IcaroLSL/VoyaGo/wiki/_new#testes)](#testes)
- [[Casos de Uso](https://github.com/IcaroLSL/VoyaGo/wiki/_new#casos-de-uso)](#casos-de-uso)
- [[FAQ](https://github.com/IcaroLSL/VoyaGo/wiki/_new#faq)](#faq)

---

## 📝 Contexto

### Problema
{Descreva o problema que a regra resolve. Por que essa regra existe?}

### Solução
{Como a regra resolve o problema?}

### Benefícios
- ✅ {Benefício 1}
- ✅ {Benefício 2}
- ✅ {Benefício 3}

---

## 🎯 Especificação BDD

### Feature: {Nome da Feature}

```gherkin
Como {ator}
Quero {objetivo}
Para {benefício}
```

---

### ✅ Cenário 1: {Nome do cenário - caso de sucesso}

**História**: {Contextualize com uma história real de uso}

```gherkin
Given {condição inicial}
And {contexto adicional}
When {ação executada}
Then {resultado esperado}
And {resultado adicional}
```

**Resultado esperado**:
```json
{
  "status": "SUCCESS",
  "campo": "valor esperado"
}
```

---

### ❌ Cenário 2: {Nome do cenário - caso de erro}

**História**: {Contextualize o caso de erro}

```gherkin
Given {condição inicial}
And {contexto que leva ao erro}
When {ação executada}
Then {erro esperado}
And {detalhes do erro}
And {ação não completada}
And {sugestão ao usuário}
```

**Resultado esperado**:
```json
{
  "status": "ERROR",
  "erro": {
    "codigo": "CODIGO_ERRO",
    "mensagem": "Mensagem descritiva",
    "detalhe": {
      "campo1": "valor1",
      "campo2": "valor2"
    },
    "sugestao": "O que fazer"
  }
}
```

---

### ✅ Cenário 3: {Outro cenário relevante}

```gherkin
Given {condição}
When {ação}
Then {resultado}
```

---

### 📊 Cenário 4: {Cenário com múltiplos exemplos (Outline)}

```gherkin
Scenario Outline: {Descrição do cenário parametrizado}
  Given {campo} com valor "<valor>"
  And {outro_campo} com "<outro_valor>"
  When {ação}
  Then resultado deve ser "<resultado>"
  And <validacao>

Examples:
  | valor    | outro_valor | resultado | validacao          |
  | valor1   | teste1      | ACEITO    | adiciona ao sistema|
  | valor2   | teste2      | REJEITADO | retorna erro       |
  | valor3   | teste3      | ACEITO    | adiciona ao sistema|
```

---

## 📐 Regras Detalhadas

### Tabela de Regras

| Condição | Regra | Ação | Justificativa |
|----------|-------|------|---------------|
| {Condição 1} | {Regra aplicável} | {Ação tomada} | {Por que?} |
| {Condição 2} | {Regra aplicável} | {Ação tomada} | {Por que?} |

### Exceções e Casos Especiais

#### ⚠️ Quando NÃO aplicar a regra:
- {Exceção 1}
- {Exceção 2}

#### 💡 Avisos (não bloqueantes):
- {Aviso 1}
- {Aviso 2}

---

## 💡 Exemplos Práticos

### Exemplo 1: {Cenário real comum}

```javascript
// ✅ VÁLIDO
{
  "exemplo": {
    "campo1": "valor1",
    "campo2": "valor2"
  }
}

// ❌ INVÁLIDO
{
  "exemplo": {
    "campo1": "valor_invalido",
    "campo2": "valor2"
  }
}
```

### Exemplo 2: {Outro cenário real}

```javascript
// ⚠️ NO LIMITE (aceito com aviso)
{
  "exemplo": {
    "campo": "valor_no_limite"
  }
}
```

---

## 🏗️ Implementação Técnica

### Arquitetura Hexagonal

```
┌─────────────────────────────────────────┐
│          CAMADA DE APLICAÇÃO            │
│  (Casos de Uso / Application Services)  │
│                                         │
│  • {UseCase1}                           │
│  • {UseCase2}                           │
└──────────────┬──────────────────────────┘
               │
               │ porta de entrada
               ▼
┌─────────────────────────────────────────┐
│           CAMADA DE DOMÍNIO             │
│              (Core/Business)            │
│                                         │
│  • {Agregado} (Aggregate Root)          │
│  • {Entidade} (Entity)                  │
│  • {ValueObject} (Value Object)         │
│  • {Enum}                               │
│  • {Validator} ◄── BR{ID}               │
│                                         │
│  REGRA: {descrição da regra no código}  │
└─────────────────────────────────────────┘
               │
               │ porta de saída
               ▼
┌─────────────────────────────────────────┐
│        CAMADA DE INFRAESTRUTURA         │
│                                         │
│  • {Repository} (DB)                    │
│  • {Controller} (API REST)              │
└─────────────────────────────────────────┘
```

### Estrutura de Classes

```
domain/
  {dominio}/
    {Agregado}.java              # Agregado raiz
    {Entidade}.java              # Entidade
    {ValueObject}.java           # Value Object (BR{ID})
    {Enum}.java                  # Enum
    {Validator}.java             # Validador
```

### Código Simplificado

```java
// Domain Layer - {Classe Principal}
public class {Classe} {
    private final {tipo} {campo};
    
    public {Classe}({parametros}) {
        validar{Regra}({parametros});
        this.{campo} = {valor};
    }
    
    private void validar{Regra}({parametros}) {
        if ({condicao_invalida}) {
            throw new {Exception}(
                {parametros_erro}
            );
        }
    }
}

// Domain Layer - Enum (se aplicável)
public enum {TipoEnum} {
    OPCAO1({valor1}),
    OPCAO2({valor2});
    
    private final {tipo} {propriedade};
    
    {TipoEnum}({tipo} {propriedade}) {
        this.{propriedade} = {propriedade};
    }
    
    public {tipo} get{Propriedade}() {
        return {propriedade};
    }
}
```

---

## 🧪 Testes

### Testes Unitários (Domain)

```java
@DisplayName("BR{ID}: {Nome da Regra}")
class {Classe}Test {
    
    @Test
    @DisplayName("Cenário 1: {Descrição do cenário}")
    void deve{AcaoEsperada}() {
        // Given - Dado
        {tipo} {variavel} = {valor};
        
        // When - Quando
        {Classe} {objeto} = new {Classe}({parametros});
        
        // Then - Então
        assertNotNull({objeto});
        assertEquals({esperado}, {objeto}.get{Campo}());
    }
    
    @Test
    @DisplayName("Cenário 2: {Descrição do cenário de erro}")
    void deveRejeitar{Situacao}() {
        // Given
        {tipo} {variavel_invalida} = {valor_invalido};
        
        // When & Then
        {Exception} exception = assertThrows(
            {Exception}.class,
            () -> new {Classe}({variavel_invalida})
        );
        
        assertEquals("CODIGO_ERRO", exception.getCodigo());
        assertTrue(exception.getMessage().contains("mensagem esperada"));
    }
}
```

### Testes de Integração (Application)

```java
@SpringBootTest
class {UseCase}Test {
    
    @Test
    void deve{ComportamentoEsperado}() {
        // Given
        {Request} request = {Request}.builder()
            .{campo}({valor})
            .build();
        
        // When
        {Response} response = useCase.executar(request);
        
        // Then
        assertTrue(response.isSuccess());
        assertEquals({esperado}, response.get{Campo}());
    }
}
```

---

## 📱 Casos de Uso

### Caso de Uso 1: {Nome do Caso de Uso}

**Ator**: {Ator principal}  
**Pré-condições**: {O que precisa existir antes}

**Fluxo Principal**:
1. {Passo 1}
2. {Passo 2}
3. Sistema valida BR{ID} → ✅ Aprovado
4. {Passo seguinte}

**Fluxo Alternativo ({Condição de erro})**:
1. {Passo que leva ao erro}
2. Sistema valida BR{ID} → ❌ Reprovado
3. {Sistema retorna erro}
4. {Usuário corrige}
5. Sistema valida BR{ID} → ✅ Aprovado

**Pós-condições**: {Estado final do sistema}

---

## ❓ FAQ

### {Pergunta comum 1}?

{Resposta detalhada}

### {Pergunta comum 2}?

{Resposta detalhada com exemplos}

### {Pergunta técnica}?

{Resposta técnica}

### Como funciona em {situação específica}?

{Explicação da situação específica}

---

## 🔗 Links Relacionados

- 📄 [Documentação técnica no repositório](../docs/business-rules/BR{ID}.md)
- 🐛 [Issue #{numero} - Implementação BR{ID}](link)
- 💻 [Código fonte - {Classe}.java](link)
- 🧪 [Testes automatizados](link)
- 📊 [Dashboard de métricas - BR{ID}](link)

---

## 📊 Métricas

| Métrica | Valor | Objetivo |
|---------|-------|----------|
| Cobertura de Testes | {%} | 100% |
| {Entidades} Impactadas | ~{%} | - |
| Taxa de Rejeição | {%} | < {%} |
| Satisfação Usuário | +{%} | > +{%} |

---

## 🔄 Histórico de Versões

| Versão | Data | Alteração | Responsável |
|--------|------|-----------|-------------|
| 1.0 | YYYY-MM-DD | Criação inicial | @username |
| 1.1 | YYYY-MM-DD | {Mudança realizada} | @username |

---

**Última atualização**: DD/MM/YYYY  
**Mantenedor**: {Time responsável}  
**Revisores**: {Roles que revisaram}