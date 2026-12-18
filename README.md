# MergeVsHeapSort

A Python/Pygame stock-data sorting demo comparing custom **Heap Sort and Tim Sort** implementations. Despite the repository name, the current UI compares Heap Sort with Tim Sort. It generates 100,000 stock records, lets you choose a field/order, and provides result and timeline views using bundled stock data.

## Setup and usage

Requires Python 3, a graphical desktop, and the packages in `requirements.txt`.

```bash
git clone https://github.com/siaslas/MergeVsHeapSort.git
cd MergeVsHeapSort
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
cd src
python main.py
```

On Windows, activate with `.venv\Scripts\Activate.ps1` in PowerShell.


Run from `src/`: images and stock files are loaded through `../imgs/` and `../Stocks/`. Choose **Order** and **Attributes**, then **Sort!** to see results. Use the analysis/timeline buttons to inspect data and **Main Menu** to return.

Create a fresh virtual environment rather than using the committed `project/` environment, which contains machine-specific dependencies.

## Interpreting results

The timing helper aliases the same sorting state and runs Heap Sort before Tim Sort. Tim Sort therefore receives the already-sorted data, so displayed timings are demonstrations rather than a controlled benchmark. Stock values generated for the initial comparison are synthetic; bundled files support the real-data analysis views.

Source is in `src/`; [docs/documentation.md](docs/documentation.md) contains additional project notes, and `archive/` contains earlier experiments.
