# Post-Quantum Verified

Homepage and documentation: https://postquantumverified.com/methodology
MCP endpoint: https://postquantumverified.com/mcp (Streamable HTTP, no authentication)

Post-Quantum Verified is an open post-quantum readiness platform. This remote MCP server lets an assistant:

- run one dated TLS key-exchange check of a public hostname you name (one DNS lookup and one TLS 1.3 handshake on port 443, no HTTP request);
- read the latest stored record for any hostname, with its date, negotiated group, expiry and scope;
- search a reviewed registry of vendor post-quantum claims, with each claim's primary source and review date;
- look up migration guides and draft a vendor post-quantum questionnaire.

Results are dated observations of one connection from one location. They are not a certification, a compliance statement, or a rating of an organization.

Official MCP Registry entry: com.postquantumverified/post-quantum-verified
