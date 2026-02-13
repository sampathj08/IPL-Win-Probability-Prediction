# IPL-Win-Probability-Prediction
Cricket analytics project predicting IPL match win probability during chase using Python and data analysis.
# 🏏 IPL Win Probability Prediction

## 🎯 Project Goal
This project predicts the win probability of an IPL team during a run chase using ball-by-ball match data.

The model estimates winning chances based on:
- Runs required
- Balls remaining
- Required run rate
- Current score during chase

This type of analysis is similar to live win probability shown during cricket broadcasts.

---

## 📊 Dataset
- IPL ball-by-ball delivery dataset
- Seasons used: 2022 (can be extended to other seasons)

---

## 🛠 Tools & Libraries
- Python
- Pandas
- Matplotlib
- Jupyter Notebook

---

## ⚙️ Project Workflow

1. Load IPL delivery dataset
2. Calculate first innings target
3. Filter second innings (chasing team)
4. Create features:
   - Current score
   - Balls left
   - Runs left
   - Required run rate
5. Calculate win probability
6. Visualize probability changes during a match

---

## 📈 Key Insights

- Win probability changes ball-by-ball based on match situation.
- Lower required run rate increases winning chances.
- Higher pressure in death overs causes sharp probability swings.
- Useful for understanding match momentum.

---

## 🚀 Future Improvements
- Add wickets remaining as a feature
- Train machine learning model for better accuracy
- Create live win probability dashboard

---

## 👨‍💻 Author
Sampath — Cricket Data Analytics Enthusiast
