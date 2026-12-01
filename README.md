<!-- This should be the location of the title of the repository, normally the short name -->
# ibm-bob-plugin-marketplace

<!-- Not always needed, but a scope helps the user understand in a short sentance like below, why this repo exists -->
## Scope

The purpose of this repository is to provide a public marketplace that IBM Bob customers
can add to their Bob Bazaar in addition to their private marketplace. Plugins in this marketplace
are provided by IBM Bob team and are managed and supporteed by it. They are useful to seed
the Bazaar with generally useful plugins. Bob admins can decide to hide or selectively
expose some plugins from this marketplace for their users.

<!-- A more detailed Usage or detailed explaination of the repository here -->
## Usage

The URL of this marketplace should be provided to Bob Bazaar section of
IBM Bob Admin UI, by creating a new marketplace and providing https://github.ibm.com/IBM/ibm-bob-plugin-marketplace
as a URL.

## Security

MCP servers use remote servers with `streamable-http` transport and OAuth for authentication. Since
Agent Plugins 1.0.0 spec does not handle authentication in mcp.json, we are exposing Bob-specific extensions
in Bob mcp yaml files under `com.ibm.bob/mcp` folder.

We have a additional object called `oauth` that has `clientId`, `clientSecret` and `scope` parameters
we are copying into mcp.json for Bob when plugin is installed. In order to avoid exposing client
credentials in clear text, we use two kinds of secret variables:

1. `${bob-secret:SECRET_NAME}` refers to secrets that are owned by Bob itself. These handle MCP servers
provided by Bob team. All the secrets for remote MCP servers in this repository are handled this way.
2. `${remote-secret:SECRET_NAME}` refers to secrets uploaded in Bob Admin UI by subscription admins
for that particular subscription. This kind of secrets is managed by subscription admins for a Bob Bazaar
set up for that subscription by admins. We don't have this kind of secrets in this repository.

When plugins using secrets are installed in IBM Bob on the desktop, connection to the remote server
is performed using an OAuth proxy API where Bob replaces the referenced secrets before calling OAuth token
endpoints to obtain access and refresh tokens, or to refresh an access token upon expiry. Secrets are 
never sent to the desktop Bob clients. Valid secret names are tied to an allowlisted endpoint URL,
and OAuth proxy will not call any other endpint except those allowlisted for the secrets.


[issues]: https://github.com/IBM/ibm-bob-plugin-marketplace/issues/new
