# ☕ Cafeteria API & Meus Planos System

Uma solução full-stack integrada que une o gerenciamento ágil de pedidos de uma cafeteria a um sistema robusto de organização de tarefas diárias e categorias. Desenvolvido com foco em alta performance, desacoplamento de código e arquitetura limpa.

---

## 🚀 Sobre o Projeto

Este ecossistema foi projetado para resolver duas frentes essenciais de gerenciamento operacional e pessoal:

1. **Cafeteria API (`cafeteria-api`)**: Backend escalável responsável por centralizar, processar e estruturar o fluxo de pedidos de clientes em tempo real. Desenvolvido aplicando conceitos rigorosos de Programação Orientada a Objetos (POO) em PHP, garantindo persistência segura e consistência de dados via MySQL.
2. **Task & Category Manager (`meus-planos-api`)**: Uma API dedicada ao planejamento e produtividade, permitindo a criação de itens acoplados a categorias dinâmicas, facilitando a organização visual e a priorização de entregas.

O ecossistema preza pela separação de responsabilidades (Single Responsibility Principle) e foi estruturado para expor endpoints RESTful limpos, consumidos por interfaces assíncronas via JavaScript (`fetch` API), proporcionando uma experiência de usuário fluida, reativa e sem gargalos de recarregamento.

---

## 🛠️ Tecnologias Utilizadas

- **Backend:** PHP 8.x (Arquitetura Orientada a Objetos)
- **Banco de Dados:** MySQL / MariaDB (Estrutura Relacional)[cite: 1]
- **Frontend:** HTML5, CSS3 (Design Responsivo & UI Moderna), JavaScript (ES6+ Assíncrono / Async-Await)[cite: 1]
- **Integração:** REST API / JSON[cite: 1]

---

## 📦 Como Testar e Rodar o Projeto (Sem Downloads Locais)

Se você quer validar, debugar ou testar o comportamento das APIs e do ecossistema **sem precisar clonar o repositório ou configurar o ambiente PHP/MySQL na sua máquina local**, você pode utilizar ferramentas de ambiente virtual e testes de requisições baseadas em nuvem[cite: 1].

Siga o passo a passo abaixo utilizando o **StackBlitz** (para o Frontend) e o **ReqBin** (para simular a API)[cite: 1]:

### Passo 1: Simulando e Testando os Endpoints (Backend)
Como a API responde estruturando dados em formato JSON, você pode simular o comportamento do banco de dados e dos endpoints usando um mock online rápido ou testar requisições públicas[cite: 1].

Para validar como o sistema processa a listagem de dados, abra o seu terminal ou uma ferramenta como **ReqBin** (ou Postman Web) e simule a requisição HTTP[cite: 1]:

* **Listar Pedidos da Cafeteria:**[cite: 1]
```http
  GET http://localhost/cafeteria-api/pedidos