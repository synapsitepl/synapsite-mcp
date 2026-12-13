# synapsite MCP: price list and quotes for AI assistants

A public, read-only [MCP](https://modelcontextprotocol.io) server run by [synapsite](https://synapsite.pl), a web and AI studio from Lublin, Poland. An AI assistant connected to it can read our price list, calculate a quote with the same model as the calculator on [synapsite.pl/cennik](https://synapsite.pl/cennik), compare website prices in Poland and check grant rounds for digital projects.

Answers are in Polish, amounts in PLN.

- Endpoint: `https://synapsite.pl/mcp`
- Transport: Streamable HTTP, no sessions, no login, JSON responses
- Protocol versions: 2025-11-25, 2025-06-18, 2025-03-26, 2024-11-05
- Official MCP registry: `pl.synapsite/cennik`
- Documentation (Polish): [synapsite.pl/serwer-mcp](https://synapsite.pl/serwer-mcp)

## Tools

Every tool only reads data that is already public on synapsite.pl and carries `readOnlyHint`.

| Tool | What it returns | Parameters |
|---|---|---|
| `uslugi` | services with the "from" price, lead time and page address, plus packages | `szukaj`, `filar` (optional) |
| `usluga` | one service: the problem it solves, scope, customer questions | `slug` |
| `wycena` | an indicative quote from the site calculator's model, with line items and totals; when the choice fits a package, also the package | `rodzaj`, `dodatki`, `opieka` |
| `ceny_rynkowe` | medians from a study of 40 public website price lists of Polish agencies and freelancers | `typ`, `firmy` (optional) |
| `nabory_dotacji` | grant rounds for software projects, with today's state, source and the day it was checked | none |
| `kontakt` | e-mail, phone, contact form, address | none |

## Connect

Claude Code:

```
claude mcp add --transport http synapsite https://synapsite.pl/mcp
```

Claude on the web and in the app: add a custom connector with the address `https://synapsite.pl/mcp`.

Any other MCP client: address `https://synapsite.pl/mcp`, transport Streamable HTTP.

Check from a terminal:

```
npx @modelcontextprotocol/inspector --cli https://synapsite.pl/mcp --transport http --method tools/list
```

## Try it

Ask the assistant, in Polish or English:

- "Ile kosztuje strona wizytówka z czatem AI i planem opieki w synapsite?" (uses `wycena`)
- "Jaka jest mediana cen landing page w Polsce?" (uses `ceny_rynkowe`)
- "Które nabory dotacji na oprogramowanie trwają teraz?" (uses `nabory_dotacji`)

A quote from the server is indicative, like the calculator on the site. The exact scope and price are given in writing after a short call.

## Data

The server stores nothing, sends nothing and contacts no one. Query contents are not kept. As with any page of the site, the hosting provider keeps basic server logs, described in the [privacy policy](https://synapsite.pl/polityka-prywatnosci).

## A server like this for your company

We build the same kind of server for other companies, with their own offer, price list and quote logic, so AI assistants answer about them from their data. Contact: [synapsite.pl/kontakt](https://synapsite.pl/kontakt), kontakt@synapsite.pl.

---

# Serwer MCP synapsite: cennik i wycena dla asystentów AI

Publiczny serwer [MCP](https://modelcontextprotocol.io) studia [synapsite](https://synapsite.pl) z Lublina. Tylko odczytuje dane. Asystent AI podłączony do serwera sprawdzi nasz cennik, policzy wycenę tak samo jak kalkulator na [synapsite.pl/cennik](https://synapsite.pl/cennik), porówna ceny stron w Polsce i sprawdzi nabory dotacji.

Adres: `https://synapsite.pl/mcp`. Pełna dokumentacja po polsku: [synapsite.pl/serwer-mcp](https://synapsite.pl/serwer-mcp).
