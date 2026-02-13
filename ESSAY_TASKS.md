# library-import-ranker-test1: Task Descriptions

This document describes the key tasks that the **library-import-ranker-test1** function must perform to fulfill the quality, value, and sentiment evaluations defined in ESSAY.md. Each task evaluates a distinct dimension of library suitability, producing comparative rankings that integrate into the overall assessment.

---

## Task 1: API Ergonomics and Developer Experience Ranking
**Type**: Vector Function (`api-ergonomics-ranker-test1`)

**Purpose**: Compare candidate libraries head-to-head on the quality of their APIs and the day-to-day developer experience they provide.

**What it evaluates**:
- **Intuitiveness**: Can developers predict the API without constant documentation reference? Do method names, parameter orders, and return types follow language and ecosystem conventions?
- **Consistency**: Is the API internally consistent in naming, patterns, and design philosophy? Do similar operations follow similar patterns?
- **Discoverability**: Can developers find what they need through IDE autocompletion and logical organization, or must they memorize non-obvious conventions?
- **Error messages**: When things go wrong, does the library provide clear, actionable error messages or cryptic stack traces?
- **Type support**: For typed languages/TypeScript, are type definitions excellent? Do types flow correctly through operations?
- **Composability**: Can library pieces be used independently and combined flexibly, or does using one feature require buying into the entire philosophy?
- **Boilerplate**: How much ceremony is required for common operations? Low boilerplate indicates good ergonomics.

**Why it matters**: A library with a beautiful API that aligns with developer mental models will be used correctly, extended confidently, and maintained happily. Poor API ergonomics compound friction with every interaction, leading to misuse, abstraction layers, and eventual replacement.

**Output**: A probability distribution over candidate libraries where higher scores indicate superior developer experience and API quality.

---

## Task 2: Contextual Fit and Compatibility Ranking
**Type**: Vector Function (`contextual-fit-ranker-test1`)

**Purpose**: Evaluate how well each library fits the specific technical context provided by the user — the project's runtime, framework, architecture, constraints, and existing dependencies.

**What it evaluates**:
- **Runtime compatibility**: Does the library work in the target environment (browser, Node.js, serverless, embedded, etc.)?
- **Framework alignment**: Does it integrate naturally with the project's framework? React libraries should feel React-native; Django libraries should follow Django conventions.
- **Language version compatibility**: Does it require language features or versions the project cannot use?
- **Architectural alignment**: Does the library's paradigm (callback vs. async/await, mutable vs. immutable, OOP vs. functional) match the project's architecture?
- **Dependency compatibility**: Does its dependency tree conflict with existing dependencies? Are there version conflicts or transitive dependency bloat?
- **Bundle size and footprint**: For client-side or resource-constrained environments, does size fit within budget? Is it tree-shakeable?
- **Existing ecosystem fit**: Does it have plugins, extensions, or integrations for the project's existing toolchain?

**Why it matters**: A library is not evaluated in a vacuum. Perfect ergonomics mean nothing if the library doesn't run in the target environment or clashes with the project's architecture. Contextual fit determines whether adoption is smooth or requires painful adaptation.

**Output**: A probability distribution where higher scores indicate better alignment with the specific project context.

---

## Task 3: Reliability and Maturity Ranking
**Type**: Vector Function (`reliability-maturity-ranker-test1`)

**Purpose**: Assess which libraries are stable, proven foundations for production software versus risky bets that may fail in non-trivial scenarios.

**What it evaluates**:
- **Track record**: How long has the library been in active production use across diverse environments?
- **Version stability**: Does it follow semantic versioning? How frequent are breaking changes? Is the API stable or still in flux?
- **Bug density and responsiveness**: Are issues triaged and fixed promptly? Or is there a backlog of thousands of open issues with no response?
- **Test coverage**: Does the library maintain comprehensive test suites with active CI/CD? Test coverage signals maintainer commitment to reliability.
- **Edge case handling**: Does it handle nulls, concurrent access, large data sets, Unicode, timezones gracefully? Or does it silently produce incorrect results?
- **Production adoption**: Is it used by significant, demanding projects and companies with strict quality requirements?
- **Regression discipline**: When bugs are fixed, are regression tests added? Or do fixed bugs reappear?

**Why it matters**: Software projects are long-lived. A library chosen today may need to serve for years. Reliability distinguishes libraries that will be stable foundations from those that will cause production incidents and force emergency migrations.

**Output**: A probability distribution where higher scores indicate greater reliability and production readiness.

---

## Task 4: Maintenance Health and Longevity Ranking
**Type**: Vector Function (`maintenance-health-ranker-test1`)

**Purpose**: Evaluate the probability that each library will be actively maintained throughout the project's lifetime, avoiding the risk of depending on abandoned or orphaned code.

**What it evaluates**:
- **Maintainer diversity**: Is it maintained by a single person (high bus factor risk), a small team, or a large organization?
- **Commit cadence**: Is development active with recent commits addressing issues and updating dependencies? Or has the repository been stale for 12+ months?
- **Release frequency**: Are releases regular and well-documented, indicating organizational health?
- **Funding and sponsorship**: Is the library financially supported through corporate backing or significant sponsorship?
- **Community engagement**: Is there an active community contributing PRs, reporting issues, and helping others?
- **Succession planning**: Are there multiple maintainers with merge access? Is internal knowledge distributed or concentrated?
- **Dependency maintenance**: Are the library's own dependencies kept current, or do stale transitive dependencies accumulate security vulnerabilities?

**Why it matters**: A library perfectly suited today but abandoned tomorrow is a ticking time bomb. Maintenance health determines whether the library will evolve with the ecosystem or become legacy debt requiring eventual replacement.

**Output**: A probability distribution where higher scores indicate healthier long-term maintenance prospects.

---

## Task 5: Documentation and Learning Curve Ranking
**Type**: Vector Function (`documentation-learning-ranker-test1`)

**Purpose**: Compare how easy it is for developers (and teams) to learn, adopt, and effectively use each library, considering both official documentation and community resources.

**What it evaluates**:
- **Getting started experience**: Can a developer go from zero to a working example in minutes? Is there a clear quickstart guide?
- **API reference completeness**: Is every public function, class, and configuration option documented with types, parameters, return values, and exceptions?
- **Conceptual guides**: Are there guides explaining the library's mental model, philosophy, and architecture — not just *how* but *why*?
- **Examples and recipes**: Are there practical examples covering common use cases? Can developers find solutions to specific problems quickly?
- **Migration guides**: When upgrading major versions, are breaking changes documented with specific remediation steps?
- **Community resources**: Are there blog posts, tutorials, videos, Stack Overflow answers, forum discussions supplementing official docs?
- **Searchability**: Can developers find answers through search? Are error messages googlable?
- **Learning curve proportionality**: Is the learning curve appropriate to the library's complexity?

**Why it matters**: Documentation is the bridge between a library's potential and its actual utility. Brilliant design with terrible documentation is practically inaccessible. Good documentation accelerates adoption, reduces mistakes, and enables teams to become productive quickly.

**Output**: A probability distribution where higher scores indicate superior documentation and easier learning curves.

---

## Task 6: Security Posture Ranking
**Type**: Vector Function (`security-posture-ranker-test1`)

**Purpose**: Evaluate the security risk profile of each library, considering vulnerability history, security practices, supply chain integrity, and update discipline.

**What it evaluates**:
- **Vulnerability history**: Has it had known CVEs? Were they addressed promptly and responsibly?
- **Security practices**: Does it follow security best practices — input validation, safe cryptographic operations, careful data handling?
- **Dependency chain security**: Is the library's own dependency tree secure, or do transitive dependencies carry vulnerabilities?
- **Supply chain integrity**: Is it published through verified, secure channels? Are releases signed? Is the build process reproducible?
- **Privilege minimization**: Does it request only necessary permissions? Excessive privilege requests are red flags.
- **Audit history**: Has it been professionally audited? Are results public?
- **Update discipline**: Are security patches backported to supported versions? Is there a security policy (SECURITY.md)?

**Why it matters**: Security vulnerabilities in dependencies are among the most common attack vectors. A single vulnerable library can compromise an entire application. Security posture determines whether a library is a safe foundation or a liability.

**Output**: A probability distribution where higher scores indicate lower security risk and better security practices.

---

## Task 7: Community and Ecosystem Strength Ranking
**Type**: Vector Function (`community-ecosystem-ranker-test1`)

**Purpose**: Assess the vibrancy, helpfulness, and extensiveness of the community and ecosystem surrounding each library.

**What it evaluates**:
- **Community size and activity**: How many contributors, stars, forks, active users? While vanity metrics alone, they indicate the pool of available help and breadth of battle-testing.
- **Responsiveness**: When developers ask questions (issues, forums, Stack Overflow, Discord), do they get helpful, timely answers?
- **Plugin and extension ecosystem**: Are there third-party plugins, middleware, adapters, integrations reducing custom code needs?
- **Corporate adoption**: Is it used by major companies? Corporate adoption brings stability (companies contribute fixes) and credibility (enterprise vetting).
- **Contributor diversity**: Are contributions spread across many developers or concentrated in one? Diverse bases are more resilient.
- **Ecosystem coherence**: Does it fit naturally within a broader ecosystem of compatible tools? Does it play well with others?

**Why it matters**: A library is not just code — it's an ecosystem. Community strength determines how quickly problems are solved, how many integrations exist, and how the library evolves. A weak community means you're on your own.

**Output**: A probability distribution where higher scores indicate stronger communities and richer ecosystems.

---

## Task 8: Performance Characteristics Scoring
**Type**: Mapped Scalar Task (completion-based, normalized into distribution)

**Purpose**: Evaluate each library's performance characteristics against the specific requirements and constraints in the provided context.

**What it evaluates**:
- **Runtime performance**: How fast is the library for the operations the project needs? Are there benchmarks? How does it compare to alternatives for the specific workload?
- **Memory efficiency**: Memory consumption, leak potential, footprint for resource-constrained environments?
- **Startup time**: Initialization speed — critical for serverless, CLI tools, frequently-restarted processes?
- **Bundle size**: For client-side applications, what's the bundle impact? Is it tree-shakeable? Can unused features be excluded?
- **Scalability**: Does performance degrade gracefully under load, or does it cliff at certain thresholds?
- **Optimization opportunities**: Are there escape hatches for performance-critical paths? Can it be tuned for specific workloads?
- **Benchmarking honesty**: Are claimed benchmarks reproducible and representative of real workloads, or synthetic and flattering?

**Why it matters**: Performance is not always the most important dimension — but when it matters, it matters absolutely. A perfectly ergonomic library that's too slow for the use case is unsuitable. Performance must be evaluated against the specific context's requirements.

**Output**: Scores per library (via mapped scalar evaluation), normalized into a probability distribution where higher scores indicate better performance fit for the context.

---

## Task 9: Licensing and Legal Suitability Scoring
**Type**: Mapped Scalar Task (completion-based, normalized into distribution)

**Purpose**: Evaluate whether each library's license is compatible with the project's legal requirements, corporate policies, and other dependencies.

**What it evaluates**:
- **License type**: MIT/Apache 2.0 (permissive), GPL variants (copyleft), AGPL (network copyleft), proprietary (commercial restrictions)?
- **License compatibility**: Is the license compatible with the project's own licensing and other dependencies?
- **Corporate policy compliance**: Does it comply with organizational legal policies? Many enterprises prohibit GPL dependencies in commercial products.
- **Patent grants**: Does the license include patent grants (Apache 2.0 does; MIT doesn't)?
- **Attribution requirements**: What attribution is required? Where must it appear (documentation, binaries)?
- **Transitive licensing**: What are the licenses of the library's dependencies? A permissive library with GPL transitive dependencies may still impose copyleft.

**Why it matters**: Licensing is often overlooked until it becomes a blocking issue. License incompatibility can force removal of an otherwise perfect library late in development. Legal suitability is often a binary pass/fail per library against context, making it well-suited to mapped scalar evaluation.

**Output**: Scores per library (via mapped scalar evaluation), normalized into a probability distribution where higher scores indicate better legal compatibility with the context.

---

## Task 10: Holistic Suitability Assessment
**Type**: Vector Function (`holistic-suitability-ranker-test1`)

**Purpose**: Provide an integrative, holistic comparison of libraries considering all dimensions together, detecting fatal flaws, aligning strengths with context priorities, and producing a final overall suitability ranking.

**What it evaluates**:
- **Fatal flaw detection**: Does any library have a disqualifying flaw in a critical dimension (incompatible license, critical unpatched vulnerability, complete abandonment)?
- **Strength alignment**: Which library's strengths best align with the project's stated priorities? Performance-critical contexts should weight performance heavily; rapid prototyping should weight ergonomics and learning curve.
- **Risk profile**: What is the overall risk of choosing each library across all dimensions? Consider maintenance abandonment risk, security exposure, performance inadequacy, team adoption failure.
- **Opportunity cost**: What is lost by choosing each library over alternatives? The best choice minimizes regret across dimensions.
- **Context weighting**: Sensitivity to context type — hobby project vs. enterprise software, startup prototype vs. medical device, greenfield vs. legacy system integration.
- **Trade-off coherence**: Do the trade-offs make sense? A library might be the best on API ergonomics but worst on security — is that acceptable for this context?

**Why it matters**: Individual dimensions can conflict. The holistic assessment integrates all signals into a final judgment, respecting that the "best" library is the one whose strengths align with context priorities and whose weaknesses are acceptable trade-offs. This is the capstone evaluation that produces the final recommended ranking.

**Output**: A probability distribution representing the overall suitability of each library for the given context, integrating insights from all other tasks.

---

## Summary

These ten tasks decompose the complex question "which library should I import?" into structured, evaluable dimensions. Eight are **vector function tasks** that produce comparative rankings directly. Two are **mapped scalar tasks** (performance and licensing) that evaluate each library individually against context-specific requirements before normalization. Together, they provide comprehensive, multi-dimensional analysis that transforms library selection from an ad-hoc decision into a rigorous evaluation process.
