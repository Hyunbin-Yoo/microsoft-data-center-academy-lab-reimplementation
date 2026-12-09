# v5.1a (GNS3) vs v5.1b (containerlab)

Both implementations build the same [v5.0 specification](../diagrams/v5.0.png). This comparison is meant to justify, or reject, moving from GNS3 to containerlab with measurements instead of impressions.

## Known biases

- **Familiarity favours GNS3.** I used GNS3 throughout my CCNA study; containerlab is new to me.
- **Build order favours containerlab.** v5.1a is built first, so the design problems will already be solved when v5.1b is built.
- **The assistant setup differs.** v5.1a is built with Claude in the Claude app, v5.1b with Claude Code in the terminal.

Because of the build-order effect, **first-build time is not compared.** It is recorded in the [journal](journal.md) as context only.

## Predictions

Written before building v5.1a.

| Criterion | GNS3 | containerlab |
|---|---|---|
| Redeploy from the repo | | |
| Change: add one server | | |
| Fault: break one Po10 member | | |
| Reproducibility by someone else | | |
| Change tracking (`git diff`) | | |
| Idle RAM and CPU | | |
| Debugging (capture, console, link state) | | |
| Documentation generated vs drawn | | |

## Standard tasks

Run in both tools **after both builds exist**, so neither benefits from learning the design.

1. **Redeploy from the repo.** Delete everything, rebuild from what is committed, and time it until the claims pass again.
2. **Add a server.** Add one more server on VLAN 100, using a spare port, from start to a working `ping` to its gateway.
3. **Break a link.** Disconnect one Po10 member, and time how long it takes to see what happened and why.

## Results

| Criterion | GNS3 | containerlab | Notes |
|---|---|---|---|
| Redeploy from the repo | | | |
| Add a server | | | |
| Break a link | | | |
| Reproducibility by someone else | | | |
| Change tracking (`git diff`) | | | |
| Idle RAM and CPU | | | |
| Debugging | | | |
| Documentation generated vs drawn | | | |

## Conclusion

To be written after both builds and all three tasks.
