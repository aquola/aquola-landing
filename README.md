# aquola-landing

  Temporary landing page for [aquola](https://github.com/aquola), served at `aquola.app` while v0.1 of the main app is in development. Single static HTML page, nginx in a Docker container, behind a Pangolin tunnel. Retires when v0.1 ships.

  > Unlimited tanks, parameters, and history. No subscription, no paywall, no cloud account required.

  ## Run

  ```bash
  docker compose up -d
  ```

  The container exposes port 80 (plain HTTP — Pangolin terminates TLS upstream).

  ## License

  [AGPL-3.0-only](./LICENSE).

