Please follow these steps to setup the Snowplow Indicative Relay on AWS Lambda:

## 1. Create an IAM role for the Lambda

Your AWS Lambda needs to have an Execution Role that allows it to use the Kinesis Stream and CloudWatch.
Open the AWS Management Console and follow these steps:

1. Go to IAM Management in the Console, choose *Roles* from the sidebar, then click *Create role*.
2. As shown in the screenshot below, for the type of trusted entity select *AWS Service* and for the service that will use this role choose *Lambda*.
![IAM Role creation - Part 1](https://i.imgur.com/Renefna.png)

3. Now you need to choose a permission policy for the role. The Lambda needs to have read access to Kinesis and write access to CloudWatch logs - for that we will choose *AWSLambdaKinesisExecutionRole*.
![IAM Role creation - Part 2](https://i.imgur.com/w8HcKWB.png)

4. On the next screen provide a name for the newly created role, then click *Create role* to finish the process.

## 2. Create the Lambda function

As with the IAM Role, we will be using the AWS Console to get our Lambda function up and running.

1. On the Console navigate to `Lambda` section and click `Create a function`. Runtime should be *Java 8*.
In the *Role* dropdown pick *Choose an existing role*, then in the dropdown below choose the name of the role you
have created in the previous part of the guide. Click *Create function*.
![Creating the Lambda - part 1](https://i.imgur.com/6oirJhz.png)

The Lambda function can be created either directly through AWS Console or through other tools like the AWS CLI.
Recommended memory setting is 256 MB. Also, please set a high timeout value, 60 seconds should be safe. This is required because of the so-called *cold start* of the JVM, which happens when the function is called for the first time
on a new instance.

### 3. Upload the code

We host a jar file on S3 through Snowplow [hosted assets][hosted-assets].
For example:
```
s3://snowplow-hosted-assets/relays/indicative/indicative-relay-0.1.0.jar
```
You will need to use a S3 bucket in the same region as your lambda. The above URL is for the *eu-west-1* region.
Buckets in other regions have their region names added to the base of the URL, like this:
```
s3://snowplow-hosted-assets-us-east-1/relays/indicative/indicative-relay-0.1.0.jar
s3://snowplow-hosted-assets-eu-central-1/relays/indicative/indicative-relay-0.1.0.jar
```

In the *Handler* textbox paste `com.snowplowanalytics.indicative.LambdaHandler::recordHandler`

### 4. Provide the Indicative API key

You will need to provide the Indicative API Key as an environment variable `INDICATIVE_API_KEY`. You can get the key
directly from the Indicative UI under `Settings -> Integrations`.

### 5. Add Kinesis Stream as an Event Source
As final step, add your Snowplow enriched Kinesis stream as an event source for the lambda function. You can
follow [the official AWS tutorial][event-source-tutorial] if you are using AWS CLI or do it directly from the
AWS Console by choosing *Kinesis Stream* from the list of triggers.



[hosted-assets]: https://github.com/snowplow/snowplow/wiki/Hosted-assets
[aws-tutorial]: https://docs.aws.amazon.com/lambda/latest/dg/with-kinesis-example-create-iam-role.html
[event-source-tutorial]: https://docs.aws.amazon.com/lambda/latest/dg/with-kinesis-example-configure-event-source.html