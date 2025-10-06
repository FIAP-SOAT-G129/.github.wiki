# 3️⃣ Entrega Fase 3

## 🛢️ Banco de Dados e Modelagem

Nesta fase, evoluímos a solução para estruturar e documentar o **banco de dados do sistema de autoatendimento** da lanchonete.  
Foi escolhida uma abordagem **relacional (SQL)** para atender às necessidades de consistência, integridade e relacionamentos entre entidades críticas como **clientes, pedidos, produtos, combos e pagamentos**.

### 📄 Justificativa da Escolha (SQL)

- **Integridade referencial** com uso de *foreign keys*;  
- **Transações ACID**, essenciais para etapas críticas como pedidos e pagamentos;  
- **Consultas estruturadas e performáticas** com *JOINs* e agregações;  
- **Relacionamentos complexos** entre pedidos, combos, produtos e clientes.

### 🐘 Por que PostgreSQL?

- Conformidade **ACID** e robustez em produção;  
- **Enums tipados** para garantir consistência em status de pedidos e pagamentos;  
- Extensibilidade com suporte a **JSON/JSONB** e diversas extensões;  
- Disponível em **serviços gerenciados** de cloud (AWS RDS, Azure Database, GCP CloudSQL);  
- **Open Source, confiável e com grande comunidade**.

### 📐 Padrões de Modelagem

A modelagem do banco segue os princípios de **normalização até a 3ª Forma Normal (3FN)**.  

**Padrões aplicados**:

- Uso de **UUIDs** para maior segurança e unicidade em clientes, produtos e categorias;  
- **SERIAL** em pedidos, combos e tabelas auxiliares, simplificando identificação sequencial;  
- **Relacionamento 0..N** entre `customers` e `orders`, permitindo pedidos anônimos;  
- Tabela associativa `combos_products` para modelar relação **N..N**;  
- Uso de **cascade deletes** e **set null** para manter consistência;  
- Enums (`order_status`, `payment_status`) para padronizar valores de status.

### 📊 Diagrama do Banco de Dados

Para melhor visualização da modelagem, utilize o diagrama abaixo ou acesse pelo link externo:

![Diagrama Relacional e Estrutural do Banco de Dados](https://github.com/FIAP-SOAT-G129/.github/blob/main/db_diagram.png)

- 🔗 [Versão online do diagrama](https://www.mermaidchart.com/app/projects/16e2e92e-f4fb-49a0-a17d-4c7417d830ef/diagrams/2d794a1c-8ea5-4610-ba7d-031e82667698/version/v0.1/edit)  

---

## 🧩 Situação Problema

_Completar com o texto oficial sobre a expansão do sistema e a necessidade de infraestrutura robusta._

---

## 🚀 Solução em Cloud

_Completar com explicação sobre escolha da cloud, uso de RDS, funções serverless, API Gateway e boas práticas adotadas._

---

## 🔒 Segurança e Boas Práticas

_Completar com políticas de segurança aplicadas, uso de Secrets, IAM roles e proteção de branchs no CI/CD._

---

## 📊 Diagrama Arquitetural
Abaixo está o diagrama da arquitetura em nuvem que representa o fluxo completo da aplicação, desde o acesso via API até a persistência de dados

![Diagrama da arquitetura Cloud](https://github.com/FIAP-SOAT-G129/.github/blob/main/AWS%20Diagram.png)

- 🔗 [Figma do Diagrama](https://www.figma.com/board/C7lP8eyngXCASfusUfbuQT/AWS-Diagram?node-id=8-1823&t=fOcUvV5uzxkjtnI1-1) 

---

## 🔗 Repositórios do Projeto

- [Infra Foundation](https://github.com/FIAP-SOAT-G129/infra-foundation-fase3)  
- [Infra Database](https://github.com/FIAP-SOAT-G129/infra-database-fase3)  
- [API Gateway + Lambda](https://github.com/FIAP-SOAT-G129/infra-apigateway-lambda)  
- [Fast Food - Fase 3](https://github.com/FIAP-SOAT-G129/fastfood-fase3)

---

## 🎥 Vídeo de Apresentação

_Completar com link para o vídeo de apresentação da arquitetura, pipelines e funcionamento da solução._