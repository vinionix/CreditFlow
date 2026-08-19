# CreditFlow

Projeto de backend idealizado para estudar um fluxo relacionado a análise/gestão de crédito.

## Estado atual

O repositório ainda **não contém evidência suficiente de implementação** para apresentar com segurança uma stack completa, endpoints, banco de dados ou arquitetura em camadas como funcionalidades já prontas.

Por isso, este README separa claramente a ideia do projeto do que ainda precisa ser implementado.

## Objetivo

Transformar um domínio de crédito em uma aplicação backend com regras explícitas e testáveis.

Possíveis conceitos de domínio incluem:

- cliente/solicitante;
- solicitação de crédito;
- valor solicitado;
- status da análise;
- validações;
- decisão;
- motivo da decisão;
- timestamps/auditoria.

A modelagem final deve nascer do código e dos testes, não apenas da documentação.

## Roadmap técnico sugerido

```text
modelagem de domínio
       ↓
contratos da API
       ↓
validação
       ↓
regras de negócio
       ↓
persistência
       ↓
migrations
       ↓
testes de integração
       ↓
Docker / ambiente local
```

## Critério para virar projeto de portfólio

Antes de promover o CreditFlow como um backend relevante, o repositório deveria conter:

- código executável;
- stack explicitamente confirmada;
- entidades/modelos;
- endpoints documentados;
- validações;
- banco e migrations;
- exemplos de request/response;
- tratamento de erros;
- testes automatizados;
- instruções reproduzíveis de execução.

## Status

Projeto em fase inicial/placeholder.

Esse status é intencionalmente explícito para evitar que uma descrição forte prometa mais do que o código atualmente prova.

## Posição no portfólio

**Recomendação atual: privado ou arquivado até existir implementação real.**

Quando a aplicação estiver funcional, ela pode voltar a ser pública e se tornar um bom projeto de backend/fintech. Antes disso, um repositório quase vazio tende a reduzir a confiança do recrutador no restante do portfólio.

## Documentação

- [Technical Overview](docs/TECHNICAL_OVERVIEW.md) — separação entre direção do projeto e evidência implementada, roadmap e quality bar para publicação.

## Autor

Projeto de estudos de [Vinícius Fidelis](https://github.com/vinionix).
