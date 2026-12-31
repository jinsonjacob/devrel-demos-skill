# Google Cloud DevRel Demos

This repository contains code that supports talks, blogs, workshops, and other activities the Google Cloud Developer Relations team engages in. It serves as a central hub for practical examples and proof-of-concepts across various Google Cloud products and services.

## Generate sequence and data-flow diagrams with Repo Walkthrough

The [Repo Walkthrough skill](./agents/repo-walkthrough/skills/repo-walkthrough/SKILL.md)
traces a request, command, or job through the source code. A Mermaid sequence
diagram shows the order of calls and replies. A data-flow diagram shows what
data moves, where it changes format, and where it is stored.

To enable the skill in Codex, run these commands from your terminal.

```bash
git clone --filter=blob:none --sparse https://github.com/jinsonjacob/devrel-demos-skill.git
cd devrel-demos-skill
git sparse-checkout set agents/repo-walkthrough
mkdir -p .agents/skills
ln -s ../../agents/repo-walkthrough/skills/repo-walkthrough .agents/skills/repo-walkthrough
```

Open the cloned repository in Codex and try one of these prompts.

- **Sequence diagram only** — `$repo-walkthrough Create a Mermaid sequence diagram for one operation in <repository URL>.`
- **Data-flow diagram only** — `$repo-walkthrough Trace the data for one request in <repository URL> and create a Mermaid data-flow diagram.`
- **Full walkthrough** — `$repo-walkthrough Build an interactive walkthrough for <repository URL> and trace one representative request.`

The full walkthrough saves both diagrams in `diagrams.md` alongside
`index.html` and `data.js`. Open `diagrams.md` on GitHub or in a
Mermaid-capable Markdown viewer. See the [Repo Walkthrough demo](./agents/repo-walkthrough)
for prerequisites and video options.

## Repository Structure

The repository is organized by domain and technology area:

*   **[agents/](./agents)**: Autonomous AI agents and diagnostic tools (e.g., AIDA, Cymbal Transit).
*   **[ai-ml/](./ai-ml)**: Machine Learning demos, including Vertex AI, Gemini API, RAG techniques, and model fine-tuning.
*   **[app-dev/](./app-dev)**: Application development on Google Cloud, covering Cloud Run, Cloud Functions, and various frameworks.
*   **[codelabs/](./codelabs)**: Source code for interactive codelabs.
*   **[containers/](./containers)**: Containerization and orchestration demos for GKE and Cloud Run.
*   **[data-analytics/](./data-analytics)**: Data processing and analytics examples using BigQuery, Apache Beam, Kafka, and Dataproc.
*   **[devops/](./devops)**: Observability, CI/CD, and infrastructure management (e.g., OpenTelemetry, GitHub Actions).
*   **[infrastructure/](./infrastructure)**: Infrastructure-focused demos for AlloyDB, Load Balancing, and more.
*   **[languages/](./languages)**: Language-specific samples and libraries.
*   **[security/](./security)**: Security-focused demos and best practices.

## How to use these demos

You can clone the entire repository to explore all samples:

```bash
git clone https://github.com/GoogleCloudPlatform/devrel-demos.git
```

### Downloading a single demo

If you only want to download a specific folder without cloning the entire repository, you can use [giget](https://github.com/unjs/giget). This is faster and more efficient for trying out a single demo.

Use the following command format:

```bash
npx -y giget@latest gh+git:GoogleCloudPlatform/devrel-demos/<DEMO_PATH> <LOCAL_DEMO_FOLDER>
```

#### Example

To pull the **AIDA** agent demo into a local folder named `my-aida-demo`:

```bash
npx -y giget@latest gh+git:GoogleCloudPlatform/devrel-demos/agents/aida my-aida-demo
```

## Contributing

Please see [CONTRIBUTING.md](./.github/CONTRIBUTING.md) for details on how to contribute to this project.

## License

All code in this repository is licensed under the Apache 2.0 License. See [LICENSE](./LICENSE) for more information.
