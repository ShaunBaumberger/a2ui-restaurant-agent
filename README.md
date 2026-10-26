# A2UI restaurant finder agent

The restaurant finder agent from Google's [A2UI](https://github.com/a2ui-project/a2ui) samples (`samples/agent/adk/restaurant_finder`, Apache 2.0), with fixes so it runs against the current A2UI libraries. It's an ADK agent served over A2A that answers with A2UI: restaurant cards, buttons and a booking form, instead of plain text.

## What's in here

- `restaurant_finder/`: the agent, including my fixes
- `a2ui-restaurant-finder-fix.patch`: the same fixes as a patch against upstream commit `3f9f12f`
- `LICENSE`: A2UI's Apache 2.0 license

## The fixes

At commit `3f9f12f` the sample still used A2UI library functions that had been renamed or removed, so the agent crashed on start and then on the first question:

- `parse_response_to_parts` was renamed to `parse_content_to_parts`, which now also takes a parser.
- `A2uiRequestProcessor.create_parser()` no longer exists. The processor's parser is a stateless `parser` property, and streaming uses `processor.open_stream()` instead of a cached per-session parser.

## Run it

The agent depends on A2UI's Python packages from the same repository, so it runs inside an A2UI checkout:

```bash
git clone https://github.com/a2ui-project/a2ui.git
cd a2ui
git apply /path/to/a2ui-restaurant-finder-fix.patch   # only needed if upstream hasn't fixed it yet
cp samples/agent/adk/restaurant_finder/.env.example samples/agent/adk/restaurant_finder/.env
# add your GEMINI_API_KEY to that .env
cd samples/client/lit
corepack enable        # Node 25+: npx corepack@latest enable --install-directory ~/.local/bin
yarn install
yarn demo:restaurant
```

Open http://localhost:5173 and ask something like *"best pizza in Bern"*.
