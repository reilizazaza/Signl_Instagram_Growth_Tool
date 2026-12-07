# Signl_Instagram_Growth_Tool

deployed link: https://signl-hosted.onrender.com




**SIGNL** is an AI-powered Instagram growth assistant designed for content creators and brands. It combines machine learning, data analytics, and AI-driven recommendations to help users understand content performance, optimize posting strategies, discover trends, and make data-informed decisions.

The platform goes beyond basic social media analytics by providing personalized recommendations, performance predictions, creator-brand matching, and continuous learning from user feedback.

## Key Features

### 1. Content Creation & Optimization
- **AI Caption Generation:** Generates captions based on a creator's content style and brand voice.
- **Hashtag Recommendations:** Suggests relevant hashtags using historical performance data.
- **Post Performance Review:** Evaluates draft posts and provides actionable suggestions for improvement.
- **Content-Type Recommendations:** Identifies content formats and categories that perform better for individual accounts.

### 2. Instagram Analytics
- **Performance Tracking:** Analyzes reach, engagement, saves, shares, and other post-level metrics.
- **Best Time Recommendations:** Identifies optimal posting days and time slots.
- **Audience Insights:** Provides insights into follower demographics and activity patterns.
- **Niche Benchmarking:** Compares account performance against similar creators.
- **Trend Detection:** Identifies relevant trends and evaluates their alignment with an account's niche.

### 3. Machine Learning & Predictive Analytics
- **Performance Prediction:** Predicts expected reach, saves, and shares using machine learning models.
- **Content Classification:** Categorizes posts using TF-IDF and Logistic Regression.
- **Growth Forecasting:** Uses baseline, trend-based, and LSTM models to forecast follower growth and reach.
- **Cover Image Analysis:** Uses a ResNet-18-based CNN to evaluate Instagram post and Reel covers.
- **Model Evaluation:** Compares predictions against actual performance using time-based validation.

### 4. Creator & Brand Collaboration
- Creator-brand matching based on niche relevance and content similarity.
- Brand discovery and collaboration applications.
- Creator benchmarking for brands.
- Portfolio generation based on high-performing content.

### 5. Learning & Personalization
- Maintains brand-voice memory for personalized content suggestions.
- Learns from user feedback and content performance.
- Provides explanations and confidence levels alongside recommendations.
- Tracks predicted versus actual performance to improve future recommendations.

## Technology Stack

| Component | Technologies |
|---|---|
| Frontend | React.js, Vite, Tailwind CSS |
| Backend | Python, Flask, REST APIs |
| Database | SQLite, PostgreSQL, Flask-SQLAlchemy |
| Machine Learning | Scikit-learn, LightGBM-style gradient boosting via scikit-learn models, PyTorch, LSTM, ResNet-18 |
| Data Analytics | Python, Pandas, NumPy |
| Visualization | Streamlit, Plotly, Recharts |
| AI Integration | LLM APIs (OpenAI, Groq, Anthropic) |
| Deployment | Render |

## Analytics & Dashboards

SIGNL includes a separate Streamlit-based analytics dashboard consisting of three sections:

1. **Data Overview:** Explores dataset composition, account distribution, posting patterns, engagement metrics, and data characteristics.
2. **Performance Analysis:** Examines the relationship between content characteristics and post performance, including formats, posting times, hashtags, and engagement.
3. **Model Analysis:** Evaluates machine learning performance through prediction comparisons, model metrics, feature importance, and forecasting results.

### Dataset

The project uses a synthetic demonstration dataset generated through the application's built-in data seeding process.

- **685 Instagram posts**
- **16 accounts**
- **12 creator accounts**
- **4 brand accounts**

The dataset contains different content categories, posting formats, engagement metrics, and account-level performance patterns.

The demonstration data allows the recommendation and prediction pipelines to be evaluated without requiring access to live Instagram accounts.

## Machine Learning Approach

| Model / Technique | Application |
|---|---|
| Gradient Boosting Regressors | Predicting reach, saves, and shares |
| TF-IDF + Logistic Regression | Content-type classification |
| Bayesian Shrinkage | Best-time and hashtag recommendations |
| Ridge Regression | Trend-based growth forecasting |
| LSTM | Time-series forecasting |
| ResNet-18 | Cover image evaluation |
| TF-IDF Cosine Similarity | Creator-brand matching |

Model performance is evaluated using time-based train-test splits and baseline comparisons to assess how well the models generalize to unseen posts.

## Project Structure

```text
SIGNL/
│
├── backend/
│   ├── signl/
│   │   ├── analysis/
│   │   ├── agent.py
│   │   ├── app.py
│   │   ├── forecast.py
│   │   ├── insights.py
│   │   ├── instagram.py
│   │   ├── models.py
│   │   ├── predictor.py
│   │   ├── recommender.py
│   │   └── ...
│   ├── tests/
│   ├── requirements.txt
│   ├── requirements-ml.txt
│   └── wsgi.py
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── App.jsx
│   │   └── api.js
│   ├── package.json
│   └── vite.config.js
│
├── docs/
│   ├── diagrams/
│   └── model_evaluation.txt
│
└── README.md
```

The Streamlit analytics dashboard is maintained separately in the `Signl_Dashboards` directory.

## Getting Started

### Prerequisites

- Python 3.10+
- Node.js 18+
- npm

### 1. Clone the Repository

```bash
git clone https://github.com/reilizazaza/Signl_Instagram_Growth_Tool.git

cd Signl_Instagram_Growth_Tool
```

### 2. Set Up the Backend

```bash
cd backend

python -m venv .venv
```

Activate the virtual environment:

**Windows:**
```bash
.venv\Scripts\activate
```

**Linux / macOS:**
```bash
source .venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

For additional machine learning features:

```bash
pip install -r requirements-ml.txt
```

Configure environment variables:

```bash
cp .env.example .env
```

For Windows Command Prompt:

```bash
copy .env.example .env
```

The application supports demo mode without requiring Instagram API credentials or an LLM API key.

Start the backend:

```bash
python wsgi.py
```

The backend will run at:

`http://localhost:5000`

### 3. Set Up the Frontend

Open another terminal:

```bash
cd frontend

npm install

npm run dev
```

The frontend will be available at:

`http://localhost:5173`

### 4. Run the Streamlit Analytics Dashboard

Navigate to the `Signl_Dashboards` directory:

```bash
pip install -r requirements.txt

streamlit run signl_dashboards.py
```

Ensure that the `demo_data/` and `model_results/` directories are present alongside the dashboard script.

## Model Evaluation

The project evaluates its models using historical demonstration data and time-based validation.

Some evaluation results include:

- Content-type classification accuracy of **76.6%** across all 685 posts.
- Platform-wide reach prediction error of approximately **29%**, compared with a 35% baseline error.
- Personal reach prediction error of approximately **23–27%** for selected accounts.
- Growth forecasting evaluated across all 16 demonstration accounts using naive, trend-based, and LSTM approaches.

These results are based on synthetic demonstration data and should not be interpreted as real-world Instagram performance guarantees.

## Future Scope

- Integration with additional social media platforms.
- Improved forecasting with larger real-world datasets.
- More advanced personalization using long-term engagement patterns.
- Enhanced creator-brand recommendation systems.
- Expanded analytics and automated reporting capabilities.

## Contributors

Developed as a collaborative project with contributions across backend development, frontend development, Instagram API integration, data collection, machine learning, analytics, and reporting.

---

**SIGNL – Turning Social Media Data into Actionable Growth Insights.**
