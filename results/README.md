# Aggregate results

These summaries transcribe public aggregate figures from the official academic repository; no images or record-level predictions are included.

reserved_summary.csv is the approved JMuBEN/JMuBEN2 reserve: 502 images after excluding 56 similar images from 558 before scoring. It reports means across seeds 1407, 1408 and 1409, except the deterministic majority baseline. This bounded reserve is not independent field validation.

Source: https://github.com/yasser57299/Tiny-AI-Coffee-Doctor-project/tree/main/Tiny-AI-Coffee-Doctor/reports/Final_Reserved_Test

development_summary.csv reports macro-F1 means and sample standard deviations over the same three seeds. BRACOL has 219 images and five reference classes; PeruPhyto has 998 images and two reference classes. Both retain five outputs. Scores across datasets are not direct evidence of improvement.

ONNX size is in MiB. CPU medians and peak RSS are from the original eight-process, single-thread benchmark. A replay did not reproduce a latency gain for M2; quantization reduced storage without a consistent CPU speedup.

Source and benchmark context: https://github.com/yasser57299/Tiny-AI-Coffee-Doctor-project/blob/main/Tiny-AI-Coffee-Doctor/reports/Phase27/RESULTS.md
