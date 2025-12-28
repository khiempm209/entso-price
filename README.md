# Trading-relevant forecasting pipeline

---

### 1) Clone & install
```bash
git clone https://github.com/khiempm209/entso-price.git
cd entso-price
```
### 2) Create your .env (use the template)
```bash
cp .env
```

Open .env and set values HF_TOKEN and GROQ_API_KEY. Tokens can be found at https://huggingface.co/ and https://console.groq.com/home respectively, once you have an account.

---

### 3) Install libraries
```bash
pip install -r requirements.txt
```

It might be worth considering creating a Python/Anaconda environment beforehand to avoid library conflicts.

---

### 4) Experiments

Parts 1), 2), and 3) were executed in the "data_pipeline" notebook. Part 4) was executed in the "llm_qa" notebook. The prediction file for the last day in the dataset is submit.csv, and the QA output files for part 4 are located in the reports folder.