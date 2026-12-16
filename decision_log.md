# RECRUITMENT NLP PROJECT – DECISION LOG

**Submitted by:** Sunandana Sahoo  
**University:** SRH University of Applied Sciences Hamburg  
**Programme:** M.Sc. Applied Data Science & Artificial Intelligence  
**Project:** NLP-Based Resume Screening and Candidate Ranking System

---

| Date | What was tried | What happened / Problem | Decision or change made |
|---|---|---|---|
| 13 Dec 2026 | Selecting the CV dataset | A suitable public dataset was not selected for this implementation. | Decided to create a synthetic dataset of 300 CVs across six job families. |
| 13 Dec 2026 | Generating synthetic CV records | Saving the generated CSV initially caused an OSError because the target folder was not ready. | Created the required `data/raw` folder and saved the dataset. |
| 13 Dec 2026 | Preparing the dataset | Separate candidate-level data splitting was needed to avoid candidate overlap. | Used GroupShuffleSplit with random seed 42. |
| 14 Dec 2026 | Comparing text representations | Different Word2Vec configurations and pooling methods produced different results. | Compared CBOW and Skip-gram, vector dimensions, window sizes, mean pooling and TF-IDF-weighted pooling. |
| 14 Dec 2026 | Evaluating skill matching | Skill matching achieved high precision but lower recall. | Retained the approach and documented its missed matches as a limitation. |
| 14 Dec 2026 | Comparing ranking approaches | The fused ranking method did not outperform Word2Vec alone. | Retained the comparison and selected Word2Vec as the strongest C4 ranking method. |
| 15 Dec 2026 | Developing the neural network | Feature scaling affected model performance. | Compared scaled and unscaled inputs and retained the scaled model for the demonstration. |
| 15 Dec 2026 | Integrating the C8 demonstration | The demo initially loaded an empty CV dataset from the incorrect file location. | Changed the data-loading path to `notebooks/data/raw/synthetic_resumes.csv`. |
| 15 Dec 2026 | Generating the candidate shortlist | The shortlist was initially empty because the demo had loaded zero CV records. | Corrected the dataset path and successfully generated the top-ten shortlist. |
| 16 Dec 2026 | Preparing model files | The models directory was empty, so the demo could not access the trained models. | Re-saved the neural network, scaler and Word2Vec model into the `models` directory. |
| 16 Dec 2026 | Preparing GitHub submission | Updated notebooks, README, requirements and evaluation files needed to be uploaded. | Staged, committed and pushed the project files to the GitHub repository. |

---

## Additional Notes

- Random seed 42 was used for reproducibility.
- Synthetic job-family labels are proxy labels, not actual recruiter decisions.
- Synthetic recruiter feedback may contain repeated patterns.
- High evaluation scores should not be interpreted as proof of real-world recruitment performance.
- The system is intended to support initial screening, not replace human decision-making.

**GitHub Repository:**  
https://github.com/9439-shilpi/NLP-Based-Resume-Screening