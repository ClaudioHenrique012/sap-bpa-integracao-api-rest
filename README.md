# Integração BPA + API REST

Integração entre SAP Build Process Automation e uma API REST
externa, com chamada dinâmica por ID.

> **Nota honesta:** a API usada foi criada no MockAPI.io,
> para fins de laboratório. Este repositório é a documentação
> do fluxo, com prints, em `docs/`.

## Fluxo

1. Trigger Form inicia o processo
2. Componente Call REST Web Service faz a chamada GET,
   com o ID informado no formulário
3. A chamada usa uma Destination HTTP configurada
   no BTP Cockpit
4. O retorno é usado no fluxo e a instância é acompanhada
   no monitoramento do BPA

## Origem

Desafio do GAB e da Lab2Learn, no programa StartSAP.

## O que está em `docs/`

Apresentação original em PDF, com prints da API no MockAPI.io,
da Destination, do fluxo e do monitoramento.

## Tecnologias

SAP Build Process Automation, API REST, MockAPI.io,
Destination HTTP, BTP Cockpit
