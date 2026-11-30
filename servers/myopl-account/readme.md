# MYOPL Account

[MYOPL MCP and OAuth documentation](https://myopl.net/developers/)

[Connection and setup guide](https://myopl.net/opl-intelligence/connect-your-ai/)

MYOPL is a pickleball solution for recreational players and open-play leagues. This hosted connector provides the consenting player's OPL Ratings, private statistics, next league session, RSVP preparation and preparation status.

OAuth authorization code with S256 PKCE, explicit consent and the required scopes are necessary. Access is limited to the consenting account. The authorization server supports published client identities and dynamic client registration. The client should use OAuth discovery rather than asking for a user's password or developer secret.

Scopes: `myopl:rating:read`, `myopl:statistics:read`, `myopl:sessions:read`, and `myopl:rsvp:write`. Request only the scopes needed. Ratings, sessions and RSVP features require MYOPL Plus or higher; own-statistics access does not require a package upgrade. There is no separate MCP connection fee. Account eligibility and OPL Intelligence settings apply.

Preparing an RSVP does not change attendance. The player reviews and confirms it on MYOPL, and `get_my_action_status` checks completion. The connector does not accept payments or book facilities.

[Protected resource metadata](https://api.myopl.net/.well-known/oauth-protected-resource/mcp/personal)

[Privacy policy](https://myopl.net/privacy/) · [MYOPL terms](https://myopl.net/terms-and-conditions/)
