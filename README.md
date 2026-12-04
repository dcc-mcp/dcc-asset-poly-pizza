# DCC-MCP Poly Pizza Assets

Cross-DCC skill for searching and downloading low-poly models through Poly
Pizza's published API. It downloads a GLB payload and returns a validated,
portable `AssetDescriptor`; it never modifies a DCC scene.

## Install

Runtime execution requires `dcc-mcp-core` 0.22.2 or newer and a free Poly
Pizza API key from <https://poly.pizza/settings/api>.
The examples use `dccmcp` from a current [DCC MCP CLI release](https://github.com/dcc-mcp/dcc-mcp-cli).
Older CLI installations may provide only the `dcc-mcp-cli` compatibility
command; the Core runtime version does not determine the installed CLI version.
Python 3.7 compatibility is retained in the organization's Core line through
2026-12-31; this skill keeps syntax compatible with Python 3.7.

```bash
dccmcp marketplace add dcc-mcp/dcc-asset-poly-pizza
dccmcp marketplace install dcc-asset-poly-pizza
```

Set the credential in the process that runs the DCC-MCP gateway. The token is
read only from the environment and is never accepted as a tool argument or
returned in results.

```powershell
$env:POLY_PIZZA_API_KEY = "your-api-key"
```

```bash
export POLY_PIZZA_API_KEY="your-api-key"
```

## Agent workflow

```bash
dccmcp search --query "Poly Pizza low-poly model" --dcc-type blender
dccmcp describe <tool-slug>
dccmcp call <tool-slug> --json '{"query":"wooden crate","limit":5}'
```

1. Call `search_poly_pizza_models` and choose an asset by ID and license.
2. Call `download_poly_pizza_model` with the ID and an output directory.
3. Pass the returned `asset_descriptor` to the target DCC's native import
   skill. The provider stays independent of Blender, Maya, Houdini, Unreal,
   Unity, and other adapters.

## License and provenance

The repository code is MIT licensed. Downloaded models keep their individual
Poly Pizza license. The current parser rejects missing or unrecognized license
metadata and requires a creator for CC-BY results, but it matches the CC-BY
prefix and labels accepted variants as CC-BY-4.0. This can mislabel restricted
variants such as CC-BY-NC or CC-BY-SA. The returned SPDX value and attribution
are not a license verification: check the original model's license and terms
before use. Every successful download returns and writes:

- source model URL, creator, title, SPDX license, and attribution text;
- final HTTPS download URL, byte size, and SHA-256 digest;
- a `.receipt.json` sidecar and a validated `AssetDescriptor`.

Users remain responsible for following the license attached to each model.
See [Poly Pizza's terms](https://poly.pizza/docs/tos).

## Safety boundaries

- Uses only the published API; no HTML scraping or browser fallback.
- The initial API request sends the API key to `api.poly.pizza`; the asset
  download request does not include it. Redirect destinations are checked only
  after the HTTP client follows them, so redirects are not a credential or
  network boundary.
- Allows only HTTPS Poly Pizza download hosts and bounded GLB payloads.
- Rejects HTML challenges, missing glTF magic bytes, unsafe IDs, final URLs on
  unrelated hosts, and existing files unless `overwrite=true`.

The download checks the glTF magic bytes and enforces `max_bytes`; it does not
fully validate GLB structure or compare the downloaded size with Content-Length.
The recorded SHA-256 is computed locally, not checked against an independent
expected digest. The asset and receipt are replaced individually with
`os.replace`, not as an atomic pair: if receipt replacement fails, the asset
may already have been replaced.

## Tools

- `search_poly_pizza_models`
- `get_poly_pizza_model`
- `download_poly_pizza_model`

