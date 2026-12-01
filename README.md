# CruiseReservation

Elixir umbrella app for cruise reservations. The domain language is Portuguese: reserva, bilhete, pagamento, itinerario, assinante, promocoes.

## Architecture

- Umbrella layout at apps/. Services share deps and config from the root.
- Runtime ports:
  - UI (front LiveView): http://localhost:4000
  - ms_reserva HTTP API (Plug.Router): http://localhost:4001

Apps and roles (Portuguese terms kept):
- apps/front: Phoenix LiveView UI para criar reserva, listar reservas e gerenciar assinante; consome ms_reserva via HTTP (Tesla).
- apps/ms_reserva: GenServer + HTTP API para itinerario e reserva; expõe rotas GET /itinerarios/disponiveis, POST /itinerarios/reserva, GET /reservas, GET /reservas/:id.
- apps/ms_pagamento: serviço AMQP que processa pagamento de uma reserva e emite eventos de aprovação/recusa.
- apps/ms_bilhete: serviço AMQP que gera o bilhete após pagamento aprovado; suporta obter_bilhete/1.
- apps/ms_marketing: serviço AMQP que publica promocoes por destino e mantém a exchange dedicada.
- apps/ms_subscriber: serviço AMQP que se inscreve em destinos e consome promocoes, imprimindo cada promocao.

Per-app READMEs:
- apps/front/README.md
- apps/ms_reserva/README.md
- apps/ms_pagamento/README.md
- apps/ms_bilhete/README.md
- apps/ms_marketing/README.md
- apps/ms_subscriber/README.md

## Messaging

- RabbitMQ via biblioteca amqp. Serviços conectam com AMQP.Connection.open() (configuração padrão).
- Exchange cruzeiros (direct) com routing keys: reserva-criada, pagamento-aprovado, pagamento-recusado, bilhete-gerado.
  - Fluxo:
    - ms_reserva publica reserva-criada.
    - ms_pagamento consome reserva-criada e publica pagamento-aprovado ou pagamento-recusado.
    - ms_bilhete consome pagamento-aprovado e publica bilhete-gerado.
    - ms_reserva consome pagamento-aprovado, pagamento-recusado e bilhete-gerado.
  - ms_reserva também liga a sua própria fila pagamento-aprovado_ms_reserva à routing key pagamento-aprovado, para que ele e ms_bilhete recebam uma cópia.
- Exchange promocoes (direct), mantida por ms_marketing.
  - Filas: promocoes-<destino em lowercase> (ex.: promocoes-caribe).
  - A routing key é igual ao nome da fila.
  - ms_subscriber consome conforme as inscrições de destino.
- Segurança: ms_pagamento assina suas mensagens; consumidores verificam a assinatura. As chaves ficam nas configs dos serviços. Não inclua chaves ou segredos na documentação.

## Setup/Run

RabbitMQ deve estar no ar primeiro (guest/guest, portas 5672 e 15672):

    docker compose up -d rabbitmq

Instalar dependências na raiz:

    mix deps.get

Executar o setup do front (alias definido em apps/front/mix.exs):

    cd apps/front && mix setup

Subir tudo a partir da raiz:

    iex -S mix phx.server

- UI: http://localhost:4000
- API ms_reserva: http://localhost:4001

## Tests and checks

- Rodar testes na raiz ou por app:
  - mix test
  - cd apps/<app> && mix test
- Formatação: mix format
- Warnings as errors: mix compile --warnings-as-errors
- Observações:
  - Alguns testes gerados em apps/ms_* ainda se referem a hello/0 (removido) e falham atualmente.
  - Os serviços conectam ao RabbitMQ na inicialização; mantenha o RabbitMQ rodando para mix test e iex -S mix
