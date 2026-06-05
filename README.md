# Desafio Dio 

[![Java](https://img.shields.io/badge/Java-17%2B-orange?style=flat-square&logo=java)](https://www.oracle.com/java/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.x-brightgreen?style=flat-square&logo=spring)](https://spring.io/projects/spring-boot)
[![Gradle](https://img.shields.io/badge/Gradle-8.x-blue?style=flat-square&logo=gradle)](https://gradle.org/)

## 📝 Visão Geral
Esta aplicação Spring Boot demonstra o uso de padrões de projeto e integração com APIs externas para gerenciar dados de clientes e seus endereços. Utiliza o cliente Feign para se comunicar com a API ViaCep para consulta de endereços baseada em códigos postais (CEPs).
---

## 🚀 Funcionalidades
* Recuperar todos os clientes e seus detalhes.
* Consultar um único cliente pelo ID.
* Adicionar novos clientes juntamente com os detalhes do endereço.
* Atualizar informações de clientes existentes.
* Excluir clientes do sistema.
---

## 🛠️ Tecnologias e Ferramentas
O projeto foi construído utilizando as seguintes tecnologias:
* **Java 17** (Linguagem principal)
* **Spring Boot 3.x** (Framework de desenvolvimento)
* **Spring Data JPA** (Camada de persistência e banco de dados)
* **[Insira o Banco de Dados, ex: PostgreSQL / H2 / MySQL]** (Armazenamento de dados)
* **Gradle** (Automação de build e gerenciamento de dependências)

---

## ⚙️ Arquitetura e Padrões de Projeto (Design Patterns)
Para garantir a escalabilidade e a manutenção do código, foram aplicados os seguintes padrões:
* **MVC (Model-View-Controller):** Divisão clara de responsabilidades entre dados, interface (ou endpoints) e lógica de negócios.
* **[Exemplo: Singleton]:** Gerenciamento centralizado de instâncias através do ecossistema do Spring.
* **[Exemplo: Strategy/Facade]:** [Breve explicação de onde aplicou].

---

## 🗺️ Endpoints da API (Rotas REST)

| Método | Endpoint | Descrição |
| :--- | :--- | :--- |
| **GET** | `/recurso` | Retorna a lista completa de registros. |
| **GET** | `/recurso/{id}` | Busca um registro específico pelo ID. |
| **POST** | `/recurso` | Cria um novo registro no sistema. |
| **PUT** | `/recurso/{id}` | Atualiza os dados de um registro existente. |
| **DELETE** | `/recurso/{id}` | Remove um registro do sistema. |

---

