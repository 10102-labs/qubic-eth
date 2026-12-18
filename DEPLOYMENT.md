# Deployment

This site auto-deploys to IPFS and updates the `qubic.eth` ENS contenthash on every push to `main` via [Omnipin](https://github.com/omnipin/omnipin).

## Setup

The deploy wallet must already be approved on the ENS Public Resolver 3 (one-time setup, shared across all 10102 ENS site repos — see `tokenpot-eth/DEPLOYMENT.md` for the original setApprovalForAll instructions).

Fast path to configure this repo's secrets (uses the shared local `~/DevMac/claude-config/secrets/ens-deploy.env`):

```bash
~/DevMac/claude-config/scripts/setup-ens-site-secrets.sh 10102-labs/qubic-eth qubic.eth
```

That sets:
- Variable: `OMNIPIN_ENS = qubic.eth`
- Secrets: `OMNIPIN_PK`, `OMNIPIN_PINATA_TOKEN`, `OMNIPIN_LIGHTHOUSE_TOKEN`, `OMNIPIN_4EVERLAND_TOKEN`

## Trigger deploy

Push to `main`, or run the workflow manually from Actions. The workflow:

1. Pins `./public/` to Pinata + Lighthouse + 4everland
2. Calls `setContenthash` on `qubic.eth`'s ENS resolver

Both steps run through `.github/scripts/omnipin-deploy.sh`, which fails the job unless the contenthash transaction is confirmed. Every 10102 site signs with the same deploy wallet, so two sites deploying at the same moment can sign the same nonce and one transaction is dropped. The script sends again only when the dropped transaction can no longer be mined, and never while it may still be pending.

## Verify

- The run log ends with `Transaction succeeded`
- `https://qubic.eth.limo` (the `x-ipfs-roots` response header equals the `Root CID` in the run log)
- Direct IPFS via the CID in workflow logs

5-15 min for ENS gateway cache to refresh.
