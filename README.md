# CruiseReservation

CruiseReservation is an Elixir umbrella app for booking cruises. Creating a `reserva` starts `pagamento` processing. Once the `pagamento` is approved, `ms_bilhete` generates a `bilhete` and `ms_reserva` attaches it to the `reserva`.

## Requirements

- Elixir 1.18 or newer in the 1.x series
- Docker with Compose

## Install and run

Run these commands from the repository root. RabbitMQ starts first. The frontend setup runs in a subshell so the umbrella starts from the root.

```sh
docker compose up -d rabbitmq
mix deps.get
(cd apps/front && mix setup)
iex -S mix phx.server
```

## Check the app

- Open <http://localhost:4000/> to see the cruise reservation home page.
- Open <http://localhost:4001/reservas> to see the reservas listing. Before you create a reserva, the API returns `{"reservas":{}}`.

```sh
curl --fail http://localhost:4001/reservas
```
