# Maciej Piskorski

I am an software, data and AI architect with 23 years of experience in technology strategy, delivery and engineering. In
recent years I worked as an enterprise architect at Accenture.

In my spare time, I run the Polish foundation
**[Dzieciństwo Bez Smartfona](https://dziecinstwobezsmartfona.pl)** ("Smartphone-Free Childhood"). I designed and built
its whole technology stack, and I also run and maintain it. The foundation website and AI agents are part of that stack. They consist of two repositories and four
services in production:

| Repository | What it is | Main technology |
|---|---|---|
| [dbs-strona](https://github.com/dziecinstwobezsmartfona/dbs-strona) | The foundation's website and content management system. It has the content pages, the sign-up for the Parents' Pact, statistics, search, and an admin panel where editors review what the AI agent found. | Next.js 16, TypeScript, Payload CMS 3, MongoDB Atlas, S3, Brevo, Railway |
| [harcerz-zwiadowca](https://github.com/dziecinstwobezsmartfona/harcerz-zwiadowca) | An AI agent that reads the sources the foundation follows (Facebook pages, websites, and the PubMed and OpenAlex research databases) and writes a daily digest in Polish. The same repository has **harcerz-api**, the HTTP API that the website uses to show and review the digests. | Python, LangGraph, LangChain, LangSmith, Playwright, FastAPI, Docker, Supabase Postgres, Railway |

Both repositories belong to the foundation's GitHub account, and I wrote the commits in them.

## The whole system

```mermaid
flowchart LR
    visitors["Parents and visitors"] --> site
    editors["Foundation editors"] --> site

    subgraph railway["Railway"]
        site["dbs-strona<br/>Next.js + Payload CMS"]
        api["harcerz-api<br/>FastAPI in Docker"]
        s3[("S3-compatible storage<br/>media")]
    end

    subgraph local["Local machine"]
        timers["systemd timers"] --> agent
        agent["harcerz-zwiadowca agent<br/>LangGraph pipeline"]
        memory[("SQLite memory<br/>+ outbox")]
        agent <--> memory
    end

    site --> mongo[("MongoDB Atlas<br/>content, search index,<br/>pacts, subscribers")]
    site --> s3
    site --> brevo["Brevo<br/>transactional, newsletter<br/>and campaign emails"]
    site -- "bearer token, private network,<br/>typed /v1 contract" --> api
    api -- "role with limited permissions" --> pg[("Supabase Postgres<br/>digests, items,<br/>accounts, proposals")]
    agent --> pg

    agent --> sources["Facebook pages (browser),<br/>RSS/Atom feeds, PubMed, OpenAlex"]
    agent --> llm["OpenAI models<br/>small: extraction, large: judgment"]
    agent -. traces .-> langsmith["LangSmith"]
```

Every day, the agent reads new posts and research papers, scores how well they match the foundation's focus, and
publishes a digest. Editors review the digest in the website's admin panel and select or reject the posts. Their
decisions go back to the database through the API. The agent uses them in its regular account review, where it
proposes sources to add or remove. A person accepts or dismisses each proposal.

## Architecture decisions

| Decision | Why I made it | Trade-off |
|---|---|---|
| The agent runs on a local machine, and only the API runs in the cloud. | To read Facebook, the agent needs a browser profile that is logged in. On a local machine, that session stays out of the cloud, and running the agent doesn't cost anything extra. | The agent isn't highly available. To make up for it, digests that can't be published wait in a local outbox, runs that were missed while the computer was off are caught up, and a day without relevant posts still produces a short "no news" digest, so readers can see that the agent ran. |
| The website gets the agent's data only through harcerz-api. It doesn't connect to the agent's database. | Each side can change how it stores data without breaking the other. The API is also the one place that enforces the rules, for example which status changes are allowed and when a proposal can be decided. | There is one more service to deploy. The API's Docker image is small, because it contains only the API's dependencies, and the website's CI has a contract test that compares the website's types with the API's OpenAPI specification. |
| Each kind of data has the database that fits it: MongoDB for the website's content, Postgres for the agent's data and SQLite for the agent's local memory. | Payload CMS runs on MongoDB. The agent's data (digests, items, accounts, editors' verdicts and statistics over time) is relational, and Postgres can protect it with row-level security. | There are three database technologies to maintain. Each database belongs to one service, so no query has to combine data from two of them. |
| The API connects to the database as a role with limited permissions. It can read five tables, update a few columns and add accounts, and it can't delete anything. | If someone stole the API's database credentials, they couldn't delete or rewrite the agent's output. | Each new kind of write needs a new permission. A CI job applies the role to a temporary Postgres database and checks both what the role can do and what it can't. |
| The language model is one component of the pipeline, with clear inputs and outputs. All model answers are structured data, and the model refers to posts by number, so the digest can only link to posts that exist. Reading feeds and research databases, removing duplicates and publishing don't use a model. | This keeps costs down and makes the agent more reliable and easier to test. Websites and research papers don't need a model call to be read, only new Facebook posts go to the small model, and the tests run the pipeline with fake models. | The model has less freedom in what it can return. I chose this on purpose. |
| The agent proposes changes, and a person decides. | The foundation's reputation depends on what it follows and publishes. | Changes to the list of sources take longer. This is also intended. |

## Security and data protection

- Personal data (the people who signed the pact and the newsletter subscribers) is stored only on the website side,
  through a separate database connection, and it isn't written to the logs. The sign-up form validates everything on
  the server, limits how often it can be used, has a hidden field that catches bots, and doesn't reveal whether an email
  address has already signed.
- The content management system has three roles (admin, editor and viewer), and a test checks every role against every
  collection. Server-side actions check the role again before they change anything.
- The website sends security headers and a Content Security Policy in report-only mode, and it checks the origin of
  requests that change data. Its configuration is checked when it starts. CI runs `npm audit`, and Dependabot proposes
  dependency updates.
- Each API client has its own token, with either read-only or read-write access. The API compares tokens in constant
  time, and it doesn't start if no tokens are configured.
- In October 2026 I ran a [structured code review](https://github.com/dziecinstwobezsmartfona/dbs-strona/blob/main/docs/code-review.md)
  of the website. It found 30 issues, and I fixed each of them in its own commit, with tests.

## How I work

- **I plan before I write code.** Before each larger change, I wrote a plan that describes where the code stood, the
  options I considered, the decisions I made and the order of the work. You can read
  [the API plan](https://github.com/dziecinstwobezsmartfona/harcerz-zwiadowca/blob/main/docs/plans/harcerz-api.md) and
  [the other plans](https://github.com/dziecinstwobezsmartfona/harcerz-zwiadowca/tree/main/docs/plans).
- **I use AI with clear rules.** Claude Code writes much of the implementation. I design the architecture, set the rules
  the code has to follow and review every change. The rules are written down in
  [CLAUDE.md](https://github.com/dziecinstwobezsmartfona/harcerz-zwiadowca/blob/main/CLAUDE.md). Tests that replace the
  network, the browser and the models with fakes, a contract test between the two repositories and CI on every push
  help me check the result.
- **Both repositories have automated checks.** Together they have about 920 automated tests. CI also runs the linter,
  the type checker and a dependency audit on every push.

## Where to look

If you have ten minutes, these files show my approach best:

1. **A database role with limited permissions, tested in CI:**
   [sql/api_role.sql](https://github.com/dziecinstwobezsmartfona/harcerz-zwiadowca/blob/main/sql/api_role.sql) and
   [scripts/check_api_db.sh](https://github.com/dziecinstwobezsmartfona/harcerz-zwiadowca/blob/main/scripts/check_api_db.sh).
2. **Publishing that keeps digests safe when the database is unavailable** (one digest per day, a local outbox, and
   resending that doesn't create duplicates):
   [publish.py](https://github.com/dziecinstwobezsmartfona/harcerz-zwiadowca/blob/main/src/harcerz_zwiadowca/publish.py).
3. **Model calls that refer to posts by number, so the digest only links to real posts:**
   [analyze.py](https://github.com/dziecinstwobezsmartfona/harcerz-zwiadowca/blob/main/src/harcerz_zwiadowca/analyze.py).
4. **A contract test between the two repositories:**
   [contract.test.ts](https://github.com/dziecinstwobezsmartfona/dbs-strona/blob/main/lib/harcerz/contract.test.ts) and
   the typed API client [client.ts](https://github.com/dziecinstwobezsmartfona/dbs-strona/blob/main/lib/harcerz/client.ts).
5. **A public form that checks everything on the server:**
   [api/pakty/route.ts](https://github.com/dziecinstwobezsmartfona/dbs-strona/blob/main/app/%28app%29/api/pakty/route.ts).

## What I plan next

- **Content creation agent** - I want to build another agent as part of the Harcerz family, which will propose the content
  of articles and social media posts based on harcerz-zwiadowca sources. Human editors will then edit and tailor the proposals
  to their needs in line with the foundation goals
- **Chat agent** - I want to build yet another agent which will serve as chat on the website to help users find adequate materials,
  and which will "speak with our voice", meaning that it will promote the goals and ideals of the foundation and it will not engage
  any other topics, or speak against our mission
- **Evaluations for the agents** - I want to build a set of past posts labelled with the editors' verdicts and run it in
  LangSmith whenever I change a prompt or a model, so I can measure the effect of a change
- **Infrastructure as code** - for the Railway services, Supabase and the database role, to replace the manual setup
  steps that are documented now
- **Alerts for failed agent runs** - At the moment a failed run shows up in the logs and in the digest, but nobody gets
  an alert
