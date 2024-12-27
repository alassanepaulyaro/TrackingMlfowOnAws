# Tracking MLFLOW On AWS

![Tracking MLFLOW ON AWS](MLFOW-With-AWS.png "MLFLOW ON AWS")

## MLflow on AWS Setup

1. Login to AWS console.
2. Create IAM user with AdministratorAccess
3. Export the credentials in your AWS CLI by running "aws configure"
4. Create a s3 bucket
5. Create EC2 machine (Ubuntu) & add Security groups 5000 port

Run the following command on EC2 machine

```bash
sudo apt update

sudo apt install python3-pip

sudo apt install pipenv

sudo apt install virtualenv

mkdir mlflow

cd mlflow

pipenv install mlflow

pipenv install awscli

pipenv install boto3

pipenv shell


## Then set aws credentials
aws configure


#Finally 
mlflow server -h 0.0.0.0 --default-artifact-root s3://mlflowtrackingyaro

#open Public IPv4 DNS to the port 5000

#### in local use vscode open terminal (bash) 
source activate venv/

# Set the MLflow tracking URI to point to the EC2 instance
export MLFLOW_TRACKING_URI=http://ec2-13-39-105-24.eu-west-3.compute.amazonaws.com:5000/

#### Update your app.py to use the same URI. Then run:

python app.py
