# circle-model-comparison



Data-driven circle fitting from CMM point clouds (SQL Server → Python → Excel/Power BI) with residual plots.



\# Circle Analyzer — CMM Measurement Analytics (SQL Server → Python → Power BI)

\*\*A data-driven metrology pipeline that turns raw CMM points into decision-ready insights.\*\*



This project was built to answer a common industrial problem:



> \*\*“We measured the same circle… why did the diameter change?”\*\*



In metrology, \*\*data alone isn’t information\*\*. The \*model\* you use to interpret the same point cloud can produce different diameters, different centers, and even different OK/NOK decisions.  

This tool makes that transparent by fitting the same dataset with \*\*three mathematical models\*\*, computing \*\*quality metrics\*\*, and exporting everything in a \*\*Power BI-ready format\*\*, with optional \*\*PNG reports\*\*.



---



\## Why this project matters



✅ \*\*Same dataset → multiple outcomes\*\*  

Even with identical CMM points, different circle models can yield significantly different diameters.



✅ \*\*Designed for real manufacturing workflows\*\*  

Pulls directly from \*\*SQL Server\*\*, exports to \*\*Excel for Power BI\*\*, generates \*\*PNG plots\*\* for engineering reports.



✅ \*\*Traceable, repeatable, automated\*\*  

Every run can store timestamp + part metadata, and generates standardized outputs for process monitoring.



---



\## Key capabilities (Impact bullets)



\- \*\*Automated SQL → Analytics pipeline\*\*

&nbsp; - Connects to SQL Server via ODBC and loads measured points as a dataset

\- \*\*Robust coordinate extraction\*\*

&nbsp; - Detects X/Y columns even when naming varies (`x`, `X`, `coordx`, `x\_mm`, etc.)

\- \*\*Three circle-fitting models (side-by-side)\*\*

&nbsp; - \*\*3-point circle\*\* (fast, sensitive to extremes)

&nbsp; - \*\*Centroid + mean radius\*\* (baseline approximation)

&nbsp; - \*\*Best-fit Gauss (least squares)\*\* (robust global fit, via SciPy)

\- \*\*Engineering metrics computed per method\*\*

&nbsp; - Diameter, radius, center (Cx, Cy)

&nbsp; - Circularity (max radius − min radius)

&nbsp; - PV radial (peak-to-peak residual)

&nbsp; - RMS radial (stability/energy of residuals)

\- \*\*Power BI-ready export\*\*

&nbsp; - Excel with `Results` + `Points` tabs (clean schema for dashboards)

\- \*\*Optional reporting plots\*\*

&nbsp; - Comparison chart (points + circles + centers)

&nbsp; - Residual plots per method

&nbsp; - Auto-saved as PNG for documentation



---



\## How it works (High-level workflow)



1\) \*\*Connect to SQL Server\*\*  

2\) \*\*Query and load measurement dataset\*\*  

3\) \*\*Detect + clean X/Y coordinates\*\*  

4\) \*\*Fit circles using 3 methods\*\*  

5\) \*\*Compute metrics (diameter, circularity, PV, RMS)\*\*  

6\) \*\*Export to Excel (Power BI ready)\*\*  

7\) \*(Optional)\* \*\*Generate PNG plots\*\*  

8\) \*\*Log a concise summary for traceability\*\*



\### Flowchart

!\[Flowchart](docs/flowchart\_en.png)



---



\## Visual outputs (Examples)



\### Comparison: measured points + fitted circles + fitted centers

!\[Comparison Plot](docs/comparison\_part.png)



\### Example: radial residuals plot (per method)

!\[Residuals Plot](docs/residuals\_example.png)



---



\## Data outputs (Power BI friendly)



The Excel export is structured for analytics:



\- \*\*Results\*\* tab (one row per method)

&nbsp; - `method`, `diameter\_mm`, `center\_x\_mm`, `center\_y\_mm`

&nbsp; - `pv\_radial\_mm`, `rms\_radial\_mm`, `circularity\_mm`, `n\_points`

&nbsp; - plus metadata (`timestamp`, `part\_id`, `temperature\_c`)

\- \*\*Points\*\* tab

&nbsp; - raw measured `x\_mm`, `y\_mm`

&nbsp; - plus metadata (`timestamp`, `part\_id`)



---



\## Tech stack



\- \*\*Python\*\* (numpy, pandas)

\- \*\*SQL Server\*\* via `pyodbc`

\- \*\*SciPy\*\* (optional) for best-fit Gauss optimization

\- \*\*Matplotlib\*\* (optional) for plot generation

\- \*\*Excel export\*\* via `openpyxl`



---



\## Setup \& Installation



\### Requirements

\- Python \*\*3.9+\*\*

\- SQL Server ODBC driver:

&nbsp; - \*\*ODBC Driver 17 for SQL Server\*\* (or 18)



\### Install

```bash

git clone https://github.com/<your-user>/<your-repo>.git

cd <your-repo>



python -m venv .venv

\# Windows (PowerShell): .venv\\Scripts\\Activate.ps1

\# Windows (CMD):       .venv\\Scripts\\activate.bat

\# macOS/Linux:         source .venv/bin/activate



pip install -U pip

pip install -r requirements.txt

````



\### Recommended `requirements.txt`



```txt

numpy

pandas

pyodbc

openpyxl

matplotlib

scipy

```



> If you don’t need Best-fit Gauss, remove `scipy`.



---



\## Run examples



\### Basic run (defaults)



```bash

python circle\_analyzer.py

```



\### Add part metadata (stored in Excel)



```bash

python circle\_analyzer.py --part-id "BIELA\_001" --temperature-c 22.5

```



\### Export Excel to custom location



```bash

python circle\_analyzer.py --out-excel "outputs/AvalModelCir\_BIELA\_001.xlsx"

```



\### Generate PNG plots



```bash

python circle\_analyzer.py --plots --plots-dir "plots"

```



\### Append TXT history log (optional)



```bash

python circle\_analyzer.py --out-txt "outputs/history\_report.txt"

```



---



\## Outputs



\### Excel



\* `AvalModelCir.xlsx` (or custom name)



\### PNG plots (when enabled)



\* `plots/comparison\_<part>.png`

\* `plots/residuals\_3\_points\_<part>.png`

\* `plots/residuals\_centroid\_<part>.png`

\* `plots/residuals\_bestfit\_gauss\_<part>.png` \*(if SciPy installed)\*



---



\## Common issues / troubleshooting



\### Best-fit Gauss missing



If SciPy isn’t installed, best-fit will be skipped:



```bash

pip install scipy

```



\### ODBC Driver error



Install Microsoft’s SQL Server ODBC driver:



\* ODBC Driver 17 (or 18)



\### Plots not showing on screen



Some environments don’t open plot windows.

Even then, the \*\*PNG files should still be saved\*\* in the `plots/` folder when `--plots` is enabled.



---



\## Suggested folder structure



```

.

├── circle\_analyzer.py

├── requirements.txt

├── Makefile

├── run.bat

├── outputs/

├── plots/

└── docs/

&nbsp;   ├── flowchart\_en.png

&nbsp;   ├── comparison\_part.png

&nbsp;   └── residuals\_example.png

```



---



\## Author ##



Gabriel Escopel da Silva



https://www.linkedin.com/in/gabriel-escopel/



Data Engineer • Data analysis • Metrology • Quality • Industrial Automation • Data Analytics for Measurement Systems



