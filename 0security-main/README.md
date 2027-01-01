```markdown
<p align="center">
  <a href="https://21.security/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="docs/assets/readme/header-dark.svg">
      <img src="docs/assets/readme/header-light.svg" alt="21 security" width="900">
    </picture>
  </a>
</p>

<h1 align="center">Build better AI agents and ship safer code</h1>

<p align="center">
  <sub>By the Swiss Applied AI &amp; Cybersecurity Research Lab</sub>
</p>

<p align="center">
  <sub>Backed by</sub>
  <a href="https://www.ycombinator.com/companies/21security"><img src="docs/assets/readme/y-combinator.png" alt="Y Combinator" width="116" height="24" align="middle"></a>
</p>

<p align="center">
  <a href="https://www.producthunt.com/products/21security?embed=true&amp;utm_source=badge-featured&amp;utm_medium=badge&amp;utm_campaign=badge-21security" target="_blank" rel="noopener noreferrer"><img alt="21 security - Open source AI agents that find and fix security holes | Product Hunt" width="250" height="54" src="https://api.producthunt.com/widgets/embed-image/v1/featured.svg?post_id=1392298&amp;theme=light&amp;t=1798739674510"></a>
</p>

<p align="center">
  <a href="https://github.com/21sec-labs/21security/releases/latest"><img src="https://img.shields.io/github/v/release/21sec-labs/21security" alt="Latest release"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-Apache--2.0-blue" alt="Apache-2.0 license"></a>
  <a href="https://github.com/21sec-labs/21security/stargazers"><img src="https://img.shields.io/github/stars/21sec-labs/21security?style=flat" alt="GitHub stars"></a>
</p>

<p align="center">
  Open-source testing, prompt optimization and security for code, AI applications and agents.<br>Give developers and coding agents a way to verify changes before they merge.
</p>

<p align="center">
  <a href="https://21.security/docs/"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/readme/nav-docs-dark.svg"><img src="docs/assets/readme/nav-docs-light.svg" alt="Documentation" height="48"></picture></a>
  <a href="https://21.security/research/"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/readme/nav-research-dark.svg"><img src="docs/assets/readme/nav-research-light.svg" alt="Security research" height="48"></picture></a>
  <a href="#quick-start"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/readme/nav-install-dark.svg"><img src="docs/assets/readme/nav-install-light.svg" alt="Install locally" height="48"></picture></a>
  <a href="https://21.security/enterprise/"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/readme/enterprise-button-dark.svg"><img src="docs/assets/readme/enterprise-button-light.svg" alt="Enterprise" height="48"></picture></a>
</p>

<p align="center">
  <img src="docs/assets/readme-cli-demo.gif" alt="Terminal recording: 21 security scans a small vulnerable Express app, lists three findings, then fixes the SQL injection on a branch and runs the tests" width="100%">
</p>

## Choose a workspace

Run `21security` and use the switcher at the top left. Each workspace opens its own tools and reports.

| Workspace | What you can test |
| --- | --- |
| **Code Security** | [Review code changes](https://21.security/docs/findings/) from developers and coding agents. Inspect evidence, propose fixes on a branch and run your project’s tests. |
| **AI Evals** | [Compare prompts and models](https://21.security/docs/prompt-evals/) on the same cases. See which answers got worse, track cost and latency when available, and [generate prompt variants](https://21.security/docs/prompt-evals/#suggesting-prompt-variants-with-your-own-model) with your model. |
| **AI Security** | [Red team a model, app or agent](https://21.security/docs/ai-security/#red-team-from-a-config-file). [Inspect model files](https://21.security/docs/ai-security/#check-model-files) before loading them and [review agent permissions](https://21.security/docs/ai-security/#check-agent-configuration). |

## Quick start

21 security is one npm package for Node.js 24 or newer. Try it without installing, or install it:

```bash
npx 21security --help          # run it once, nothing to install
npm install -g 21security      # or install the `21security` command (alias `21`)

```

npm is the only package registry 21 security publishes to. The `21security` package is not on npm yet: it is published from the first release with npm publishing turned on. Until then, use the install script, which installs the same package from the GitHub release (verified against the release checksums) with the foxguard scanner, or Docker:

```bash
curl -fsSL [https://raw.githubusercontent.com/21sec-labs/21security/main/install.sh](https://raw.githubusercontent.com/21sec-labs/21security/main/install.sh) | bash
docker run --rm ghcr.io/21sec-labs/21security:latest --help

```

[Windows, Docker and source installs](https://www.google.com/url?sa=E&source=gmail&q=https://21.security/docs/)

[Auto-improve a prompt](https://www.google.com/search?q=%23auto-improve-a-prompt) · [Test AI behavior without an API key](https://www.google.com/search?q=%23test-ai-behavior) · [Compare prompts in the console](https://www.google.com/search?q=%23compare-prompts-in-the-console)

### Use the CLI

```bash
21security scan ./your-repo   # Review code in the terminal
21security                    # Open the web console

```

Without a model, the local scanner reports unverified leads. For model review, connect a provider or use an existing Codex login.

```bash
21security models connect

```

You can also set `ANTHROPIC_API_KEY` or `OPENAI_API_KEY`. [Model setup](https://www.google.com/search?q=https://21.security/docs/models/) · [CLI reference](https://www.google.com/search?q=https://21.security/docs/commands/)

To add checks to every pull request, run the following command in your repository. It opens a setup PR on GitHub.

```bash
21security ci init --pr

```

Only scan code you own or are authorized to test.

### Test and improve an AI application

With the [current source build](https://www.google.com/search?q=https://21.security/docs/ai-evals/) and an `evaluation.yaml` in your project, run the following commands.

```bash
21 test                           # Measure the current prompt
21 improve --variants 2 --rounds 2 # Try up to four alternatives
21 compare previous latest        # Inspect changes across saved runs

```

The second round uses earlier drafts and development scores to guide the next attempt. Your generation model gets no ticket text or replies from those tests. Review the recommendation, then test your chosen prompt under the same ID to compare it against the original.

### Auto-improve a prompt

> Improve support ticket routing. Return exactly one queue name and check for regressions.

The original prompt returned answers like `**Queue Name:** Access`. Our application expected `access`. We used GPT-6 Luna to rewrite the prompt and Gemma 4 E4B to route 36 synthetic tickets.

| Prompt | Exact matches |
| --- | --- |
| Original | 0/36 |
| First round, best of two | 28/36 |
| Second round, best of two | 36/36 |

On 12 separate tickets, `21 compare` found **12 fixes and no regressions**. The winning prompt used 961 tokens, up from 883. To require a cost reduction as well, add `--min-savings 30` and supply target pricing. Missing prices make the savings decision inconclusive.

[Inspect every draft and reply, or reproduce the two-model run](https://www.google.com/search?q=examples/support-routing/live/README.md%23two-rounds-with-separate-models).

### Test AI behavior

A support assistant routes a password reset to `billing`. The queue exists, so a format check passes. A test for the **right queue** catches the mistake.

Try the [support routing suite](https://www.google.com/search?q=examples/support-routing/README.md) from a checkout of this repo. It grades saved replies without a model or API key. This example requires a [current source build](https://www.google.com/search?q=https://21.security/docs/%23install): replace `21` with `node /absolute/path/to/21security/packages/cli/dist/index.js`.

```bash
cd examples/support-routing
21 test \
  --prompt prompts/candidate.txt --model-outputs replies/candidate.json --require-complete --no-history

```

Both candidate replies pass. [Compare the baseline](https://www.google.com/search?q=examples/support-routing/README.md%23compare-both-prompts) to see the failed case. Change the [prompts](https://www.google.com/search?q=examples/support-routing/prompts/), [cases](https://www.google.com/search?q=examples/support-routing/cases/tickets.yaml) or [checks](https://www.google.com/search?q=examples/support-routing/checks/routing.yaml) independently. Record fresh replies after changing a prompt.

Need a check specific to your product? [Write a verifier in Python or JavaScript](https://www.google.com/search?q=examples/custom-verifiers/README.md). The example grades the same saved replies in both languages and shows how a 100% pass rate can hide a missing label.

For a live app, [configure a target](https://www.google.com/url?sa=E&source=gmail&q=https://21.security/docs/prompt-evals/) and run `21 test` from the directory containing `evaluation.yaml`.

### Compare prompts in the console

Run `21security` and select **AI Evals → Evaluations → View example**. Edit a response or select **Changed verdicts only** to see which cases improved or regressed. The example runs without an API key.

## Before you ship

* [Audit dependencies](https://www.google.com/search?q=https://21.security/docs/dependency-audit/) for advisories and license issues. Generate a CycloneDX software inventory without a model key.
* Check [post-quantum readiness](https://www.google.com/search?q=https://github.com/21sec-labs/foxguard%23security-modes) with the separate Foxguard CLI and review the inventory in the console.
* Add [code review](https://www.google.com/search?q=https://21.security/docs/ci/) and [AI regression checks](https://www.google.com/search?q=https://21.security/docs/redteam-ci/) to pull requests.
* Run evaluations from [Python and pytest](https://www.google.com/search?q=https://21.security/docs/python/) or [TypeScript and Node.js](https://www.google.com/search?q=https://21.security/docs/programmatic-api/). Use [Vitest, Jest or Chai](https://www.google.com/search?q=https://21.security/docs/test-matchers/) in existing test suites. Grade [recorded production traces](https://www.google.com/search?q=https://21.security/docs/production-traces/) with the same assertions.
* Bundle [release evidence](https://www.google.com/search?q=https://21.security/docs/cra-evidence/) for offline verification. [Enterprise](https://www.google.com/search?q=enterprise/README.md) adds signing, shared findings and custom roles.

See [self-hosting](https://www.google.com/search?q=https://21.security/docs/self-hosting/), the [feature guide](https://www.google.com/search?q=https://21.security/docs/features/) and [command reference](https://www.google.com/search?q=https://21.security/docs/commands/).

[21verse](https://www.google.com/search?q=packages/21verse/README.md) is the research-stage analysis engine for compiled programs with no source. It is a separate install.

## Contributing

Report bugs in [issues](https://www.google.com/search?q=https://github.com/21sec-labs/21security/issues), improve the docs, or write a skill or extension. Start with the [contributing guide](https://www.google.com/search?q=.github/CONTRIBUTING.md), and open an issue before large changes. To report a vulnerability in 21 itself, see [SECURITY.md](https://www.google.com/search?q=.github/SECURITY.md).

## License

[Apache-2.0](https://www.google.com/search?q=LICENSE). The `enterprise/` folder is source-available under the 21 security Enterprise License ([enterprise/LICENSE](https://www.google.com/search?q=enterprise/LICENSE)): you can read and change it, and production use needs a license key. See [enterprise/README.md](https://www.google.com/search?q=enterprise/README.md).

```

```
