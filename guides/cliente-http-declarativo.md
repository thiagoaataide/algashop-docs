# Guia: cliente HTTP declarativo no Spring

## Mapa mental

```text
Domínio
  └─ ProductCatalogService
       └─ ProductCatalogServiceHttpImpl
            ├─ chama ProductCatalogAPIClient
            └─ converte ProductResponse → Product

Infraestrutura HTTP
  ├─ ProductCatalogAPIClient: descreve endpoint e parâmetros
  ├─ ProductAPICatalogConfig: cria o proxy HTTP e define a URL base
  └─ ProductResponse: representa o JSON externo
```

## Quando esse padrão cabe

Use-o quando um módulo precisa consumir uma API HTTP externa, especialmente quando:

- a chamada é relativamente direta e baseada em endpoints REST;
- a aplicação usa Spring e pode centralizar a URL por configuração;
- o domínio não deve conhecer HTTP, JSON, URLs ou classes do Spring;
- a resposta externa precisa ser convertida para um modelo interno;
- testes precisam substituir a implementação real por uma fake ou mock.

## Responsabilidade de cada peça

### `ProductCatalogAPIClient`

Declara o contrato HTTP com `@GetExchange`, `@PostExchange` etc. Não deve conter regra de negócio.

### Classe `@Configuration`

Cria o cliente durante a inicialização da aplicação. Configura `RestClient`, URL base, adaptador e proxy. Não é executada novamente a cada chamada.

### Serviço de infraestrutura

Implementa o contrato do domínio, chama o cliente HTTP e traduz a resposta externa para objetos internos. É o ponto adequado para tratar conversão e detalhes da integração.

### DTO de resposta

Representa o formato recebido da API. Deve permanecer na infraestrutura, porque o contrato externo pode mudar sem obrigar o domínio a mudar.

## Fluxo de execução

1. O Spring inicializa a classe `@Configuration`.
2. O método `@Bean` cria a implementação dinâmica de `ProductCatalogAPIClient`.
3. O Spring injeta esse bean em `ProductCatalogServiceHttpImpl`.
4. O caso de uso chama `ProductCatalogService`.
5. O serviço chama o método do cliente.
6. O proxy realiza a requisição HTTP e desserializa o JSON.
7. O serviço converte o DTO externo para o modelo do domínio.

## Condições ideais

- URL base definida em configuração externa, por exemplo `application.yml`.
- Contrato da API conhecido e estável o suficiente para ser modelado em uma interface.
- DTOs separados dos objetos do domínio.
- Tratamento explícito para erros HTTP, timeouts e respostas inexistentes.
- Testes do serviço usando mock/fake do cliente, sem depender da API real.
- Autenticação, headers, observabilidade e políticas de retry configurados conforme a necessidade da integração.

## Quando evitar ou reavaliar

Reavalie o padrão quando houver streaming, protocolos que não sejam HTTP, fluxo muito complexo de múltiplas chamadas, necessidade de controle fino sobre cada etapa da requisição ou comportamento fortemente assíncrono. Nesses casos, um cliente mais explícito pode ser mais adequado.

## Checklist rápido

- [ ] Existe um contrato interno que o domínio realmente precisa?
- [ ] O cliente HTTP está separado do serviço de domínio/aplicação?
- [ ] A URL vem de configuração, e não está fixa no código?
- [ ] O DTO externo está separado do modelo interno?
- [ ] O serviço traduz tipos e trata ausência/erros?
- [ ] Há testes sem depender da API externa?
- [ ] Timeouts, autenticação e logs foram considerados?

## Regra para lembrar

> A interface declara como falar com a API; o `@Configuration` cria o executor; o serviço adapta a API ao domínio.
