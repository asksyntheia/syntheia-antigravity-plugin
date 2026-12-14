# Syntheia for Google Antigravity

[Syntheia](https://syntheia.io) is a legal document analysis platform. This plugin connects
Antigravity to your Syntheia workspace, so an agent can answer questions from your contracts with the
clause text quoted, find provisions across every document, and redline two versions of an agreement.

The plugin contains no code. It points Antigravity at the MCP server of Syntheia's hosted service,
Super Comparer:

| | |
|---|---|
| Endpoint | `https://mcp.us.supercomparer.com/mcp` |
| Transport | Streamable HTTP |
| Authentication | OAuth 2.1 with PKCE, signed in through your Syntheia account |
| Tools | 18 |

The plugin connects to the hosted service only. An organisation that runs its own dedicated Syntheia
deployment has its own MCP endpoint, which this plugin does not reach.

## Requirements

- Google Antigravity (app, IDE or the `agy` CLI).
- A Syntheia account on the hosted service. Sign up or request access at
  [syntheia.io](https://syntheia.io).

## Install

Install **Syntheia** from the Antigravity Marketplace, or straight from this repository:

```shell
agy plugin install https://github.com/asksyntheia/syntheia-antigravity-plugin
```

## Sign in

There are no API keys to create or paste.

1. The first time an agent uses a Syntheia tool, Antigravity opens the Syntheia sign-in page in your
   browser.
2. A consent page names the application asking for access and the address that will receive it.
   Review it and approve.
3. Sign in with your Syntheia account. If your organisation uses single sign-on, the same policy
   applies here.
4. The browser returns to Antigravity and the Syntheia tools become available. The sign-in is reused
   in later sessions.

Each person signs in for themselves, and an agent can only reach what that person can open in
Syntheia.

To disconnect, open the Syntheia web portal and go to **Settings › Developers › Connected Apps**,
then revoke the Antigravity connection. You can also disable or uninstall the plugin in Antigravity.

## What you can do

| Area | What the agent can do |
|---|---|
| Documents | List and find documents with their indexing status, filter them by tag, upload PDF and Word files, get a link to download a document |
| Questions and search | Answer from the clause text of one document, a group of documents or the whole workspace, and search for provisions by meaning or by exact wording |
| Instant Compare | Redline two versions of a document, list the changes, reopen, export, rename and delete saved comparisons |
| Account | Show the signed-in account and the workspace in use |

On the hosted service each account has one personal workspace, and the agent works in it. The tools
that list, switch, create and update workspaces belong to dedicated Syntheia deployments and are not
offered through this plugin.

Things to try:

- "List the documents in my Syntheia workspace and their indexing status"
- "What is the termination notice period in each of my agreements? Quote the clause."
- "Does any contract cap liability? What is the amount?"
- "Redline the two Word documents in this folder with Syntheia and summarise the key changes"

## Tools

| Tool | Scope | What it does |
|---|---|---|
| `list-syntheia-documents` | `documents:read` | List the documents in the workspace, with indexing status |
| `list-syntheia-documents-by-tag` | `documents:read` | List the documents that carry any of the given tags |
| `get-syntheia-document-tags` | `documents:read` | Show the tags assigned to one document |
| `download-syntheia-document` | `documents:read` | Get a sign-in link to a document's source file |
| `get-syntheia-index-json` | `documents:read` | Fetch a document's structural index |
| `get-syntheia-index-provisions` | `documents:read` | Fetch the text of selected clauses |
| `search-syntheia-provisions` | `documents:read` | Search clause text by meaning |
| `find-syntheia-text` | `documents:read` | Find exact wording in clause text |
| `upload-syntheia-document` | `documents:write` | Upload one document |
| `create-syntheia-instant-report` | `comparisons:write` | Redline two documents and save the comparison |
| `list-syntheia-instant-comparisons` | `comparisons:read` | List saved comparisons |
| `open-syntheia-instant-comparison` | `comparisons:read` | Get a sign-in link to the redlined Word file of a saved comparison |
| `export-syntheia-instant-comparison` | `comparisons:read` | Get a sign-in link to a PDF of a saved comparison |
| `list-syntheia-instant-comparison-changes` | `comparisons:read` | List every change in a saved comparison |
| `rename-syntheia-instant-comparison` | `comparisons:write` | Rename a saved comparison |
| `delete-syntheia-instant-comparison` | `comparisons:write` | Permanently delete a saved comparison |
| `get-syntheia-current-workspace` | `syntheia` | Show the workspace in use |
| `get-syntheia-account` | `syntheia` | Show who is signed in and their subscription |

## Permissions

Access is granted through OAuth scopes. A tool is available only when the sign-in holds its scope. A
connection to the hosted service can hold these six:

| Scope | Allows |
|---|---|
| `syntheia` | Connecting, and reading the signed-in account and current workspace |
| `documents:read` | Listing, searching, reading and downloading documents |
| `documents:write` | Uploading documents |
| `comparisons:read` | Listing, opening and exporting comparisons |
| `comparisons:write` | Creating, renaming and deleting comparisons |
| `offline_access` | Staying signed in between sessions |

Creating a comparison also needs `documents:read`. A connection without `documents:write` and
`comparisons:write` cannot change anything. The scopes `workspaces:read` and `workspaces:write`
belong to dedicated deployments and are not granted on the hosted service.

## Data and security

- Tool calls travel over HTTPS from Antigravity to Syntheia's MCP server. The clause text or report a
  tool returns goes back to Antigravity. Syntheia's MCP server never calls a language model itself.
- Every call is authorised as the signed-in user, against the same workspace permissions as the
  Syntheia web app.
- Access tokens last one hour and refresh tokens rotate. Tokens are bound to the endpoint above and
  are not accepted anywhere else.
- An upload is sent over HTTPS with a single-use token that expires after two minutes. The limit is
  50 MB per file.
- The download, open and export tools return a link, never the file. The link is valid for ten
  minutes and serves the file only after you sign in to Syntheia.

More detail: [security](https://syntheia.io/security) ·
[privacy policy](https://syntheia.io/privacy-policy) ·
[terms of use](https://syntheia.io/terms-of-use)

## Support

Contact us at [syntheia.io/contact](https://syntheia.io/contact).

## Licence

The files in this repository are licensed under the [Apache License 2.0](https://github.com/asksyntheia/syntheia-antigravity-plugin/blob/main/LICENSE). The licence covers
this plugin only. It does not cover the Syntheia service, which is provided under the
[terms of use](https://syntheia.io/terms-of-use). "Syntheia" and the Syntheia logo are trademarks of
their owner, and the licence grants no right to use them.
