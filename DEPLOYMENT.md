# Deployment Guide for Customer Churn Prediction

## Push to GitHub

Once you have created a repository on GitHub, run these commands:

```bash
cd n:\customer-churn-prediction-main
git remote add origin https://github.com/YOUR-USERNAME/customer-churn-prediction.git
git branch -M main
git push -u origin main
```

Replace `YOUR-USERNAME` with your actual GitHub username.

## Deploy on Streamlit Cloud

1. Go to https://share.streamlit.io/
2. Click "New app"
3. Connect your GitHub account
4. Select the repository: `YOUR-USERNAME/customer-churn-prediction`
5. Set the main file path to: `streamlit_app.py`
6. Click "Deploy"

Your app will be live at: `https://share.streamlit.io/YOUR-USERNAME/customer-churn-prediction/streamlit_app.py`

## Alternative Deployment Options

- **Heroku:** Deploy using `Procfile` and `runtime.txt`
- **AWS/Azure/GCP:** Use cloud functions or App Engine
- **Docker:** Containerize and deploy anywhere

## Local Development

To run locally:
```bash
streamlit run streamlit_app.py
```
