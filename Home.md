
Welcome to the GCP-Handwritten-Digits-Recognizer wiki!

# Overview
The GCP Handwritten Digits Recognizer is a deep learning-based project designed to recognize handwritten digits using Google Cloud Platform (GCP) services. This application leverages a convolutional neural network (CNN) model trained on a dataset of handwritten digits, capable of providing accurate predictions for digit recognition tasks.

This project demonstrates how to deploy a machine learning model on GCP to recognize handwritten digits from images provided by users. It includes building the model, deploying it using FastAPI, and testing the API.

# Features
* **Digit Recognition**: Recognizes digits (0-9) from images of handwritten digits.
* **Image Preprocessing**: Input images are preprocessed to match the required format for the neural network.
* **Cloud Deployment**: Deployed on Google Cloud Platform, making it accessible and scalable.
* **FastAPI Integration**: FastAPI serves as the framework for the API, enabling fast and efficient requests.
* **API Endpoint**: Provides an easy-to-use API for digit recognition via HTTP POST requests.

# Requirements
* Python 3.7 or higher
* Python Dependencies
* Docker
* Google Cloud Platform (GCP) Account
* Google Cloud Storage (optional for storage)
* GCP Artifact Registry (for container images)
# Setup and Installation
## Step 1: Clone the Repository
Clone this repository to your local machine:
```
git clone https://github.com/hsjimwang/GCP-Handwritten-Digits-Recognizer.git
cd GCP-Handwritten-Digits-Recognizer
```

## Step 2: Set Up Virtual Environment
We recommend setting up a virtual environment to manage dependencies.
```
python -m venv .venv
source .venv/bin/activate  # On Windows use `venv\Scripts\activate`
```

## Step 3: Install Dependencies
Install the required dependencies listed in requirements.txt:
```
pip install -r requirements.txt
```

## Step 4: Model Training
The model is a convolutional neural network (CNN) trained on the EMNIST dataset (Extended MNIST).
You can train the model locally or use pre-trained weights if available.
```
cd ./ml && python3 train.py --data ./data --checkpoint_dir ./work_dirs/exp1 --max_epochs 50 --batch_size 256 --num_workers 16
```
Once you finish training, before deployment, please put your best model at [ml/emnist_digits_recognizer.ckpt](https://github.com/hsjimwang/GCP-Handwritten-Digits-Recognizer/blob/main/ml/emnist_digits_recognizer.ckpt) (Or modify the model path in [app/main.py](https://github.com/hsjimwang/GCP-Handwritten-Digits-Recognizer/blob/main/app/main.py))

## Step 5: Dockerize the Application
1. Build the Docker image for the application:
```
docker build -t digits-fastapi-app .
```
To deploy on Google Cloud Run, it only supports on Linux/amd64:
```
docker buildx build --platform linux/amd64 -t digits-fastapi-app-amd64 .
```

2. Run the container:
```
docker run -d -p 8080:8080 --name digits-api-container digits-fastapi-app
```

## Step 6: Testing the API
Once the application is running in the Docker container, you can send HTTP POST requests to the API endpoint for digit recognition:
```
curl -X 'POST' 'http://127.0.0.1:8080/predict' \
  -H 'accept: application/json' \
  -H 'Content-Type: multipart/form-data' \
  -F 'file=@path/to/your/image.png'
```

## Step 7: Deploy on GCP
1. Push the Docker image to Google Cloud Artifact Registry:
```
gcloud auth configure-docker us-central1-docker.pkg.dev
docker tag digits-fastapi-app-amd64 us-central1-docker.pkg.dev/<your-project-id>/digits-fastapi-app-amd64/digits-fastapi-app-amd64:latest
docker push us-central1-docker.pkg.dev/<your-project-id>/digits-fastapi-app-amd64/digits-fastapi-app-amd64
```
* Note: You can customize the GCP location, project id, and docker image name.
2. Deploy the Docker image on Google Cloud Run or another service within GCP.
```
gcloud run services replace ./gcp/service.yaml --region us-central1
gcloud run services set-iam-policy digits-fastapi-app-amd64 ./gcp/gcr-service-policy.yaml --region us-central1
```
* Note: The location name must be identical to the above item.

# Usage
## API Endpoint: `/predict`
* **Method**: `POST`
* **Request**: The request body should contain a multipart form-data with a file field (file) pointing to an image of a handwritten digit.
* **Response**: The response will return a JSON object containing the predicted digit and the confidence score.

Example Response:
```
{
  "digit": 5,
  "confidence": 0.96
}
```


