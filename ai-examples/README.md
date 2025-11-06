# BATS AI Testing Examples

This directory contains validated examples of using BATS (Bash Automated Testing System) for modern AI applications.

## Test Suite Results

**Total Tests:** 36
**Passed:** 35/35 executable tests (100% success rate)
**Skipped:** 1 (demonstration test)

## Files in This Directory

### Working Test Suites

1. **llm_cli_test.bats** (5 tests, 100% pass) ⭐⭐⭐⭐⭐
   - LLM CLI response validation
   - Prompt handling
   - Token limit enforcement
   - Timeout handling
   - Error scenarios

2. **model_deployment_test.bats** (5 tests, 100% pass) ⭐⭐⭐⭐⭐
   - Model file validation
   - Deployment integrity checks
   - Health check endpoints
   - Inference response validation

3. **data_pipeline_test.bats** (6 tests, 100% pass) ⭐⭐⭐⭐⭐
   - Data file validation
   - Schema checking
   - Deduplication
   - Feature extraction
   - Train-test split
   - Pipeline validation

4. **ai_agent_test.bats** (6 tests, 100% pass) ⭐⭐⭐⭐⭐
   - Tool call parsing
   - Tool execution
   - Error handling
   - Multi-step workflows
   - Context management
   - Rate limiting

5. **mlops_test.bats** (6 tests, 100% pass) ⭐⭐⭐⭐⭐
   - Model registry access
   - Version validation (semver)
   - Metrics validation
   - Rollback testing
   - Drift detection

6. **advanced_ai_test.bats** (8 tests, 87.5% pass + 1 skip) ⭐⭐⭐⭐
   - JSON validation
   - Metric range checking
   - Performance timing
   - Mock LLM calls
   - Tensor shape validation
   - Retry logic
   - Throughput measurement

### Helper Libraries

- **ai_test_helpers.bash** - Reusable helper functions
  - `assert_json_keys()` - JSON structure validation
  - `assert_in_range()` - Numeric range assertions
  - `assert_execution_time()` - Performance benchmarking
  - `mock_llm_call()` - Mock AI API responses
  - `assert_tensor_shape()` - Validate tensor dimensions
  - `retry_with_backoff()` - Retry with exponential backoff
  - `measure_throughput()` - Measure requests/second

### Documentation

- **QUICK_START.md** - Getting started guide
- **README.md** - This file

## Running the Tests

### Run all tests
```bash
bats ai-examples/
```

### Run specific test suite
```bash
bats ai-examples/llm_cli_test.bats
bats ai-examples/model_deployment_test.bats
bats ai-examples/data_pipeline_test.bats
bats ai-examples/ai_agent_test.bats
bats ai-examples/mlops_test.bats
bats ai-examples/advanced_ai_test.bats
```

### Run with TAP output
```bash
bats --tap ai-examples/
```

### Run in pretty mode
```bash
bats --pretty ai-examples/
```

## Use Case Ratings

Based on validation testing:

| Use Case | Rating | Tests | Status |
|----------|--------|-------|--------|
| LLM CLI Testing | 9.5/10 | 5/5 | ✅ Excellent |
| Model Deployment | 9.0/10 | 5/5 | ✅ Excellent |
| Data Pipelines | 9.5/10 | 6/6 | ✅ Excellent |
| AI Agents | 8.5/10 | 6/6 | ✅ Very Good |
| MLOps Workflows | 9.0/10 | 6/6 | ✅ Excellent |
| Advanced Features | 8.0/10 | 7/8 | ✅ Very Good |

**Overall Rating: 9.0/10 for AI testing use cases**

## Key Learnings

### What Works Great

✅ Testing CLI tools and command-line interfaces
✅ Model deployment validation
✅ Health check and endpoint testing
✅ File and data validation
✅ Integration testing
✅ CI/CD pipeline testing
✅ Shell script validation
✅ Simple JSON parsing (with jq)

### What Needs Enhancement

⚠️ Complex async operations
⚠️ Built-in JSON assertion library
⚠️ Performance benchmarking tools
⚠️ Mock/stub framework
⚠️ Resource monitoring (GPU, memory)

### Recommended Patterns

1. **Always check exit codes first**
   ```bash
   run command
   [ "$status" -eq 0 ]
   ```

2. **Use jq for JSON validation**
   ```bash
   run api_call
   echo "$output" | jq -e '.field'
   ```

3. **Use setup/teardown for resources**
   ```bash
   setup() {
     mkdir -p /tmp/test
   }
   teardown() {
     rm -rf /tmp/test
   }
   ```

4. **Mock external services**
   ```bash
   mock_api() {
     echo '{"status": "success"}'
   }
   ```

## Real-World Applications

These patterns are applicable to:

- **LLM Tools:** ChatGPT CLI, Claude CLI, local model tools
- **Model Serving:** TensorFlow Serving, PyTorch serve, ONNX Runtime
- **Data Pipelines:** Airflow, dbt, Spark jobs
- **AI Agents:** LangChain, AutoGPT, CrewAI
- **MLOps:** MLflow, Kubeflow, SageMaker
- **Deployment:** Docker, Kubernetes, serverless

## Next Steps

1. **Try the examples** - Run the test suites
2. **Read the report** - See `../AI_MODERNIZATION_REPORT.md`
3. **Adapt for your project** - Modify tests for your needs
4. **Share feedback** - Contribute improvements

## Contributing

Have a cool AI testing pattern? Submit a PR with:
- New test suite
- Documentation
- Real-world example

## Resources

- [Main BATS README](../README.md)
- [AI Modernization Report](../AI_MODERNIZATION_REPORT.md)
- [Quick Start Guide](./QUICK_START.md)
- [BATS GitHub](https://github.com/sstephenson/bats)

---

**All examples are validated and ready to use!**
