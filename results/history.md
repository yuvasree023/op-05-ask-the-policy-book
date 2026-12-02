# Dev-set run history

Complete runs only (the raw reports for every run stay in `results/raw/` and nothing was deleted): all 146 dev questions answered and judged, zero judge errors. Runs that stopped part-way are not listed (they are incomplete, not scored). No result files were deleted; every row below has its report in `results/raw/`.

Accuracy and citation support come from a stand-in judge, not the organisers' judge, so compare rows only to each other. Bars: accuracy 0.88, citation support 0.82. Citation verbatim was 1.0 and answered-on-answerable 0.983 in every run.

| Run | Generator | Judge | Accuracy | Citation support | Report |
|---|---|---|---|---|---|
| v3 (2026-11-09) | model generator (see EXPERIMENT_LOG.md) | Gemini flash-lite | 0.8235 | 0.6569 | grader_dev_llm_v3_2026-11-09.judged.json |
| v4A (2026-11-10) | model generator (see EXPERIMENT_LOG.md) | Gemini flash-lite | 0.8151 | 0.6475 | grader_dev_llm_v4A_2026-11-10.judged.json |
| v4A re-judged (2026-11-23) | same answers | Gemini flash-lite, low effort | 0.8319 | 0.6619 | grader_dev_llm_v4A_loweffort_2026-11-23.report.json |
| v5 (2026-11-23) | Gemini flash-lite | Gemini flash-lite, low effort | 0.8319 | 0.7405 | grader_dev_llm_v5_2026-11-23_loweffort_2026-11-23.report.json |
| v5b2600 (2026-11-23) | Gemini flash-lite, smaller evidence | Gemini flash-lite, low effort | 0.8151 | 0.8047 | grader_dev_llm_v5b2600_loweffort_2026-11-23.report.json |
| v6 (2026-11-23) | Gemini | Gemini flash-lite, low effort | 0.7815 | 0.7638 | grader_dev_llm_v6_loweffort_2026-11-23.report.json |
| v7groq (2026-11-24) | Groq gpt-oss-120b | Gemini flash-lite, low effort | 0.8571 | 0.7083 | grader_dev_llm_v7groq_loweffort_2026-11-24.report.json |
| v7nim (2026-11-24) | NVIDIA NIM open model | Gemini flash-lite, low effort | 0.6723 | 0.6258 | grader_dev_llm_v7nim_loweffort_2026-11-24.report.json |
| v8gemini (2026-11-24) | Gemini flash-lite | Gemini flash-lite, low effort | 0.8151 | 0.7164 | grader_dev_llm_v8gemini_loweffort_2026-11-24.report.json |
| v9nim (2026-11-24) | NVIDIA NIM open model | Gemini flash-lite, low effort | 0.7311 | 0.6257 | grader_dev_llm_v9nim_loweffort_2026-11-24.report.json |
| v9groq (2026-11-25), diagnostic only | Groq gpt-oss-120b (outside the candidate model limit) | Gemini flash-lite, low effort | 0.8824 | 0.8472 | grader_dev_llm_v9groq_loweffort_2026-11-25.report.json |
| v9groq re-judged (2026-12-03) | same answers | local Qwen2.5 7B on a Colab T4 | 0.8571 | 0.8542 | not committed (Colab run) |

The v9groq row is a diagnostic run: its generator is outside the candidate model limit, so it is not a headline result for the hackathon rules.

The last two rows score the same answers file with different judges, which shows how much the judge alone moves the numbers.
