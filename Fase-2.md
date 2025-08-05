# 2️⃣ Entrega Fase 2

## 🧠 Padrão Arquitetural

Atualizamos o projeto para adotar a **Arquitetura Limpa (Clean Architecture)** combinada com os princípios da **Arquitetura Hexagonal (Ports and Adapters)** aplicada na primeira fase. O objetivo é garantir uma separação clara de responsabilidades, manter o núcleo de negócio isolado de implementações externas e facilitar a escalabilidade, testabilidade e manutenção do sistema.

**Estrutura de Pastas Geral**

```
core/
external/
```

- `core/`: Contém toda a **regra de negócio pura**, interfaces de entrada/saída, e casos de uso.
- `external/`: Contém as implementações concretas de frameworks, banco de dados, APIs REST e outros detalhes periféricos.

`core/` – Camada Central da Aplicação

Aqui estão os elementos essenciais do domínio e da lógica de negócio, totalmente desacoplados de frameworks e tecnologias externas.

`adapter/in/` – Adaptadores de Entrada

- **Função**: Permitem que o mundo externo acesse a aplicação.
- **Responsáveis por**: Receber requisições e traduzi-las para ações internas.

```
adapter/
└── in/
    ├── controllers/
    │   ├── interfaces
    │   └── impls
    └── dtos/
```

`adapter/out/` – Adaptadores de Saída

- **Função**: Permitem que a aplicação se comunique com o mundo externo (DB, APIs, UI).
- **Responsáveis por**: Implementar interfaces definidas pelo domínio para persistência, comunicação externa, etc.

```
adapter/
└── out/
    ├── datasources/
    ├── gateways/
    ├── presenters/
    └── mappers/
```

`application/usecases/` – Casos de Uso

- **Função**: Coordena a lógica de negócio com base em regras da aplicação.

```
application/
└── usecases/
    ├── interfaces
    └── impls
```

`domains/` – Regra de Negócio

- **Função**: Contém o **coração do sistema**: entidades de domínio, regras e validações.

```
domains/
├── entities
├── enums
└── exceptions
```

`external/` – Implementações externas (infraestrutura)

Contém tudo o que está fora da lógica central do sistema: frameworks, persistência, controladores REST, etc.

`api/` – Camada Web/API

- **Advices**: Tratamento global de exceções (ex: `@ControllerAdvice`)
- **REST Controllers**: Implementações reais de endpoints REST, geralmente chamam os controladores do `core`.

```
external/
└── api/
    ├── advices/       → Exceções HTTP e validações
    ├── controllers/   → Controllers REST com endpoints reais da aplicação
    └── dto/           → Objetos de Transferência Externos utilizados para requisições REST.
```

`entities/` – Entidades de Persistência

- Representações das entidades de domínio para uso com frameworks como JPA/Hibernate.

`repositories/` – Implementações de persistência

- Definição das interfaces JPA.
- Repositórios concretos que implementam os `datasources` definidos no `core` e utilizam do JPA.

`mappers/` – Conversores externos

- Traduzem entre DTOs do domínio (`core/adapter/in/dtos`) e entidades de persistência (`external/entities`)

`client/` – Clientes HTTP externos

- Interfaces que se comunicam com APIs externas usando ferramentas como Feign.
- Contêm contratos para endpoints de serviços terceiros (ex: Mercado Pago, Stripe, etc).
- Isolam a lógica de consumo de serviços externos do restante da aplicação.

`provider/` – Implementações de provedores externos

- Adaptam as chamadas feitas pelos clients externos aos formatos e contratos usados internamente.
- Implementam interfaces de datasource definidos no core, encapsulando a lógica de integração.
- Responsáveis por converter dados externos em DTOs internos com uso de mappers.

`config/` – Configurações de infraestrutura

- Contém configurações globais da aplicação, como interceptadores, beans e propriedades externas.
- Utilizada para definir comportamentos específicos de bibliotecas como Feign, Spring, etc.

### 🔄 Fluxo da Arquitetura

```
[ REST Controller (external/api) ]
         ↓
[ Controller (core/adapter/in) ]
         ↓
[ Gateway (core/adapter/out) ]
         ↓
[ Use Case (core/application/usecases) ]
         ↓
[ Resposta é retornada ao Controller ]
         ↓
[ Presenter (core/adapter/out) ]
         ↓
[ Resposta é retornada ao REST Controller ]
```

### 🎯 Vantagens desta Arquitetura

- ✅ Domínio isolado e testável
- ✅ Baixo acoplamento entre camadas
- ✅ Fácil de trocar frameworks, banco de dados, ou APIs
- ✅ Alta manutenibilidade e escalabilidade


## 🧩 Situação Problema

Com o sucesso crescente da lanchonete e sua recente expansão, o volume de clientes atendidos diariamente aumentou significativamente — especialmente em horários de pico e durante ações promocionais. Essa alta demanda tem gerado um número expressivo de requisições simultâneas à aplicação, como pedidos sendo feitos via totens de autoatendimento, atualizações de status dos pedidos pela cozinha, e acessos administrativos para gestão de produtos e acompanhamento em tempo real.

Apesar de a aplicação ter sido desenvolvida utilizando alguns padrões arquiteturais, surgiram gargalos de performance e instabilidade em momentos críticos, como:

- ⚠️ Lentidão no processamento de pedidos simultâneos;
- ⚠️ Falhas momentâneas no envio dos pedidos para a cozinha;
- ⚠️ Interface travando ou apresentando mensagens de erro durante a finalização do pagamento;
- ⚠️ Dificuldade de escalar a aplicação manualmente para suportar campanhas promocionais.

Esses problemas impactavam diretamente a experiência do cliente, comprometendo o tempo de espera, a confiabilidade do sistema e, consequentemente, a imagem da lanchonete.

## 🚀 Solução com Kubernetes (K8s)

Para resolver esses desafios e garantir que o sistema continue performando bem mesmo sob alta carga, foi adotado o **Kubernetes (K8s)** como plataforma de orquestração de contêineres. 

Os principais recursos utilizados foram:

- **Autoescalonamento Horizontal (HPA)**: permite ajustar automaticamente o número de instâncias da aplicação conforme a demanda, garantindo estabilidade nos horários de pico.

- **ConfigMaps e Secrets**: facilitam o gerenciamento seguro de configurações e dados sensíveis, como integrações com gateways de pagamento.

- **Load Balancer**: distribui o tráfego de forma eficiente entre as instâncias da aplicação, assegurando uma experiência fluida para o usuário.

- **Volumes Persistentes e StatefulSets**: garantem a integridade e persistência dos dados no banco PostgreSQL, mesmo durante reinicializações ou atualizações da aplicação.

### 📊 Diagrama K8s

Abaixo está o diagrama que representa visualmente a arquitetura da aplicação implantada no Kubernetes. Ele ilustra os principais componentes e suas interações entre outros recursos utilizados.

[➡️ Acessar o diagrama no Figma](https://www.figma.com/board/JkW302IMIlk5SkB34vFXzW/Diagrama-Arch-K8s?node-id=0-1&t=CZ0CqrNbjJSmFjqu-1)

> O diagrama serve como apoio para entender como a infraestrutura está organizada e como a aplicação é orquestrada para garantir escalabilidade, resiliência e desempenho sob alta carga.

## 🪝 Implementação de Webhook

A integração com o Mercado Pago permite que o sistema da lanchonete seja notificado, em tempo real, sobre mudanças no status dos pagamentos realizados pelos clientes.

Sempre que um pagamento sofre uma atualização, o Mercado Pago envia uma notificação HTTP para o endpoint:

**`POST /v1/payments/webhook`**

Esse endpoint executa os seguintes passos:

1. **Recebe o ID do pagamento** através do corpo da notificação enviada pelo Mercado Pago;
2. **Consulta o status atual** da transação via chamada à API do Mercado Pago (`GET /merchant_orders/{id}`);
3. **Verifica se o pagamento foi aprovado**;
4. Se aprovado:
   - Atualiza o status do **pagamento para "confirmado"** no sistema interno;
   - Atualiza o status do **pedido correspondente para "preparando"**, liberando-o para a cozinha ou produção.

Esse fluxo garante que o sistema reaja corretamente às notificações, mantendo a consistência entre o status do pagamento e o andamento do pedido, sem depender de ações manuais ou polling constante.

## 🔗 Repositório do Projeto

Você pode acessar o código-fonte completo dessa segunda fase do projeto através do repositório no GitHub:

[➡️ Acessar repositório no GitHub](https://github.com/FIAP-SOAT-G129/fastfood-fase2)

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

[![Clique para assistir ao vídeo](https://img.youtube.com/vi/Rupph6fTEhI/mqdefault.jpg)](https://www.youtube.com/watch?v=Rupph6fTEhI)
