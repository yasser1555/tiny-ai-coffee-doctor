# Tiny AI Coffee Doctor

**Yasser Alassad — Lead Developer and Primary Technical Contributor.** Yasser carried out the technical development, programming, model implementation, training, experiments, optimization, testing, application development and research report preparation. Academic team members Umar Ayyash and Moataz Alahmadi contributed to the demonstration video and research poster.

A completed educational research prototype for lightweight, CPU-based coffee leaf classification.

<a href="https://github.com/yasser1555/tiny-ai-coffee-doctor/archive/refs/tags/v17.4-portfolio.2.zip"><img alt="Download the source release" src="https://img.shields.io/badge/Download-source%20release-245b40?style=for-the-badge"></a>

Extract the source ZIP, open `app/`, and follow [the app guide](app/README.md). Python 3.12 is recommended for the pinned dependencies; this is not a standalone executable.

<p><img alt="Completed" src="https://img.shields.io/badge/status-completed-2f6f4e"> <img alt="Python 3.12" src="https://img.shields.io/badge/Python-3.12-blue"> <img alt="ONNX Runtime" src="https://img.shields.io/badge/runtime-ONNX%20Runtime-orange"></p>
<p><img alt="Application upload screen" src="https://raw.githubusercontent.com/yasser57299/Tiny-AI-Coffee-Doctor-project/main/Tiny-AI-Coffee-Doctor/reports/Release_v1.1/screenshots/desktop_upload.png"></p><h2>Overview</h2><p>Can attention improve a compact classifier while selective INT8 reduces its storage footprint? This project compares MobileNetV3-Small, CBAM and channel-only attention, quantization, MobileNetV2 and a majority baseline. The local v17.4 app uses ONNX Runtime and the M2 selective INT8 model. It outputs scores for Healthy, Miner, Rust, Cercospora and Phoma.</p><p><strong>Educational use only:</strong> use one sharp coffee leaf image. The software cannot establish plant species or independent field reliability; a Healthy result can miss disease. Do not make treatment decisions from its scores.</p><h2>Architecture</h2><pre>Leaf photo → preprocess (224 × 224) → MobileNetV3-Small → CBAM → classifier → five scores</pre><p>Selective INT8 QDQ targets the two classifier linear layers; the remaining graph is not fully quantized.</p><h2>Final reserved evaluation</h2><p>The supervisor-approved JMuBEN/JMuBEN2 reserve contained 502 images after 56 similar records were excluded from 558 before scoring using a perceptual-hash rule. The table reports means over matched seeds 1407, 1408 and 1409, except the deterministic training-only majority baseline. These are bounded reserve results, not evidence of independent field performance.</p><table><tr><th>Model</th><th>Accuracy (%)</th><th>Macro-F1 (%)</th></tr><tr><td>MobileNetV3-Small FP32 (M0)</td><td>97.94</td><td>98.14</td></tr><tr><td>M0 + CBAM (M1)</td><td>98.47</td><td>98.79</td></tr><tr><td>M1 selective INT8 (M2)</td><td>98.47</td><td>98.79</td></tr><tr><td>Channel attention only (E4)</td><td>98.47</td><td>98.83</td></tr><tr><td>M0 INT8 without attention</td><td>97.94</td><td>98.14</td></tr><tr><td>MobileNetV2 FP32</td><td>97.21</td><td>97.62</td></tr><tr><td>Majority baseline</td><td>38.84</td><td>11.19</td></tr></table><p><a href="https://github.com/yasser57299/Tiny-AI-Coffee-Doctor-project/tree/main/Tiny-AI-Coffee-Doctor/reports/Final_Reserved_Test">Protocol, aggregate tables and error analysis</a></p><h2>Development and efficiency</h2><p>BRACOL (219 images, five reference classes) and PeruPhyto (998, two reference classes) are separate development cohorts. Mean Macro-F1 for M0 / M1 / M2 was 81.42 / 81.07 / 80.81% on BRACOL and 69.40 / 71.11 / 71.25% on PeruPhyto. Scores across datasets are not direct evidence of improvement. CBAM did not consistently improve performance; channel-only attention ablates the spatial gate.</p><p>M2 reduced the matching M1 ONNX graph from 6.272 MB to 4.502 MB (28.22%). The original eight-process, single-thread CPU benchmark measured median 1.964 ms for M1 and 1.918 ms for M2; a replay did not reproduce a latency gain. Storage fell without establishing a consistent CPU speedup.</p><h2>Error analysis and limitations</h2><p>Miner to Phoma was M2's most frequent reserve error across the three seeds (7, 6 and 6). Healthy had only 11 references. Wider perceptual-hash screens left similar candidates after the approved exclusion, and original-photo lineage remains unresolved. Cross-source variation and class imbalance limit generalization; these results do not establish independent real-world diagnostic reliability.</p><h2>Run the educational demo</h2><p>On 64-bit Windows, clone the <a href="https://github.com/yasser57299/Tiny-AI-Coffee-Doctor-project">official repository</a> and open its Tiny-AI-Coffee-Doctor/app/portable_demo_v17 directory in PowerShell:</p><pre>py -3.12 -m venv .venv&#10;.\.venv\Scripts\python.exe -m pip install -r requirements-win-py312.lock.txt&#10;.\.venv\Scripts\python.exe app.py --self-test&#10;.\.venv\Scripts\python.exe app.py</pre><p>Open the local URL printed by the app, choose a single sharp coffee leaf photo and review the five scores. See the official repository for source, locked dependencies, reproducibility, benchmarks and aggregate evidence.</p><h2>Research and reproducibility</h2><p>The <a href="https://github.com/yasser57299/Tiny-AI-Coffee-Doctor-project">official academic repository</a> is the authoritative source for methods, code, configurations and evidence. See its <a href="https://github.com/yasser57299/Tiny-AI-Coffee-Doctor-project/blob/main/Tiny-AI-Coffee-Doctor/reports/Release_v1.1/REPRODUCIBILITY.md">reproducibility guide</a> and <a href="https://github.com/yasser57299/Tiny-AI-Coffee-Doctor-project/blob/main/Tiny-AI-Coffee-Doctor/reports/Phase27/RESULTS.md">development results and CPU benchmarks</a>. Dataset images and private evaluation records are not distributed here.</p><h2>Academic context</h2><p>CS4085 Deep Learning, Effat University: a team project by Yasser Alassad, Umar Ayyash and Moataz Alahmadi. This portfolio presents the joint work without implying sole authorship.</p><p><a href="https://github.com/yasser1555">GitHub</a> · <a href="https://www.linkedin.com/in/yasser-alassad/">LinkedIn</a> · <a href="https://yasser-alassad-portfolio.vercel.app/">Portfolio</a></p>

## Application in use
<img alt="Desktop prediction: Rust with class scores" src="https://raw.githubusercontent.com/yasser57299/Tiny-AI-Coffee-Doctor-project/main/Tiny-AI-Coffee-Doctor/reports/Release_v1.1/screenshots/desktop_prediction.png">

Example prediction from the public application screenshot; scores are model outputs, not confirmed diagnoses. [Mobile view](https://github.com/yasser57299/Tiny-AI-Coffee-Doctor-project/blob/main/Tiny-AI-Coffee-Doctor/reports/Release_v1.1/screenshots/mobile_prediction.png).
## Architecture at a glance
```mermaid
flowchart LR; A["Coffee leaf"] --> B["Preprocess 224 x 224"] --> C["MobileNetV3-Small"] --> D["CBAM"] --> E["Classifier: selective INT8 on two linear layers"] --> F["Five class scores"]
```
## Research charts
Three-seed means on the 502-image reserved evaluation. M0 is MobileNetV3-Small FP32; M1 adds CBAM; M2 is selective INT8; E4 uses channel-only attention; V2 is MobileNetV2 FP32.
```mermaid
xychart-beta
title "Reserved accuracy: three-seed mean"
x-axis [M0, M1, M2, E4, V2]
y-axis "Accuracy percent" 0 --> 100
bar [97.94, 98.47, 98.47, 98.47, 97.21]
```
ONNX storage fell by 28.22%; this does not establish a consistent CPU speedup.
```mermaid
xychart-beta
title "ONNX model size"
x-axis [M1, M2]
y-axis "Size MB" 0 --> 7
bar [6.272, 4.502]
```

## Repository guide

The app/ directory contains the entry point, interface, configuration, dependency pins and the two ONNX models published in the official academic repository. Install the pinned dependencies and run `python app.py` from app/; see app/README.md for details.

results/reserved_summary.csv contains the public aggregate scores from the official final report, not image-level records. The official repository also provides a development metrics and CPU archive verification script and its supporting evidence.

## Demo video

<a href="https://github.com/yasser1555/tiny-ai-coffee-doctor/releases/download/v17.4-portfolio.2/tiny_ai_coffee_doctor_v3.mp4"><img src="results/video-thumbnail.png" alt="Historical demonstration video — click to download" width="560"></a>

**Historical demonstration:** This video was recorded before the final evaluation and includes illustrative outputs and earlier results. Subsequent experiments updated the research findings; use the verified three-seed, 502-image results above for the final evaluation.

[Download the historical video](https://github.com/yasser1555/tiny-ai-coffee-doctor/releases/download/v17.4-portfolio.2/tiny_ai_coffee_doctor_v3.mp4) · [View the public research poster](results/coffee-research-poster.pdf)
