<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:7F5AF0,100:2CB67D&height=210&section=header&text=Archita&fontSize=72&fontColor=ffffff&fontAlignY=36&desc=I%20break%20models%20on%20purpose%2C%20so%20they%20don%27t%20break%20in%20production&descSize=18&descAlignY=58&animation=fadeIn" width="100%" alt="Archita">
</p>

<p align="center">
  <a href="https://arckived.netlify.app/"><img src="https://img.shields.io/badge/Portfolio-7F5AF0?style=for-the-badge&logo=netlify&logoColor=white" alt="Portfolio"></a>
  <a href="https://www.linkedin.com/in/archita-409603203/"><img src="https://img.shields.io/badge/LinkedIn-2CB67D?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:archita.l@northeastern.edu"><img src="https://img.shields.io/badge/Email-7F5AF0?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
  <a href="https://github.com/arckived/Resume_Archita"><img src="https://img.shields.io/badge/Resume-2CB67D?style=for-the-badge&logo=readdotcv&logoColor=white" alt="Resume"></a>
</p>

> [!TIP]
> **Open to ML Engineer and MLOps internships and co-ops for Spring 2027.** Based in Boston, happy to relocate.

```python
class Archita:
    school    = "MS in Artificial Intelligence @ Northeastern University (Dec 2027)"
    building  = ["NLP and RAG systems", "MLOps pipelines", "robot policy evaluation"]
    believes  = "a model isn't done until it's served, monitored and stress-tested"
    published = ["Chatbots for Healthcare (ICCTRDA 2025)",
                 "Non-Invasive Health Monitoring and Fitness Scoring (IJHTM 2024)"]
    fun_fact  = "my robot could pick up the ketchup, until I said 'put' instead of 'pick up'"
```

<h2 align="center">Selected Work</h2>

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🦾 <a href="https://github.com/arckived/vla-study">SmallHands</a></h3>
      Fine-tuned a 450M-parameter vision-language-action policy to <b>65%</b> task success, then showed it collapses to <b>0 to 26%</b> when instructions are just reworded.<br/><br/>
      <code>PyTorch</code> <code>LeRobot</code> <code>Hugging Face</code> <code>MuJoCo</code>
    </td>
    <td width="50%" valign="top">
      <h3>📨 <a href="https://github.com/arckived/comms">Comms Triage</a></h3>
      Slack request router for a 5-team comms group. <b>95%</b> accuracy, <b>68%</b> auto-routed, the rest go to a one-click human review queue.<br/><br/>
      <code>MiniLM</code> <code>FAISS</code> <code>FastAPI</code> <code>Postgres</code> <code>Docker</code>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🍳 <a href="https://github.com/arckived/SousChef">SousChef</a></h3>
      Hybrid recommender and RAG cooking assistant over <b>20K</b> recipes and <b>500K</b> interactions, answering with cited sources.<br/><br/>
      <code>Sentence Transformers</code> <code>FAISS</code> <code>SVD</code> <code>Streamlit</code>
    </td>
    <td width="50%" valign="top">
      <h3>🔭 <a href="https://github.com/arckived/model-watchtower">Model Watchtower</a></h3>
      FastAPI model service with live Prometheus and Grafana dashboards tracking confidence, latency and data drift.<br/><br/>
      <code>FastAPI</code> <code>Prometheus</code> <code>Grafana</code> <code>Docker</code>
    </td>
  </tr>
</table>

<details>
<summary><b>More projects</b></summary>
<br/>

- [**PoseMotion Coach**](https://github.com/arckived/PoseMotion-Coach): real-time webcam fitness coach with rep counting and form feedback (MediaPipe, LSTM, Transformers)
- [**Drowsiness Detection**](https://github.com/arckived/Drowsiness-Detection-System): eye-state (98.7%) and yawn (95.1%) detection with audio alerts, built at C-DAC (TensorFlow, OpenCV)
- [**MarketMind AI**](https://github.com/arckived/MarketMind-AI): stock market regime detection with 1 week to 1 year forecasts (scikit-learn, Streamlit)
- [**Wine Quality Sommelier**](https://github.com/arckived/mlops-docker-lab): trainer, dashboard and Postgres logger as three containers (Docker Compose)

</details>

<h2 align="center">How It All Connects</h2>

```mermaid
flowchart LR
  A["Data and Retrieval<br/>SousChef"] --> B["Train and Fine-tune<br/>SmallHands"]
  B --> C["Serve and Containerize<br/>Wine Quality Sommelier"]
  C --> D["Route with Human Review<br/>Comms Triage"]
  C --> E["Monitor and Detect Drift<br/>Model Watchtower"]
  E -. "feedback" .-> B
  classDef purple fill:#7F5AF0,stroke:#7F5AF0,color:#fff
  classDef green fill:#2CB67D,stroke:#2CB67D,color:#fff
  class A,C,E purple
  class B,D green
```

<h2 align="center">Things My Models Taught Me</h2>

| | Lesson | Where I learned it |
|:-:|---|---|
| 01 | **Lower loss did not mean a better robot.** Tuning only the action module matched full fine-tuning at lower compute cost. | [SmallHands](https://github.com/arckived/vla-study) |
| 02 | **Benchmarks flatter models.** Reworded instructions dropped success from 65% to 0 to 26%. It memorized phrasing, not meaning. | [SmallHands](https://github.com/arckived/vla-study) |
| 03 | **A model doesn't have to answer everything.** A confidence threshold plus human review beat forcing every prediction. | [Comms Triage](https://github.com/arckived/comms) |
| 04 | **Accuracy is not enough in production.** Watch confidence and input drift, not just the test score. | [Model Watchtower](https://github.com/arckived/model-watchtower) |
| 05 | **Be honest about what an evaluation proves.** In-catalog retrieval scores come with their limits stated. | [SousChef](https://github.com/arckived/SousChef) |

<h2 align="center">Where I've Worked</h2>

```text
2025   AI Automation Analyst · Technip Energies
       Sentence-BERT ticket classifier for ERP support, 0.80 confidence
       threshold routing uncertain cases to human review

2023   Machine Learning Intern · C-DAC (MeitY, Govt. of India)
       Real-time drowsiness detection, 40% faster image processing,
       fed into a later research study
```

<h2 align="center">Toolbox</h2>

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,cpp,r,postgres,pytorch,tensorflow,sklearn,opencv&theme=dark&perline=8" alt="Languages and ML"><br/>
  <img src="https://skillicons.dev/icons?i=docker,fastapi,aws,githubactions,grafana,prometheus,git,linux&theme=dark&perline=8" alt="MLOps and tools">
</p>

<p align="center">
  <code>Hugging Face</code> <code>LeRobot</code> <code>FAISS</code> <code>RAG</code> <code>Sentence Transformers</code> <code>MediaPipe</code> <code>Streamlit</code> <code>Snowflake</code> <code>SageMaker</code> <code>Power BI</code>
</p>

<h2 align="center">Activity</h2>

<p align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=arckived&theme=tokyonight" height="165" alt="Stats">
  <img src="https://streak-stats.demolab.com?user=arckived&theme=tokyonight&hide_border=true&ring=7F5AF0&fire=2CB67D&currStreakLabel=2CB67D" height="165" alt="Streak">
</p>

<p align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=arckived&theme=tokyonight" width="100%" alt="Contributions">
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/arckived/arckived/output/github-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/arckived/arckived/output/github-snake.svg" />
  <img alt="contribution snake" src="https://raw.githubusercontent.com/arckived/arckived/output/github-snake.svg" />
</picture>

<h2 align="center">Off the Clock</h2>

<table align="center">
  <tr>
    <th>🎵 On repeat</th>
    <th>🦉 Duolingo, because it counts too</th>
  </tr>
  <tr>
    <td align="center" valign="middle"><a href="https://github.com/kittinan/spotify-github-profile"><img src="https://spotify-github-profile.kittinanx.com/api/view?uid=qqeih0h1794hjqeme6hw8yfq0&cover_image=true&theme=default&show_offline=false&background_color=121212&interchange=false&profanity=false&hide_remaster=false" alt="Spotify now playing" width="220"></a></td>
    <td align="center" valign="middle"><img src="https://duolingo-card.vercel.app/api?username=arc.bento&theme=dark" alt="Duolingo stats" width="340"></td>
  </tr>
</table>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=arckived&label=visitors&color=7F5AF0&style=for-the-badge" alt="Visitors">
</p>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2CB67D,100:7F5AF0&height=110&section=footer" width="100%" alt="">
