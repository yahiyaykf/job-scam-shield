# job-scam-shield
# 🛡️ Job Scam Shield - Fake Job Detector

An AI-powered system to detect fake / fraudulent job postings using Machine Learning.

Built to protect students and job seekers from scams that ask for registration fees, promise unrealistic salaries, or hire via 【entity-WhatsApp¦canonical_name=WhatsApp】/Telegram.

## 🚀 Live Demo
Run the project in Google Colab: [Open Notebook](https://colab.research.google.com/drive/1tmjONoj93bpf9OU_TiXfIz2zUm9VALS1)

## 📌 Problem
Thousands of fake jobs are posted online every day. Victims lose money to:
- Registration / processing fees
- Too-good-to-be-true salaries
- No interview, direct 【entity-WhatsApp¦canonical_name=WhatsApp】 hiring
- Fake company profiles

## 💡 Solution
Job Scam Shield analyzes the job title, description, and company profile using NLP and predicts whether a job is **Real ✅** or **Fake 🚨** with a confidence score and red-flag explanation.

## 🛠️ Tech Stack
- **Language:** Python
- **Platform:** Google Colab
- **Libraries:** Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn, ipywidgets
- **Model:** TF-IDF Vectorizer + Logistic Regression
- **Dataset:** Fake Job Postings Dataset (17,880 jobs, 866 fraudulent)

## ✨ Features
- ML-based fake job prediction with % confidence
- Red-flag checker (asks for money, 【entity-WhatsApp¦canonical_name=WhatsApp】 hiring, unrealistic salary, vague company)
- Interactive UI in Colab to paste and test any job post
- Confusion matrix and accuracy report

## 📊 Results
- **Accuracy:** ~95%+
- Trained on 80% data, tested on 20% data
- `class_weight='balanced'` used to handle imbalanced data (only ~5% fake jobs)

## ▶️ How to Run
1. Open the Colab notebook link above
2. Click `Runtime > Run all`
3. Scroll to the last cell
4. Paste any job title + description and click **CHECK JOB**

## 🧪 Example

**Input:**
> Work From Home - Earn $5000 per week, No Experience Needed! Pay $199 registration fee via 【entity-WhatsApp¦canonical_name=WhatsApp】.

**Output:**
> 🚨 FAKE JOB - High confidence it's a scam
> Red Flags: Asks for money / 【entity-WhatsApp¦canonical_name=WhatsApp】 hiring, Too-good-to-be-true promises, No company profile

## 🔮 Future Improvements
- Deploy as a web app using Streamlit
- Use BERT for higher accuracy
- Add URL / company website verification

## 👨‍💻 Author
**Yahiya**
GitHub: [@yahiyaykf](https://github.com/yahiyaykf)
