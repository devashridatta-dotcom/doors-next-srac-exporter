# DOORS Next SRAC Exporter

A read-only reference exporter for converting selected IBM Engineering
Requirements Management / DOORS Next lifecycle records into a portable
Safety Relevance Assertion Capability (SRAC) interchange document.

DOORS Next remains authoritative. The exporter does not write to DOORS Next,
infer safety relevance, assign ASIL, perform hazard analysis, or approve a
safety decision. It transports already-authored lifecycle information and
binds it to an explicit product and software-component identity.

## Architecture

The project has two distinct stages:

1. **Live raw capture (v0.3.0):** bounded, read-only Reportable REST retrieval
   using the community-maintained IBM ELM Python Client. It preserves raw XML
   pages and SHA-256 hashes. It does not claim IBM support or endorsement.
2. **Normalized SRAC conversion:** converts a deployment-normalized JSON
   response into the SRAC interchange document. The operator-selected
   configuration is compared with configuration metadata in that normalized
   response, and mismatches fail closed.

The live capture intentionally does not yet infer configuration metadata or
map deployment-specific XML fields. A real deployment's XML must be inspected
and mapped before it can be passed to the normalized converter. See
[docs/live-reportable-rest.md](docs/live-reportable-rest.md).

The exporter does not query OSLC RM or discover configurations. The operator
selects the configuration and supplies a Reportable REST request path already
verified for that deployment.

## Offline demonstrator

The offline fixture workflow produces source URLs, artifact identity,
revision, project area, configuration context, component pURL/version/digest,
externally authored safety-relevance outcome, review data, rationale,
traceability references, and a digest of the normalized source response.

Run the demonstrator:

```powershell
python -m doors_srac_exporter `
  --config config.example.json `
  --input fixtures/reportable-rest-response.json `
  --output srac-export.json
```

Validate the output:

```powershell
python -m doors_srac_exporter --validate srac-export.json
```

## Live Reportable REST capture

Install the optional ELM client dependency:

```bash
python -m pip install -e ".[elm]"
```

Copy live.example.json to a private local configuration file, set the ELM
server origin, a deployment-verified Reportable REST request path, and the
explicitly selected configuration URI. Set ELM_USERNAME and ELM_PASSWORD in
the environment, then run:

```bash
doors-srac-fetch --config live.local.json --output-dir capture/
```

The command writes raw XML pages and a manifest with per-page SHA-256 hashes.
Configuration verification remains pending until a deployment-specific
normalizer reads the actual response metadata. Raw capture is not itself an
SRAC interchange document.

## Tests

```bash
python -m unittest discover -s tests -v
```

## Security and deployment notes

- Use an organization-approved, least-privilege read-only identity.
- Never commit credentials, tokens, or real lifecycle records.
- Keep TLS verification enabled.
- Scope Reportable REST requests narrowly and limit page counts; Reportable
  REST can impose significant load on an ELM server.
- Pin exports to a selected stream or baseline and verify returned
  configuration metadata before SRAC generation.
- Source URLs and evidence links remain subject to DOORS Next access controls.

## Status

The offline converter is a reference implementation. The v0.3.0 live feature
is a raw capture adapter, not a fully validated end-to-end IBM deployment
integration. A deployment-specific XML normalizer and live environment test
are still required. This project is not an IBM product integration and is
not endorsed or supported by IBM.
