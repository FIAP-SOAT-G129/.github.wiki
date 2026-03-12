# 5️⃣ Entrega Fase 5

## 1. Projeto 👨‍💻

O desafio foi construído como parte do Hackathon SOAT, Fase 5. Ela permite que usuários façam upload de vídeos, acompanhem o andamento do processamento e baixem um arquivo ZIP contendo os frames extraídos do vídeo.
Todo o sistema é dividido em serviços independentes. Cada serviço tem uma função bem definida e se comunica com os demais de forma padronizada. Isso facilita a manutenção, o teste isolado de cada parte e a escalabilidade do sistema como um todo.
Um princípio adotado em todos os serviços é a Arquitetura Hexagonal (também chamada de Ports and Adapters). A ideia central é simples: a lógica de negócio nunca deve depender diretamente de detalhes de infraestrutura, como banco de dados ou serviço de mensagens. Isso garante que mudanças tecnológicas não impactem o núcleo da aplicação.
A stack principal é Java 21 com Spring Boot.

## 2. Repositórios🗂️
O projeto é composto por cinco repositórios, cada um com uma responsabilidade clara.

### 2.1 Auth Service 

* é o guardião do projeto Antes de qualquer usuário interagir com os vídeos, ele precisa se identificar — e é esse serviço que cuida disso. Ele expõe endpoints para cadastro, login e, após a autenticação bem-sucedida, emite um token JWT que o usuário usará nas demais chamadas.tes de qualquer usuário interagir com os vídeos, ele precisa se identificar — e é esse serviço que cuida disso. Ele expõe endpoints para cadastro, login e, após a autenticação bem-sucedida, emite um token JWT que o usuário usará nas demais chamadas.
- [➡️ Hackaton - Auth Service](https://github.com/FIAP-SOAT-G129/hackathon-auth-ms-fase5)

### 2.2 Video Service 

* É o ponto central do fluxo de vídeos. O usuário faz upload por aqui, consulta o status do processamento e, quando tudo estiver pronto, faz o download do ZIP. Por baixo dos panos, ele salva os metadados no banco, usa um cache para responder consultas de status rapidamente e delega o trabalho pesado de processamento para o Worker, via mensageria.
- [➡️ Hackaton - Video Service](https://github.com/FIAP-SOAT-G129/hackathon-video-ms-fase5)

### 2.3 Video Processing Worker

* É o Worker — o serviço que faz o trabalho pesado. Ele fica escutando uma fila no RabbitMQ. Quando um novo pedido de processamento chega, ele pega o vídeo, usa o FFmpeg para extrair os frames e avisa o video-ms que terminou, publicando o resultado em outra fila.
- [➡️ Hackaton - Video Processing Worker](https://github.com/FIAP-SOAT-G129/hackathon-video-processing-worker-fase5)

### 2.4 Storage Lib

É uma biblioteca Java pura — não é um serviço rodando, mas um componente reutilizável que os microserviços importam. Ela centraliza toda a lógica de leitura e escrita de arquivos, com validações de segurança embutidas.
Por que ela existe: sem ela, cada serviço precisaria reimplementar as mesmas regras de acesso a arquivos, incluindo proteções contra ataques como Path Traversal (quando um agente mal-intencionado tenta acessar arquivos fora do diretório permitido). A biblioteca resolve isso uma vez e disponibiliza para todos.

O que ela garante:

* Proteção contra Path Traversal: valida que qualquer operação acontece dentro do diretório base configurado, usando caminhos normalizados e absolutos.
* Entidades ricas: os objetos da biblioteca validam seus próprios dados no momento da criação — não é possível criar um objeto inválido.
* Separação por tipo: vídeos e ZIPs têm espaços de armazenamento distintos, tanto logicamente quanto fisicamente.
* Desacoplamento total: a lógica de negócio não sabe como os arquivos são armazenados de fato — isso é um detalhe da infraestrutura.
- [➡️ Hackaton - Storage Lib](https://github.com/FIAP-SOAT-G129/hackathon-storage-lib-fase5)

### 2.5 Infra 

* É o repositório que une tudo. Ele contém as configurações do Docker Compose para subir o ecossistema completo da plataforma: todos os microserviços, os bancos de dados, o broker de mensagens,Kong, o cache e o API Gateway.
- [➡️ Hackaton - Infra Service](https://github.com/FIAP-SOAT-G129/hackathon-infra-fase5)  
## 3. Arquitetura 📋
Aqui será apresentado a arquitetura do sistema e quais são as peças, por que elas existem separadas e como elas conversam entre si.

### 3.1 A ideia central: cada serviço faz uma coisa só

* A plataforma é construída no modelo de microserviços: em vez de um único sistema monolítico que faz tudo, o projeto é dividido em serviços menores, cada um com uma responsabilidade bem delimitada.

* O custo dessa abordagem é a complexidade de orquestração — é preciso garantir que os serviços consigam se encontrar, se comunicar e lidar bem com falhas uns dos outros. É exatamente para isso que existem o Docker Compose e o Kong API Gateway neste projeto.

### 3.2 O padrão que todos os serviços seguem: Arquitetura Hexagonal

* Independente da função de cada serviço, todos eles foram construídos seguindo o mesmo padrão interno: a Arquitetura Hexagonal, também conhecida como Ports and Adapters.

### 3.3 Como os serviços se comunicam
Os serviços trocam informações de duas formas distintas, escolhidas de acordo com a natureza de cada interação.

**Comunicação síncrona — HTTP via Kong**

* Quando o cliente (um browser, um app ou outra API) precisa de uma resposta imediata, a comunicação é feita via HTTP. Toda requisição externa passa obrigatoriamente pelo Kong API Gateway antes de chegar a qualquer serviço.

**Comunicação assíncrona — Mensageria via RabbitMQ**

* Quando uma operação é demorada ou não precisa de resposta imediata, a comunicação é feita via mensagens no RabbitMQ. Esse é o caso do processamento de vídeos.

## 4. Decisões de Design 📐
Cada escolha aqui foi feita por um motivo. Esta seção explica o raciocínio por trás das principais decisões.
### 4.1 Por que microserviços?
* Dividir o sistema em serviços menores permite que cada parte evolua, escale e falhe de forma independente. Uma sobrecarga no Worker de processamento não afeta a autenticação de novos usuários, por exemplo. Cada serviço pode ser redimensionado conforme a demanda real de cada função.

### 4.2 Por que Arquitetura Hexagonal em todos os serviços?

* Adotar esse padrão de forma consistente garante que a lógica de negócio nunca fique "presa" a um banco de dados específico, um broker ou um framework. Se amanhã o projeto precisar trocar o PostgreSQL por outro banco, a mudança fica isolada na camada de infraestrutura — o domínio não é tocado.

### 4.3 Por que processamento assíncrono com RabbitMQ?

* Extrair frames de um vídeo pode levar tempo. Se o video-ms esperasse o processamento terminar para responder ao usuário, a requisição ficaria aberta por muito tempo — o que é ruim para experiência e para a estabilidade do sistema. Com mensageria assíncrona, o usuário recebe uma confirmação imediata de que o pedido foi recebido e pode consultar o status depois.

### 4.4 Por que Redis para cache de status?

* Utilizamos o Redis para fazer o cache do e-mail do usuário, evitando que o sistema precise consultar o microsserviço de Autenticação toda vez que uma notificação for disparada. Isso reduz o tempo de resposta e evita sobrecarregar o serviço de login com requisições repetitivas, garantindo que o envio de mensagens seja muito mais rápido e independente.

### 4.5 Por que centralizar a segurança no Kong?

* Delegar a validação de JWT ao Kong significa que os microserviços internos não precisam saber nada sobre segurança — eles recebem apenas requisições já autorizadas. Isso simplifica o código dos serviços, centraliza a política de acesso em um único lugar e facilita auditorias e mudanças nas regras de segurança.

### 4.6 Por que a storage-lib como biblioteca separada?

* Lógica de acesso a arquivos tem nuances de segurança importantes. Centralizar isso em uma biblioteca garante que todos os serviços que manipulam arquivos sigam as mesmas regras — sem duplicação de código e sem risco de um serviço esquecer de validar algo crítico.

## 5. Fluxograma Visual 🖼️
![Diagrama Relacional e Estrutural do Banco de Dados](https://github.com/FIAP-SOAT-G129/.github/blob/main/hackaton_diagram.png)

## 6. Vídeo de Apresentação 🎥

### Assista ao vídeo ▶️ 

[![Clique para assistir ao vídeo](https://i9.ytimg.com/vi_webp/CnAqwdEMlbw/mq1.webp?sqp=COjQys0G-oaymwEmCMACELQB8quKqQMa8AEB-AH-CYAC0AWKAgwIABABGF8gXyhfMA8=&rs=AOn4CLC3LYgGttdsoPW7YbPBX9dCFEojUA)](https://youtu.be/CnAqwdEMlbw)  

