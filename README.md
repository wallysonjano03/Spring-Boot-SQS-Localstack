# Spring-Boot-SQS-Localstack

Integração **Spring Boot** com **Amazon SQS** usando **LocalStack** para desenvolver e validar filas localmente, sem depender de conta AWS real no dia a dia.

## Problema

Integrar filas SQS cedo no ciclo, com feedback rápido e ambiente reproduzível.

## Abordagem

- App Spring Boot produtora/consumidora de mensagens SQS
- LocalStack para emular o serviço AWS em desenvolvimento
- Configuração clara para subir, publicar e consumir mensagens

## Stack

Java · Spring Boot · AWS SQS · LocalStack · Docker (quando aplicável)

## Autor

[James Jano](https://github.com/wallysonjano03) · [Portfólio](https://wallysonjano03.github.io/portfolio/)
