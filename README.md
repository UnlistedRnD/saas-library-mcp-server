# SaaS Library MCP server

<!-- mcp-name: io.saaslibrary/saas-library -->

<!-- Directory badges: add only badges that Martin has approved. -->

SaaS Library is a library of SaaS products, by Unlisted R&D. Visitors can browse 21 categories or search and see what each one does, what it costs, if it has a free plan and how to get it. Every listing is reviewed before it goes live and checked again every day. The shelf score, from 0 to 100, says how open a maker is about price, contact, papers, safety and changes. It does not say how good the product is. New launches start every Monday at midnight UTC, and members vote on their order.

Makers can list projects for free, claim pages that SaaS Library added, translate their listings and answer reviews. Makers can pay for a priority review with a launch week, or for days above the lists marked "Promoted". Payment never changes votes, rank or score. Makers also get a free audit of their website with 26 checks and a free MCP server to manage listings from an AI assistant. Visitors can also read guides and articles, write reviews, and subscribe to the weekly newsletter. The site is available in 15 languages.

This repository contains the documentation and directory metadata for the official remote MCP server of [SaaS Library](https://www.saaslibrary.io/en). The server is hosted by SaaS Library; this repository does not contain its source code.

| | |
| --- | --- |
| Endpoint | `https://www.saaslibrary.io/mcp` |
| Transport | Streamable HTTP |
| Authentication | OAuth |
| Price | Free |
| Registry name | `io.saaslibrary/saas-library` |

## Connect

SaaS Library requires an OAuth sign-in. In your browser, sign in to SaaS Library with your email and the code sent to it, then choose what the assistant may do. There is no API key to copy. The assistant can change things only if you allow it; otherwise it can only read. You can end the connection at any time under Connections in your account.

### Claude (web and desktop)

1. Open Connectors in Claude on the web or in Claude Desktop. A connector added to your account is used by both.
2. Choose Add, then Add custom connector.
3. Enter SaaS Library as the name, paste `https://www.saaslibrary.io/mcp` and choose Continue.
4. Choose OAuth as the way to sign in, then Add, Connect.
5. Sign in in your browser and choose what the assistant may do.

The Free plan allows one custom connector. On Team and Enterprise, an owner adds the connector first.

### Claude Code

```bash
claude mcp add --transport http saas-library https://www.saaslibrary.io/mcp
```

Start Claude Code, type `/mcp` and choose `saas-library` to sign in. Add `--scope user` to the command to use the server in all folders.

### Cursor (now Grok Build)

[Add to Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=saas-library&config=eyJ1cmwiOiJodHRwczovL3d3dy5zYWFzbGlicmFyeS5pby9tY3AifQ==)

Or add this to `~/.cursor/mcp.json` for all projects, or to `.cursor/mcp.json` for one project:

```json
{
  "mcpServers": {
    "saas-library": {
      "url": "https://www.saaslibrary.io/mcp"
    }
  }
}
```

Turn the server on and sign in. In the Grok Build terminal, you can run:

```bash
grok mcp add --transport http saas-library https://www.saaslibrary.io/mcp
```

### VS Code

Run **MCP: Add Server** from the Command Palette, choose HTTP and enter `https://www.saaslibrary.io/mcp`.

To configure a workspace, add this to `.mcp.json` at the root of the workspace:

```json
{
  "mcpServers": {
    "saas-library": {
      "type": "http",
      "url": "https://www.saaslibrary.io/mcp"
    }
  }
}
```

For the earlier editor-managed configuration, add this to `.vscode/mcp.json`:

```json
{
  "servers": {
    "saas-library": {
      "type": "http",
      "url": "https://www.saaslibrary.io/mcp"
    }
  }
}
```

The same earlier configuration can be added from a Bash shell with:

```bash
code --add-mcp '{"name":"saas-library","type":"http","url":"https://www.saaslibrary.io/mcp"}'
```

### Windsurf

Open Cascade's MCP menu and choose **Open MCP config file**. Add this to the file it opens, then refresh and sign in:

```json
{
  "mcpServers": {
    "saas-library": {
      "serverUrl": "https://www.saaslibrary.io/mcp"
    }
  }
}
```

### Gemini CLI

Install this repository as an extension:

```bash
gemini extensions install https://github.com/UnlistedRnD/saas-library-mcp-server
```

Or add the server directly:

```bash
gemini mcp add --transport http saas-library https://www.saaslibrary.io/mcp
```

Then run `/mcp auth saas-library` in Gemini CLI.

Manual configuration for `~/.gemini/settings.json`:

```json
{
  "mcpServers": {
    "saas-library": {
      "httpUrl": "https://www.saaslibrary.io/mcp"
    }
  }
}
```

### ChatGPT

1. Open Plugins and choose +, then Add custom MCP server.
2. Enter SaaS Library as the name. Paste `https://www.saaslibrary.io/mcp` under Connection.
3. Choose OAuth as the way to sign in, then I understand and want to continue, Create as a plugin.
4. Sign in in your browser and choose what the assistant may do.

Only on the web. OpenAI names the plans Business, Enterprise and Edu for this.

### Other clients

Add `https://www.saaslibrary.io/mcp` to any client that supports remote MCP servers with OAuth.

## Tools

| Tool | Access | Description |
| --- | --- | --- |
| `list_my_listings` | Read only | Lists the listings of the signed-in maker, with their state, the next step and how many languages have a text. |
| `get_listing` | Read only | Reads one own listing: all fields, the texts in the languages asked for, the state, the latest checks and the edit version that changes need. |
| `get_writing_rules` | Read only | Returns how texts of listings are written: lengths, required fields, what is refused, the 15 languages, the subjects and how to translate. |
| `list_open_texts` | Read only | Lists the languages in which a listing has no text or an old one. Returns the English text and, for up to 3 languages asked for, the guide and the present text. |
| `get_language_guide` | Read only | Returns how to write in one language: form of address, usual words, punctuation and typical mistakes. |
| `create_submission` | Changes data | Starts a draft for a new listing from a GitHub address or the website of the product, or empty by hand. Nothing is public yet. |
| `update_listing` | Changes data | Changes facts of an own listing. Only fields you send change, but a list replaces the whole old list. |
| `set_listing_texts` | Changes data | Saves the texts of an own listing in up to 3 languages. Call it again for the rest. Show the English text to the maker first and save it after their yes: saving it says that a person has checked it. The answer says what was saved and what to look at again. |
| `restore_text` | Changes data | Brings back an earlier version of the text in one language. The present text stays among the versions. |
| `set_listing_pictures` | Changes data | Saves the logo and the pictures at the top of the page of an own listing from public https addresses: PNG, JPG or WebP. The pictures replace the whole old list. The answer says for each one whether it was saved. |
| `get_score_report` | Read only | Returns the shelf score of an own listing: nine facts about how open the maker is, and how many points each missing one gains. |
| `run_audit` | Changes data | Starts the launch check of the website of a product: does it open, is it ready for search engines and assistants, are price, papers and contact there, is it safe. The result is ready after about a minute. |
| `get_audit` | Read only | Returns the result of an audit: what to fix, what to improve and why. |
| `list_reviews` | Read only | Lists what members wrote about an own listing, with rating and the maker's reply. The words of members are marked as such. |
| `reply_to_review` | Changes data | Publishes the maker's answer to a member review of an own listing. It replaces an earlier answer. Show the text to the maker first. |
| `list_my_tickets` | Read only | Lists the maker's tickets to the support of SaaS Library, newest first, and who has to answer. New tickets and answers are written on the website. |
| `get_ticket` | Read only | Reads one of the maker's tickets with its newest messages. Links in them are left out and stand on its page. |
| `get_ownership_code` | Changes data | Returns the code that proves that a project belongs to the maker, and where to put it: a DNS record, a file on the website or in the repository, or a tag on the home page. |
| `check_ownership` | Changes data | Looks now for the DNS record, the file or the tag with the ownership code. |
| `run_checks` | Changes data | Starts the first checks of an own listing, or repeats them after a repair, also for a page that is hidden because it did not work. While they run, the answer is their progress. |
| `check_link_back` | Changes data | Looks for the link to SaaS Library on the maker's page. If it is found, the review becomes a priority: the listing goes to the front of the queue, and has its own color, a followed link and a week on the launch board. The link has to stay. |
| `join_free_queue` | Changes data | Puts a checked listing into the free queue. The maker gives nothing for it: the review takes about a week, and the page is gray, with a nofollow link and without a launch week. A link back or a payment makes it a priority at any time. Ask the maker first. |
| `get_review_options` | Read only | Shows the three ways to a review of an own listing in every state: free, with a link back, or paid. With the HTML of the link, where it has to be, its rules and what is still needed first. |
| `claim_listing` | Changes data | Starts to take over a page that SaaS Library added and that nobody owns. The maker then proves the ownership as for a new listing. Call it again for the same draft. |

The server also provides the prompt `translate_my_listing`, which helps write the texts of a listing in other languages.

The server cannot pay, delete, withdraw or hand over a listing, change your email address or your account, or write to support. Every change goes through the same checks as a change you make on the website.

## Links and support

- [SaaS Library website](https://www.saaslibrary.io/en)
- [Connection guide](https://www.saaslibrary.io/en/connect)
- [Privacy policy](https://www.saaslibrary.io/en/privacy)
- [Terms](https://www.saaslibrary.io/en/terms)
- Support: [hello@saaslibrary.io](mailto:hello@saaslibrary.io) or the [contact page](https://www.saaslibrary.io/en/contact)

Publisher: mountain explorer, s. r. o.

## License

The contents of this repository are available under the [MIT License](LICENSE). The hosted SaaS Library service is a separate service.
