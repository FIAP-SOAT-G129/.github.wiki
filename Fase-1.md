# 1️⃣ Entrega Fase 1

## 📖 Dicionário de linguagem Ubíqua
Linguagem ubíqua é um vocabulário comum e claro, criado em conjunto com o time, que representa o domínio do negócio e será usado em todo o projeto.

|Palavras| Significado |
|--|--|
| Cliente | Pessoa que acessa o sistema, realiza pedidos e efetua pagamentos pelos produtos.|
| Cozinha | Área onde os pedidos são preparados. No sistema, representa o local que recebe os detalhes do pedido e atualiza seu status conforme a produção avança. |
| Sistema | Conjunto integrado de componentes (softwares, interfaces, banco de dados) que automatizam e controlam os processos operacionais da lanchonete, desde o acesso do cliente até a entrega do pedido. |
| Mercado Pago | Sistema externo responsável por gerenciar os processos de pagamento da aplicação. |
| Produtos | Itens disponíveis para compra no cardápio, como lanches, acompanhamentos, bebidas e sobremesas. |
| Carrinho | Espaço virtual onde os produtos escolhidos pelo cliente são armazenados antes da finalização do pedido. |
| Identificação | Processo em que o cliente informa dados básicos (como CPF) para ser reconhecido pelo sistema. |
| Cadastro | Registro de informações do cliente, como nome, email, cpf e senha, necessário para compras e acompanhamento de pedidos. |
| Pagamento | Etapa em que o cliente realiza o pagamento via QR Code gerado pelo Mercado Pago (sistema externo) e conclui a compra. |
| Pedido | Conjunto de itens selecionados pelo cliente, com informações dos produtos e status. É enviado para a cozinha após a confirmação do pagamento. |
| Status do Pedido | Indicação do andamento do pedido, como: **Recebido**, **Em preparo**, **Pronto para retirada**, **Finalizado**. |

## 🗺️ Mapeamento de domínios

**Domínio Principal**  
Pedidos - Criação e gerenciamento do fluxo de pedidos junto ao controle de status e fila de preparação.  
  
**Subdomínios de Suporte**
- Produtos (listar, criar, editar, remover, categorizar)  
- Cadastro (cliente e administrador)  
- Campanhas promocionais  
  
**Subdomínios Genéricos**
- Pagamento: Integração com gateway de pagamento (Mercado Pago)  
- Autenticação e Autorização  
- Notificação: Alertas de status do pedido

## ⚡ DDD - Event Storming

Realizamos a dinâmica de Event Storming e construimos no *FigJam* o passo a passo das definições:  [Event Storming](https://www.figma.com/board/28btebardkJyuiyZxriKTn/Event-Storming?node-id=0-1&t=JRxRxp3Oqs0ju6Uk-1)

No board é possível verificar que organizamos por fases e definimos também os agregados e contextos delimitados.

## 🔗 Repositório do Projeto

Você pode acessar o código-fonte completo dessa primeria fase do projeto através do repositório no GitHub:

[➡️ Acessar repositório no GitHub](https://github.com/FIAP-SOAT-G129/fastfood-fase1)

## 🎥 Vídeo de Apresentação

A seguir, apresentamos um vídeo demonstrativo da execução da aplicação e do banco de dados utilizando **Docker Compose**. O objetivo é mostrar os passos necessários para subir a aplicação de forma completa, assim como informações relevantes sobre o funcionamento geral do projeto.

### 🔧 Conteúdo Demonstrado

- Apresentação do Domain Storytelling e Event Storming
- Estrutura do projeto
- Como executar o projeto via Docker Compose
- Teste de endpoints básicos via Postman ou navegador

### ▶️ Assista ao vídeo

[![Clique para assistir ao vídeo](https://img.youtube.com/vi/Rupph6fTEhI/mqdefault.jpg)](https://www.youtube.com/watch?v=Rupph6fTEhI)
