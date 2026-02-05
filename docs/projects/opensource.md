# Contribuições Open Source

Além de criar meus próprios projetos, eu contribuo ativamente para a comunidade Java. Acredito que ler e melhorar o código de outros desenvolvedores é a melhor forma de elevar a régua técnica.

## Projeto: JavaDump

O **JavaDump** é uma biblioteca para inspeção de objetos em tempo de execução (similar a um "console.log" superpotente para Java).

### 1. Suporte a Campos Estáticos (Static Fields)

**Status:** <span style="color:green">✅ Merged (Aceito)</span>

Adicionei a funcionalidade que permite aos desenvolvedores inspecionarem campos `static` de uma classe, algo que não era suportado nativamente pela biblioteca. Isso é crucial para debugar Singletons e constantes globais.

<div class="admonition quote">
  <p class="admonition-title">Feedback do Mantenedor (programmerjide)</p>
  <p>
    "Great work! This looks solid. [...] The core functionality is there and well-documented. Nice first contribution! 🎉"
  </p>
</div>

<a href="https://github.com/programmerjide/javadump/pull/48" class="md-button">Ver Pull Request #48</a>

---

### 2. Configuração de Campos Privados (Private Fields)

**Status:** <span style="color:green">✅ Merged (Aceito)</span>

Expandiu a biblioteca para permitir o controle granular sobre a visualização de campos `private`. Utilizei **Java Reflection** para garantir que o acesso fosse seguro e configurável pelo usuário final.

<div class="admonition quote">
  <p class="admonition-title">Feedback do Mantenedor</p>
  <p>
    "Thanks for your work @Frogzinkkj! 🎉 Merging this now. [...] But this is a solid foundation. Great job! 👍"
  </p>
</div>

<a href="https://github.com/programmerjide/javadump/pull/52" class="md-button">Ver Pull Request #52</a>

---

## Competências Demonstradas

Essas contribuições provam minha capacidade de:

* **Ler código legado:** Entender uma base de código que não fui eu quem escreveu.
* **Java Avançado:** Uso de **Reflection API** para manipulação de metadados de classes.
* **Git Flow:** Criação de PRs, resolução de conflitos e Code Review.
* **Comunicação:** Discussão técnica em inglês com mantenedores internacionais.
