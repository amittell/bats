# Quick Start Guide: BATS for AI Applications

## Installation

```bash
git clone https://github.com/sstephenson/bats.git
cd bats
./install.sh /usr/local
```

## 5-Minute Tutorial

### 1. Test an LLM CLI Tool

Create `test_llm.bats`:

```bash
#!/usr/bin/env bats

@test "LLM responds to prompt" {
  run your-llm-cli "Hello, AI!"
  [ "$status" -eq 0 ]
  [[ "$output" =~ "response" ]]
}
```

Run it:
```bash
bats test_llm.bats
```

### 2. Test Model Deployment

Create `test_deployment.bats`:

```bash
#!/usr/bin/env bats

setup() {
  export MODEL_PATH="/opt/models/my-model"
}

@test "Model files exist" {
  [ -f "$MODEL_PATH/model.bin" ]
  [ -f "$MODEL_PATH/config.json" ]
}

@test "Model server is healthy" {
  run curl -s http://localhost:8080/health
  [ "$status" -eq 0 ]
  [[ "$output" =~ "healthy" ]]
}
```

### 3. Test Data Pipeline

Create `test_pipeline.bats`:

```bash
#!/usr/bin/env bats

@test "Input data has correct schema" {
  columns=$(head -1 data.csv | awk -F',' '{print NF}')
  [ "$columns" -eq 10 ]
}

@test "Pipeline produces output" {
  run python pipeline.py --input data.csv
  [ "$status" -eq 0 ]
  [ -f "output/processed.csv" ]
}
```

## Helper Functions for AI

Create `ai_helpers.bash`:

```bash
# Assert JSON has key
assert_json_has() {
  echo "$1" | jq -e ".$2" > /dev/null
}

# Assert metric in range
assert_metric_ok() {
  value=$1
  min=$2
  max=$3
  awk -v val="$value" -v min="$min" -v max="$max" \
    'BEGIN {exit !(val >= min && val <= max)}'
}

# Run with timeout
run_with_timeout() {
  timeout "$1" "${@:2}"
}
```

Load in your tests:

```bash
#!/usr/bin/env bats

load ai_helpers

@test "API returns valid JSON" {
  response='{"status": "ok", "accuracy": 0.95}'
  run assert_json_has "$response" "status"
  [ "$status" -eq 0 ]
}
```

## CI/CD Integration

### GitHub Actions

```yaml
name: AI Tests
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - name: Install BATS
        run: |
          git clone https://github.com/sstephenson/bats.git
          cd bats
          sudo ./install.sh /usr/local
      - name: Run tests
        run: bats tests/**/*.bats
```

### GitLab CI

```yaml
test:
  script:
    - apt-get update && apt-get install -y bats
    - bats tests/
```

## Best Practices

1. **One test file per component**
   - `test_model.bats`
   - `test_api.bats`
   - `test_pipeline.bats`

2. **Use setup/teardown for resources**
   ```bash
   setup() {
     export TEMP_DIR=$(mktemp -d)
   }
   teardown() {
     rm -rf "$TEMP_DIR"
   }
   ```

3. **Test exit codes first**
   ```bash
   run command
   [ "$status" -eq 0 ]  # Always check this
   # Then check output
   ```

4. **Use jq for JSON**
   ```bash
   run api_call
   accuracy=$(echo "$output" | jq -r '.metrics.accuracy')
   ```

5. **Mock external services**
   ```bash
   # Don't call real OpenAI API in tests
   mock_openai() {
     echo '{"choices":[{"text":"test"}]}'
   }
   ```

## Common Patterns

### Testing JSON API

```bash
@test "API endpoint works" {
  run curl -s http://localhost:8080/predict -d '{"text":"hello"}'
  [ "$status" -eq 0 ]

  # Parse response
  prediction=$(echo "$output" | jq -r '.prediction')
  [ -n "$prediction" ]
}
```

### Testing Performance

```bash
@test "Inference under 100ms" {
  start=$(date +%s%3N)
  run model_inference
  end=$(date +%s%3N)

  duration=$((end - start))
  [ "$duration" -lt 100 ]
}
```

### Testing with Fixtures

```bash
setup() {
  cp fixtures/sample.json $BATS_TMPDIR/
}

@test "Processes sample data" {
  run process $BATS_TMPDIR/sample.json
  [ "$status" -eq 0 ]
}
```

### Retry Logic

```bash
@test "Flaky API succeeds eventually" {
  attempts=0
  until run api_call && [ "$status" -eq 0 ]; do
    attempts=$((attempts + 1))
    [ "$attempts" -lt 3 ] || return 1
    sleep 1
  done
}
```

## Examples by Use Case

See the `ai-examples/` directory:

- `llm_cli_test.bats` - Testing LLM command-line tools
- `model_deployment_test.bats` - Model serving and health checks
- `data_pipeline_test.bats` - ETL and data validation
- `ai_agent_test.bats` - Multi-agent systems
- `mlops_test.bats` - MLOps workflows
- `advanced_ai_test.bats` - Advanced features

## Resources

- [BATS README](../README.md)
- [AI Modernization Report](../AI_MODERNIZATION_REPORT.md)
- [TAP Specification](http://testanything.org)

## Get Help

If you have questions:
1. Check existing examples
2. Read the BATS wiki
3. Open an issue on GitHub
