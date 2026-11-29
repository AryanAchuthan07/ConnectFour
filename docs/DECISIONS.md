# Decisions and trade-offs

The aim was a small game that feels finished, with a clean, tested codebase, rather than a bigger one that's half built.

## Main decisions

| Decision | Why | Trade-off |
| --- | --- | --- |
| The server decides every move | The rules can't be bypassed from the browser | A piece appears only once the server accepts it |
| Each move is one transaction that locks the game | Two moves sent together can't both be saved | Moves in one game happen one at a time, which suits a turn-based game |
| Postgres with plain JDBC, no Hibernate | Two simple tables, with the row lock easy to see | SQL and row mapping are written by hand |
| No routing or state-management library | The app has only two screens | The small router is our own code |
| kind with plain Kubernetes manifests | One command runs the whole app locally | Needs Docker, and isn't a production setup |
| `make up` always starts a new cluster | It behaves like a first run on a new computer | It erases saved games |
| The backend's liveness check ignores the database; its readiness check includes it | A database outage doesn't restart healthy backends | A backend with stuck database connections stops getting traffic but isn't restarted |
| Phones on the same network can connect | Makes it easy to play from another device | No accounts or HTTPS, so use it only on a trusted network |

## What I'd do next

- Online play between two devices in real time.
- Accounts, game history and replays.
- A computer opponent.
- Automated browser tests that run on every push.
- Testing on Windows (WSL2), Intel hardware and a brand-new Mac.
- Before real deployment: HTTPS, access control, real secrets and a safer database setup.

## Known limitations

- There's only one database and one frontend copy, so restarting either briefly interrupts the game.
- On very small sideways screens, the bottom of the board needs scrolling.
- Some malformed or oversized requests get a web server error page instead of the app's usual error response.
- Very heavy traffic, far beyond two players, can cause temporary errors.
