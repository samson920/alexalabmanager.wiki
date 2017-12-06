# Setup of AWS

First and foremost, you need an AWS account to access all of Amazon's services. The free tier will be more than sufficient to handle the amount of storage/computational power required from a single person using and testing this app. Go to `aws.amazon.com` to set up a free account. Be sure to always be working in US East (N. Virginia; us-east-1). This refers to the physical location of Amazon's servers. While typically one should pick the location closest to them physically, only Amazon's N. Virginia servers are currently equipped to handle the Alexa skills kit.

# Setup of Identity and Access Management (IAM)

Go to `console.aws.amazon.com`. Search for IAM and navigate to the home page. On the left, click roles and create a new role. Say Lambda is going to be using this role. On the next page, search for and add AWSLambdaFullAccess, AmazonDynamoDBFullAccess, and AmazonSNSFullAccess. This will allow the Alexa skill to invoke the Lambda function (necessary to process the input and send an output to the user), modify the DynamoDB database to store information, and invoke Amazon's SNS service (to text you!). Name the role and complete the process.

# Setup of the AWSLambda Function

Go to `console.aws.amazon.com`. Search for and open Lambda. Create a new lambda function from the blueprint: `alexa-skill-kit-sdk-factskill`. This will start the lambda function with default code, but that is easily replaced. Using this blueprint configures your Lambda function to interact with the Alexa SDK automatically. Name your function, and select "Choose an Existing Role." Select the role you set up in the previous part. Leave the code as is. Click on "Create Function" at the bottom of the page. Once the function has been created, there should be a section for "triggers" at the top; click on "Alexa Skills Kit" on the left to connect the Lambda function to the Alexa SDK. Also add the Amazon SNS tile from the right column. Not set up should be necessary for either. Click save. Click the tile at the top that contains the name of your Lambda function. If you scroll down the page you should see code in an in-browser IDE. Copy and paste the code from `lambda.js` into the IDE and click save. In the "IAmLowIntent" function in the params object change PhoneNumber to your number (or whomever you would like to receive texts) in the following format: `+1##########`

# Setup of DynamoDB and Amazon's SNS Service

None! Everything is done for you by the Lambda function! You may wish to access DynamoDB from `console.aws.amazon.com` to investigate your database as its modified, for debugging purposes (although note the update may be delayed by a few minutes on the database inspector). 

# Setup of the Alexa Skill

Go to `developer.amazon.com`. Click Alexa, then "Your Alexa Dashboards" in the upper right hand corner. Click "Get Started" on Alexa skills kit. Click "Add New Skill." Name your skill, and for "Invocation Name" type "My Lab Manager." You can change the invocation name, however please note that the commands listed in the README will change accordingly. Click next. Click "Launch Skill Builder." Go to the "Code Editor" in the left column and upload `skillBuilder.json`. Click "Save Model" and then "Build Model" at the top of the page. Then click "Configuration." The end point should be an AWS Lambda ARN. Paste the ARN from your Lambda function. It can be found in the upper right corner of the page when you're editing your Lambda function. It will have the form `arn:aws:lambda:us-east-1:46130414023:function:yourName`

# Final Notes
You're done! If you're logged into your Amazon account on an Alexa-enabled device you should be able to invoke your skill and test it! Be careful not to give away any of your access keys for your AWS Skills! You can invoke a Lambda function hundreds of thousands of times a month for free, but if other malicious people get ahold of your ARN (or access to any of your AWS functions!) they can rack up thousands of dollars in bills very quickly. 