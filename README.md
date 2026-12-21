# Walnut for Claude

Use Walnut from Claude. Ask in plain words to record a test case, run it or fix it: on the web, on
an API, on an Android phone or on an iPhone.

## Before you start

- The **Walnut Connector** is installed and running on this computer.
- **Node.js 20 or newer** is installed.
- You know your Walnut address, for example `https://qa.wnut.ai/`.

## Set up

In Claude Code, run these two lines:

```
/plugin marketplace add walnutai-labs/walnut-claude-plugin
/plugin install walnut@walnut
```

It asks for one value: your Walnut address. There is no key and no token to copy.

## Sign in

The first time you ask for something, Walnut opens its own page and asks you to sign in. You are
then asked which project to work in. The test case and the live screen are shown on that page while
Claude works.

## What you can ask for

- Record a test case on a web page, an API, an Android phone or an iPhone.
- Run a test case, and fix the step that fails.
- Open a test case that is saved in Walnut, change its steps or its test data, and save it.
- Read and change the rest of your Walnut: stories, defects, test cases, suites, test data, reports.
- Start an execution and read its result.

## If it does not work

| You see | What to do |
|---|---|
| `Walnut Connector did not answer on this computer` | Start the Walnut Connector, then ask again. |
| No Walnut tools in Claude | Restart Claude, with the Connector running. |

## What it runs

The plugin starts the npm package [`walnut-mcp`](https://www.npmjs.com/package/walnut-mcp), which
hands Claude's requests to the Walnut Connector on your computer.
