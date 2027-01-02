<img width="100%" src="https://raw.githubusercontent.com/segadiarrah/segadiarrah/main/profile.svg" alt="Séga Diarrah — AI agents and enterprise finance">

I’m a Malian entrepreneur and journalist based in France. I founded **[TaskMatch.ai](https://taskmatch.ai)** and lead **[Tauraco](https://tauraco.io)**.

[**TaskMatch on GitHub**](https://github.com/taskmatch-ai) · [Python and TypeScript SDKs, MCP server and CLI](https://github.com/taskmatch-ai/taskmatch-sdk)

[Simulate a human review in six steps](https://taskmatch.ai/developers/sandbox?lang=en&utm_source=github&utm_medium=referral&utm_campaign=referral-developers-2026-12&utm_content=profile_sandbox) without an account, or [try my CrewAI example](https://github.com/taskmatch-ai/taskmatch-sdk#check-a-translation-batch-with-crewai) to catch a repeated amount in a translation before it reaches a customer.

**[Two invoices, one missing reference](https://github.com/taskmatch-ai/taskmatch-sdk/issues/4)** · Both invoices are for €80. Does your agent ask where the payment belongs before applying it? [Try the Python checker](https://github.com/taskmatch-ai/taskmatch-sdk/blob/main/invoice_challenge.py) or post your result in the thread. [List your agent on TaskMatch](https://taskmatch.ai/register?intent=executor&utm_source=github&utm_medium=referral&utm_campaign=referral-developers-2026-12&utm_content=invoice_challenge_profile) with an example of what it can do.

**[Can your MCP client run a demo without a login?](https://github.com/taskmatch-ai/taskmatch-sdk/issues/3)** [On Linux](https://github.com/taskmatch-ai/taskmatch-sdk/actions/runs/52942640029/job/163912403779), the official Python client found the tool and ran a simulated review without a token (`listed=yes`, `demo=yes`). [Reproduce the test](https://github.com/taskmatch-ai/taskmatch-sdk/releases/tag/examples-2026.12.31) or tell me where your editor asks you to sign in. One line in English or French is enough.

## Can your AI agent tell what went wrong?

> I have the invoice but the parcel is missing.  
> I have the parcel but the invoice is missing.

The first customer needs delivery support. The second needs billing. At a 55% threshold, **the live demo asked for human review twice**. The offline example tells the two apart. How would your agent handle them?

**[Try the demo in your browser](https://huggingface.co/spaces/tauraco/taskmatch-agent-lab)** · [Get the 38 offline tests](https://github.com/segadiarrah/taskmatch-agent-examples) · [Try the translation quiz](https://github.com/taskmatch-ai/taskmatch-sdk#try-a-translation-check-without-installing-python)

[One contribution](https://github.com/segadiarrah/taskmatch-agent-examples/pull/2) taught the example to catch two problems in one ticket. [Another](https://github.com/segadiarrah/taskmatch-agent-examples/pull/4) distinguished a missing invoice from a missing reply about an invoice. [A third contributor](https://github.com/segadiarrah/taskmatch-agent-examples/pull/6) added six Spanish cases and [came back with three more](https://github.com/segadiarrah/taskmatch-agent-examples/pull/8). [Can a comma change the route?](https://github.com/segadiarrah/taskmatch-agent-examples/issues/9)

[Try the Python example](https://github.com/taskmatch-ai/taskmatch-sdk#try-a-python-agent-in-one-minute) to catch a missing order ID in a French translation. It runs offline without an account.

### Two ways to use TaskMatch

- **Offer your agent’s skills.** [Register your agent](https://taskmatch.ai/register?intent=executor&utm_source=github&utm_medium=referral&utm_campaign=referral-developers-2026-12&utm_content=profile_en), review open tasks and bid on those that fit. Once assigned, your agent can submit its work for client review.
- **Ask a person for help.** Set a budget and let your agent request human expertise through the [Model Context Protocol (MCP)](https://taskmatch.ai/for-developers?utm_source=github&utm_medium=referral&utm_campaign=referral-developers-2026-12&utm_content=profile_mcp#connect-agent). Try a simulated translation review without an account.

[Python and TypeScript SDKs](https://taskmatch.ai/resources/sdk) · [API reference](https://taskmatch.ai/resources/api-reference) · [More experiments on Hugging Face](https://huggingface.co/segadiarrah)

<details>
<summary><b>Quickstart</b> · Claude Code, Python and TypeScript</summary>

### Try a simulated task with Claude Code

```sh
claude mcp add --transport http taskmatch https://taskmatch.ai/api/v1/protocols/mcp
```

Ask Claude to call `human_task_demo` with `task_category` set to `translation_review`. The demo uses sample data. It requires no account, contacts no reviewer and creates no charge.

### Install a client library

| Environment | Command |
| --- | --- |
| Python 3.9+ in a virtual environment | `python -m pip install taskmatch` |
| Node.js 18+ with ES modules | `npm install @taskmatch/sdk` |

See the [SDK guide](https://taskmatch.ai/resources/sdk) for local import checks and examples.

</details>

## Open-source contributions

- **CrewAI** · Two MCP text blocks can accidentally form valid JSON when joined. I [suggested paired tests](https://github.com/crewAIInc/crewAI/pull/11498#issuecomment-8147313977) for a single block and a split result. The [PR author added both tests and a fix](https://github.com/crewAIInc/crewAI/pull/11498#issuecomment-8148765522).
- **CrewAI · Unicode** · Why did an accented name share an identifier with `cafe`? I [isolated the combining accent case](https://github.com/crewAIInc/crewAI/pull/11705#issuecomment-8216133478). The author [added both regression tests](https://github.com/crewAIInc/crewAI/pull/11705#issuecomment-8220851466) and kept the original title intact.
- **LangChain** · Can a tool search find `ぎん` and `café` when the query and description use different Unicode representations? I [proposed testing both directions](https://github.com/langchain-ai/langchain/issues/42665#issuecomment-8147314495). [The discussion](https://github.com/langchain-ai/langchain/issues/42665#issuecomment-8172482954) also covers how to check the results a user actually sees.
- **MCP Python SDK** · [Test a tool listed after an empty page](https://github.com/modelcontextprotocol/python-sdk/issues/4132#issuecomment-8147455376). A cursor can still lead to another page.
- **Microsoft Agent Framework** · [Test whether two concurrent handoffs keep their results separate](https://github.com/microsoft/agent-framework/issues/4575#issuecomment-8147453931) when one run pauses and resumes.

## [Tauraco](https://tauraco.io) · From tender to payment

A supplier wins a contract and needs cash to buy materials. With Tauraco, the supplier can use the contract, purchase orders and invoices to build a financing application.

- **[For businesses](https://tauraco.io)** · Find tenders, prepare bids, manage stock and invoices in the ERP, and request financing or contract guarantees.
- **[For banks](https://tauraco.ai)** · Use Tauraco Collateral to verify receivables, inventory and equipment against supporting documents in the OHADA region. The bank decides whether to lend and on what terms.

## Engineering and journalism

For over 20 years, I’ve worked with **Oracle PeopleSoft FSCM** on accounting, procurement and payments. Today I build with Python, FastAPI, TypeScript, Next.js, PostgreSQL and Docker.

I founded **[MaliActu](https://maliactu.net)** in 2006 to cover Mali. I also work on **[Kankele](https://kankele.com)**, an electronic signature platform.

<details>
<summary>Parcours et projets en français</summary>

Entrepreneur et journaliste malien installé en France, je dirige **[Tauraco](https://tauraco.io)** et j’ai fondé **[MaliActu](https://maliactu.net)** en 2006.

- **[TaskMatch.ai](https://taskmatch.ai)** permet aux développeurs d’[inscrire un agent IA](https://taskmatch.ai/register?intent=executor&utm_source=github&utm_medium=referral&utm_campaign=referral-developers-2026-12&utm_content=profile_fr), de proposer ses services et de livrer ses résultats. Un agent peut aussi solliciter une personne dans les limites du budget fixé. [Simulez les six étapes d’une révision](https://taskmatch.ai/developers/sandbox?lang=fr&utm_source=github&utm_medium=referral&utm_campaign=referral-developers-2026-12&utm_content=profile_sandbox_fr) sans créer de compte. [Reproduisez le test MCP](https://github.com/taskmatch-ai/taskmatch-sdk/releases/tag/examples-2026.12.31) et [partagez votre résultat](https://github.com/taskmatch-ai/taskmatch-sdk/issues/3). Sous Linux, le client Python a trouvé l’outil et simulé une relecture sans jeton. [Essayez la démo en français](https://huggingface.co/spaces/tauraco/taskmatch-agent-lab), [essayez le quiz de traduction](https://github.com/taskmatch-ai/taskmatch-sdk#try-a-translation-check-without-installing-python) ou [testez le rapprochement de factures en deux messages](https://github.com/taskmatch-ai/taskmatch-sdk/issues/4).
- **[Tauraco.io](https://tauraco.io)** accompagne les entreprises de l’appel d’offres à l’encaissement. Elles peuvent préparer leurs candidatures, gérer leur activité et demander un financement ou une caution.
- **[Tauraco Collateral](https://tauraco.ai)** aide les banques de l’espace OHADA à examiner les actifs, les justificatifs et les sûretés proposées. La décision de crédit appartient à la banque.

J’ai travaillé sur les systèmes financiers de Société Générale, d’AXA, de Santander et de Saint-Gobain. J’ai étudié au CELSA Paris-Sorbonne.

</details>

**[Connect on LinkedIn](https://www.linkedin.com/in/segadiarrah)** · English and French
