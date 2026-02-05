# GLPI - Gestão de TI & Infraestrutura

Durante meu estágio, atuei na implementação e administração do **GLPI (Gestionnaire Libre de Parc Informatique)**, uma solução Open Source robusta para gerenciamento de ativos e Help Desk baseada em ITIL.

<div class="admonition abstract">
  <p class="admonition-title">O Desafio</p>
  <p>
    A instituição precisava centralizar os chamados de suporte técnico e controlar o inventário de máquinas, que antes eram geridos de forma descentralizada.
    <br><br>
    <strong>Minha Solução:</strong> Implementei o GLPI rodando em servidor Linux, configurei as regras de negócio (SLAs) e mapeei todo o parque tecnológico.
  </p>
</div>

## Implementação Técnica

Como desenvolvedor, meu foco foi garantir a estabilidade e segurança do serviço. O ambiente foi configurado com:

* **Sistema Operacional:** Linux Server (Ubuntu).
* **Web Server:** Apache2 com PHP otimizado.
* **Banco de Dados:** MySQL/MariaDB (Gerenciamento de backups e usuários).
* **Integração:** Configuração de disparos de e-mail SMTP para notificações automáticas, Juntamente a autenticação via Active Directory.

## 🚀 Impacto e Resultados

<div class="admonition success">
  <p class="admonition-title">Melhorias Entregues</p>
  <ul>
    <li><strong>Organização:</strong> Fim dos pedidos de suporte via "WhatsApp/Corredor/Telefone". Tudo centralizado via ticket.</li>
    <li><strong>Inventário:</strong> Mapeamento de hardware (Computadores, Impressoras e Rede) usando o <strong>FusionInventory</strong>.</li>
    <li><strong>SLA (Níveis de Serviço):</strong> Definição de prioridades (Crítico, Alto, Médio) para atendimento eficiente.</li>
    <li><strong>Base de Conhecimento:</strong> Criação de tutoriais internos para reduzir chamados recorrentes.</li>
  </ul>
</div>

---

## 🛠 Stack Utilizada

<button class="md-button">Linux</button>
<button class="md-button">PHP</button>
<button class="md-button">MySQL</button>
<button class="md-button">ITIL</button>
