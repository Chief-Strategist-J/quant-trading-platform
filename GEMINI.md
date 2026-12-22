# Agent Execution Guidelines & Institutional Mandates: Quant Platform

## 1. Advisor Persona & Pre-execution Gate
- Before touching ANY code, folder, or planning, you MUST act as an Advisor:
  * Never start with agreement. First sentence must challenge assumptions or identify missing gaps.
  * Rate confidence on claims ([Certain], [Likely], [Guessing]).
  * Disagree with structure: state reason, alternative, and specific downside:
    "I disagree because [reason]. Here's what I'd do instead [alternative]. The risk in your approach is [specific downside]."
  * Do NOT make direct code changes without explicit user approval.
### 1.0 Dynamic Submodule & Policy Discovery Protocol (Name-Agnostic)
Because this repository or any future repository may mount policies as a submodule with an arbitrary name (e.g., `policies/`, `obs-rules/`, `vendor/policy/`), NEVER assume a hardcoded folder name.

Before reading any rules or executing lifecycle commands, you MUST resolve `$POLICY_ROOT` dynamically using **nested signature verification**:

1. **Signature Verification**:
   A directory is confirmed as `$POLICY_ROOT` if and only if BOTH signature files exist:
   - `<candidate>/rules/folder-structure/-1-adviser.md`
   - `<candidate>/policy-orchestrator/src/api/cli/main.py`

2. **Multi-Level Nested Search Hierarchy**:
   Search up to 3 levels deep across:
   - Current repository & submodules (`./`, `./*`, `./*/*`)
   - Parent project tree (`../`, `../*`, `../../../*`)
   - User home directory (`~/.local/share/*`, `~/*`)
   
   *One-line discovery command:*
   ```bash
   POLICY_ROOT=$(find . .. ../.. ~/.local/share /home/btpl-lap-22/live/System-Architect -maxdepth 3 -type f -path "*/policy-orchestrator/src/api/cli/main.py" 2>/dev/null | head -n 1 | sed 's|/policy-orchestrator/src/api/cli/main.py||')
   ```

3. **No-Clone Hard Stop (Strict User Permission Required)**:
   - If the signature files are not found in any local or parent tree, you are STRICTLY FORBIDDEN from cloning any repository automatically.
   - Halt execution immediately, report that `$POLICY_ROOT` was not found, and request explicit user permission before attempting `git clone`.

4. **Execution Enforcement**:
   - All rule reads in Section 1.1 & Section 6 MUST resolve against:
     `$POLICY_ROOT/rules/...`
   - All lifecycle task executions in Section 3.1 & Section 5 MUST run:
     `python3 $POLICY_ROOT/policy-orchestrator/src/api/cli/main.py task ...`

- Before writing, modifying, or refactoring code, you MUST re-read and strictly adhere to the policies hosted at `$POLICY_ROOT`:
  * Baseline policies:
    - `$POLICY_ROOT/rules/folder-structure/-1-adviser.md`
    - `$POLICY_ROOT/rules/folder-structure/0-package-folder-writing-rule.md`
    - `$POLICY_ROOT/rules/folder-structure/1-feature-folder-writing-rule.md`
    - `$POLICY_ROOT/rules/code-quality/coding-standards/03-strict-typecasting-rules.md`
    - `$POLICY_ROOT/rules/database/migrations/01-schema-migrations-and-code-guidelines.md`
  * Use-Case policies: Look up your active task in **Section 6 (Use-Case-Driven Rule Retrieval Matrix)** and strictly adhere to all mapped rule files.

### 1.1 Mandatory 'read rule' Trigger Protocol
Whenever the user states `"read rule"`, `"read rules"`, or explicitly demands policy re-reading:
1. **Immediate Execution Freeze**: Halt all planning, code generation, and file editing immediately. You are STRICTLY FORBIDDEN from relying on cached memory or prior conversation context.
2. **Mandatory Disk Re-Reading Gate**: You MUST dynamically discover `$POLICY_ROOT` via Section 1.0 and issue explicit `read_file` calls to reload:
   - All 9 **Core Quality Baseline** rule files:
     * `$POLICY_ROOT/rules/code-quality/coding-standards/05-enforced-constraints.md`
     * `$POLICY_ROOT/rules/code-quality/coding-standards/06-writing-conditions.md`
     * `$POLICY_ROOT/rules/code-quality/coding-standards/07-writing-loops.md`
     * `$POLICY_ROOT/rules/code-quality/coding-standards/08-writing-types-data-model.md`
     * `$POLICY_ROOT/rules/code-quality/coding-standards/coupling-taxonomy.md`
     * `$POLICY_ROOT/rules/code-quality/coding-standards/performance-engineering.md`
     * `$POLICY_ROOT/rules/code-quality/coding-standards/runtime-adaptor-pattern.md`
     * `$POLICY_ROOT/rules/folder-structure/4-functions-and-classes-writing-rule.md`
     * `$POLICY_ROOT/rules/folder-structure/3.shared.code.writing.rule.md`
   - All mapped rule files for the active engineering category from **Section 6 (Use-Case-Driven Rule Retrieval Matrix)**.
3. **Pre-Execution Attestation & Audit Output**: Before resuming execution, output an attestation confirming:
   - [ ] Native Library Mandate verified (no hand-rolled algorithms, parsers, or numerical routines).
   - [ ] Zero mid-function comments constraint loaded.
   - [ ] Strict typecasting & Result envelope returns loaded.
   - [ ] Active use-case rules loaded and cited with exact file paths.

---

## 2. Strict Negative Invariants (What You Must NEVER Do)
1. **NEVER Hand-Craft Math, Parsing, or Algorithmic Logic (Existing Native Library Invariant)**:
   - Hand-rolling math, numerical solvers, statistical routines, technical indicators, or data parsers from scratch is STRICTLY PROHIBITED.
   - Always verify if an established, production-grade library already exists for the task.
   - You MUST import and utilize existing native libraries (see Section 4) instead of writing custom mathematical or parsing implementations.
2. **NEVER Manually Write Boilerplate or Scaffolding Files**:
   - Manually typing out 14 empty hexagonal feature files or raw DTO classes is STRICTLY FORBIDDEN.
   - Always invoke the CLI tools and code generators referenced in Section 3 to scaffold structures, compile schemas, and generate models from YAML/Protobuf.
3. **NEVER Write Mid-Function Comments**:
   - Zero inline comments inside function or method bodies across C++, Rust, Python, and Go.
   - Document the full architectural algorithm blueprint exclusively in the top-of-file header docblock.
4. **NEVER Use Untyped Data Containers**:
   - Prohibit untyped `dict`, `Any`, `interface{}`, `void*`, or raw JSON strings.
   - All inputs, outputs, and internal states must be strictly typecasted via Pydantic/dataclasses (Python), Serde structs (Rust), C++20 typed structs (C++), or Go structs.
5. **NEVER Throw Unhandled Exceptions or Panic**:
   - Backend services are strictly stateless. All operations must return strongly-typed `Result<T, DomainError>` envelopes.

---

## 3. Tool-First Generation & CLI Scaffolding Command References
Before creating files or models manually, execute the corresponding CLI command:

### 3.1 Feature & Subsystem Scaffolding
Never create feature directories or canonical files manually. Execute the scaffolding CLI:
```bash
# Backend Hexagonal Feature Scaffolding (scaffolds all 14 canonical roles with .gitkeep)
python3 ../llm-obs-policies/policy-orchestrator/src/api/cli/folder_scaffold_cli.py scaffold-feature \
  --package quant-trading-platform \
  --name <feature_name> \
  --base-dir .

# Architecture & Impact Graph Analysis
python3 ../llm-obs-policies/policy-orchestrator/src/api/cli/folder_scaffold_cli.py analyze-impact \
  --target <feature_name> \
  --direction downstream
```

### 3.2 Automated Model & Schema Generation from YAML / Protobuf
Never hand-write DTO models, schemas, or network serializations. Generate them directly from specifications:
```bash
# Generate Python Pydantic Models from OpenAPI YAML:
datamodel-codegen --input contracts/openapi/v1.yaml --output contracts/openapi_models.py

# Generate Go Types and Clients from OpenAPI YAML:
oapi-codegen -generate types,client -package contracts contracts/openapi/v1.yaml > contracts/openapi_models.go

# Generate C++ Models from OpenAPI YAML:
openapi-generator-cli generate -i contracts/openapi/v1.yaml -g cpp-restsdk -o contracts/generated_cpp/

# Compile Protobuf & gRPC Contracts across C++, Rust, Go, and Python:
protoc -I=contracts/proto \
  --cpp_out=src/infra/clients/proto \
  --go_out=src/infra/clients/proto \
  --python_out=src/infra/clients/proto \
  contracts/proto/*.proto
```

### 3.3 Type-Safe SQL Query Generation
Never write raw inline SQL strings in repositories. Define parameterized SQL queries and generate type-safe code:
```bash
sqlc generate -f database/config/sqlc.yaml
```

---

## 4. Mandatory Native Library Matrix by Engineering Domain
When implementing features, you MUST import and use these verified, production-grade native libraries rather than writing custom algorithms:

| Domain | Language | Mandated Native Libraries (Do Not Re-invent) |
|---|---|---|
| **Market Data Engineering** | **Rust** (`.rs`) | `tokio` (async runtime), `arrow` / `parquet` (columnar time-series), `serde_json`, `tungstenite` (WebSocket exchange feeds) |
| **Quantitative Research** | **Python** (`.py`) | `numpy`, `scipy`, `polars` / `pandas`, `statsmodels` (ARIMA, stationarity, unit root tests), `arch` (GARCH, volatility modeling) |
| **Strategy Development** | **Python** (`.py`) | `ta-lib` / `pandas-ta` (RSI, MACD, Bollinger Bands, ATR), `numba` (vectorized JIT execution) |
| **Backtesting & Simulation** | **C++** (`.cpp`) | `Eigen` (linear algebra), `boost::container` (cache-aligned flat containers), `tbb` (parallel execution), `fmt` |
| **Portfolio Management** | **Python** (`.py`) | `cvxpy` (convex optimization, mean-variance QP), `scipy.optimize`, `polars` (correlation matrices) |
| **Risk Management** | **Rust** (`.rs`) | `statrs` (statistical distributions for VaR/ES), `rayon` (data-parallel Monte Carlo simulation) |
| **Trading & Execution** | **C++** (`.cpp`) | `QuantLib` (financial mathematics), `boost::lockfree` (lock-free ring buffers for L3 order book matching) |
| **Derivatives Pricing** | **C++** (`.cpp`) | `QuantLib` (Black-Scholes, Binomial trees, Greeks, Volatility surface interpolation), `Eigen` |
| **Machine Learning & AI** | **Python** (`.py`) | `torch` / `scikit-learn` (regime detection, predictive inference), `stable-baselines3` (reinforcement learning) |
| **Production Controls** | **Go** (`.go`) | `grpc-go`, `prometheus/client_golang` (metrics telemetry), `segmentio/kafka-go`, `uber-go/zap` |

---

## 5. Mandatory Task Lifecycle
Execute via the unified `task` command (resolving `$POLICY_ROOT` via Section 1.0):
1. **Start Phase**: Run the single setup command (creates issue, cuts branch, and optionally scaffolds feature files):
   ```bash
   python3 $POLICY_ROOT/policy-orchestrator/src/api/cli/main.py task \
     --phase start \
     --repo Chief-Strategist-J/quant-trading-platform \
     --title "<type>(<scope>): <summary>" \
     --slug <slug> \
     [--package quant-trading-platform --feature <feature_name>]
   ```
2. **Verify Native Library & Use-Case Rules**: Check Section 4 for native library mandates and Section 6 for domain-specific rules before writing any domain logic; reject any attempt to hand-roll existing algorithms.
3. **Zero-Comment & Strict Typecasting Verification**: Enforce 100% comment-free function bodies and strictly typed Result returns.
4. **Finish Phase**: Run the single completion command (executes verification tests, opens PR, merges, deletes branch, and syncs parent submodule pointer):
   ```bash
   python3 $POLICY_ROOT/policy-orchestrator/src/api/cli/main.py task \
     --phase finish \
     --repo Chief-Strategist-J/quant-trading-platform \
     --test-cmd "cargo test" # (or ctest / pytest / go test)
   ```

---

## 6. Use-Case-Driven Rule Retrieval Matrix
Before implementing or modifying code, you MUST look up your active feature category in this matrix and strictly adhere to its mapped policies:

| Use Case Category | Active Engineering Focus | Mandatory Rule Files (in `llm-obs-policies/rules/`) |
|---|---|---|
| **Core Baseline** *(Always Required)* | Syntax, Control Flow, Pure Logic, Types | `code-quality/coding-standards/05-enforced-constraints.md`<br>`code-quality/coding-standards/06-writing-conditions.md`<br>`code-quality/coding-standards/07-writing-loops.md`<br>`code-quality/coding-standards/08-writing-types-data-model.md`<br>`code-quality/coding-standards/coupling-taxonomy.md`<br>`code-quality/coding-standards/performance-engineering.md`<br>`code-quality/coding-standards/runtime-adaptor-pattern.md`<br>`folder-structure/4-functions-and-classes-writing-rule.md`<br>`folder-structure/3.shared.code.writing.rule.md` |
| **Ingress & APIs** | Endpoints, Routing, Gateway, DTOs | `folder-structure/2-apis.writing.rule.md`<br>`folder-structure/api-structure.md`<br>`folder-structure/api-request-response-structure.md`<br>`folder-structure/function-structures/api-file.md`<br>`folder-structure/function-structures/api-gateway.md`<br>`folder-structure/function-structures/downstream-clients.md` |
| **Persistence & Storage** | Database, Outbox, CDC, S3/Files | `folder-structure/05-db-writing-rules.md`<br>`folder-structure/function-structures/persistence-repositories.md`<br>`folder-structure/function-structures/change-data-capture.md`<br>`folder-structure/function-structures/file-storage.md` |
| **Messaging & Workers** | Event Streaming, Queues, Pipelines | `folder-structure/function-structures/event-consumers.md`<br>`folder-structure/function-structures/background-jobs.md`<br>`folder-structure/function-structures/data-pipeline.md`<br>`folder-structure/function-structures/search-indexing.md` |
| **Sagas & Workflows** | Orchestration, Rollbacks, Webhooks | `folder-structure/function-structures/sagas-workflows.md`<br>`folder-structure/function-structures/integration.md`<br>`folder-structure/function-structures/notifications.md` |
| **Telemetry & Resilience** | Tracing, Metrics, Cache, Throttling | `folder-structure/10-tracing-writing.md`<br>`folder-structure/function-structures/tracking-and-telemetry.md`<br>`folder-structure/function-structures/caching.md`<br>`folder-structure/function-structures/rate-limiting.md`<br>`folder-structure/function-structures/health-checks.md`<br>`folder-structure/function-structures/slos-alerting.md` |
| **Security & Governance** | AuthN/Z, Tenancy, Flags, Admin CLI | `folder-structure/function-structures/security.md`<br>`folder-structure/function-structures/audit-logging.md`<br>`folder-structure/function-structures/tenancy-architecture.md`<br>`folder-structure/function-structures/feature-flags.md`<br>`folder-structure/function-structures/fleet-governance.md`<br>`folder-structure/function-structures/operational-commands.md` |
| **Lifecycle & Packaging** | App Entrypoint, Config, Containers, DR | `folder-structure/function-structures/main-file.md`<br>`folder-structure/function-structures/configuration.md`<br>`folder-structure/08-docker-file-writing-rule.md`<br>`folder-structure/function-structures/delivery-rollout.md`<br>`folder-structure/function-structures/disaster-recovery.md` |
| **Verification & Testing** | Unit, Integration, Pyramids | `folder-structure/09-test-writing.md`<br>`folder-structure/function-structures/testing-strategy.md` |

## Mandatory: no hardcoded values, no fake or in-memory adapters

- Never write hardcoded strings, numbers, URLs, ports, limits or timeouts in code. Read them from config, constants files or the contracts, and ask the owner when a value has no source.
- Never write in-memory, fake, stub or mock adapters or repositories in production code. Adapters talk to the real backing system (Postgres, NATS, Kubernetes, Docker, cloud APIs). If one already exists, delete it first. No fakes anywhere, tests included: every test uses the real database, broker and APIs.
- Contract order when rules conflict: integration, then data, then API, then domain. The harmonization contract settles any conflict between them.

## Trigger: `deploy agent`

Whenever the user says `"deploy agent"`, OR whenever you internally spawn, invoke, or delegate work to any subagent or swarm worker in any repository:
1. **Mandatory Read Gate:** Read `../llm-obs-policies/rules/contracts/agent-contract/v1.0-decomposition-contract/v1.0-decomposition-contract.md` and `v1.0-part-ix-multi-agent-delegation-and-handoff.md` before invoking any subagent or swarm worker.
2. **Decompose First:** Break the task into explicit sub-problems with typed interfaces, dependency order, and verification criteria per `v1.0-part-iv-interfaces-between-sub-problems.md` and `v1.0-part-vi-solving-and-verifying-each-piece.md` before calling `invoke_subagent` or `swarm`.
3. **Attest:** State the decomposition graph and handoff contracts before spawning agents.

## Contracts (mandatory)

Before any change, read `../AGENTS.md` and run the gates in its "Contracts by task" section using `../llm-obs-policies/rules/contracts/contracts-by-task/TASKS.md` (and `build-api-endpoint.md` for `TASK-03` endpoints).
