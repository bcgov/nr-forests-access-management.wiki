Specifically for managing the Terraform state, it can be much easier to interrogate the state and potentially fix it up from your local command line than always trying to make it happen with GitHub Actions.

# Setup for running Locally (assuming Linux)

## Install Software

Make sure the terraform and terragrunt executables are runnable from the command line.

* Terraform should be v1.12.2
* Terragrunt can be any version that works with Terraform v1.12.2 (e.g. 0.39.2)

## Connect to AWS
Installing AWS CLI locally - https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html

Your personal AWS credentials will time out. That's why the commands outlined in this document can't be fully scripted. In GitHub actions, the commands are performed by an agent running in Terraform Cloud which operates via a persistent service account. We don't get persistent service accounts.

### Using AWS IAM User Access Keys:
* [Login to AWS](https://oidc.gov.bc.ca/auth/realms/umafubc9/protocol/saml/clients/amazon-aws)
* Choose the environment you want to connect to from command line
* Copy or Obtain your AWS access key ID and secret access key from the AWS console
* In your local terminal
  Run:
   ```bash
   aws configure
   ```
  When prompted, enter:
   - AWS Access Key ID: `<your-access-key>`
   - AWS Secret Access Key: `<your-secret-key>`
   - Default region name: `ca-central-1`
   - Default output format: `json`

   Verify the configuration:
   ```bash
   aws sts get-caller-identity
   ```
   Then check the output information for "Account" is the intended connected environment.

   After finishing the AWS session, remember to remove credential from local (aws stores it at `~/.aws/credentials`)
   ```
   aws configure set aws_access_key_id ""
   aws configure set aws_secret_access_key ""
   aws configure set aws_session_token ""
   ```

## Get the Terraform Token (can be skipped)

* run this line to get terraform token

`aws ssm get-parameter --name "/octk/tfc/team-token" --with-decryption | jq -r '.Parameter.Value'`

* copy the parameter into ~/.terraformrc (create this file if necessary)

```
credentials "app.terraform.io" {
    token = "terraform-token-goes-here"
}
```

Alternatively can run command "terraform login" which will populate this file. 

This only needs to be done once.

# Create a github.auto.tfvars file

When Terraform runs from GitHub actions, the workflow at .github/workflows/reusable_terraform_server.yml sets up a bunch of variables in the "Create Terraform vars" step. The values for these variables are necessary when doing a "plan" or an "apply", but not when executing the "state" command. The file needs to be set up with dummy values in order for Terraform to actually work.

Create a file called "github.auto.tfvars" in terraform/{environment} depending on the environment you want to run against ("terraform/dev", "terraform/test", or "terraform/prod"). Make sure you don't check this into version control (use .gitignore if necessary).

```
db_cluster_snapshot_identifier = "no_value_required"
execute_flyway = "no_value_required"
dev_oidc_idir_idp_client_secret = "no_value_required"
test_oidc_idir_idp_client_secret = "no_value_required"
prod_oidc_idir_idp_client_secret = "no_value_required"
dev_oidc_bceid_business_idp_client_secret = "no_value_required"
test_oidc_bceid_business_idp_client_secret = "no_value_required"
prod_oidc_bceid_business_idp_client_secret = "no_value_required"
forest_client_api_api_key = "no_value_required"
dev_oidc_bcsc_idp_client_secret = "no_value_required"
test_oidc_bcsc_idp_client_secret = "no_value_required"
prod_oidc_bcsc_idp_client_secret = "no_value_required"
fam_gha_lza_role="arn:aws:iam::000000000000:role/placeholder"
idim_proxy_api_api_key = "no_value_required"
gc_notify_email_api_key = "no_value_required"
fam_update_user_info_api_key = "no_value_required"
```

## Create the necessary .zip files

In the directory "infrastructure/server", create two zip files. They don't need any contents, they just need to be there in order to get the Terraform commands to not error out. Make sure you don't check these files into version control (use .gitignore if necessary).

* fam_auth_function.zip
* fam-ui-api.zip
* fam-admin-management-api.zip
You can create empty file instead:
```bash
touch lza-infrastructure/terraform/server/fam_auth_function.zip
touch lza-infrastructure/terraform/server/fam-ui-api.zip
touch lza-infrastructure/terraform/server/fam-admin-management-api.zip
```


## Set the required environment variable
```
export licenceplate="[AWS_LICENSE_PLATE]"
export target_env="[ENV]"
export tfc_workspace=[AWS_LICENSE_PLATE]-[ENV]
```

## Run Terraform Commands

When the above has been accomplished, you can change to the appropriate directory in your terminal and start running Terraform commands (depending on the environment you want to run against --"terraform/dev", "terraform/test", or "terraform/prod"). 

### Investigate the Terraform state

`terragrunt state list`

### Remove something from the Terraform state

One problem we have is that if a KMS key is created by Terraform and then removed from the configuration, Terraform will try to delete it. This does not work due to the rules in the AWS Secure Accelerator Environment (SAE). If you can find the key that you want to remove, you can remove it from the Terraform state with:

`terragrunt state rm [name_of_resource]`

### Backing up and restoring the state

`terragrunt state pull > backup.tfstate`

`terragrunt state push backup.tfstate`

### Unlock when encounter issue with lock file
`terraform force-unlock -force [replace with lock id]`

The other way is to delete the lock file from AWS console. You need to know the lock ID that is having trouble with.
DO NOT delete the wrong lock file.
![image](https://github.com/bcgov/nr-forests-access-management/assets/81595625/96cc1227-fd1d-4a2c-8ccb-6dd394e9fb27)

### Import something to the Terraform state if it existed manually.
For example, existing API Gateway stage was 'v1' but implicitly added, not a stage resource 
```
resource "aws_api_gateway_deployment" "fam_api_gateway_deployment" {
...
stage_name  = var.api_gateway_stage_name
}
```
When changing to reference a new resource 'aws_api_gateway_stage', the stage name 'v1' was already at the AWS but not in state 'aws_api_gateway_stage'
```
resource "aws_api_gateway_stage" "fam_api_gateway_stage" {
...
stage_name    = var.api_gateway_stage_name
}
```
The Terraform run will fail:
│ Error: creating API Gateway Stage (v1): operation error API Gateway: CreateStage, https response error StatusCode: 409, RequestID: beae770f-2d4b-4896-90a6-6e671f31ba73, ConflictException: Stage already exists

In this case, we just need to import existing stage into state file then run terraform in pipeline again.
```
  REST_API_ID=$(aws apigateway get-rest-apis \
  --query "items[?name=='fam-api-lambda-${target_env}-gateway'].id" \
  --output text)
```

```
terragrunt import \
  aws_api_gateway_stage.fam_api_gateway_stage \
  "${REST_API_ID}/v1"
  
```

### Other Terraform Operations

It's fully possible to execute all the other Terraform commands from a local environment, but the github.auto.tfvars file would need to be populated with actual values in order for it to work, and the two zip files would need to be built correctly as well. The commands for building the zip files can be pulled out of the GitHub Actions files. The various secrets live inside of GitHub Actions secrets but cannot be retrieved from that location. The FAM team has the secrets stored securely somewhere very secret as these values should not be floating around in chat or show up in repositories or logs!!

### With the front-end

The Terragrunt setup in "terraform-frontend" could be run in the same way from local command line, but the dependencies would need to be set up in advance. If you want to do it, mimic the steps in the "reusable_terraform_frontend.yml" workflow and give it a shot.














