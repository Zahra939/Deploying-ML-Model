# Deploying a Machine Learning Model with Docker

## Overview

This project demonstrates how to deploy a trained machine learning model using Flask and Docker.

## Features

- Train a Random Forest classifier
- Flask REST API
- Docker containerization
- Predict Iris flower species

## Technologies

- Python
- Flask
- Scikit-learn
- Docker

## Installation

Clone the repository

```bash
git clone <repository_url>
```

Install dependencies

```bash
pip install -r requirements.txt
```

Train the model

```bash
python train_model.py
```

Run the application

```bash
python app.py
```

Build Docker

```bash
docker build -t ml-model .
```

Run Docker

```bash
docker run -p 5000:5000 ml-model
```

## API Endpoint

POST

```
/predict
```

Sample JSON

```json
{
  "sepal_length":5.1,
  "sepal_width":3.5,
  "petal_length":1.4,
  "petal_width":0.2
}
```

Response

```json
{
    "prediction":0
}
```

## Screenshots

Add screenshots of:

- Docker container running
- Flask API
- Postman request

## Author

Zahra Fathima I