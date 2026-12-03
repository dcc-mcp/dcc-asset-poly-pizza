---
name: poly-pizza-assets
description: Search and download Poly Pizza low-poly GLB models as AssetDescriptors for any DCC adapter.
license: MIT
compatibility: "dcc-mcp-core 0.19.90+, Python 3.7+"
metadata:
  dcc-mcp:
    version: v0.1.0
    dcc: python
    layer: domain
    tags:
      - asset
      - poly-pizza
      - low-poly
      - 3d-models
      - glb
      - download
    search-hint: "poly pizza low poly model asset glb cc0 cc-by search download"
    produces: [asset_descriptor]
    tools: tools.yaml
---

# Poly Pizza Assets

Use this DCC-neutral provider to discover and acquire low-poly GLB models from
Poly Pizza's published API. Set `POLY_PIZZA_API_KEY` in the gateway process.
Never request or place the token in tool arguments, prompts, logs, or results.

Call `search_poly_pizza_models`, inspect each result's license and creator, then
call `download_poly_pizza_model`. The download tool checks model metadata,
glTF magic bytes, and the `max_bytes` limit, then writes a receipt and returns
an `asset_descriptor`. These checks do not fully validate GLB structure or
compare the downloaded size with Content-Length; the recorded SHA-256 is not
checked against an independent expected digest. The asset and receipt are
replaced individually with `os.replace`, not as an atomic pair; a receipt
replacement failure can leave the asset already replaced.

Pass the descriptor to the chosen DCC adapter's import tool. This skill does not
import files or modify a scene.

Missing or unrecognized license metadata and CC-BY records without a creator
are rejected. The current prefix-based parser can label CC-BY-NC or CC-BY-SA
as CC-BY-4.0. Verify the license and terms on the original model page before
use; the descriptor and receipt do not establish license provenance.

