# Pillar 2: Cognitive Reliability

## Philosophy

> *"Measure, Don't Assume"* - If you cannot quantify reliability, you do not have a reliable system. Intuition is not evidence.

Cognitive reliability addresses the correctness problem: ensuring outputs are accurate, grounded, and trustworthy. Unlike traditional software bugs (deterministic and reproducible), AI failures are probabilistic-hallucinations, drift, and inconsistency emerge unpredictably.

**The goal:** Validate outputs, detect drift, and continuously improve through measurement.

---

## Core Concepts

### 1. Self-Reflection & Correction

**Principle:** Make agents critique their own outputs before finalizing decisions.

For high-stakes decisions, single-pass reasoning is insufficient. Self-reflection adds a validation layer where the agent reviews its own work.

**Two Approaches:**

**Chain-of-Thought with Reflection:**
1. Agent generates initial answer with reasoning
2. Agent critiques its own reasoning (identify flaws, biases, missing context)
3. Agent revises answer based on critique
4. Return final answer

**Multi-Agent Debate:**
1. Multiple agents independently generate answers
2. Agents debate their solutions (argue for/against each approach)
3. Consensus mechanism selects final answer (majority vote, confidence-weighted, or meta-agent arbitration)

**When to Use:**
- High-stakes decisions (medical diagnosis, legal advice, financial transactions)
- Complex reasoning tasks (multi-step math, code generation, strategic planning)
- Low-confidence outputs (agent uncertainty score <0.7)

**Trade-offs:**
- **Cost:** 2-5x more LLM calls
- **Latency:** 2-3x slower response time
- **Accuracy:** 15-40% reduction in error rate (domain-dependent)

**Implementation Pattern:**

```pseudocode
function selfReflect(userQuery):
    # Step 1: Generate initial answer
    initialAnswer = llm.generate(userQuery)

    # Step 2: Self-critique
    critique = llm.generate(
        "Review this answer for errors, biases, and gaps: " + initialAnswer
    )

    # Step 3: Revise based on critique
    finalAnswer = llm.generate(
        "Original: " + initialAnswer +
        "\nCritique: " + critique +
        "\nProvide revised answer:"
    )

    return finalAnswer
```

---

### 2. Structured Outputs

**Principle:** Force outputs into predictable formats for deterministic validation.

LLMs produce unstructured text. Structured outputs (JSON, enums, regex-constrained) enable programmatic validation and downstream integration.

**Three Techniques:**

| Technique | Use Case | Example |
|-----------|----------|---------|
| **JSON Schema** | Complex nested data | `{"sentiment": "positive", "confidence": 0.92, "entities": [...]}` |
| **Forced Choice (Enums)** | Classification tasks | `status: ["approved", "rejected", "needs_review"]` |
| **Regex Constraints** | Formatted strings | Email, phone numbers, dates |

**Benefits:**

- **Validation:** Reject malformed outputs before they reach production
- **Type Safety:** Integrate with strongly-typed codebases
- **Consistency:** Eliminate format variations ("yes" vs "Yes" vs "true")

**Implementation Pattern:**

```pseudocode
schema = {
    "type": "object",
    "properties": {
        "action": {"enum": ["approve", "reject", "escalate"]},
        "confidence": {"type": "number", "minimum": 0, "maximum": 1},
        "reasoning": {"type": "string"}
    },
    "required": ["action", "confidence"]
}

function processWithSchema(userQuery):
    rawOutput = llm.generate(userQuery)

    try:
        structuredOutput = validateSchema(rawOutput, schema)
        return structuredOutput
    catch ValidationError:
        # Retry with schema in prompt
        retryOutput = llm.generate(
            userQuery + "\nRespond in JSON format: " + schema
        )
        return validateSchema(retryOutput, schema)
```

---

### 3. Human-in-the-Loop (HITL) Protocols

**Principle:** Use humans as a safety net for edge cases-not a crutch for poor engineering.

HITL adds human review for high-stakes or low-confidence decisions. The goal is to **reduce HITL over time** through active learning.

**Confidence-Based Escalation:**

```mermaid
graph TD
    A[Agent Output] --> B{Confidence > 0.9?}
    B -->|Yes| C[Auto-Execute]
    B -->|No| D{Confidence > 0.7?}
    D -->|Yes| E[Execute with Warning]
    D -->|No| F[Escalate to Human]
    F --> G[Human Decision]
    G --> H[Add to Golden Dataset]
    H --> I[Retrain Model]
```

**Design Patterns to Reduce HITL:**

| Pattern | Description | Example |
|---------|-------------|---------|
| **Active Learning** | Add human corrections to training data | HITL corrections → golden dataset → model retraining |
| **Staged Rollout** | Start with 100% HITL, reduce over time | Month 1: 100% review → Month 3: 10% review |
| **Confidence Calibration** | Improve agent's self-awareness | Train model to predict its own accuracy |
| **Batch Review** | Group similar low-confidence cases | Human reviews 50 refund requests at once |

**Metrics:**

- **HITL Rate:** % requests requiring human review (target: <10%)
- **HITL Response Time:** Median time from escalation to human decision (target: <5 minutes)
- **Override Rate:** % times humans overrule agent (target: <20%)

*Note: The <10% HITL target corresponds to L3 (Supervised) maturity. Teams at L4 (Autonomous) target <5%. See [Progressive Autonomy Model](../pillars/operational-excellence.md#3-ai-ops-mindset-progressive-autonomy) for level-specific targets.*

**Anti-Pattern:** Using HITL for all decisions because "we don't trust the AI." This defeats the purpose of automation.

---

### 4. Confidence Calibration

**Principle:** A model that says "I'm 80% confident" should be correct 80% of the time. Most LLMs are overconfident.

Confidence calibration measures the alignment between a model's predicted confidence and its actual accuracy. Poorly calibrated models undermine HITL routing — if confidence scores are unreliable, you can't trust them to decide when to escalate.

**Measuring Calibration — Expected Calibration Error (ECE):**

1. Bin all predictions by confidence level (e.g., 0-10%, 10-20%, ..., 90-100%)
2. For each bin, calculate the average confidence and actual accuracy
3. ECE = weighted average of |accuracy - confidence| across all bins

| Confidence Bin | Good Calibration (Accuracy) | Poor Calibration (Accuracy) |
|---------------|---------------------------|---------------------------|
| 90-100% | 91% correct | 68% correct (overconfident) |
| 70-80% | 74% correct | 72% correct (acceptable) |
| 50-60% | 53% correct | 61% correct (underconfident) |
| 20-30% | 27% correct | 45% correct (underconfident) |

**Target:** ECE < 10% (the "Within 10%" target in Metrics & Observability).

**Improving Calibration:**

| Technique | How It Works | When to Use |
|-----------|-------------|-------------|
| **Temperature scaling** | Apply a learned temperature parameter to logits on a held-out calibration set | Post-hoc calibration; works with any model |
| **Verbalized confidence prompting** | Ask the model to rate its own confidence (1-100%), then calibrate these self-reports against actual accuracy | When logit access is unavailable (API-only models) |
| **Multi-sample consistency** | Run the same query N times (N=5+), measure agreement rate as a proxy for confidence | When you need confidence estimates without prompt changes |

**When to Re-Calibrate:**

- After model updates or version changes
- After significant input drift is detected
- Quarterly at minimum, even without detected changes
- After any change to system prompts or tool configurations

---

### 5. Drift Detection

**Principle:** Monitor for distribution shifts in inputs, outputs, and model behavior.

AI systems degrade over time as real-world data drifts from training data. Proactive drift detection prevents silent failures.

**Three Types of Drift:**

| Drift Type | What Changes | Example | Detection Method |
|------------|--------------|---------|------------------|
| **Input Drift** | User query distribution | COVID pandemic shifts customer support queries | Embedding divergence, statistical tests |
| **Output Drift** | Agent response patterns | Model starts refusing more queries | Sentiment shift, keyword frequency |
| **Model Drift** | Underlying model behavior | GPT-4 version update changes reasoning style | A/B test old vs new model |

**Embedding Divergence Tracking:**

Compare embedding distributions between baseline (training data) and production (live queries):

```pseudocode
function detectInputDrift():
    # Baseline embeddings from golden dataset
    baselineEmbeddings = embed(goldenDataset.inputs)

    # Production embeddings from last 24 hours
    productionEmbeddings = embed(recentQueries)

    # Calculate divergence (KL divergence, cosine distance)
    divergence = calculateDivergence(baselineEmbeddings, productionEmbeddings)

    if divergence > DRIFT_THRESHOLD:
        alert("Input drift detected: " + divergence)
        triggerDatasetRefresh()
```

**Mitigation Strategies:**

- **Dataset refresh:** Add recent production examples to golden dataset
- **Model retraining:** Fine-tune on recent data
- **Prompt updates:** Adjust prompts for new query patterns
- **Fallback triggers:** Route drifted queries to more powerful models

**Drift Response Playbook:**

When drift is detected, respond based on severity:

| Severity | Drift Score | Response | Timeline |
|----------|------------|----------|----------|
| **Minor** | 0.1-0.2 | Log and monitor; increase sampling rate; update golden dataset with recent examples | 1-2 weeks |
| **Moderate** | 0.2-0.4 | Route affected queries to more capable model; increase HITL rate temporarily; prioritize dataset refresh | 2-5 days |
| **Severe** | >0.4 | Circuit break affected categories; full HITL for affected queries; emergency golden dataset update and re-evaluation | Immediate |

**Recovery Verification:**

After drift mitigation, verify recovery before restoring normal operations:

1. **Re-run golden dataset evals** — accuracy should return to baseline (within 1% of pre-drift performance)
2. **Compare embedding distributions** — production embeddings should re-align with baseline (divergence score < 0.1)
3. **Monitor for 48 hours** — confirm drift score remains stable before reducing HITL rate or removing circuit breakers

---

## Metrics & Observability

Track these metrics to measure cognitive reliability:

| Metric | Target | Measurement |
|--------|--------|-------------|
| **Hallucination Rate** | <0.1% | % outputs containing factually incorrect claims |
| **Groundedness** | >95% | % claims supported by retrieved context or known facts |
| **Consistency Rate** | >90% | % identical inputs producing semantically equivalent outputs |
| **HITL Rate** | <10% | % requests requiring human review |
| **Confidence Calibration** | Within 10% | Difference between predicted confidence and actual accuracy |
| **Drift Alert Frequency** | <1/week | Count of drift alerts triggering dataset refresh |

**Measurement Techniques:**

- **Hallucination Rate:** Use fact-checking models (e.g., retrieval-augmented verification)
- **Groundedness:** Compare output claims against source documents (citation matching)
- **Consistency:** Generate embeddings for outputs to same input; measure cosine similarity
- **Confidence Calibration:** Plot predicted confidence vs. actual accuracy; measure calibration error

---

## Hallucination Measurement Protocol

The <0.1% hallucination rate target requires rigorous measurement. This section defines how to measure, what to measure, and at what cost.

### Measurement Approaches

| Approach | Type | How It Works | Strengths | Limitations |
|----------|------|-------------|-----------|-------------|
| **Retrieval-Augmented Verification (RAV)** | Automated | Extract claims from output, verify each against source documents/knowledge base | Scalable, consistent, low cost per evaluation | Limited to factual claims with retrievable sources; misses reasoning errors |
| **LLM-as-Judge** | Semi-automated | Use a separate model to evaluate outputs for factual accuracy | Cost-effective at scale, handles nuanced claims | Requires calibration against human judgments; judge model can also hallucinate |
| **Human Audit Sampling** | Manual (gold standard) | Human reviewers evaluate random samples against ground truth | Most accurate, catches subtle errors | Expensive, slow, doesn't scale beyond sampling |

### Sampling Methodology

Measuring a 0.1% rate with statistical confidence requires careful sampling:

- **Sample size:** To measure a 0.1% rate with 95% confidence and ±0.05% margin of error, you need approximately 15,000 samples. For sequential sampling (stop early if rate is clearly above/below target), ~5,000 samples often suffice.
- **Stratified sampling:** Oversample high-risk categories (financial, medical, legal) and low-confidence outputs, as hallucinations concentrate in these segments.
- **Recommended tiered approach:**
  - RAV on **100%** of outputs (automated, near-zero marginal cost)
  - LLM-as-Judge on **10%** of outputs (semi-automated, moderate cost)
  - Human audit on **1%** of outputs (manual, high cost per sample but gold-standard accuracy)

### Hallucination Classification Taxonomy

Not all hallucinations are equal. Classify by type to prioritize mitigation:

| Type | Description | Severity | Example |
|------|-------------|----------|---------|
| **Fabricated facts** | Information that doesn't exist in any source | Critical | Inventing a company policy that doesn't exist |
| **Misattribution** | Correct fact attributed to wrong source | High | Citing the wrong regulatory document |
| **Outdated information** | Facts that were once true but no longer | High | Referencing a deprecated API endpoint |
| **Subtle distortion** | Mostly correct but with meaningful inaccuracies | Medium | Stating "99.9% uptime" when the actual target is "99.5%" |
| **Confident uncertainty** | Presenting speculation as established fact | Medium | "This will definitely reduce costs by 40%" without evidence |

### Measurement Cost Estimates

| Scale (queries/month) | RAV (100%) | LLM-as-Judge (10%) | Human Audit (1%) | Total Monthly Cost |
|----------------------|------------|--------------------|--------------------|-------------------|
| 10K | ~$50 | ~$100 | ~$125 (50 reviews) | ~$275 |
| 100K | ~$500 | ~$1,000 | ~$1,250 (500 reviews) | ~$2,750 |
| 1M | ~$5,000 | ~$10,000 | ~$12,500 (5,000 reviews) | ~$27,500 |

*RAV assumes $0.005/verification. LLM-as-Judge assumes $0.10/evaluation. Human audit assumes $2.50/review.*

---

## Consistency Measurement

The >90% consistency target requires a structured measurement protocol.

### Protocol

1. **Select test inputs:** Use high-stakes queries from your golden dataset (minimum 100 inputs)
2. **Generate multiple outputs:** Run each input N times (N=5 minimum) with identical parameters
3. **Compute embeddings:** Generate embeddings for each output using a sentence embedding model (e.g., sentence-transformers, OpenAI embeddings)
4. **Calculate pairwise similarity:** Compute cosine similarity between all output pairs for each input

### Interpreting Results

| Average Pairwise Similarity | Interpretation | Action |
|-----------------------------|---------------|--------|
| >0.85 | **Consistent** — outputs are semantically equivalent | No action needed |
| 0.70-0.85 | **Moderately consistent** — minor variations | Investigate; may need prompt tightening or temperature reduction |
| <0.70 | **Inconsistent** — outputs vary significantly | Root cause analysis required; consider structured outputs or lower temperature |

### Practical Tips

- **Focus testing on high-stakes queries** from your golden dataset, not all traffic
- **Run consistency tests weekly** as part of your eval pipeline
- **Compare consistency across model versions** — consistency often changes after model updates
- **Temperature matters:** Lower temperature (0.0-0.3) improves consistency but may reduce creativity. Choose based on use case.

---

## Common Pitfalls

1. **No Structured Outputs**
      - *Problem:* LLM returns freeform text that breaks downstream systems
      - *Fix:* Enforce JSON schemas or enums for all production outputs

2. **Over-Reliance on Self-Reflection**
      - *Problem:* Using reflection for all queries wastes cost/latency
      - *Fix:* Reserve reflection for high-stakes decisions only

3. **Static Golden Datasets**
      - *Problem:* Dataset becomes stale as real-world queries drift
      - *Fix:* Continuously update golden dataset from production failures

4. **HITL as Crutch**
      - *Problem:* 50%+ of queries need human review indefinitely
      - *Fix:* Implement active learning to reduce HITL over time

5. **No Confidence Calibration**
      - *Problem:* Agent claims 90% confidence but is only 50% accurate
      - *Fix:* Train model on confidence prediction; validate against ground truth

6. **Ignoring Drift**
      - *Problem:* Performance silently degrades as data distribution shifts
      - *Fix:* Set up automated drift monitoring with alerts

---

*This pillar is part of the [AI Reliability Engineering (AIRE) Standards](../index.md). Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).*
