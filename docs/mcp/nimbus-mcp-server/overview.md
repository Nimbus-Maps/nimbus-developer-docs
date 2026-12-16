---
sidebar_position: 1
title: Nimbus MCP Server
slug: /mcp/nimbus-mcp-server
description: Connect Claude, ChatGPT, Microsoft 365 Copilot, and other MCP clients to Nimbus property intelligence.
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# Nimbus MCP Server

The Nimbus MCP server lets supported AI assistants search Nimbus property intelligence through the [Model Context Protocol](https://modelcontextprotocol.io/). Use it when you want Claude, ChatGPT, Microsoft 365 Copilot, or another MCP-compatible client to answer property questions or perform an analysis using live Nimbus data.

In order to use your MCP connector, you will be prompted to sign in using the same email address that you use to login to https://platform.nimbusmaps.co.uk. First contact Nimbus to enable MCP for your account and then sign in when prompted by your AI assistant.

Once you have it setup, you can try prompts ranging from a simple:

```text
Find the title for 103 Colmore Row, Birmingham and tell me who owns it.
```

to the more complex:

```text
Please create a full, professional commercial report on that property.
```

or try bringing it into whatever your usual workflow is: 

```text
Find comparable evidence to support the valuation of grade A office space in that building.
```
```text
Show me the planning history and any listed building or conservation area constraints.
```
```text
Find the brochures for any similar freeholds that are currently on the market.
```
```text
Estimate footfall and road traffic for that title.
```

## Server Details

| Setting | Value |
|---------|-------|
| MCP server URL | `https://mcp.nimbusmaps.co.uk/mcp` |
| Transport | Streamable HTTP |
| Authentication | OAuth 2.0. Claude and ChatGPT register automatically using Dynamic Client Registration (DCR). Microsoft 365 Copilot uses a client ID and secret issued by Nimbus. |

Your Nimbus account, subscription, and product permissions determine which tools and data are available after authentication.

## Before You Start

Make sure you have:

- Access to a Nimbus account that is enabled for the MCP server.
- Permission from your organization to connect external AI tools to your Nimbus data.
- A client that supports remote MCP servers over Streamable HTTP, such as Claude, ChatGPT or Microsoft 365 Copilot.
- Access to `https://mcp.nimbusmaps.co.uk/mcp` from the AI platform you are using.

During setup, the AI client should open a Nimbus authorization page. Sign in, review the requested access, and approve the connection. Claude and ChatGPT don't need a client ID or client secret. For Microsoft 365 Copilot, your admin needs a client ID and secret from Nimbus (see the Microsoft 365 Copilot tab below).

## Connect Your AI Assistant

Choose your AI assistant:

<Tabs groupId="mcp-client" queryString="client">
<TabItem value="claude" label="Claude" default>

Claude supports remote MCP custom connectors in Claude, Claude Desktop, Cowork, and Claude mobile. For Team and Enterprise plans, an Owner adds the connector for the organization first; individual users then connect their own Nimbus account.

#### Team and Enterprise Plans

1. In Claude, an Owner opens **Organization settings > Connectors**.
2. Select **Add**.
3. Choose **Custom**, then **Web**.
4. Enter the remote MCP server URL:

   ```text
   https://mcp.nimbusmaps.co.uk/mcp
   ```

5. Leave advanced OAuth client ID and client secret fields blank unless Nimbus has told you to use a specific static client registration.
6. Select **Add**.
7. Each user opens **Customize > Connectors**, finds the Nimbus custom connector, and selects **Connect**.
8. Complete the Nimbus OAuth authorization flow.
9. In a chat, use the **+** menu, select **Connectors**, and enable the Nimbus connector for the conversation.

#### Individual Plans

1. In Claude, open **Customize > Connectors**.
2. Select **+**, then **Add custom connector**.
3. Enter:

   ```text
   https://mcp.nimbusmaps.co.uk/mcp
   ```

4. Leave advanced OAuth client ID and client secret fields blank unless Nimbus has supplied them.
5. Select **Add**.
6. Select **Connect** and complete the Nimbus OAuth authorization flow.
7. Enable the connector from the **+** menu in any conversation where you want Claude to use Nimbus data.

For Claude's latest custom connector guidance, see [Get started with custom connectors using remote MCP](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp).

</TabItem>
<TabItem value="chatgpt" label="ChatGPT">

ChatGPT connects to remote MCP servers through custom apps. Availability and publishing controls depend on your ChatGPT plan and workspace settings. For workspace deployments, a ChatGPT Business, Enterprise, or Edu admin normally creates, tests, and publishes the custom MCP app before users enable it.

1. In ChatGPT, make sure developer mode for custom MCP apps is enabled for your workspace or account.
2. Open **Settings > Apps > Create**, or ask a workspace Admin or Owner to open **Workspace settings > Apps > Create**.
3. Create a new custom app and enter the Nimbus MCP endpoint:

   ```text
   https://mcp.nimbusmaps.co.uk/mcp
   ```

4. Select OAuth authentication when prompted.
5. Select **Scan Tools**.
6. Complete the Nimbus OAuth authorization prompt.
7. Wait for ChatGPT to finish scanning the available MCP tools.
8. Select **Create**.
9. Test the draft app in a new chat by selecting it from the tools menu or mentioning it in your prompt.
10. When testing is complete, an Admin or Owner can publish the app from **Workspace settings > Apps > Drafts**.

After the app is published, users can select it for a message from the ChatGPT tools menu or mention it when they want fresh Nimbus data.

For ChatGPT-specific setup and admin controls, see the OpenAI Docs pages for [Developer mode and MCP apps in ChatGPT](https://help.openai.com/en/articles/12584461-developer-mode-apps-and-full-mcp-connectors-in-chatgpt-beta) and [Apps in ChatGPT](https://help.openai.com/en/articles/11487775-connectors-in).

</TabItem>
<TabItem value="m365" label="Microsoft 365 Copilot">

Microsoft 365 Copilot connects to Nimbus through a federated Copilot connector. Copilot asks the Nimbus MCP server for data when a user's question needs it. Nimbus data isn't copied into or indexed by Microsoft 365.

Your Microsoft 365 admin sets up the connector once for your organization. Each user then signs in with their own Nimbus account.

#### Microsoft 365 Requirements

As well as the requirements above, you need:

- **A Microsoft 365 Copilot licence for every user.** Each user who will use Nimbus in Copilot needs the Microsoft 365 Copilot add-on licence. Copilot Chat pay-as-you-go and Copilot Studio licences don't include connectors.
- **An admin with the right role.** Setting up the connector needs a Global Administrator or AI Administrator in the [Microsoft 365 admin center](https://admin.microsoft.com/).
- **Access to the [Teams Developer Portal](https://dev.teams.microsoft.com/)** for the same admin.
- **A client ID and client secret from Nimbus.** Contact Nimbus to request credentials for Microsoft 365 Copilot. Nimbus issues them for your organization only. Treat the client secret like a password.

#### Step 1: Register Nimbus Sign-In in the Teams Developer Portal

1. Open the [Teams Developer Portal](https://dev.teams.microsoft.com/) and go to **Tools > OAuth client registration**.
2. Select **New OAuth client registration** (or **Register client**).
3. Enter these values:

   | Field | Value |
   |-------|-------|
   | Registration name | `Nimbus` |
   | Base URL | `https://mcp.nimbusmaps.co.uk/mcp` |
   | Restrict usage by org | **My organization only** |
   | Restrict usage by app | **Any Teams app** |
   | Client ID | The client ID from Nimbus |
   | Client secret | The client secret from Nimbus |
   | Authorization endpoint | `https://mcp.nimbusmaps.co.uk/authorize` |
   | Token endpoint | `https://mcp.nimbusmaps.co.uk/token` |
   | Refresh endpoint | `https://mcp.nimbusmaps.co.uk/token` |
   | Scope | `search.titles search.address search.comps` |
   | Enable Proof Key for Code Exchange (PKCE) | On |

4. Select **Save**.
5. Copy the **OAuth client registration ID**. You need it in the next step.

You don't need to set a redirect URI. Nimbus has already allowed Microsoft's redirect URI, `https://teams.microsoft.com/api/platform/v1.0/oAuthRedirect`, for your client ID.

#### Step 2: Create the Connector in the Microsoft 365 Admin Center

1. In the [Microsoft 365 admin center](https://admin.microsoft.com/), go to **Copilot > Connectors**.
2. Open the **Gallery** tab. Under **Created by your org**, find the **Create a new connector** tile and select **Add**.
3. On the **Custom connector** page, under **Connect to MCP server**, select **Add**.
4. Enter these values:

   | Field | Value |
   |-------|-------|
   | Display name | `Nimbus` |
   | Description | `Search Nimbus UK property data: titles, ownership, planning, EPCs, comparable deals and listings.` |
   | Base URL | `https://mcp.nimbusmaps.co.uk/mcp` |
   | Authentication | **OAuth 2.0** |
   | OAuth registration ID | The OAuth client registration ID from step 1 |

5. Select **Save**.

{/* TODO: confirm whether the admin center asks for developer details (company name, website, privacy policy and terms of use URLs) and, if so, list the Nimbus values here. */}

#### Step 3: Make the Connector Available to Users

1. In the Microsoft 365 admin center, go to **Agents > Settings > Agent and plugin access** and make sure **Allow agents and plugins built by your organization** is on.
2. Open the Nimbus connector and set **User access** to everyone who should use Nimbus in Copilot. To try it with a few people first, use **Staged rollout** to deploy it to selected users or groups, then select **Deploy to all users** when you're ready.

Changes can take up to 10 minutes to reach users.

#### Step 4: Each User Signs In

1. Open Microsoft 365 Copilot Chat.
2. Go to **Settings > Sources**.
3. Find **Nimbus** and sign in. Use the same email address you use for [platform.nimbusmaps.co.uk](https://platform.nimbusmaps.co.uk).
4. Ask Copilot a property question, for example one of the prompts at the top of this page.

If Nimbus doesn't appear under **Sources**, refresh Copilot or start a new conversation.

#### Troubleshooting

| Problem | What to check |
|---------|---------------|
| A user can't see Nimbus under **Sources** | Check each of these: the user has a Microsoft 365 Copilot licence; organization-built agents and plugins are allowed in **Agent and plugin access**; the connector isn't disabled or blocked in **Agents > Tools**; the user is included in **User access** and in any staged rollout; at least 10 minutes have passed since the last change. Then ask the user to refresh Copilot. |
| Only the admin can see the connector | The connector is probably still in a staged rollout. Add the users or groups, or select **Deploy to all users**. |
| Sign-in shows `Unknown client_id` or `redirect_uri is not registered` | The client ID in the Teams Developer Portal doesn't match the one Nimbus issued, or it wasn't issued for Microsoft 365 Copilot. Check for extra spaces, or contact Nimbus. |
| Sign-in completes, then the connection fails with `invalid_client` | The client secret is wrong or has been replaced. Update the secret in the Teams Developer Portal registration. If you've lost it, ask Nimbus for a new one. |
| Sign-in fails with `code_verifier required` | PKCE is turned off. Turn on **Enable Proof Key for Code Exchange (PKCE)** in the Teams Developer Portal registration. |
| Sign-in fails with `Unsupported scope` | The **Scope** field must be exactly `search.titles search.address search.comps`. |
| The user signs in, but Nimbus refuses access | That user's Nimbus account isn't enabled for MCP. Contact Nimbus to enable it. |
| Every Nimbus request fails, or returns a 404 error | **Restrict usage by app** must be **Any Teams app**. The **Base URL** must be exactly `https://mcp.nimbusmaps.co.uk/mcp` in both the Teams Developer Portal and the admin center. |

For Microsoft's own guidance, see [Set up custom federated Copilot connectors](https://learn.microsoft.com/en-us/microsoft-365/copilot/connectors/set-up-custom-federated-connectors).

</TabItem>
</Tabs>

## Security And Permissions

MCP clients can call tools on your behalf after you authorize them. Keep these practices in mind:

- Connect only from AI tools and workspaces that your organization trusts.
- Review the OAuth consent screen before authorizing access.

## Support

When contacting Nimbus support, include:

- The AI client and plan you are using.
- The user or tenant affected.
- The approximate time of the failed connection.
- The error message shown by the AI client.
- Whether OAuth authorization completed successfully.
