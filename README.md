# 📁 Repository Structure

```
pyspark-streaming/
│
├── stream tutorial.ipynb        # End-to-end structured streaming pipeline
├── OutPut Modes.ipynb           # Demonstration of append, complete, update modes
├── Windows.ipynb                # Windowing (tumbling, sliding, session)
├── ForEachBatch.ipynb           # Advanced processing using foreachBatch
│
└── README.md
```

---

# 📒 Notebook Descriptions

### 🔹 `stream tutorial.ipynb`

Covers:

* Reading streaming JSON data
* Schema definition
* Flattening nested JSON
* Writing streaming output
* Checkpointing

---

### 🔹 `OutPut Modes.ipynb`

Demonstrates:

* Append Mode
* Complete Mode
* Update Mode
* When to use each mode in production

---

### 🔹 `Windows.ipynb`

Includes:

* Tumbling windows
* Sliding windows
* Session windows
* Event-time aggregations
* Watermarking

---

### 🔹 `ForEachBatch.ipynb`

Covers advanced concepts:

* Running batch logic on streaming data
* Delta upserts / merges
* Writing to multiple sinks
* Production-grade pipeline patterns

---

# 🚀 How to Use This Repository

### 1️⃣ Clone the repo

```bash
git clone https://github.com/[your username]/pyspark-streaming.git
cd pyspark-streaming
```

---

### 2️⃣ Run in Databricks or Local PySpark

* Upload notebooks to Databricks workspace
  OR
* Open with Jupyter + PySpark environment

---

# 🎯 What This Repo Demonstrates

* Build real-time data pipelines
* Work with semi-structured JSON data
* Implement stateful streaming aggregations
* Use watermarking for late data
* Optimize output modes
* Implement production-grade streaming using `foreachBatch`
