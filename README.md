# Netify MCP Registry entry

This repository holds the [MCP Registry](https://registry.modelcontextprotocol.io) metadata for Netify's remote MCP server. The live implementation is served from [https://netify.co.uk/api/mcp/](https://netify.co.uk/api/mcp/) and is maintained in the main Netify site repository.

The registry name is `io.github.netifymarketplace/bt-reseller`.

## What the live server does

Netify enables businesses to resell Broadband, SD-WAN, SASE, Device Threat Protection, Leased Lines and Hosted VoIP. Every service is provided by BT Business or Virgin Media O2 Business. Meraki and Fortinet are delivered through BT. Netify is not wholesale or white label: the provider bills the client and pays commission to Netify, which shares it with the reseller. Buyers can also price and purchase through Netify.

Call `tools/list` on the live endpoint for the current tool list. Do not rely on older tool names from earlier versions of this README.

## Connect

Use the apex URL with the trailing slash. `www` and the no-slash path both return HTTP redirects, and a POST to those variants does not complete the MCP handshake.

```
https://netify.co.uk/api/mcp/
```

Transport: Streamable HTTP. When checked on 3 December 2026, the server negotiated MCP protocol version `2025-06-18`. Public research tools are unauthenticated. Write tools require explicit consent in the tool arguments. There is no OAuth identity bridge.

Example client config:

```json
{
  "mcpServers": {
    "netify": {
      "type": "streamable-http",
      "url": "https://netify.co.uk/api/mcp/"
    }
  }
}
```

## Publish or update the registry entry

1. Edit `server.json` if the remote URL, description or version needs to change. Keep `description` to 100 characters or fewer.
2. Validate: `mcp-publisher validate ./server.json`
3. Publish, as the GitHub user `netifymarketplace` (this is a user account, not a GitHub organisation):

```bash
mcp-publisher login github
mcp-publisher publish
```

Or add `docs/publish-mcp.workflow.yml` as `.github/workflows/publish-mcp.yml` (the copy in this repository is not under `.github/workflows` because the token used to open the PR cannot create workflow files). Then run the "Publish to MCP Registry" GitHub Action. It uses GitHub OIDC and does not run on merge by itself.

4. After version `2.0.0` is live, deprecate the old `1.0.0` record so clients do not keep the previous remote URL, which returns 404:

```bash
mcp-publisher status --status deprecated --message "Use 2.0.0. The previous remote URL returned 404." \
  io.github.netifymarketplace/bt-reseller 1.0.0
```

A later domain-namespaced listing would use `uk.co.netify/...` (the reverse-DNS form of netify.co.uk), after a DNS TXT or HTTP well-known proof is in place. That would be a new name. It would not update this existing entry by itself.

## About Netify

[Netify Group Limited](https://netify.co.uk/) is a UK-registered company (company number 07087612). It is an Authorised Partner of BT Business (since 2012) and of Virgin Media O2 Business. Registered office: Moor Hall Barn, Workhouse Lane, Melton Constable, Norfolk, NR24 2BE, England.

Contact: [support@netify.com](mailto:support@netify.com) or [support@netify.co.uk](mailto:support@netify.co.uk). Website contact page: [https://netify.co.uk/contact/](https://netify.co.uk/contact/).

## License

MIT. See `LICENSE`.
