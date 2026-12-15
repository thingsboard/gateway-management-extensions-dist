# ThingsBoard Gateway Management Extension Distributions

The project offers distribution files for the [ThingsBoard Gateway Management Extension v1.0][1], designed to streamline gateway configuration and connector management using a modular, component-based approach.

## Which Branch to Use

Download the files from the branch that matches your ThingsBoard version:

| ThingsBoard | Branch |
|---|---|
| 4.4.x | `release/4.4.0` |
| 4.3.x | `release/4.3.0` |
| 4.2.x | `release/4.2` (same content as `release/4.2.0`) |

Contributors: see [CONTRIBUTING.md](CONTRIBUTING.md) for the branch model and
where to open pull requests.

## Steps to Run the Extension

### 1. Access Files
- Download the necessary files from this repository.

### 2. Upload the Resource
- In ThingsBoard, upload the `gateway-management-extension.js` file as a resource with the following details:
  - **Type**: JS Module
  - **Title**: Gateway
  - **Resource File**: Upload the downloaded `gateway-management-extension.js` file.

### 3. Add/Update Selected Widgets
- Upload or update the following files in the Widget Library:
  - **Gateway Configuration**: `gateway_configuration.json`
  - **Gateway Configuration for Single Device**: `gateway_configuration__single_device_.json`
  - **Gateway Connectors**: `gateway_connectors.json`
  - **Gateway Custom Statistics**: `gateway_custom_statistics.json`
  - **Gateway General Chart Statistics**: `gateway_general_chart_statistics.json`
  - **Gateway General Configuration**: `gateway_general_configuration.json`
  - **Gateway Logs**: `gateway_logs.json`
  - **Service RPC**: `service_rpc.json`
  - **Gateway Markdown/HTML Card**: `gateway_markdown_html_card.json`

### 4. Update the Gateways Dashboard
- Upload or update the Gateways Dashboard using the `gateways_dashboard.json` dashboard file.

## SBOM

`sbom/gateway-management-extension.cdx.json` is the CycloneDX SBOM of
`resources/gateway-management-extension.js` on the same branch. It records the
source commit the `.js` was built from, the `.js` hashes, and the third-party
packages bundled into it. You don't upload it to ThingsBoard.

[1]: https://github.com/thingsboard/gateway-management-extensions
