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

- À medida que a lanchonete foi crescendo, ficou cada vez mais difícil atender todos os pedidos com rapidez e precisão. Clientes fazem combinações personalizadas, e a cozinha precisa receber essas informações de forma clara e imediata.

- Com o aumento do movimento, também surgiu a necessidade de organizar melhor os sistemas que dão suporte ao funcionamento do negócio e garantir que os dados dos clientes e dos pedidos sejam protegidos. Foi então que se percebeu a importância de migrar parte da operação para a nuvem, garantindo que os pedidos sejam processados corretamente, que os clientes possam ser identificados de maneira simples e segura, e que tudo funcione de forma integrada e confiável, mesmo nos horários mais movimentados.

---

## 🚀 Solução em Cloud

- A solução foi desenvolvida na AWS Cloud para garantir escalabilidade, segurança e alta disponibilidade, aproveitando a integração nativa entre serviços      gerenciados.

- O fluxo inicia no Amazon API Gateway, que atua como ponto de entrada seguro para todas as requisições externas. Ele direciona as chamadas para duas funções AWS Lambda que compõem o fluxo de autenticação e consulta de clientes:

   - Lambda Login: recebe solicitações externas contendo o CPF e consulta os dados do cliente diretamente no backend hospedado no Amazon EKS, por meio do Network Load Balancer (NLB). O cliente não precisa informar senha — apenas o CPF.

    - Lambda Auth: funciona como Custom Authorizer do API Gateway, validando tokens JWT antes de permitir o acesso aos endpoints protegidos. O segredo   usado na validação é obtido do AWS Secrets Manager, garantindo segurança e centralização das credenciais.

- O serviço principal da aplicação é executado no Amazon EKS (Elastic Kubernetes Service), que fornece gerenciamento automatizado de contêineres e integração com o ECR (Elastic Container Registry), onde as imagens são armazenadas e versionadas. O Amazon RDS (PostgreSQL) é usado como banco de dados relacional.

- Toda comunicação entre serviços ocorre de forma privada via AWS Private Link, mantendo o tráfego interno dentro da VPC.


---

## 🔒 Segurança e Boas Práticas

- A arquitetura foi projetada com foco em segurança, isolamento de recursos e controle de acesso entre os componentes da solução.

- A autenticação é centralizada no API Gateway, que integra a Lambda Auth para validar tokens JWT antes de permitir o acesso às rotas protegidas. Os tokens são assinados com uma chave armazenada no AWS Secrets Manager.

- As credenciais da AWS são utilizadas diretamente nos pipelines de CI/CD, permitindo que as etapas de build, push e deploy sejam executadas com permissões controladas. Essas credenciais são armazenadas de forma segura em GitHub Secrets, evitando exposição no código-fonte e nos arquivos de configuração.

- A comunicação entre serviços ocorre em sub-redes privadas e protegidas por Security Groups, assegurando que o tráfego interno não transite pela internet pública. Além disso, segredos e variáveis sensíveis — como tokens e senhas — são gerenciados via Secrets Manager, eliminando a necessidade de armazenar informações críticas no repositório.

- No repositório, as branchs protegidas garantem que apenas código revisado e validado seja implantado em produção. As seguintes regras são implementadas nas principais branchs dos repositórios (main)

Configuração do ruleset (base-ruleset-main)

![ruleset-main-branch](https://github.com/FIAP-SOAT-G129/.github/blob/main/branch%20rules.png)

Essas práticas asseguram um equilíbrio entre segurança, controle operacional e agilidade nos deploys, mantendo o ambiente protegido e padronizado em todas as etapas do ciclo de vida da aplicação.

---

## 📊 Diagrama Arquitetural
Abaixo está o diagrama da arquitetura em nuvem que representa o fluxo completo da aplicação, desde o acesso via API até a persistência de dados

![Diagrama da arquitetura Cloud](https://github.com/user-attachments/assets/ac1ec071-7b8e-4b07-b3fa-d5cf38bd51ab)

- 🔗 [Figma do Diagrama](https://www.figma.com/board/C7lP8eyngXCASfusUfbuQT/AWS-Diagram?node-id=8-1823&t=fOcUvV5uzxkjtnI1-1) 

---

## 🔗 Repositórios do Projeto

Você pode acessar o código-fonte completo dessa terceira fase do projeto através dos repositórios no GitHub:

- [➡️ Fast Food - Fase 3](https://github.com/FIAP-SOAT-G129/fastfood-fase3)
- [➡️ Infra Foundation](https://github.com/FIAP-SOAT-G129/infra-foundation-fase3)  
- [➡️ Infra Database](https://github.com/FIAP-SOAT-G129/infra-database-fase3)  
- [➡️ Infra EKS + ECR](https://github.com/FIAP-SOAT-G129/infra-eks-fase3)  
- [➡️ API Gateway + Lambda](https://github.com/FIAP-SOAT-G129/infra-apigateway-lambda)  

---

## 🎥 Vídeo de Apresentação

Neste vídeo demonstrativo, apresentamos a solução desenvolvida para a lanchonete, com foco na **arquitetura limpa**, além de destacar o funcionamento da API e a infraestrutura moderna adotada para garantir **escalabilidade, resiliência e manutenção eficiente**.

O vídeo evidencia como o sistema responde sob demanda crescente, mostra o funcionamento dos principais **endpoints REST**, e detalha a **execução da aplicação utilizando Kubernetes (K8s)** com suporte a recursos como autoescalonamento, balanceamento de carga e configuração segura por meio de Helm Charts.

Além disso, é apresentada a integração com o serviço de pagamento **Mercado Pago**, destacando a implementação do **webhook** responsável por receber e processar notificações de status de pagamento em tempo real.

### 🔧 Conteúdo Demonstrado

- Visão geral da arquitetura limpa e hexagonal aplicada ao projeto
- Funcionamento e testes dos principais endpoints REST da API
- Execução e gerenciamento da aplicação via **Kubernetes**, com Helm para provisionamento
- Estratégias de autoescalonamento, balanceamento de carga e persistência de dados
- Integração com o Mercado Pago via webhook de notificação de pagamento

### ▶️ Assista ao vídeo

Neste vídeo demonstrativo, apresentamos a evolução da solução desenvolvida para a lanchonete na Fase 3, destacando a migração para uma arquitetura híbrida que combina serviços serverless com containers gerenciados, além de uma infraestrutura como código totalmente automatizada e escalável na AWS.

O vídeo evidencia como o sistema evoluiu para uma arquitetura mais robusta e enterprise-ready, demonstrando a integração entre API Gateway, AWS Lambda, Amazon EKS e RDS, com foco em alta disponibilidade, segurança e governança de infraestrutura.

Além disso, é apresentada a implementação de autenticação JWT via Lambda, provisionamento automatizado via Terraform e pipelines CI/CD para garantir qualidade e rastreabilidade em todas as mudanças de infraestrutura.

## 🔧 Conteúdo Demonstrado
Arquitetura Serverless e Containerizada:

Implementação de API Gateway como ponto de entrada unificado
Funções Lambda para autenticação e login com JWT
Amazon EKS para orquestração da aplicação Java Spring Boot
Amazon ECR para registry de imagens Docker
Infraestrutura como Código:

Terraform modularizado para provisionamento de toda infraestrutura AWS
Quatro módulos independentes: Foundation (VPC/Redes), Database (RDS), EKS/ECR e API Gateway/Lambda
Backend remoto S3 para gerenciamento de estado distribuído
Segurança e Governança:

AWS Secrets Manager para gestão segura de credenciais e chaves JWT
Security Groups dedicados para cada camada da aplicação
VPC Link para comunicação segura entre API Gateway e EKS via Network Load Balancer
Automação e CI/CD:

Pipelines GitHub Actions para validação, planejamento e aplicação da infraestrutura
Helm Charts para deployment automatizado no Kubernetes
Autoescalonamento baseado em CPU e memória via HPA (Horizontal Pod Autoscaler)
Integração e Conectividade:

Network Load Balancer para distribuição de tráfego no EKS
Integração entre serviços serverless (Lambda) e containerizados (EKS)
Endpoints públicos e privados com controle de acesso via JWT

[![Clique para assistir ao vídeo](https://img.youtube.com/vi/N4QN3SHbjPA/mqdefault.jpg)](https://www.youtube.com/watch?v=N4QN3SHbjPA)