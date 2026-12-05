# Live DOORS Next Reportable REST capture

This step retrieves bounded raw XML pages from a deployment-verified DOORS Next
Reportable REST request. It uses the community-maintained
[IBM ELM Python Client](https://github.com/IBM/ELM-Python-Client) for ELM
authentication and Reportable REST transport. That project explicitly states
that it is not an IBM-supported offering.

## Why raw capture comes first

Reportable REST XML varies with the selected report resource, requested
attributes, server version, and deployment configuration. The exporter must
not guess XML field names or silently map an unknown review/approval field.
This command preserves raw XML pages and SHA-256 hashes first. A deployment-
verified normalizer must map those pages into the existing normalized input
shape before SRAC generation.

## Install and configure

```bash
python -m pip install -e ".[elm]"
```

Set credentials in environment variables; never put credentials in JSON,
command-line arguments, source control, or request URLs.

PowerShell:

```powershell
$env:ELM_USERNAME = "your-read-only-user"
$env:ELM_PASSWORD = "your-secret"
```

Copy live.example.json to a private local file. Set:

- baseUrl: ELM server origin only, without /rm or /jts.
- requestPath: exact Reportable REST path and query verified for your
  deployment and selected configuration. Do not use an unrestricted
  resources/* query against a large production project.
- expectedConfigurationUri: configuration URI selected by the operator.
- maxPages and pageDelaySeconds: conservative retrieval limits.

Run:

```bash
doors-srac-fetch --config live.local.json --output-dir capture/
```

The output contains page-001.xml, subsequent pages, and manifest.json. The
manifest records each page's SHA-256 digest and the operator-selected
configuration URI.

## Important limitation

A successful capture does NOT prove that returned records belong to the
selected configuration. The manifest deliberately marks configuration
verification as pending. Before converting to SRAC, inspect the actual
configuration/cover-page data returned by the selected Reportable REST query,
implement and test a version-specific normalizer, and fail closed if the
returned configuration URI does not match the operator's selection.

The client performs GET retrieval only. It does not create, update, approve,
or delete DOORS Next records. TLS verification is enabled by default.
Pagination is bounded and cross-host paging links are rejected.

Reportable REST can be expensive on an ELM server. Coordinate with the ELM
administrator, scope queries narrowly, use a least-privilege read-only account,
and avoid frequent full-project exports.
