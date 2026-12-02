How to Automatically Fix Public S3 Buckets on AWS in Seconds
Bilal Amjad
Bilal Amjad
6 min read
·
Just now





Press enter or click to view image in full size

A step-by-step guide to building a self-healing security workflow using AWS Config, Security Hub, EventBridge, and Lambda.

Accidentally leaving an Amazon S3 bucket open to the public is one of the fastest ways sensitive company data gets leaked. In fast-moving teams, a single human mistake — like turning off Block Public Access during testing — can expose files to the entire internet.

Waiting for a human to notice and fix that mistake hours later is too risky. Instead, we can build a self-healing security workflow on AWS that detects any public S3 bucket and automatically locks it back down within seconds.

How This Workflow Works
AWS Config continuously monitors your S3 buckets and flags any bucket that allows public read access as Noncompliant.
AWS Security Hub receives that compliance alert as a security finding.
Amazon EventBridge catches the Security Hub finding in real time and triggers our remediation function.
AWS Lambda runs a short Python script that automatically re-enables Block All Public Access on the exposed bucket.
Press enter or click to view image in full size

Step 1: Create a Test S3 Bucket and Make It Public
First, let’s create a test bucket and intentionally expose it so we can watch our automation fix it later.

Open the Amazon S3 console and click Create bucket.
Enter a unique bucket name, uncheck “Block all public access”, check the acknowledgment box, and click Create bucket.
Press enter or click to view image in full size

Open your new bucket, upload any sample test file, copy its Object URL, and open it in an Incognito browser window. You will see an Access Denied error because the bucket still needs a public bucket policy.
[Insert Screenshot: Incognito tab showing Access Denied]
Press enter or click to view image in full size

Go to your bucket’s Permissions tab, edit the Bucket policy, and paste the following JSON (replacing your-bucket-name with your actual bucket name):
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicRead",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::your-bucket-name/*"
    }
  ]
}
Click Save changes and refresh your Incognito browser tab. Your test file is now completely public.
Press enter or click to view image in full size

Step 2: Set Up AWS Config to Detect Public Buckets
Next, we configure AWS Config to watch our S3 buckets and flag public access immediately.

Open the AWS Config console and go to Settings.
Under Data and delivery, create or select an S3 bucket where AWS Config will store configuration logs, then click Save.
Under Recorder, enable recording, select Specific resource types → AWS::S3::Bucket, and click Save.
Press enter or click to view image in full size

Go to Rules → Add rule, search for s3-bucket-public-read-prohibited, click Next, and click Save.
Press enter or click to view image in full size

Open the rule details. Within a minute, AWS Config will list your test bucket as Noncompliant.
Press enter or click to view image in full size

Step 3: Enable AWS Security Hub
AWS Security Hub aggregates compliance findings from AWS Config so EventBridge can react cleanly.

Open AWS Security Hub and enable it for your AWS account.
Go to Findings, filter by Resource type = AWS::S3::Bucket, and open the control "S3 general purpose buckets should block public access".
Press enter or click to view image in full size

Confirm that the compliance status currently shows Failed.
Press enter or click to view image in full size

Step 4: Create the Auto-Remediation Lambda Function
Now we build the Python Lambda function that will automatically lock down any noncompliant S3 bucket.

1. Create an IAM Execution Role

Open IAM → Roles → Create role and choose AWS service → Lambda.
Attach AWSLambdaBasicExecutionRole (for CloudWatch logs) and AmazonS3FullAccess (or a least-privilege policy allowing s3:PutBucketPublicAccessBlock).
Name the role LambdaS3RemediationRole and click Create role.
Press enter or click to view image in full size

2. Create and Test the Lambda Function

Open AWS Lambda → Create function, name it FixPublicS3Bucket, choose Python (latest) runtime, select your LambdaS3RemediationRole, and click Create function.
Paste the following Python code into the code editor and click Deploy:
import json
import boto3

s3 = boto3.client('s3')

def lambda_handler(event, context):
    print("Received Event:", json.dumps(event))
    try:
        resource_arn = event['detail']['findings'][0]['Resources'][0]['Id']
        bucket_name = resource_arn.split(":::")[-1]
        print(f"Target Bucket Name: {bucket_name}")
    except Exception as e:
        print(f"ERROR: Could not extract bucket name. Error: {e}")
        return {'statusCode': 400, 'body': 'Could not extract resource ARN.'}

    try:
        s3.put_public_access_block(
            Bucket=bucket_name,
            PublicAccessBlockConfiguration={
                'BlockPublicAcls': True,
                'IgnorePublicAcls': True,
                'BlockPublicPolicy': True,
                'RestrictPublicBuckets': True
            }
        )
        print(f"SUCCESS: Block Public Access enabled for {bucket_name}")
        return {'statusCode': 200, 'body': json.dumps(f'Successfully fixed {bucket_name}')}
    except Exception as e:
        print(f"FATAL ERROR applying Public Access Block: {e}")
        return {'statusCode': 500, 'body': json.dumps(f'Error: Could not fix bucket {bucket_name}')}
Click Test → Create new event, name it TestFix, and paste this sample Security Hub JSON payload (replace your-bucket-name with your test bucket name):

{
  "detail": {
    "findings": [
      {
        "Resources": [
          {
            "Id": "arn:aws:s3:ap-south-1:123456789012:your-bucket-name"
          }
        ]
      }
    ]
  }
}
Run the test and confirm it returns a 200 status code. (Note: Testing manually first verifies your code works before connecting EventBridge).
Step 5: Connect Security Hub to Lambda via EventBridge
Finally, let’s automate the trigger so Lambda runs whenever Security Hub detects a public S3 bucket.

Open Amazon EventBridge → Rules → Create rule and name it S3SecurityHubFix.
Under Event source, select AWS events or EventBridge partner events, choose Security Hub as the AWS service, and match Security Hub findings imported events.
Under Select a target, choose Lambda function, select FixPublicS3Bucket, and click Create.
Press enter or click to view image in full size

Press enter or click to view image in full size

Step 6: Verify the Self-Healing Fix
Make your test S3 bucket public again (by unchecking Block all public access) and wait a few moments for AWS Config and Security Hub to evaluate it:

In Amazon S3: Open your bucket’s Permissions tab — Block all public access has automatically turned back On. Refreshing your Incognito tab now shows Access Denied again.
Press enter or click to view image in full size

In AWS Config & Security Hub: Refresh both dashboards — your bucket is back to Compliant and the Security Hub control status shows PASSED.
Press enter or click to view image in full size

Cleanup Resources (Avoid Extra AWS Charges)
Once you finish testing, delete the lab resources so you don’t incur ongoing AWS Config recording charges:

Delete the EventBridge rule (S3SecurityHubFix).
Delete the AWS Config rule (s3-bucket-public-read-prohibited) and turn off the AWS Config Recorder.
Delete the Lambda function (FixPublicS3Bucket) and the IAM role (LambdaS3RemediationRole).
Empty and delete both S3 buckets (your test bucket and your AWS Config log bucket).
Key Takeaway
Cloud security works best when it is automated. By combining AWS Config, Security Hub, EventBridge, and Lambda, a mistake that used to cause a data breach is now detected and fixed in seconds without human intervention.

About This Article: This hands-on lab guide is based on my cloud security practice and implementation notes.

Let’s connect!

If you have any questions, suggestions, or AWS security ideas to share, drop a comment below — I’d love to hear from you.

Medium

LinkedIn

AWS

Cloud Security

DevOps

Serverless

Cloud Computing







2-DEC-2026
