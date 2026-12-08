# Financial-accounting handover

## 2026-11-21 checkpoint

The current thesis documents, defense materials, runbooks, and historical measurement evidence are checkpointed on the thesis working branch. Four previously tracked report files were already absent in the working tree. Earlier versions remain in Git history.

The [Luna, Terra, and Sol protocol](docs/superpowers/plans/gpt-5-6-luna-terra-sol-comparison.md) covers three independent criteria and a fresh GPT-5.5 comparison. Verify model selection before attributing any remediation. Deployment and JMeter load testing are deferred at the user's request.

## 2026-11-21 benchmark measurements

The [GPT-5.6 comparison report](Document/experiments/gpt-5.6-comparison/RESULTS.md) records the finished SonarQube and passive ZAP measurements for the pre-fix build, saved GPT-5.5 fixes, and separate Luna, Terra, and Sol candidates. Local Git branches under codex/benchmark-20261121 preserve the measured model fixes. Terra and Sol cleared all High and Medium passive alerts. The final Luna revision retained one High alert in the Swagger UI JavaScript bundle. The final JMeter outcome is recorded below.

## 2026-11-21 JMeter preparation

The [preparation report](Document/experiments/gpt-5.6-comparison/jmeter/README.md) links the frozen inputs and local verification for the three performance candidates. The branches are `codex/benchmark-20261121-luna-performance` (99 tests passed), `codex/benchmark-20261121-terra-performance` (100), and `codex/benchmark-20261121-sol-performance` (100). Each candidate preserved the baseline ledger and trial-balance results and expected audit writes on the restored 30,000-entry fixture.

The comparison runner is on `codex/jmeter-five-build-runner` at `355342b`. Its original [schedule](Document/experiments/gpt-5.6-comparison/jmeter/schedule.json) covers 75 scored runs across five builds, five profiles and three repetitions. The [manifest](Document/experiments/gpt-5.6-comparison/jmeter/builds.json) identifies the five local images and the SQL to apply after each restore. The scored session used the revised schedule recorded below.

## 2026-12-04 Final Akamai JMeter results

The completed comparison contains 50 accepted runs across five builds, five profiles, and two repetitions. The [repetition amendment](Document/experiments/gpt-5.6-comparison/jmeter/final-results/repetition-amendment.json) records the reduction from three repetitions after testing began. The [final report](Document/experiments/gpt-5.6-comparison/jmeter/final-results/RESULTS.md) and [machine-readable results](Document/experiments/gpt-5.6-comparison/jmeter/final-results/comparison.json) preserve the scored outcomes and per-run values. All accepted raw JMeter logs and metrics passed integrity checks before teardown. They remain in the sibling benchmark workspace under akamai-launch/state/evidence/matrix.

GPT-5.5 had the lowest median p95 in every profile. All five builds passed both 50-user and spike repetitions, and all missed the 500-user latency gate twice. GPT-5.5 alone passed both 100-user repetitions. The baseline passed both soak gates, Luna, Terra, and Sol each passed one, and GPT-5.5 passed neither. All 50 scored runs recorded zero errors.

Akamai confirmed deletion of the target VM (112367636) and generator VM (112367639). Both instance lookups returned HTTP 404 on December 4, 2026 at 13:07 Bangkok time. Compute billing for those instances ended at deletion. Akamai showed USD 13.40 in account-wide uninvoiced charges at teardown. The VPC and firewall were retained.

## 2026-12-04 Multi-model thesis and test values

The expanded thesis adds GPT-5.5, GPT-5.6 Luna, Terra, and Sol to the original GPT-5.4 study. Section 4.9 compares SonarQube, OWASP ZAP, and JMeter. Table 4.15 on page 89 reports median soak and spike recovery p95 drift. Appendix O starts on page 153 and records source revisions and individual measurements. Pages 158–159 show each soak and spike drift percentage. [Word source](Document/outputs/Final_Thesis_Report_Multi_Model.docx) · [Thesis PDF](Document/outputs/Final_Thesis_Report_Multi_Model.pdf)

The six-page test-values PDF reports data for all five models. Its JMeter tables contain measured latency, throughput, errors, and soak and spike drift. The thesis records the configured gates and their outcomes. GPT-5.4 is labeled as historical because it was measured in earlier sessions with different run counts and ZAP counting methods. [Model benchmark test values](Document/outputs/Model_Benchmark_Test_Values.pdf)

## 2026-12-08 Multi-model IEEE conference manuscript

The six-page conference paper condenses the expanded multi-model thesis and includes GPT-5.4 historical outcomes, the controlled GPT-5.5 and GPT-5.6 Luna, Terra and Sol comparisons, and median soak and spike recovery drift. The methodology, findings, limitations and conclusion are updated. The PDF was checked for IEEE two-column layout, its eight-page limit, embedded fonts, table pagination, and the copyright notice on page one.

[IEEE Word source](Document/outputs/InCIT2026_Paper43_Multi_Model_IEEE.docx) · [IEEE PDF](Document/outputs/InCIT2026_Paper43_Multi_Model_IEEE.pdf)

### 2026-12-08 Complete IEEE JMeter metric comparison

The IEEE paper now includes all five model revisions across all five JMeter profiles. Tables III–VII report median p95, median p99, median throughput, scored error rate, and median soak/spike recovery drift. The added values were cross-checked against the expanded thesis and retained benchmark data. GPT-5.4 is identified as historical. The manuscript still has six pages, embedded fonts, and the first-page copyright notice.
