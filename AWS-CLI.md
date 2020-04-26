pip install awscli 

aws --version

use --dryrun to test things


## get the credentials from live server 

vim .aws/config 

region = ap-south-1 

aws_secret_access_key = xxx

aws_access_key_id = xxx


## configure your local instance 

aws configure 

Enter--> access key: XXX 

secret key: XXX 

region: XXX 

output format: table


## test setup 

aws help


## access an S3 folder

aws s3 ls s3://knaps.sandbox/media/ 

aws s3 ls s3://knaps.sandbox/media/SMGB/tickets/uploads --recursive 

aws s3 cp s3://knaps.sandbox/media/SMGB/tickets/uploads s3://knaps.sandbox/media/SMGB/tickets/uploads2


aws s3 rm s3://knaps.sandbox/media/ --recursive --exclude "*" --include "*default_header.jpg" --include 
"*default_footer.png" 

aws s3 ls s3://knaps.sandbox/media/ --recursive

aws s3 rm s3://knaps.sandbox/media/ --dryrun --recursive --exclude "*" --include "*default_header.jpg" --include "*default_footer.png"

## authweb

ssh -i C:/Users/L380/OneDrive/_AUTHWEB/aws-cli/bismila1.pem ubuntu@34.235.6.43 

$aws configure 

Enter--> access key: AKIAJZK5WRUCK67UWY7Q 

secret key: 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 

region: us-east-1 

output format: text


## test using 

$aws ec2 describe-regions 

$aws ec2 describe-regions --output json 

$aws ec2 describe-regions --output table 

$aws ec2 describe-regions --output text
