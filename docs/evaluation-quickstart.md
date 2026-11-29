# Reproduce a RAG run, an agent run and a CI gate

Run these commands from the repository root with Node.js 22 or newer.
They use the committed synthetic datasets and make no model or tool calls.

## Inspect a retrieval run

```sh
node src/cli.mjs rag-run datasets/rag-synthetic.json --k 5 --min-recall 1 --min-citation-accuracy 1
```

The command prints JSON with `gate: "pass"` and exits 0. It scores the
retrieved IDs and the supplied citation quotes against the labeled fixture.
Exact quote containment checks citation evidence. Judging entailment is
outside the scope of this run.

## Inspect an agent trace

```sh
node src/cli.mjs agent-run datasets/agent-synthetic.json
```

This also exits 0 and prints `gate: "pass"`. It compares recorded tool names,
arguments, order and completion labels. The commands recorded in the fixture
are data.

## Run all three gates in a disposable directory

```sh
run_dir=$(mktemp -d)
mkdir "$run_dir/baselines"
cp -R datasets "$run_dir/"
cp evalops.config.json "$run_dir/"

for suite in deterministic rag agent; do
  node src/cli.mjs baseline-create "$run_dir/evalops.config.json" --suite "$suite"
done

node src/cli.mjs gate "$run_dir/evalops.config.json" --out "$run_dir/gate.json" --junit "$run_dir/junit.xml"
```

The gate exits 0. Its evidence reports `gate: "pass"` for the deterministic,
RAG and agent suites. The commands create files exclusively, so use a fresh
directory for a second run. To see a deliberate regression, change the first
agent fixture case's recorded completion flag in the **disposable** copy and
run the gate again with a different output path:

```sh
node --input-type=module - "$run_dir/datasets/agent-synthetic.json" <<'JS'
import { readFileSync, writeFileSync } from 'node:fs';

const path = process.argv[2];
const data = JSON.parse(readFileSync(path, 'utf8'));
data.cases[0].actualCompleted = !data.cases[0].expectedCompleted;
writeFileSync(path, JSON.stringify(data, null, 2));
JS
node src/cli.mjs gate "$run_dir/evalops.config.json" --out "$run_dir/failure.json"
```

This exits 1 and reports a failed agent suite. Invalid inputs, incompatible
baselines and I/O errors exit 2. Reports are unsigned. In CI, compare against
reviewed, trusted baselines rather than generating them from the candidate
revision. See [Reusable CI gates](ci-gates.md) for baseline rules.

After inspecting the reports, remove the directory created by this example:

```sh
rm -r -- "${run_dir:?run the disposable-directory example first}"
```
