## Hey 👋, I'm [Vinod](https://vinodk.net)

**Engineering Director building AI platforms, and the teams that ship on them.**

[vinodk.net](https://vinodk.net) · [LinkedIn](https://www.linkedin.com/in/vinodkanneganti/) · [X](https://x.com/vinodkanneganti)

### What I lead
- **Multi-brand commerce platform:** I lead 40+ engineers building a shared platform (Next.js, Spring Boot WebFlux) that serves multiple consumer brands from one codebase.
- **AI in production:** my teams built MCP tool servers connecting an enterprise conversational AI platform to customer-facing chatbots across those brands.
- **Forward-deployed by design:** my teams run on FDE principles. Engineers sit close to the business and customer-facing teams who have the problem, own the outcome from discovery through production, and measure success by adoption, not by delivery.

### What I'm building with AI
I build self-hosted software factories on Claude Code: an issue goes in, and a reviewed, tested pull request comes out.

- **Issue → triage → design → spec → implement → review → verify → PR.** Agents do the work; people answer scoping questions, pick a design from screenshots of working variants, approve the spec and merge.
- **The workflow is a spec, not a script.** Workers, stages and approval gates are declared in the [Open Factory Spec](https://github.com/warpdotdev/open-factory-spec), and a small engine walks that graph. Rules route the work; a model is asked only when a rule can't decide.
- **Evidence over claims.** A verifier agent runs the app like a user would, then the host re-runs the build and tests itself in a clean container. An LLM judge grades every stage.
- **Measured before it changes.** Benchmark suites replay pinned tasks against different models and prompts, so a factory change ships on numbers, not a hunch.
- **Agents never hold the keys.** Each agent works in its own sandboxed checkout with no GitHub token; the host checks every change against protected paths before pushing a draft PR.
- **Deterministic guardrails:** architecture and stack rules enforced as pre-push checks on agent output, not left to model judgment.

First real build: a market-data and investor-discussion web app, from a written PRD to a merged PR with 70 passing tests, for about $20 of agent time.

### How I think about AI platforms
- Paved roads over one-off pilots: shared tooling (MCP, evals, guardrails) that every team builds on.
- Evals and human approval gates before autonomy.
- Measure the system like you test the product: benchmarks before and after every change.
- Platform teams that work forward-deployed: build with the product teams, not just for them.

**Stack:** TypeScript/React · Next.js · Java/Spring Boot · Kotlin Multiplatform · Python · Claude Code & Agent SDK · MCP · Docker · GCP

📫 Talking about AI platforms, software factories or forward-deployed engineering teams? [LinkedIn](https://www.linkedin.com/in/vinodkanneganti/)
