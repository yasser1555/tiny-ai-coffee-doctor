# Application

This folder contains the v17.4 application entry point, interface, configuration, dependency pins and two ONNX models published in the official academic repository. The disease model is M2 Recovery v15 selective INT8; the optional severity model is separate.

## Run locally

Use Python 3.12. From this folder, create and activate a virtual environment, then run: python -m pip install -r requirements-win-py312.lock.txt

Run python app.py --self-test to check the disease model hash, class order, signatures and synthetic inference. Start the server with python app.py and open http://127.0.0.1:8765/ in a browser. Choose one clear coffee-leaf image.

The five scores are educational only. The app cannot verify that an input is a coffee leaf, and its results do not establish independent field reliability or justify treatment decisions. The research page reports the final three-seed reserved results.

Official academic source and experimental evidence: https://github.com/yasser57299/Tiny-AI-Coffee-Doctor-project
