# Money rewards

Optional. Expeditions can pay into **CobbleDollars** or **Impactor** 5.3.5, never both. Impactor only needs to be
on the server.

Settings are in the `pokeDollars` section of `config/cobblemon_expeditions.json`:

| Setting | Default | What it does |
| --- | --- | --- |
| `enabled` | `true` | `false` turns money rewards off |
| `provider` | `auto` | `auto` (CobbleDollars if installed, else Impactor), `cobbledollars`, `impactor` or `none` |
| `scale` | `1.0` | Multiplies every payout: `0.01` turns a 45000 boss reward into 450 |
| `impactorCurrency` | empty | The Impactor currency, such as `impactor:dollars`; empty uses the primary one |
| `failMultiplier` | `0` | Share of the money paid on a Fail |
| `partialMultiplier` | `0.5` | Share paid on a Partial |
| `successMultiplier` | `1` | Share paid on a Success |
| `greatMultiplier` | `1.5` | Share paid on a Great |

The payout is the expedition's `poke_dollars`, times the result's share, times `scale`, rounded down. A wrong value
or a missing mod pays nothing and logs a warning at startup.
