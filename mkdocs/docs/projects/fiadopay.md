# FiadoPay Core

O **FiadoPay** é um motor de processamento de pagamentos focado em robustez e segurança. O objetivo deste projeto foi refatorar um sistema legado para uma arquitetura moderna e escalável.

!!! success "Testar Agora (Live Demo)"
    A API está rodando na nuvem (Render). Você pode testar os endpoints e ver a documentação interativa pelo Swagger:
    
    👉 **[Acessar Swagger UI (API Documentation)](https://fiadopayrefatorado.onrender.com/swagger-ui.html)**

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

[Confira o código completo no GitHub](https://github.com/Frogzinkkj/FiadoPayRefatorado)

### 4. Acesso ao Banco de Dados (H2 Console)
Para fins de transparência e demonstração técnica, o banco de dados em memória (H2) está exposto publicamente.

> [!TIP] "Credenciais para Conexão"

    Ao clicar no link abaixo, o console abrirá. **Você deve alterar a JDBC URL** para conectar no banco correto:

    * **Driver Class:** `org.h2.Driver`
    * **JDBC URL:** `jdbc:h2:mem:fiadopaydb`
    * **User Name:** `sa`
    * **Password:** *(deixe em branco)*

    > *Nota: A propriedade `web-allow-others` foi ativada estritamente para este ambiente de portfólio.*

[Acessar Banco de Dados (H2 Console)](https://fiadopayrefatorado.onrender.com/h2-console)


---