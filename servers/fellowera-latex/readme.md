# FellowEra LaTeX

[Documentation, sample paper and video](https://fellowera.com/latex-mcp/) · [Tool reference](https://fellowera.com/media/fellowera-mcp-tools.md) · [Support](https://fellowera.com/support/)

Use a saved FellowEra project to check claims against LaTeX and BibTeX, discuss shared comments and send revisions to an author for review. The service runs at `https://api.fellowera.com/mcp` over Streamable HTTP.

## Connect through Docker

1. Sign in to [FellowEra](https://fellowera.com/latex/) and save a cloud project. For a first test, use the [Orchard Study sample](https://fellowera.com/latex-mcp/#sample).
2. Open **Account → Settings → AI connections → Advanced settings → Personal access tokens**. Create a token named **Docker**. Choose an expiry, **Selected projects**, and the sample project. Start with **Read saved LaTeX and BibTeX files**.
3. For review proposals, also enable reading review tasks and submitting review proposals. Leave direct editing off for a review-only connection. Select **Create access token** and copy the value.
4. In Docker MCP Toolkit, configure **FellowEra LaTeX**. Store only the token value in the secret `fellowera-latex.personal_access_token`. Docker adds the Bearer prefix. Keep tokens out of prompts, configuration files in Git, and support requests.
5. Connect your MCP client to Docker MCP Gateway. Refresh the tool list after changing tokens. The available tools depend on your permissions.

## Try it

> List the FellowEra projects I can access. In Orchard Study, compare the two mean flowering times. Cite the file and line. Leave the manuscript unchanged.

The sample reports 18 days for group A and 15 days for group B in `main.tex` on line 6. Group A took three days longer.

> Propose replacing “The change was large.” with a sentence reporting the difference. Leave the decision to the author.

With proposal permission, the suggestion appears for review in FellowEra. A proposal leaves the saved paper unchanged until accepted. A direct edit saves a new version immediately and requires separate permission.

## Access and privacy

FellowEra returns authorized project data to your connected client. A DOI lookup sends the requested DOI to Crossref. To change access or renew an expired token, create a replacement, update the Docker secret and revoke the old token in FellowEra. Revoke a token immediately if exposed.

[Privacy](https://fellowera.com/privacy/) · [Terms](https://fellowera.com/terms/) · [Report a security issue](mailto:support@fellowera.com)
