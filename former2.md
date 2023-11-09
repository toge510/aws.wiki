[Former2](https://github.com/iann0036/former2) can generate CloudFormation / Terraform / Troposphere templates from your existing AWS resources.

## Generate CloudFormation from the existing AWS resources.

### Start former2

```
git clone https://github.com/iann0036/former2.git
```

```
cd former2
docker compose up -d
```

Go to `localhost`.

<div align="center">
<img src="https://github.com/toge510/aws/assets/38236031/f1e1f04c-2639-4136-a439-5833b6e3a908">
</div>

### SetUp

* Introduction: Install Former2 Helper for Google Chrome.
* Credentials: Use ReadOnly user in IAM Identity Center.
  * AccessKeyId
  * SecretAccessKey
  * SessionToken
* Parameters
* Settings

#### Generate CloudFormation from the existing AWS EC2 instance

* Click EC2 in Dashboard
* Select `Instances`
* Check an `instance`, click `Add Selected` and click `Generate`

<img width="491" alt="image" src="https://github.com/toge510/aws/assets/38236031/1c2d7181-7257-42f1-af8e-5e1dc321e301">

<img width="528" alt="image" src="https://github.com/toge510/aws/assets/38236031/89cc58a4-eb65-4067-aaa6-e86b98f81eae">

