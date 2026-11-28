# AWS

Core AWS concepts and operational reminders.

## Quick reference
- Use least-privilege IAM and temporary role credentials.
- Use budgets, encryption, audit logging, and infrastructure as code.

## Notes

- **Regions and Availability Zones:** choose for latency, compliance, and resilience; distribute critical workloads across zones.
- **Compute:** EC2 for virtual machines, Lambda for event-driven functions, and managed container services for containers.
- **Storage:** S3 is object storage; select databases based on access patterns and operational needs.
- Prefer IAM roles and short-lived credentials over long-lived access keys. Never place credentials in images or source files.

## Documentation
- [https://docs.aws.amazon.com/](https://docs.aws.amazon.com/)

> Check the linked documentation for the version used by your project; framework commands and behavior may change between releases.

## Original notes (retained)

> Consolidated from the original note. Existing details and examples are retained; some older commands may be version-specific. Credential values have been replaced with dummy placeholders.

AWS - Amazon Web Services (Cloud Service Provider or Secuer Cloud Service Platform)


### Cloud Computing includes
- Storing data/apps on remote servers
- Processing data/apps from servers
- Accessing data/apps via internet

### Cloud Service Providers (CSP)
1. AWS
2. GCS
3. AZURE
4. ORACLE

### Types of cloud computing service models
-- Iaas : Infrastructure-as-a-service
-- Paas : Platform-as-a-service
-- Saas : Software-as-a-service

### AWS advantages
1. Flexibility
2. Cost Effective (uses Pay-as-you-go model)
3. Scalability
4. Security


#### AWS SDK for PHP (https://docs.aws.amazon.com/sdk-for-php/)
-- The AWS SDK for PHP allows developers to interact with various Amazon Web Services (AWS) using PHP. It provides a comprehensive
   set of classes and methods to interact with services like S3, DynamoDB, EC2, and many more.
-- To use the AWS SDK for PHP, you must be using PHP version 5.5.0 or later with the SimpleXML PHP extension enabled.
   If you need to sign private Amazon CloudFront URLs, you also need the OpenSSL PHP extension

-- The SDK is available via Packagist under the aws/aws-sdk-php package.
      composer require aws/aws-sdk-php

-- Aws Sdk PHP Classes
	Aws\S3\S3Client
	Aws\DynamoDb\DynamoDbClient
	Aws\Ec2\Ec2Client
	Aws\Sns\SnsClient
	Aws\Rds\RdsClient
	Aws\Sqs\SqsClient
	Aws\Lambda\LambdaClient
	Aws\CloudWatch\CloudWatchClient
