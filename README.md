# algoum examples

Examples of what you can do with the SEC filing data from [algoum.de](https://algoum.de).

> **Important:** Everything in this repository is an illustrative example. Nothing
> here is **investment advice, a financial recommendation or a solicitation** to
> buy, sell or trade any security, nor a recommendation to invest in any form. The
> figures shown come from backtests, i.e. calculations on historical data. Past
> performance is not a reliable indicator of future results. Trading securities can
> result in the loss of the capital invested. Any decision you make is your own and
> at your own risk. See also the [algoum disclaimer](https://algoum.de/legal/disclaimer).

Each example takes a simple trading idea, runs it on historical data from
[algoum.de](https://algoum.de) and shows what comes out, what it costs and where the
limits of the calculation are.

## Examples

| Example | What it is about |
| --- | --- |
| [Insider purchases: hold for one day](insider-one-day/insider-one-day.ipynb) | Officers and directors must report their share purchases to the SEC on Form 4. What happens if you buy after each such public filing and sell on the next day? Backtest July 2020 to August 2026 with a portfolio of 10 or 7 slots, built on [algoum insider transactions](https://algoum.de/docs/reference#listInsiderTransactions). |

## Viewing the notebooks

The examples are Jupyter notebooks. GitHub renders them directly, including all
tables and charts, so you do not need to install anything.

The notebooks were run against the full data, and their outputs are saved in the
file. The price and spread data is licensed and therefore not included in this
repository. Re-running the examples requires access to that data.

## What "insider" means here

It means **publicly reported** purchases by people in a company's management. These
filings are required by law and visible to everyone. The examples have nothing to do
with illegal insider trading, i.e. trading on non-public information. Why such
filings carry information is summarised, with the published research, on
[algoum.de/research](https://algoum.de/research#insider).

## Get the data

- [Create an account](https://algoum.de/signup) and follow
  [Getting started](https://algoum.de/docs/getting-started)
- [API reference](https://algoum.de/docs/reference) and
  [methodology](https://algoum.de/docs/methodology)
- [algoum MCP server](https://algoum.de/docs/mcp) for AI assistants
- [Pricing](https://algoum.de/docs/pricing)
