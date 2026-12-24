# SeedNode docs

Source for [docs.seednode.ai](https://docs.seednode.ai): the SeedNode whitepaper and the Scoring API reference.

SeedNode Ring turns a wallet's public on-chain history into a reputation score, computed by a published, deterministic formula and anchored as a non-transferable credential. It currently runs on the Base Sepolia testnet.

- Try it: [ring.seednode.ai](https://ring.seednode.ai)
- Website: [seednode.ai](https://seednode.ai)
- Updates: [@SeedNode_AI](https://x.com/SeedNode_AI)

## Editing

Pages are MDX files, and navigation lives in `docs.json`. Every push to `main` is published automatically.

```bash
npx mint@latest dev            # local preview
npx mint@latest broken-links   # check links before pushing
```
