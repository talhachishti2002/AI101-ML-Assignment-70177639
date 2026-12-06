# AI-101 Machine Learning Assignment — Three Data Modalities

**Student Name:** Sayyed Muhammad Talha Chishti  
**Roll No. / SAP ID:** 70177639  
**Section:** B  
**GitHub:** [talhachishti2002](https://github.com/talhachishti2002)  
**Repository:** https://github.com/talhachishti2002/AI101-ML-Assignment-70177639  
**Course Instructor:** Dr. Muhammad Awais, AI Architect — Department of Intelligent Systems, The University of Lahore  

---

## Tasks Attempted (All 9 Tasks: 3 Graded + 6 Bonus)

* **Graded Tasks (1 per Pool):** `A2` (Pool A), `B1` (Pool B), `C3` (Pool C)
* **Bonus Tasks (6 additional tasks):** `A1`, `A3`, `B2`, `B3`, `C1`, `C2`

| Task ID | Pool | Category | Task Title | Notebook | Report PDF |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **A1** | Pool A | Bonus | Breast Cancer Diagnosis | [A1_notebook.ipynb](A1_Breast_Cancer_Diagnosis/A1_notebook.ipynb) | [70177639_A1_Report.pdf](A1_Breast_Cancer_Diagnosis/report/70177639_A1_Report.pdf) |
| **A2** | Pool A | **Graded** | Concrete Compressive Strength | [A2_notebook.ipynb](A2_Concrete_Strength/A2_notebook.ipynb) | [70177639_A2_Report.pdf](A2_Concrete_Strength/report/70177639_A2_Report.pdf) |
| **A3** | Pool A | Bonus | Dry Bean Variety Recognition | [A3_notebook.ipynb](A3_Dry_Bean_Varieties/A3_notebook.ipynb) | [70177639_A3_Report.pdf](A3_Dry_Bean_Varieties/report/70177639_A3_Report.pdf) |
| **B1** | Pool B | **Graded** | Fraudulent Job-Posting Detection | [B1_notebook.ipynb](B1_Fake_Job_Postings/B1_notebook.ipynb) | [70177639_B1_Report.pdf](B1_Fake_Job_Postings/report/70177639_B1_Report.pdf) |
| **B2** | Pool B | Bonus | Wine Critic-Score Prediction | [B2_notebook.ipynb](B2_Wine_Review_Scores/B2_notebook.ipynb) | [70177639_B2_Report.pdf](B2_Wine_Review_Scores/report/70177639_B2_Report.pdf) |
| **B3** | Pool B | Bonus | Clothing Review Star Rating | [B3_notebook.ipynb](B3_Clothing_Review_Ratings/B3_notebook.ipynb) | [70177639_B3_Report.pdf](B3_Clothing_Review_Ratings/report/70177639_B3_Report.pdf) |
| **C1** | Pool C | Bonus | English-to-Urdu Neural Machine Translation | [C1_notebook.ipynb](C1_English_Urdu_Translation/C1_notebook.ipynb) | [70177639_C1_Report.pdf](C1_English_Urdu_Translation/report/70177639_C1_Report.pdf) |
| **C2** | Pool C | Bonus | Abstractive Summarisation of BBC News (XSum) | [C2_notebook.ipynb](C2_News_Summarisation/C2_notebook.ipynb) | [70177639_C2_Report.pdf](C2_News_Summarisation/report/70177639_C2_Report.pdf) |
| **C3** | Pool C | **Graded** | Image Captioning (Flickr8k) | [C3_notebook.ipynb](C3_Image_Captioning/C3_notebook.ipynb) | [70177639_C3_Report.pdf](C3_Image_Captioning/report/70177639_C3_Report.pdf) |

---

## How to Run

1. Create a Python 3.11+ environment and install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
2. Follow the instructions in each task's `data/README.md` to obtain datasets (raw datasets and large model weights are excluded via `.gitignore`).
3. Execute any task notebook from top to bottom using Jupyter / `nbconvert`:
   ```bash
   jupyter nbconvert --to notebook --execute --inplace <TaskFolder>/<TaskID>_notebook.ipynb
   ```
