# 4️⃣ Entrega Fase 4

## 📐Arquitetura Distribuída
Este projeto foi desenvolvido seguindo os princípios da arquitetura de microsserviços, com o objetivo de garantir baixo acoplamento, alta coesão, escalabilidade e facilidade de manutenção.
A solução é composta por três microsserviços independentes, cada um responsável por um domínio específico do negócio:

- **Order Service**
- **Catalog Service**
- **Payment Service**

Cada microsserviço possui seu próprio ciclo de vida, responsabilidades bem definidas e comunicação baseada em APIs REST, permitindo evolução independente e maior resiliência do sistema como um todo.

### 🍕Order Service
O Order Service é responsável por gerenciar todo o ciclo de vida dos pedidos no sistema.

Principais responsabilidades:
- Criação de pedidos
- Gerenciamento de status do pedido (RECEIVED,PREPARING,DONE,FINISHED)
- Associação de produtos ao pedido
- Cálculo do valor total da ordem
-Orquestração do fluxo de negócio envolvendo catálogo e pagamento

Este serviço atua como o núcleo do fluxo de negócio, sendo o ponto central de interação entre os demais microsserviços.

### 📃Catalog Service
O Catalog Service é responsável pela gestão das informações centrais do domínio de catálogo. Este microsserviço concentra o controle de usuários, clientes, funcionários, categorias e produtos, atuando como a principal fonte de dados estruturados relacionados a esses contextos.

Principais responsabilidades:
- Cadastro e gerenciamento de usuários, clientes e funcionários
- Gestão de categorias e produtos
- Controle de estoque
- Gerenciamento de reservas de produtos
- Fornecimento de informações confiáveis para outros microsserviços

Além de garantir a consistência e integridade das informações, o Catalog Service desempenha o papel de organizar e disponibilizar os dados consumidos pelo Order Service, assegurando que produtos e suas respectivas condições estejam válidos no momento da criação e processamento de pedidos.

### 💰Payment Service
O Payment Service é responsável por processar os pagamentos relacionados aos pedidos.

Principais responsabilidades:
- Processamento de pagamentos
- Validação de dados de pagamento
- Controle de status do pagamento (PENDING, CONFIRMED, REJECTED, CANCELLED)
- Integração com provedores externos de pagamento (Mercado Pago)

O isolamento do domínio de pagamento permite maior segurança, flexibilidade e facilidade de integração com diferentes gateways no futuro.

---

## 🛢️ Banco de Dados
A camada de persistência do projeto foi projetada seguindo o princípio de Database per Service, uma das práticas fundamentais em arquiteturas de microsserviços.
Cada microsserviço possui seu próprio banco de dados, garantindo isolamento de dados, autonomia tecnológica e baixo acoplamento entre os domínios.

### 🐘​Payment Service e Catalog Service – PostgreSQL

Os microsserviços de Payment e Catalog utilizam o PostgreSQL, um banco de dados relacional robusto e amplamente consolidado no mercado, ideal para dados estruturados que exigem consistência, integridade e confiabilidade.

O uso do PostgreSQL nesses serviços atende aos requisitos comuns de ambos os domínios, tais como:

- Garantia de integridade referencial
- Suporte completo a transações ACID
- Modelo relacional adequado para dados estruturados
- Facilidade para consultas complexas, filtros e relatórios

No **Catalog Service**, o modelo relacional favorece a gestão de produtos, preços, descrições e demais atributos, garantindo consistência e previsibilidade das informações consumidas por outros serviços.

No **Payment Service**, o PostgreSQL é fundamental para assegurar a integridade dos dados financeiros, controle rigoroso do estado dos pagamentos, rastreabilidade das operações e suporte a auditorias.

### 🌿​Order Service – MongoDB
O Order Service utiliza o MongoDB, um banco de dados NoSQL orientado a documentos, adequado para o domínio de pedidos, que possui estruturas mais flexíveis e hierárquicas.

Principais motivos para a escolha do MongoDB:
- Modelagem flexível de pedidos e seus itens
- Armazenamento de documentos complexos e aninhados
- Evolução de schema sem impacto imediato nos dados existentes
- Boa performance em operações de leitura e escrita no fluxo de pedidos

Cada pedido é persistido como um documento único, contendo todas as informações necessárias para seu processamento, facilitando a leitura do agregado e reduzindo a complexidade de consultas.

---

## 🧩 Situação Problema


---

## 🚀 Solução em Cloud


---

## 🔒 Segurança e Boas Práticas


- No repositório, as branchs protegidas garantem que apenas código revisado e validado seja implantado em produção. As seguintes regras são implementadas nas principais branchs dos repositórios (main)

Configuração do ruleset (base-ruleset-main)

![ruleset-main-branch](https://github.com/FIAP-SOAT-G129/.github/blob/main/branch%20rules.png)

Essas práticas asseguram um equilíbrio entre segurança, controle operacional e agilidade nos deploys, mantendo o ambiente protegido e padronizado em todas as etapas do ciclo de vida da aplicação.

---

## 🔗 Repositórios do Projeto

Você pode acessar o código-fonte completo dessa terceira fase do projeto através dos repositórios no GitHub:

- [➡️ Fast Food MS Payment - Fase 4](https://github.com/FIAP-SOAT-G129/fastfood-payments-fase4)
- [➡️ Fast Food MS Order - Fase 4](https://github.com/FIAP-SOAT-G129/fastfood-orders-fase4)
- [➡️ Fast Food MS Catalog - Fase 4](https://github.com/FIAP-SOAT-G129/fastfood-catalog-fase4)
- [➡️ Infra Foundation](https://github.com/FIAP-SOAT-G129/infra-foundation-fase4)  
- [➡️ Infra Database](https://github.com/FIAP-SOAT-G129/infra-database-fase4)  
- [➡️ Infra EKS](https://github.com/FIAP-SOAT-G129/infra-k8s-fase4)  
- [➡️ API Gateway + Lambda](https://github.com/FIAP-SOAT-G129/infra-apigateway-fase4)  

---

## 🎥 Vídeo de Apresentação

### ▶️ Assista ao vídeo

[![Clique para assistir ao vídeo](https://img.youtube.com/vi/7mSlTTE_LB4/mqdefault.jpg)](https://www.youtube.com/watch?v=7mSlTTE_LB4)