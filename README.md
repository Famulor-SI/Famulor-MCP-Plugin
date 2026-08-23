# Famulor Assistants & History

Connect Cursor to the read-only Famulor MCP directory profile.

The plugin can inspect existing assistant configurations, saved assistant versions,
available models, languages and voices, and existing conversation history in the
workspace that the user authorizes.

It cannot create or change assistants, start calls, send messages, launch campaigns,
purchase phone numbers, or open billing flows.

## Authentication

Cursor connects to `https://app.famulor.io/mcp?profile=assistant-history` and starts
Famulor OAuth. The profile requests only `assistants:read` and `calls:read`.

## Documentation and support

- [Famulor MCP documentation](https://docs.famulor.io/en/api-reference/introduction)
- [Famulor support](https://www.famulor.io/support)
- [Privacy policy](https://www.famulor.io/privacy)
- [Terms of service](https://www.famulor.io/terms)

The manifest is licensed under MIT. The Famulor service remains subject to the linked
terms of service.
