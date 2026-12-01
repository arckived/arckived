# Hi, I'm Archita 👋

![Typing SVG](https://readme-typing-svg.herokuapp.com?font=JetBrains+Mono&size=26&duration=3000&color=00F7FF&center=true&vCenter=true&width=650&lines=MS+in+AI+%40+Northeastern;NLP+and+RAG+Systems;MLOps+and+Model+Monitoring;Vision-Language-Action+Models)

I'm doing my Master's in Artificial Intelligence at Northeastern University in Boston (graduating Dec 2027). Before that I worked as an AI Automation Analyst at Technip Energies and as an ML intern at C-DAC. I like building ML systems that go past the notebook: routed, monitored, containerized and tested against messy real inputs.

- 🎯 **Looking for:** ML Engineer and MLOps internship and co-op roles for **Spring 2027**
- 🔭 **Currently working on:** stress-testing a 450M-parameter vision-language-action robot policy ([SmallHands](https://github.com/arckived/vla-study)) and building out MLOps labs
- 🌱 **Learning right now:** MLOps, model monitoring, and robotics policies
- 👯 **Open to collaborating on:** NLP, RAG, retrieval systems, and applied computer vision
- 💬 **Ask me about:** sentence embeddings, FAISS, human-in-the-loop routing, Docker Compose setups
- 📄 **Published:** "Chatbots for Healthcare: A Literature Review" (ICCTRDA 2025) and "Non-Invasive Health Monitoring and Fitness Scoring System: A Literature Review" (IJHTM 2024)
- ⚡ **Fun fact:** my robot policy could pick up the ketchup perfectly, until I asked it to "put" the ketchup instead of "pick up" the ketchup

## 🌐 Find me here

[![Portfolio](https://img.shields.io/badge/Portfolio-%23000000.svg?logo=netlify&logoColor=%2300C7B7)](https://arckived.netlify.app/) [![LinkedIn](https://img.shields.io/badge/LinkedIn-%230077B5.svg?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/archita-409603203/) [![Email](https://img.shields.io/badge/Email-D14836?logo=gmail&logoColor=white)](mailto:archita.l@northeastern.edu) [![Resume](https://img.shields.io/badge/Download%20my%20resume-%23181717.svg?logo=readdotcv&logoColor=white)](https://github.com/arckived/Resume_Archita)

## 🚀 Featured Projects

| Project | What it does | Stack |
|---|---|---|
| [**SmallHands**](https://github.com/arckived/vla-study) | Fine-tuned SmolVLA (450M params) to 65% task success on LIBERO, then showed it breaks when instructions are simply reworded (0 to 26%) | PyTorch, LeRobot, Hugging Face, MuJoCo |
| [**Comms Triage**](https://github.com/arckived/comms) | Slack request router for a 5-team comms group: 95% accuracy, 68% auto-routed, the rest sent to a one-click review queue | MiniLM, FAISS, FastAPI, Postgres, Docker, GitHub Actions |
| [**SousChef**](https://github.com/arckived/SousChef) | Hybrid recipe recommender and RAG cooking assistant over 20K recipes and 500K interactions, with cited answers | Sentence Transformers, FAISS, SVD, Streamlit |
| [**Model Watchtower**](https://github.com/arckived/model-watchtower) | FastAPI model service with live Prometheus and Grafana monitoring, including confidence tracking and data drift checks | FastAPI, Prometheus, Grafana, Docker |
| [**PoseMotion Coach**](https://github.com/arckived/PoseMotion-Coach) | Real-time webcam fitness coach that recognizes exercises, counts reps and gives form feedback | MediaPipe, LSTM, Transformers |
| [**Drowsiness Detection**](https://github.com/arckived/Drowsiness-Detection-System) | Real-time eye-state (98.7%) and yawn (95.1%) detection with audio alerts, built at C-DAC | TensorFlow, OpenCV, MobileNetV2 |
| [**MarketMind AI**](https://github.com/arckived/MarketMind-AI) | Stock market regime detection dashboard with forecasts from 1 week to 1 year | scikit-learn, Streamlit |
| [**Wine Quality Sommelier**](https://github.com/arckived/mlops-docker-lab) | Trainer, Streamlit dashboard and Postgres logger running as three containers | Docker Compose, scikit-learn, Postgres |

## 🛠️ How my projects fit together

Each project covers a different stage of the ML lifecycle:

```mermaid
flowchart LR
  A["📚 Data and Retrieval<br/>SousChef"] --> B["🧠 Train and Fine-tune<br/>SmallHands"]
  B --> C["🐳 Serve and Containerize<br/>Wine Quality Sommelier"]
  C --> D["🔀 Route with Human Review<br/>Comms Triage"]
  C --> E["📈 Monitor and Detect Drift<br/>Model Watchtower"]
  E -. "feedback" .-> B
```

## 🤖 Same robot, same scene, different words

<p align="center">
  <img src="https://raw.githubusercontent.com/arckived/vla-study/main/assets/eval_episode.gif" width="45%" alt="Original instruction: success">
  <img src="https://raw.githubusercontent.com/arckived/vla-study/main/assets/restruct_fail.gif" width="45%" alt="Reworded instruction: failure">
</p>
<p align="center"><em>Left: "pick up the ketchup and place it in the basket" ✅ &nbsp; Right: "put the ketchup into the basket" ❌<br/>From <a href="https://github.com/arckived/vla-study">SmallHands</a>, my SmolVLA robustness study.</em></p>

## 🧪 Things my models taught me

- **Lower loss did not mean a better robot.** Tuning only the action module matched full fine-tuning at lower compute cost. ([SmallHands](https://github.com/arckived/vla-study))
- **Benchmarks flatter models.** Rewording a correct instruction dropped task success from 65% to between 0 and 26%. The policy had memorized phrasing, not meaning. ([SmallHands](https://github.com/arckived/vla-study))
- **A model does not have to answer everything.** A confidence threshold auto-routed 68% of requests and sent the uncertain rest to a one-click human review queue. ([Comms Triage](https://github.com/arckived/comms))
- **Accuracy is not enough in production.** Tracking prediction confidence and input drift catches problems before users report them. ([Model Watchtower](https://github.com/arckived/model-watchtower))
- **Be honest about what an evaluation can prove.** In-catalog retrieval scores (HitRate@k, MRR) get reported with their limits, not as proof of generalization. ([SousChef](https://github.com/arckived/SousChef))

## 💼 Experience

**AI Automation Analyst, Technip Energies** (Jan 2025 to Aug 2025)
Built an NLP ticket classifier with Sentence-BERT for ERP support requests (100+ tickets a week), with a 0.80 confidence threshold sending uncertain cases to human review under Segregation of Duties rules.

**Machine Learning Intern, C-DAC (MeitY, Govt. of India)** (Nov 2023 to May 2024)
Built a real-time drowsiness detection system and cut image processing time by 40%. The work fed into a later research study.

## 💻 Tech Stack

**Languages & Databases**

![Python](https://img.shields.io/badge/python-3670A0?style=plastic&logo=python&logoColor=ffdd54) ![C++](https://img.shields.io/badge/c++-%2300599C.svg?style=plastic&logo=c%2B%2B&logoColor=white) ![R](https://img.shields.io/badge/r-%23276DC3.svg?style=plastic&logo=r&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-%2300758F.svg?style=plastic&logo=mysql&logoColor=white) ![Postgres](https://img.shields.io/badge/postgres-%23316192.svg?style=plastic&logo=postgresql&logoColor=white) ![Snowflake](https://img.shields.io/badge/snowflake-%2329B5E8.svg?style=plastic&logo=snowflake&logoColor=white)

**Deep Learning & ML**

![PyTorch](https://img.shields.io/badge/PyTorch-%23EE4C2C.svg?style=plastic&logo=PyTorch&logoColor=white) ![TensorFlow](https://img.shields.io/badge/TensorFlow-%23FF6F00.svg?style=plastic&logo=TensorFlow&logoColor=white) ![Keras](https://img.shields.io/badge/Keras-%23D00000.svg?style=plastic&logo=Keras&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-%23F7931E.svg?style=plastic&logo=scikit-learn&logoColor=white) ![Pandas](https://img.shields.io/badge/pandas-%23150458.svg?style=plastic&logo=pandas&logoColor=white) ![NumPy](https://img.shields.io/badge/numpy-%23013243.svg?style=plastic&logo=numpy&logoColor=white) ![Matplotlib](https://img.shields.io/badge/Matplotlib-%23ffffff.svg?style=plastic&logo=Matplotlib&logoColor=black)

**NLP & Generative AI**

![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=plastic&logo=huggingface&logoColor=000) ![OpenAI](https://img.shields.io/badge/OpenAI%20API-412991?style=plastic&logo=openai&logoColor=white) ![FAISS](https://img.shields.io/badge/FAISS-0467DF?style=plastic&logo=meta&logoColor=white) ![NLTK](https://img.shields.io/badge/NLTK-154f5b?style=plastic&logo=python&logoColor=white) ![RAG](https://img.shields.io/badge/RAG-6E40C9?style=plastic)

**Computer Vision & Robotics**

![OpenCV](https://img.shields.io/badge/opencv-%235C3EE8.svg?style=plastic&logo=opencv&logoColor=white) ![MediaPipe](https://img.shields.io/badge/MediaPipe-0097A7?style=plastic&logo=google&logoColor=white) ![LeRobot](https://img.shields.io/badge/LeRobot-FFD21E?style=plastic&logo=huggingface&logoColor=000) ![MuJoCo](https://img.shields.io/badge/MuJoCo-333333?style=plastic)

**MLOps & Tools**

![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?style=plastic&logo=docker&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-005571?style=plastic&logo=fastapi) ![Streamlit](https://img.shields.io/badge/Streamlit-%23FE4B4B.svg?style=plastic&logo=streamlit&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/github%20actions-%232671E5.svg?style=plastic&logo=githubactions&logoColor=white) ![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=plastic&logo=Prometheus&logoColor=white) ![Grafana](https://img.shields.io/badge/grafana-%23F46800.svg?style=plastic&logo=grafana&logoColor=white) ![AWS](https://img.shields.io/badge/AWS%20SageMaker%20%7C%20Lambda-%23FF9900.svg?style=plastic&logo=amazon-aws&logoColor=white) ![Slack API](https://img.shields.io/badge/Slack%20API-4A154B?style=plastic&logo=slack&logoColor=white) ![Power BI](https://img.shields.io/badge/power_bi-F2C811?style=plastic&logo=powerbi&logoColor=black) ![Jupyter](https://img.shields.io/badge/jupyter-%23FA0F00.svg?style=plastic&logo=jupyter&logoColor=white) ![Git](https://img.shields.io/badge/git-%23F05033.svg?style=plastic&logo=git&logoColor=white)

## 📊 GitHub Stats

![Stats](https://github-profile-summary-cards.vercel.app/api/cards/stats?username=arckived&theme=github_dark) ![Top languages by repo](https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=arckived&theme=github_dark)<br/>
![Streak](https://streak-stats.demolab.com?user=arckived&theme=dark&hide_border=false)

## 📈 Contribution Graph

![Contribution graph](https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=arckived&theme=github_dark)

## 🐍 Contribution Snake

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/arckived/arckived/output/github-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/arckived/arckived/output/github-snake.svg" />
  <img alt="github contribution snake" src="https://raw.githubusercontent.com/arckived/arckived/output/github-snake.svg" />
</picture>

## 🎧 Off the keyboard

What I've been listening to lately:

[![Spotify now playing](https://spotify-github-profile.kittinanx.com/api/view?uid=qqeih0h1794hjqeme6hw8yfq0&cover_image=true&theme=default&show_offline=false&background_color=121212&interchange=false&profanity=false&hide_remaster=false)](https://github.com/kittinan/spotify-github-profile)

And my Duolingo streak, because it counts too:

![Duolingo stats](https://duolingo-card.vercel.app/api?username=arc.bento&theme=dark)

## ✍️ Random Dev Quote

![Random dev quote](https://quotes-github-readme.vercel.app/api?type=horizontal&theme=radical)

---

![Profile Views](https://komarev.com/ghpvc/?username=arckived&label=Profile%20views&color=0e75b6&style=flat)
