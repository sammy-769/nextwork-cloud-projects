<picture><source media="(prefers-color-scheme: dark)" srcset="https://nextwork.ai/static/nextwork-logo-paper.svg" /><img src="https://nextwork.ai/static/nextwork-logo-leather.svg" alt="NextWork" width="300" /></picture>

# Build a Security Monitoring System

**Project Link:** [View Project](https://nextwork.ai/projects/a6948fcf-cdce-53e8-9037-892917ce7585)

**Author:** Sammy Shah Saleh

---

![](https://nextwork.ai/sammy769/uploads/a6948fcf-cdce-53e8-9037-892917ce7585_reghtjy)

## Introducing Today's Project!

In this project, I configured AWS CloudTrail to track access events involving secrets and used Amazon CloudWatch to monitor these events and trigger notifications. I also created Amazon SNS alerts to receive notifications when secrets were accessed. Finally, I built a second notification system and compared both approaches to understand their differences and security benefits.

### ✍️ What are we doing in this step?

In this step, I created a new secret in AWS Secrets Manager to use as the target for monitoring secret access events in the upcoming steps.

### Tools and concepts

I learnt how to use AWS CloudTrail to record and monitor account activity, Amazon CloudWatch Logs to analyse log data, and CloudWatch Alarms to detect specific events and trigger notifications. I also gained practical experience with metric filters, SNS topics, email subscriptions and the difference between targeted CloudWatch notifications and direct CloudTrail SNS notifications.

### Project reflection

It took me approximately 2.5 hours to complete this project.

### ❤️ Thanks for doing this project!

I wanted to learn how to monitor access to sensitive information stored in AWS Secrets Manager and receive notifications when someone accessed it. This project helped me understand how different AWS monitoring and notification services work together to improve security and visibility.

## Create a Secret

AWS Secrets Manager is a managed AWS service that securely stores, manages and retrieves sensitive information such as passwords, API keys and database credentials.

I created a secret called `the-name` in AWS Secrets Manager. It contained a simple name value: `Harry`. I used this secret as a test resource for monitoring and tracking secret access events.

### ✍️ What are we doing in this step?

In this step, I created a new AWS CloudTrail trail to record activity in my AWS account. I configured it to deliver the recorded event logs to an S3 bucket so I could store and review account activity later.

![Create a Secret](https://nextwork.ai/sammy769/uploads/a6948fcf-cdce-53e8-9037-892917ce7585_o5p6q7r8)

## Set Up CloudTrail

**AWS CloudTrail** is a service that records and monitors activity in an AWS account, including actions performed by users, roles and AWS services through the console, CLI or APIs.

A **trail** is a configuration that enables CloudTrail to continuously record events and deliver log files to a destination, such as an Amazon S3 bucket, for storage and later analysis.

AWS CloudTrail records three main types of events:

- **Management events:** Record administrative actions performed on AWS resources, such as creating an S3 bucket or modifying an IAM policy.
- **Data events:** Record actions performed on or within resources, such as uploading or downloading objects from S3 or accessing a secret in Secrets Manager.
- **Insights events:** Identify unusual patterns in API activity, such as unexpected increases in API call volume.

API activities are the actions performed when users, applications or AWS services interact with AWS through the console, CLI or SDKs. CloudTrail records these API calls, including who performed them, when they occurred and which resources were involved.

### Read vs Write Activity

- **Read API activities:** Retrieve or view information without changing the resource. For example, `GetSecretValue` retrieves a secret from AWS Secrets Manager.
- **Write API activities:** Create, modify or delete resources or their data. For example, `CreateSecret` creates a new secret, while `UpdateSecret` modifies an existing one.

In short, Read APIs retrieve information, whereas Write APIs make changes to AWS resources.

### ✍️ What are we doing in this step?

In this step, I accessed my secret in AWS Secrets Manager to generate a secret access event. I then checked AWS CloudTrail to verify that it had recorded the API activity associated with accessing the secret.

## Verifying CloudTrail

I retrieved my secret in two ways:

1. **AWS Management Console:** I opened AWS Secrets Manager, selected `the-name` and viewed its secret value.
2. **AWS CLI:** I used the `aws secretsmanager get-secret-value` command to retrieve the secret directly from the terminal.

Both methods generated API activity that CloudTrail could record.

I discovered that CloudTrail recorded many different API events related to my AWS account, including trail configuration changes and CloudWatch log operations. To find the secret access activity, I filtered the events by `secretsmanager.amazonaws.com`. I found events such as `GetSecretValue`, `DescribeSecret` and `GetResourcePolicy`. Most importantly, the `GetSecretValue` event confirmed that CloudTrail had recorded when I retrieved the secret `the-name`, including the event time, user name and resource details.

### ✍️ What are we doing in this step?

In this step, I enabled CloudWatch Logs for my CloudTrail trail to send recorded events to CloudWatch for monitoring and analysis. I then created a CloudWatch metric to track secret access events, allowing me to monitor when someone retrieves a secret from AWS Secrets Manager.

![Verifying CloudTrail](https://nextwork.ai/sammy769/uploads/a6948fcf-cdce-53e8-9037-892917ce7585_s8t9u0v1)

## CloudWatch Metrics

Amazon CloudWatch Logs is a service that collects, stores and monitors log data from AWS resources and applications. It is important for monitoring because it allows me to analyse recorded events, identify unusual activities, troubleshoot issues and create alerts when specific events occur.

**CloudTrail** records AWS account activity and API events, providing an audit history of who performed an action, when it happened and which resources were affected. It can store these logs in an S3 bucket.

**CloudWatch Logs** collects and stores log data so I can search, analyse and monitor events in near real time. It also allows me to create metric filters and alarms to trigger notifications when specific activities occur.

In short, CloudTrail records AWS activity, while CloudWatch helps monitor and analyse that activity.

- **Metric value:** The numerical value added to the CloudWatch metric whenever a log event matches the metric filter. For example, I could set it to `1` so each secret access event increases the metric by one.
- **Default value:** The value recorded when no log events match the filter during a metric period. Setting it to `0` helps distinguish periods with no matching events from periods where events were not recorded.

In short, the metric value counts matching events, while the default value represents periods with no matching events.

### ✍️ What are we doing in this step?

In this step, I created a CloudWatch alarm based on the `SecretIsAccessed` metric to monitor secret access events. I then created an Amazon SNS topic and subscribed my email address to it so I could receive email notifications whenever the alarm was triggered.

![CloudWatch Metrics](https://nextwork.ai/sammy769/uploads/a6948fcf-cdce-53e8-9037-892917ce7585_a9b0c1d2)

## CloudWatch Alarm

The threshold defines the metric value at which a CloudWatch alarm changes its state. In my project, I configured the alarm to trigger when the `SecretIsAccessed` metric reached or exceeded the threshold. This meant that when a secret access event was detected, the alarm could change to the ALARM state and send an email notification through SNS.

I created an SNS topic along the way. An Amazon SNS (Simple Notification Service) topic is a communication channel used to send messages and notifications to subscribed endpoints, such as email addresses, phone numbers or applications. In my project, I used an SNS topic to send email notifications when my CloudWatch alarm detected secret access events.

AWS requires email confirmation to verify that the email address belongs to someone who agrees to receive notifications. This prevents unwanted subscriptions and ensures that notifications are sent to a valid, consenting recipient.

### ✍️ What are we doing in this step?

In this step, I retrieved my secret value again to generate another `GetSecretValue` event and test whether the CloudWatch alarm would be triggered. I then checked the monitoring system and investigated why I was not receiving an email notification through SNS.

![CloudWatch Alarm](https://nextwork.ai/sammy769/uploads/a6948fcf-cdce-53e8-9037-892917ce7585_fsdghstt)

## Troubleshooting Notification Errors

When I tested the monitoring system by retrieving my secret, I did not receive an email notification. This indicated that something in the monitoring pipeline was not working as expected, so I needed to troubleshoot the CloudWatch metric filter, alarm configuration and SNS subscription.

I performed five troubleshooting checks to identify why I wasn't receiving email notifications:

1. **Tested CloudTrail:** I checked whether CloudTrail was recording events. It passed, and the secret access events were recorded successfully.
2. **Checked log delivery:** I verified that CloudTrail was sending logs to CloudWatch by checking the *Last log file delivered* timestamp. It was recent, confirming successful delivery.
3. **Tested the metric filter:** I used sample CloudTrail JSON log data to test the filter. It successfully detected the `GetSecretValue` events and generated matching results.
4. **Tested the CloudWatch alarm:** I manually changed the alarm state to `ALARM` using the AWS CLI. This worked and confirmed that the alarm could trigger notifications.
5. **Fixed the alarm configuration:** I discovered that I had selected `Average` instead of `Sum` as the statistic. Since I wanted to count secret access events, `Sum` was the correct choice. I also reduced the evaluation period from five minutes to one minute to receive alerts more quickly.

I didn't receive an email because I had configured the CloudWatch alarm to use the `Average` statistic instead of `Sum`. Since the metric was designed to count secret access events, `Sum` was the correct statistic. Using `Average` meant the alarm evaluated the average metric value rather than the total number of matching events, so it did not trigger as expected.

## Success!

I retrieved the secret again using the AWS CLI to trigger a new `GetSecretValue` event. This time, the CloudWatch alarm detected the access and triggered an SNS notification, confirming that the monitoring system was working correctly. I also received the email notification.

![Success!](https://nextwork.ai/sammy769/uploads/a6948fcf-cdce-53e8-9037-892917ce7585_ageraergearge)

## Comparing CloudWatch with CloudTrail Notifications

I updated my CloudTrail configuration to test a second notification method. Instead of relying on CloudWatch Alarms to send notifications through SNS, I configured CloudTrail to send SNS notifications directly when new log files were delivered to the S3 bucket. This allowed me to explore another way of receiving notifications about AWS activity.

After I retrieved the secret again, I received multiple emails in my inbox rather than just one. CloudTrail sent SNS notifications as new log files were delivered, and those files contained several recorded events. As a result, I received notifications for different events, not just the secret access event.

![Comparing CloudWatch with CloudTrail Notifications](https://nextwork.ai/sammy769/uploads/a6948fcf-cdce-53e8-9037-892917ce7585_d7e8f9g0)
