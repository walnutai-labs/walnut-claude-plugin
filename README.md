# Walnut plugins

Use Walnut from Claude or ChatGPT. Ask in plain words to record a test case, run it or fix it: on the web, on
an API, on an Android phone or on an iPhone.

## Before you start

- The **Walnut Connector** is installed and running on this computer.
- **Node.js 20 or newer** is installed.
- You know your Walnut address, for example `https://qa.wnut.ai/`.

## Set up in Claude

In Claude Code, run these two lines:

```
/plugin marketplace add walnutai-labs/walnut-plugins
/plugin install walnut@walnut
```

It asks for one value: your Walnut address. There is no key and no token to copy.

## Set up in ChatGPT

In the ChatGPT desktop app:

1. Open **Plugins**, press **Add**, and choose **Add plugin marketplace**.
2. In **Source**, type `walnutai-labs/walnut-plugins`. Leave the other boxes empty.
3. Press **Add marketplace**.
4. Press **Browse directory**, choose the **Walnut** source, and install Walnut.

With the Codex CLI, this line adds the same source:

```
codex plugin marketplace add walnutai-labs/walnut-plugins
```

The ChatGPT plugin uses the Walnut address `https://app.walnutai.ai/`.

## Sign in

The first time you ask for something, Walnut opens its own page and asks you to sign in. You are
then asked which project to work in. The test case and the live screen are shown on that page while
the work goes on.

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
| No Walnut tools in Claude or ChatGPT | Restart the app, with the Connector running. |

## What it runs

The plugin starts the npm package [`walnut-mcp`](https://www.npmjs.com/package/walnut-mcp), which
hands the requests to the Walnut Connector on your computer.
