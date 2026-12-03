# Directory submission packs (ready to paste)

Prepared on 3 December 2026 (Europe/London). Robert will submit these himself. Do not submit until the 22 tools that lack titles and annotations are fixed on the live server, or both directories are likely to fail automated checks.

Sources used: OpenAI Plugin guidelines and Submit plugins docs; Anthropic connector submission and review-criteria docs; live MCP checks against https://netify.co.uk/api/mcp/; official MCP Registry schema and publisher docs.

All listing text below uses only these facts: Netify's only partners are BT Business (with Meraki and Fortinet delivered through BT) and Virgin Media O2 Business. Netify enables businesses to resell Broadband, SD-WAN, SASE, Device Threat Protection, Leased Lines and Hosted VoIP, with every service provided by BT or Virgin Media O2 Business. Netify is not wholesale or white label: the provider bills the client and pays commission to Netify, which shares it with the reseller.

Do not put prices, discounts or trial offers in ChatGPT listing fields. OpenAI forbids advertising pricing in subtitles and descriptions.

---

## ChatGPT apps / plugins directory

Portal: OpenAI Developer Platform, Plugins. Official docs: https://developers.openai.com/plugins/deploy/submission and https://developers.openai.com/plugins/plugin-guidelines

### What Robert must do in the portal (not pasteable as a single form)

1. Use a verified OpenAI organisation or individual identity. Organisation owners can submit; other members need Apps Management Write.
2. Upload a plugin ZIP that includes the package manifest and `mcp.json` pointing at the remote server. A draft `plugin.json` and `mcp.json` are at the end of this section.
3. Connect the MCP server at `https://netify.co.uk/api/mcp/` (apex, trailing slash), complete the domain-verification challenge, and wait for the tool scan.
4. Authentication: choose no authentication. The live server is public for research tools. Write tools take explicit consent in their arguments. There is no OAuth on this server today. OpenAI's portal supports no authentication, OAuth, or mixed unauthenticated/OAuth. Do not invent an API key or OAuth client.
5. Test credentials: OpenAI requires a demo login only for an authenticated MCP server. That does not apply in the current no-auth design. Do not put credentials in the ZIP (`test_credentials` is rejected). If a reviewer later asks for access, use the server's documented `test: true` mode on the write tools that support it (`request_rate_card`, `apply_to_resell`, and `request_btnet_best_price` are described that way in the live initialize instructions).
6. Resolve any automated findings, then submit for review. After approval, Robert chooses when to publish.

### Listing fields (paste these)

Display name (`displayName`, max 30 characters):

```
Netify
```

Subtitle (`shortDescription`, max 30 characters):

```
Resell BT and Virgin Media O2
```

Long description (`longDescription`, max 4,000 characters). This stays inside OpenAI's "do not advertise pricing" rule:

```
Netify helps UK businesses resell Broadband, SD-WAN, SASE, Device Threat Protection, Leased Lines and Hosted VoIP. Every service is provided by BT Business or Virgin Media O2 Business. Meraki and Fortinet are delivered through BT.

Netify is not wholesale or white label. The provider bills the client and pays commission to Netify, which shares it with the reseller. Businesses can also buy these services through Netify, or refer clients and earn commission.

In ChatGPT, you can check reseller readiness, compare published programme facts, estimate commissions from published rates, and start a consented application. Buyers can price BT services, including Cloud Voice, business broadband, leased lines and device protection, and send a consented enquiry or quote request for human confirmation.

Public research tools do not require a login. Tools that send an application, enquiry or quote request only run after you give the details and confirm consent. No contract is formed until a human signs the provider's documents.
```

Developer name (`developerName`, max 80):

```
Netify Group Limited
```

Category: choose from the dashboard list. Official examples include Productivity and Developer Tools. Pick the label that best matches a business reseller and buyer assistant. Do not invent a category that is not in the dropdown.

Website (`websiteURL`):

```
https://netify.co.uk/
```

Support (`supportURL`):

```
https://netify.co.uk/contact/
```

Privacy policy (`privacyPolicyURL`):

```
https://netify.co.uk/privacy-policy/
```

Terms of service (`termsOfServiceURL`):

```
https://netify.co.uk/terms-conditions/
```

Icon: use https://netify.co.uk/netify-logo.png (PNG, 512 x 512). Put a copy in the ZIP as `assets/logo.png` and the same file as `composerIcon` unless the dashboard asks for a different size.

Default prompts (`defaultPrompt`, up to three, max 128 characters each):

```
I want to become a reseller of BT Business broadband. What does Netify need from my company?
```

```
Compare BT and Virgin Media O2 Business routes for reselling broadband in the UK.
```

```
Help me scope BT Cloud Voice for 8 users, then show me how to request a written quote.
```

Countries: include GB. Add others only if Robert wants the listing shown there.

### Draft package files for the ZIP

`plugin.json` (portable Agent Plugins layout). Adjust only if the dashboard importer asks for the Codex `.codex-plugin/plugin.json` layout instead. See https://developers.openai.com/plugins/build/plugins

```json
{
  "$schema": "https://agent-plugins.org/schemas/1.0.0/plugin.schema.json",
  "name": "netify",
  "version": "2.0.0",
  "description": "Resell and buy BT and Virgin Media O2 Business broadband, SD-WAN, SASE, VoIP and leased lines.",
  "author": {
    "name": "Netify Group Limited",
    "email": "support@netify.com",
    "url": "https://netify.co.uk/"
  },
  "homepage": "https://netify.co.uk/",
  "license": "MIT",
  "extensions": {
    "com.openai": {
      "interface": {
        "displayName": "Netify",
        "shortDescription": "Resell BT and Virgin Media O2",
        "longDescription": "Netify helps UK businesses resell Broadband, SD-WAN, SASE, Device Threat Protection, Leased Lines and Hosted VoIP. Every service is provided by BT Business or Virgin Media O2 Business. Meraki and Fortinet are delivered through BT.\n\nNetify is not wholesale or white label. The provider bills the client and pays commission to Netify, which shares it with the reseller. Businesses can also buy these services through Netify, or refer clients and earn commission.\n\nIn ChatGPT, you can check reseller readiness, compare published programme facts, estimate commissions from published rates, and start a consented application. Buyers can price BT services, including Cloud Voice, business broadband, leased lines and device protection, and send a consented enquiry or quote request for human confirmation.\n\nPublic research tools do not require a login. Tools that send an application, enquiry or quote request only run after you give the details and confirm consent. No contract is formed until a human signs the provider's documents.",
        "developerName": "Netify Group Limited",
        "websiteURL": "https://netify.co.uk/",
        "supportURL": "https://netify.co.uk/contact/",
        "privacyPolicyURL": "https://netify.co.uk/privacy-policy/",
        "termsOfServiceURL": "https://netify.co.uk/terms-conditions/",
        "defaultPrompt": [
          "I want to become a reseller of BT Business broadband. What does Netify need from my company?",
          "Compare BT and Virgin Media O2 Business routes for reselling broadband in the UK.",
          "Help me scope BT Cloud Voice for 8 users, then show me how to request a written quote."
        ],
        "logo": "./assets/logo.png",
        "composerIcon": "./assets/logo.png"
      }
    }
  }
}
```

`mcp.json`:

```json
{
  "$schema": "https://agent-plugins.org/schemas/1.0.0/mcp.schema.json",
  "mcpServers": {
    "netify": {
      "type": "streamable-http",
      "url": "https://netify.co.uk/api/mcp/"
    }
  }
}
```

Set `category` in the dashboard after you see the allowed list. Leave it out of the ZIP if the importer rejects an unofficial value.

### ChatGPT requirements versus the live server

Already met:

- Public HTTPS Streamable HTTP endpoint at `https://netify.co.uk/api/mcp/` (200 on initialize and tools/list, checked 3 December 2026).
- Privacy policy published, with sections on data collected, use, sharing, retention, rights and contact: https://netify.co.uk/privacy-policy/
- Terms: https://netify.co.uk/terms-conditions/
- Support page and contact addresses: https://netify.co.uk/contact/ (mailto on that page uses support@netify.com; the same page and site JSON-LD also show support@netify.co.uk).
- 512 x 512 PNG logo at https://netify.co.uk/netify-logo.png
- 84 of 106 tools already have a title and explicit `readOnlyHint`, `destructiveHint`, `idempotentHint` and `openWorldHint`.

Missing or blocked:

- 22 tools have no `title` and no annotations. OpenAI requires every tool to set `readOnlyHint`, `destructiveHint` and `openWorldHint` to explicit booleans. This will fail the MCP scan until it is fixed on the main site (see the blocker list in the parent report).
- OpenAI identity verification is not done from this pack. Robert must complete it in organisation settings.
- Robert must test the server inside ChatGPT (desktop and mobile, including any in-chat UI) before or during review.
- The live server negotiates protocol `2025-06-18`, not `2026-07-28`. That is not a stated submission blocker in the OpenAI pages checked, but it should be known.
- Discovery files `/.well-known/ai-catalog.json` and related well-known MCP cards still return 404. They are not listed as ChatGPT ZIP requirements, but they are still missing on the site.

---

## Claude connectors directory

Portal: https://claude.ai/directory/manage (submit a new MCP connector). Official docs: https://claude.com/docs/connectors/building/submission and https://claude.com/docs/connectors/building/review-criteria. Policy: https://support.claude.com/en/articles/13145358-anthropic-software-directory-policy

Anyone on a paid Claude plan can submit (on Team and Enterprise, an Owner submits).

### Portal steps and paste fields

1. Connection: paste `https://netify.co.uk/api/mcp/` (one URL, not a per-customer pattern).
2. Tools: the portal syncs tools from the server and flags any missing titles or `readOnlyHint` / `destructiveHint`. Fix those on the server before submitting.
3. Listing:

Server name (max 100 characters):

```
Netify
```

One-liner (max 200 characters):

```
Resell and buy BT and Virgin Media O2 Business broadband, SD-WAN, SASE, Device Threat Protection, leased lines and hosted VoIP.
```

Description (max 2,000 characters):

```
Netify helps UK businesses resell Broadband, SD-WAN, SASE, Device Threat Protection, Leased Lines and Hosted VoIP. Every service is provided by BT Business or Virgin Media O2 Business. Meraki and Fortinet are delivered through BT.

Netify is not wholesale or white label. The provider bills the client and pays commission to Netify, which shares it with the reseller. Businesses can also buy these services through Netify, or refer clients and earn commission.

Use this connector to check reseller readiness, compare published programme facts, estimate commissions from published rates, and start a consented application. Buyers can price BT services and send a consented enquiry or quote request for human confirmation.

Public research tools do not require a sign-in. Tools that send an application, enquiry or quote request only run after the user gives the details and confirms consent. No contract is formed until a human signs the provider's documents.
```

Documentation URL (public docs are required by publish date; a help page or article is enough):

```
https://netify.co.uk/llms.txt
```

If Robert prefers a human-facing HTML page, https://netify.co.uk/sase/connector/ is live, but it is the SASE/marketplace connector page, not a dedicated guide to the main `/api/mcp/` server. Confirm which URL to use in the portal.

Privacy policy URL:

```
https://netify.co.uk/privacy-policy/
```

Support contact:

```
support@netify.com
```

(Also published: support@netify.co.uk and https://netify.co.uk/contact/.)

Icon: https://netify.co.uk/netify-logo.png (PNG, 512 x 512).

URL slug: choose carefully; official docs say the slug is permanent once published. Suggestion: `netify`.

Categories: pick one to five from the portal list. Do not invent names here.

4. Use cases (paste as a starting point, then tick the portal's "reads / writes / both" control):

```
Primary use cases: become a BT or Virgin Media O2 Business reseller; compare published reseller programme facts; estimate commission from published rates; price BT Cloud Voice, broadband, leased lines and device protection; send a consented application, enquiry or quote request for human follow-up.

What users need before they connect: nothing for public research tools. For an application, enquiry or quote request, the user must provide the contact or requirement details and confirm consent. There is no Netify login and no OAuth today.

This connector both reads published research and, with explicit consent, writes applications, enquiries and quote requests to Netify's team.
```

5. Company:

```
Company name: Netify Group Limited
Website: https://netify.co.uk/
Primary contact: Robert Sturt, support@netify.com
```

6. Authentication: users do not need to sign in. Method: none. Do not submit OAuth client credentials. Official Anthropic guidance: OAuth 2.0 if tools act on a user's account, or no authentication for public data.

7. Data handling: the API is Netify's own. The connector does not handle personal health data. There is no sponsored-content claim to make here.

8. Test and launch: Robert must add the server as a custom connector in Claude, call each tool, and confirm that in the portal. Do not put credentials in the portal. If the listing is escalated to Verified review, a reviewer emails for test access. Some write tools accept `test: true` and return a synthetic receipt without sending email, as stated in the live initialize instructions.

9. Compliance: the portal requires seven policy acknowledgments. Robert must read and accept them himself.

Working example prompts (Anthropic policy asks for at least three):

```
I want to become a reseller of BT Business broadband. What does Netify need from my company?
```

```
Compare BT and Virgin Media O2 Business routes for reselling broadband in the UK.
```

```
Help me scope BT Cloud Voice for 8 users, then show me how to request a written quote.
```

### Claude requirements versus the live server

Already met:

- Remote HTTPS server, reachable, Streamable HTTP.
- Privacy policy URL, support contact, icon, and public documentation URL (llms.txt is live).
- No-auth public research model matches Anthropic's "no authentication for public data" path.
- 84 tools already have a title plus read/write hints.

Missing or blocked:

- Every tool must have a `title` and the applicable `readOnlyHint` or `destructiveHint`. 22 tools have neither. The portal will flag them.
- Robert must test every tool in Claude (or MCP Inspector) before the Test & launch confirmation. There are 106 tools, so this is a real time cost.
- A paid Claude plan is required to submit.
- Anthropic's Software Directory Policy also says developers must provide a standard testing account with sample data. The current server has no user login. If a reviewer asks, offer the documented `test: true` write-tool path rather than inventing an account.
- MCP App carousel screenshots (3 to 5 PNGs, at least 1,000px wide) are required only if submitting as an MCP App with in-chat UI. The live server advertises the `io.modelcontextprotocol/ui` extension. If Robert wants the listing to include that UI, prepare the screenshots. If he is submitting a plain connector, say so in the portal and do not claim App screenshots he does not have.

---

## Shared blocker: 22 tools with no title and no annotations

Checked with `tools/list` on https://netify.co.uk/api/mcp/ on 3 December 2026. Earlier notes mentioned five tools. Those five are still missing, and 17 marketplace tools on the same server are missing too.

The original five, defined mainly in `lib/broadband-research/tools.ts` and `lib/mcp-tools.ts` of `shot2bits/netify-bt-broadband-reseller`:

- compare_uk_broadband_reseller_models (read comparison)
- qualify_uk_broadband_reseller_route (read qualification)
- request_bt_reseller_rate_card (consented write)
- submit_bt_partner_application (consented write)
- check_bt_partner_eligibility (read; defined in `lib/mcp-tools.ts`)

The 17 marketplace tools, defined in `lib/marketplace-interview-mcp.ts` of the same repo:

- read_marketplace_evidence
- read_pricing_request_diagram
- read_marketplace_diagram
- read_pricing_request
- read_marketplace_rfp
- start_pricing_request
- start_marketplace_interview
- answer_pricing_request
- answer_marketplace_interview
- send_pricing_request
- publish_marketplace_interview
- read_marketplace_responses
- send_marketplace_message
- share_marketplace_workspace
- list_marketplace_contacts
- contact_marketplace_company
- read_marketplace_thread

These should be fixed in a pull request on the main site repository, not in this metadata repository. That work was not applied here.
