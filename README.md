# MLflow Tracking with AWS

A production-ready MLflow tracking server deployment on AWS with S3 artifact storage, demonstrating end-to-end machine learning experiment tracking and model registry capabilities.

![Tracking MLFLOW ON AWS](MLFOW-With-AWS.png "MLFLOW ON AWS")

## Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Features](#features)
- [Prerequisites](#prerequisites)
- [Setup](#setup)
  - [AWS Infrastructure Setup](#aws-infrastructure-setup)
  - [EC2 MLflow Server Configuration](#ec2-mlflow-server-configuration)
  - [Local Development Setup](#local-development-setup)
- [Usage](#usage)
- [Project Structure](#project-structure)
- [Example Application](#example-application)
- [Troubleshooting](#troubleshooting)
- [Best Practices](#best-practices)

## Overview

This project demonstrates how to set up and use MLflow with AWS infrastructure for scalable machine learning experiment tracking. It includes a complete example using the Wine Quality dataset with ElasticNet regression, logging parameters, metrics, and models to a remote MLflow tracking server.

## Architecture

- **MLflow Tracking Server**: Hosted on AWS EC2 (Ubuntu)
- **Artifact Storage**: AWS S3 bucket for model artifacts and large files
- **Backend Store**: SQLite database (can be upgraded to RDS for production)
- **Client Application**: Local Python application that logs experiments to the remote server

## Features

- Remote MLflow tracking server on AWS EC2
- S3-based artifact storage for scalability
- Model registry for versioning and deployment
- Example ML pipeline with Wine Quality prediction
- Automated experiment logging (parameters, metrics, models)
- Production-ready infrastructure setup

## Prerequisites

- AWS Account with appropriate permissions
- AWS CLI installed locally
- Python 3.7+ installed
- Git (for version control)
- Basic understanding of AWS services (EC2, S3, IAM)

## Setup

### AWS Infrastructure Setup

#### 1. Create IAM User

1. Log in to the AWS Console
2. Navigate to IAM → Users → Add User
3. Create a user with **AdministratorAccess** policy (or custom policy with EC2, S3, and IAM permissions)
4. Save the **Access Key ID** and **Secret Access Key**

#### 2. Configure AWS CLI

```bash
aws configure
```

Enter your credentials when prompted:
- AWS Access Key ID
- AWS Secret Access Key
- Default region (e.g., `eu-west-3`)
- Default output format (e.g., `json`)

#### 3. Create S3 Bucket

```bash
# Replace with your unique bucket name
aws s3 mb s3://mlflowtrackingyaro --region eu-west-3
```

Or via AWS Console:
- Navigate to S3 → Create Bucket
- Choose a unique name (e.g., `mlflowtrackingyaro`)
- Select your preferred region
- Keep default settings or adjust as needed

#### 4. Launch EC2 Instance

1. Navigate to EC2 → Launch Instance
2. Configure:
   - **AMI**: Ubuntu Server 22.04 LTS
   - **Instance Type**: t2.micro (or larger for production)
   - **Security Group**: Create/select with the following inbound rules:
     - SSH (port 22) - Your IP
     - Custom TCP (port 5000) - Your IP or 0.0.0.0/0 for public access
3. Create or select a key pair for SSH access
4. Launch the instance and note the **Public IPv4 DNS** and **Public IP**

### EC2 MLflow Server Configuration

SSH into your EC2 instance:

```bash
ssh -i your-key.pem ubuntu@<EC2-PUBLIC-IP>
```

Run the following commands:

```bash
# Update system packages
sudo apt update && sudo apt upgrade -y

# Install Python and package managers
sudo apt install python3-pip -y
sudo apt install pipenv -y
sudo apt install virtualenv -y

# Create MLflow directory
mkdir mlflow
cd mlflow

# Install MLflow and dependencies using pipenv
pipenv install mlflow awscli boto3

# Activate the virtual environment
pipenv shell

# Configure AWS credentials
aws configure
# Enter your AWS Access Key ID, Secret Access Key, and region

# Start MLflow server
# Replace s3://mlflowtrackingyaro with your S3 bucket name
mlflow server -h 0.0.0.0 --default-artifact-root s3://mlflowtrackingyaro
```

The MLflow UI should now be accessible at:
```
http://<EC2-PUBLIC-DNS>:5000/
```

**Note**: To keep the server running after disconnecting from SSH, use `nohup` or `screen`:

```bash
nohup mlflow server -h 0.0.0.0 --default-artifact-root s3://mlflowtrackingyaro > mlflow.log 2>&1 &
```

### Local Development Setup

#### 1. Clone the Repository

```bash
git clone <your-repository-url>
cd TrackingMlfowOnAws
```

#### 2. Create Virtual Environment

```bash
# Using venv
python -m venv venv

# Activate virtual environment
# On Windows:
venv\Scripts\activate
# On Linux/Mac:
source venv/bin/activate
```

#### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

#### 4. Configure MLflow Tracking URI

**Option A**: Set environment variable (recommended)

```bash
# Linux/Mac
export MLFLOW_TRACKING_URI=http://<EC2-PUBLIC-DNS>:5000/

# Windows PowerShell
$env:MLFLOW_TRACKING_URI="http://<EC2-PUBLIC-DNS>:5000/"

# Windows CMD
set MLFLOW_TRACKING_URI=http://<EC2-PUBLIC-DNS>:5000/
```

**Option B**: Update [app.py](app.py) (lines 18 and 75) with your EC2 instance DNS

```python
os.environ["MLFLOW_TRACKING_URI"]="http://<YOUR-EC2-DNS>:5000/"
remote_server_uri="http://<YOUR-EC2-DNS>:5000/"
```

## Usage

### Running the Example Application

The [app.py](app.py) script demonstrates a complete ML pipeline with MLflow tracking:

```bash
# Run with default parameters (alpha=0.5, l1_ratio=0.5)
python app.py

# Run with custom parameters
python app.py 0.3 0.3

# Run with different alpha and l1_ratio
python app.py 0.7 0.8
```

### What the Application Does

1. **Data Ingestion**: Downloads Wine Quality dataset from MLflow's GitHub repository
2. **Data Preprocessing**: Splits data into training and testing sets
3. **Model Training**: Trains an ElasticNet regression model
4. **Evaluation**: Calculates RMSE, MAE, and R² metrics
5. **MLflow Logging**:
   - Logs hyperparameters (alpha, l1_ratio)
   - Logs metrics (RMSE, MAE, R²)
   - Registers model to MLflow Model Registry
6. **Artifact Storage**: Stores model artifacts in S3

### Viewing Results

1. Open your MLflow UI: `http://<EC2-PUBLIC-DNS>:5000/`
2. Navigate to **Experiments** to view runs
3. Compare different runs and their metrics
4. Access registered models in the **Models** tab

## Project Structure

```
TrackingMlfowOnAws/
├── app.py                  # Main ML pipeline with MLflow tracking
├── requirements.txt        # Python dependencies
├── README.md              # Project documentation
├── .gitignore             # Git ignore rules
├── MLFOW-With-AWS.png     # Architecture diagram
├── venv/                  # Virtual environment (excluded from git)
└── mlruns/                # Local MLflow runs (excluded from git)
```

## Example Application

The [app.py](app.py) demonstrates the following MLflow features:

- **Automatic Logging**: Parameters and metrics are logged automatically
- **Model Registry**: Models are registered with unique names
- **Remote Tracking**: All experiments are sent to the remote EC2 server
- **Artifact Storage**: Model artifacts are stored in S3
- **Experiment Comparison**: Multiple runs can be compared in the UI

### Key Components

- **eval_metrics()**: Calculates regression metrics (RMSE, MAE, R²)
- **ElasticNet Model**: Sklearn regression with configurable alpha and l1_ratio
- **MLflow Integration**:
  - `mlflow.start_run()`: Creates a new experiment run
  - `mlflow.log_param()`: Logs hyperparameters
  - `mlflow.log_metric()`: Logs evaluation metrics
  - `mlflow.sklearn.log_model()`: Logs the trained model

## Troubleshooting

### Cannot Connect to MLflow Server

- Verify EC2 instance is running
- Check Security Group allows inbound traffic on port 5000
- Confirm MLflow server is running on EC2: `ps aux | grep mlflow`
- Test connectivity: `curl http://<EC2-PUBLIC-DNS>:5000/`

### S3 Permissions Issues

- Ensure IAM user has S3 access permissions
- Verify AWS credentials are configured correctly on EC2
- Check S3 bucket name is correct and exists
- Ensure bucket policy allows EC2 instance access

### Model Not Appearing in Registry

- Verify `tracking_url_type_store != "file"` condition is true
- Check MLflow UI for error messages
- Ensure remote tracking URI is set before logging the model

### Python Dependencies

```bash
# If you encounter import errors, reinstall dependencies
pip install --upgrade -r requirements.txt
```

## Best Practices

### Security

- **Restrict EC2 Access**: Limit port 5000 to specific IP ranges in Security Groups
- **Use IAM Roles**: Instead of access keys, attach IAM roles to EC2 instances
- **Enable S3 Encryption**: Enable server-side encryption for S3 bucket
- **HTTPS**: Configure MLflow with SSL/TLS for production use

### Production Deployment

- **Database Backend**: Use RDS (PostgreSQL/MySQL) instead of SQLite
- **High Availability**: Deploy MLflow behind a load balancer
- **Authentication**: Implement authentication for MLflow UI
- **Monitoring**: Set up CloudWatch alarms for EC2 and S3
- **Backup**: Enable S3 versioning and EC2 snapshots

### Cost Optimization

- **Instance Sizing**: Use appropriate EC2 instance types
- **S3 Lifecycle Policies**: Archive old artifacts to Glacier
- **Auto-Shutdown**: Stop EC2 instances when not in use
- **Spot Instances**: Consider spot instances for non-critical workloads

### Experiment Organization

- Use descriptive experiment names
- Tag runs with meaningful metadata
- Document hyperparameter ranges
- Regularly clean up old experiments

## Contributing

Contributions are welcome! Please feel free to submit issues or pull requests.

## License

This project is open-source and available under the MIT License.

## Acknowledgments

- MLflow documentation and examples
- Wine Quality dataset from UCI Machine Learning Repository
- AWS documentation for best practices
