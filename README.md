# Advanced MCP Module for Ignition 8.1: MCP Server with a Free Trial

**Connect an AI agent to your Ignition 8.1 gateway.** Advanced MCP Server is a gateway module that turns an Ignition SCADA gateway into an MCP server. Claude Code and other AI agents can then work with your tags, alarms, tag history, projects, Perspective and Vision.

### [Download the module: free 2-hour trial](https://github.com/rudy774/ignition-8.1-mcp-module/releases/download/v1.0.17/Advanced-MCP-Server-1.0.17.modl)

Version 1.0.17, for Ignition 8.1.33 to 8.1.56. Every tool works during the trial. You don't need a license key to try it.

[Docs](https://www.ignitionaiskills.com/ignition-8-1-mcp-server/docs) · [Product page](https://www.ignitionaiskills.com/ignition-8-1-mcp-server) · [Compare Ignition 8.1 MCP servers](https://www.ignitionaiskills.com/ignition-8-1-mcp-server/compare) · [Buy a license](https://www.ignitionaiskills.com/ignition-8-1-mcp-server/buy) · [Ask a question](https://www.ignitionaiskills.com/contact)

**On Ignition 8.3?** That module is coming. [Join the 8.3 waitlist](https://www.ignitionaiskills.com/ignition-8-3-mcp-server)

![The Keys and tools page: a list of AI agents, each with its own key, profile, number of tools and what it can change](images/keys-and-rights.png)

## What the Advanced MCP module for Ignition 8.1 does

- **157 tools for your AI agent:** tags and UDTs, OPC, alarms, tag history, projects and scripts, named queries and SQL, Perspective, Vision, gateway logs and settings, users and security.
- **10 skills built in.** The agent reads them before it builds: Jython, Perspective, expressions, UDTs, SQL, Vision, alarm pipelines and log diagnostics.
- **Unlimited agents per gateway.** Each one gets its own key, its own tools and its own limits.
- **Read-only until you allow changes.** You list the tags and projects each agent may change.
- **See a change before it runs.** A dry run shows the plan. Before a big change, the module keeps a copy that one tool can put back. [What can be undone](https://www.ignitionaiskills.com/ignition-8-1-mcp-server/docs/latest/backups)

![The tool switches of one key, grouped by area](images/tool-switches.png)

## Install the module

1. [Download the module file](https://github.com/rudy774/ignition-8.1-mcp-module/releases/download/v1.0.17/Advanced-MCP-Server-1.0.17.modl).
2. On the gateway web page, open **Config > System > Modules**, click **Install or Upgrade a Module...**, choose the file and accept the certificate.
3. Open **Config > Advanced MCP > Settings** and turn on **Master switch**.
4. Open **Config > Advanced MCP > Keys and tools**, click **Create the first key**, and copy the key. It is shown once.

[Install steps with pictures](https://www.ignitionaiskills.com/ignition-8-1-mcp-server/docs/latest/install)

## Connect Claude Code to Ignition

```bash
export AMCP_KEY='paste the key here'
claude mcp add --transport http advanced-mcp https://GATEWAY:8043/data/advanced-mcp/mcp \
  --header "Authorization: Bearer $AMCP_KEY"
```

`GATEWAY` is your gateway's name or address. The [examples](examples) folder has settings files for a Claude Code project and for clients that only start local programs. [Other clients](https://www.ignitionaiskills.com/ignition-8-1-mcp-server/docs/latest/connect)

## What you can ask your AI agent

- "Is anything wrong with this gateway? Check faulted modules and recent errors."
- "Which alarms are active and not acknowledged?"
- "Show the average speed of the Line 1 pump per hour for yesterday."
- "Why is the Overview page of project Plant blank?"
- "Make a Motor UDT with Speed, Current and Running, and three instances under `[default]Line1`." This one needs changes turned on.

[More examples](https://www.ignitionaiskills.com/ignition-8-1-mcp-server/docs/latest/what-you-can-ask)

## Requirements

- Ignition 8.1.33 to 8.1.56. It does not run on Ignition 8.3.
- Not for Ignition Maker Edition. Ignition Edge has not been tested at this time.
- Do not use it on safety systems. Start on a test gateway.

## Trial and license

The module runs on Ignition's own 2-hour trial. On a gateway that is not activated, you can reset the trial and keep going. [How the trial works on an activated gateway](https://www.ignitionaiskills.com/ignition-8-1-mcp-server/docs/latest/license-keys)

A license is $3,500 per gateway, paid once. A backup gateway is $1,750. [Buy a license](https://www.ignitionaiskills.com/ignition-8-1-mcp-server/buy)

This is commercial software. This repository has the signed module file and setup examples, not the source code. [Terms](https://www.ignitionaiskills.com/terms)

## Check the file

| Module file | Version 1.0.17 |
|---|---|
| File | `Advanced-MCP-Server-1.0.17.modl`, 7,786,069 bytes |
| SHA-256 | `9f763001bc8474db8c6582cc3024969260909fbe23ce9a7cc92783b5709391fe` |
| Certificate thumbprint, as the gateway shows it | `3E:60:C0:1E:2E:8D:DF:10:37:31:74:72:85:68:68:9D:8B:0B:EB:56` |

## Advanced MCP module for Ignition 8.3: join the waitlist

Advanced MCP Server for Ignition 8.3 is a separate module, planned for late January 2027. [Join the waitlist](https://www.ignitionaiskills.com/ignition-8-3-mcp-server) and we'll email you when it's ready.

Working in 8.3 today? The [Ignition 8.3 skills](https://www.ignitionaiskills.com/ignition-8-3-skills) and the 8.3 Gateway API are available now.

## Questions

**Is there an MCP server for Ignition 8.1?**
Yes. Advanced MCP Server is a gateway module for Ignition 8.1.33 to 8.1.56. Download it here and try it free.

**Is there an MCP server for Ignition 8.3?**
Ours is planned for late January 2027. The [waitlist](https://www.ignitionaiskills.com/ignition-8-3-mcp-server) is open.

**How do I connect Claude to an Ignition gateway?**
Install the module, make an API key on the gateway, and run the `claude mcp add` command above.

**Is it safe to connect an AI agent to an Ignition gateway?**
You decide what it can do. The module answers nothing until an admin turns it on and makes a key. A new key can only read. Every call is recorded. Start on a test gateway, and go through the [security checklist](https://www.ignitionaiskills.com/ignition-8-1-mcp-server/docs/latest/security-checklist) before you use it in a plant.

**Do I need the Web Dev module or Ignition 2027?**
No. It is one module file on your 8.1 gateway.

**Does the module send my data anywhere?**
It sends nothing to us. What an agent reads goes to that agent and the AI service behind it.

## About Ignition AI Skills

[Ignition AI Skills](https://www.ignitionaiskills.com) helps controls engineers use AI agents with Inductive Automation's Ignition.

| Product | What it is |
|---|---|
| [Advanced MCP Server for Ignition 8.1](https://www.ignitionaiskills.com/ignition-8-1-mcp-server) | The module in this repository. $3,500 per gateway, free trial |
| [Advanced MCP Server for Ignition 8.3](https://www.ignitionaiskills.com/ignition-8-3-mcp-server) | Coming, waitlist open |
| [Ignition AI Toolkit](https://www.ignitionaiskills.com/skills) | Skills for AI agents that build in Ignition 8.1 and 8.3: Perspective, Vision, UDTs, Jython, expressions and more. $99 each, or $499 for everything |
| [Gateway APIs](https://www.ignitionaiskills.com/api-runner) | API packages for Ignition 8.1 and 8.3 |
| [Demo videos](https://www.ignitionaiskills.com/demos) and [articles](https://www.ignitionaiskills.com/blog) | AI agents at work in Ignition |

Advanced MCP Server is an independent module. It is not made by, affiliated with or endorsed by Inductive Automation. Ignition is a trademark of Inductive Automation.
