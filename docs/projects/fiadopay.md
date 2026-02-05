# FiadoPay Core

O **FiadoPay** é um motor de processamento de pagamentos focado em robustez e segurança. O objetivo deste projeto foi refatorar um sistema legado para uma arquitetura moderna e escalável.

<div class="admonition success">
  <p class="admonition-title">Testar Agora (Live Demo)</p>
  <p>
    A API está rodando na nuvem (Render). Você pode testar os endpoints e ver a documentação interativa pelo Swagger:
    <br><br>
    👉 <a href="https://fiadopayrefatorado.onrender.com/swagger-ui.html"><strong>Acessar Swagger UI (API Documentation)</strong></a>
  </p>
</div>

## 🏗 Arquitetura e Decisões Técnicas

### 1. Domain-Driven Design (DDD) & Annotations

Para garantir a segurança das transações, criei anotações personalizadas para validar riscos de fraude diretamente no modelo.

```java
@AuthCheck(name = "HighValueTransaction", threshold = 5000.00)
public void processPayment(Payment payment) {
    // Lógica de validação injetada automaticamente
}
```

### 2. Processamento Assíncrono (Concurrency)

Utilizei ExecutorService para processar pagamentos e Webhooks em threads separadas, garantindo que a API não trave durante picos de requisições.

### 3. Stack Tecnológica

Java 21 + Spring Boot 3

Docker (Multi-stage build para imagens leves)

H2 Database (In-memory para alta performance em testes)

Clean Architecture (Separação estrita de Domínio e Infraestrutura)

<a href="https://github.com/Frogzinkkj/FiadoPayRefatorado" class="md-button md-button--primary">Confira o codigo completo no GitHub</a>

### 4. Acesso ao Banco de Dados (H2 Console)

<div class="admonition tip">
  <p class="admonition-title">Credenciais para Conexão</p>
  <p>
    Ao clicar no link abaixo, o console abrirá. <strong>Você deve alterar a JDBC URL</strong> para conectar no banco correto:
    <ul>
      <li><strong>Driver Class:</strong> <code>org.h2.Driver</code></li>
      <li><strong>JDBC URL:</strong> <code>jdbc:h2:mem:fiadopaydb</code></li>
      <li><strong>User Name:</strong> <code>sa</code></li>
      <li><strong>Password:</strong> <em>(deixe em branco)</em></li>
    </ul>
    <em>Nota: A propriedade web-allow-others foi ativada estritamente para este ambiente de portfólio.</em>
  </p>
</div>

<a href="https://fiadopayrefatorado.onrender.com/h2" class="md-button md-button--primary">Acesse o Banco de Dados(H2)</a>
