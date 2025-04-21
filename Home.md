# Instrumenting an AWS Bedrock Lambda function for Datadog LLM Obs (Python)

In this lab, we will create a very simple AWS Bedrock based chatbot running in an AWS Lambda function, in Python. Then we will instrument the Lambda function with Datadog LLM Obs to get the LLM chain traces sent to Datadog.
First we will create the AWS Lambda function from scratch, then we will instrument it with the Datadog Lambda extension (APM tracing library for Lambda functions) + LLM Obs environment variables.

Questions/Fixes/Comments: [Yannick Guillerm](mailto:yannick.guillerm@datadoghq.com)
Last modified: 04/21/2025

## 1- Create a simple Lambda function chatbot using AWS Bedrock in Python

We’re going to build a very simple chatbot that will ask the user for an input. It will generate a response from the user input and loop to present itself another input - until you type ‘exit’ or ‘quit’ to leave the application. We’ll launch the application via the AWS CloudShell. In a future iteration of this tutorial we will use a web interface to interact with the chatbot.

In this example we will use one the LLM models available in AWS Bedrock: [Anthropic Claude 3.5 Sonnet](https://www.anthropic.com/news/claude-3-5-sonnet) - available in the AWS Bedrock model catalog. (Note that you can change that in the code if you want to use a different model).

For this tutorial we will use the following AWS components:
 - AWS Lambda function,
 - AWS Bedrock,
 - AWS API Gateway.

On the Datadog side we will use the following components:
 - Datadog AWS Lambda Extension (APM instrumentation),
 - Datadog RUM (Real User Experience),
 - Datadog LLM Observability.
The following diagram depicts the architecture for this tutorial:

![](https://github.com/obiyann/llmobs/blob/main/images/image_1.png)

### 1. Create the Lambda function

Let’s create the Lambda function. In the AWS console, at the top, search for Lambda:

![](https://github.com/obiyann/llmobs/blob/main/images/image_2.png)

Then click on the first item, **Lambda**.

Then click on **Create Function** (top right):

![](https://github.com/obiyann/llmobs/blob/main/images/image_3.png)

Update the following:
  - Mode: **Author from scratch**.
  - Function name: choose a name for your Lambda function. Here I chose **YannickLLMObsTutorial**.
  - Select the runtime you want to use: choose **Python 3.13**.
Leave all other choices as default.

![](https://github.com/obiyann/llmobs/blob/main/images/image_4.png)

Click on **Create Function**. If the function is successfully created you would see the following view:

![](https://github.com/obiyann/llmobs/blob/main/images/image_5.png)

In the **Code** tab, replace the sample lambda_handler code with the [Lambda Function Code](https://docs.google.com/document/d/1DVX5JBQ-QGih6MnRWYZZAXYiC2JcGVSxnvtglz2_V4o/edit?tab=t.0#bookmark=id.tcb69d4ehno3) at the end of this document.
Then click on **Deploy** to deploy the code and verify that you don’t have any errors in the code. If the deployment if successful you will see the following view:

![](https://github.com/obiyann/llmobs/blob/main/images/image_6.png)

## 2. Add the proper policy to the Lambda function role

In order for the Lambda function we just created to access the Bedrock LLM model we want to use - `anthropic.claude-3-sonnet-20240229-v1:0` - we need to add some policies to the function.
Go to the **Configuration** tab of the Lambda function and select **Permissions**:

![](https://github.com/obiyann/llmobs/blob/main/images/image_7.png)

Then click on the Role name - here it is `YannickLLMObsTutorial-role-5tlwf2h9`. This will lead you to the Role configuration panel:

![](https://github.com/obiyann/llmobs/blob/main/images/image_8.png)

In the **Permissions policies (1)** section, click on **Add Permissions** (on the right side), and click on **Create Inline Policy**:

![](https://github.com/obiyann/llmobs/blob/main/images/image_9.png)

Choose JSON and replace the content of the policy with the following JSON payload:
```json
{
	"Version": "2012-10-17",
	"Statement": [
		{
			"Sid": "VisualEditor0",
			"Effect": "Allow",
			"Action": [
				"bedrock:InvokeModel",
				"bedrock:ListFoundationModels"
			],
			"Resource": "*"
		}
	]
}
```
You should see this:

![](https://github.com/obiyann/llmobs/blob/main/images/image_10.png)

Click on Next. Give a name to the policy, for example **YannickLambdaListBedrockModels**:

![](https://github.com/obiyann/llmobs/blob/main/images/image_11.png)

Then click on **Create Policy** to save the changes. You should now see policy **YannickLambdaListBedrockModels** associated to the Lambda function role:

![](https://github.com/obiyann/llmobs/blob/main/images/image_12.png)

One last thing we need to change is the Lambda function timeout. The LLM models can sometimes take some time to answer a request, so we don’t want the Lambda function to timeout while waiting for an answer from the LLM model. Back to your Lambda function, in the **Configuration** tab:

![](https://github.com/obiyann/llmobs/blob/main/images/image_13.png)

Click on **Edit** and change the value of the **timeout** from **3 seconds to 20 seconds**:

![](https://github.com/obiyann/llmobs/blob/main/images/image_14.png)

And **Save**. At this point the configuration of the Lambda function is done.

### 3. Create the API Gateway to the Lambda function

The last thing we need to configure for the Lambda function is the API Gateway to access it. API Gateway provides tools for creating and documenting web APIs that route HTTP requests to Lambda functions. We will want to use that from the chatbot Python client code in order to invoke the LLM model. The chatbot Python client code is described in the next section 2-.

In the AWS console, in the search bar, search for **API Gateway**:

![](https://github.com/obiyann/llmobs/blob/main/images/image_15.png)

Then click on the first item, **API Gateway**.

Then click on **Create API** (top right):

![](https://github.com/obiyann/llmobs/blob/main/images/image_16.png)

We’ll use a **HTTP API** endpoint. Click on **Build**, in the HTTP API section:

![](https://github.com/obiyann/llmobs/blob/main/images/image_17.png)

Give a name to the API Gateway, e.g. **YannickLLMObsTutorialAPIGateway**. Then click on **Add Integration** and from the drop down menu select **Lambda**. In the Lambda function, search for your Lambda function - here our Lambda function is named **YannickLLMObsTutorial**. You should see the ARN of your function. Select it. So you should have this:

![](https://github.com/obiyann/llmobs/blob/main/images/image_18.png)

Click on **Next**. Leave the default proposed route as-is. You should see something like this:

![](https://github.com/obiyann/llmobs/blob/main/images/image_19.png)

Click on **Next**. Leave the default proposed stages as-is. You should see something like this:

![](https://github.com/obiyann/llmobs/blob/main/images/image_20.png)

Click on **Next**. You should see a view like the following:

![](https://github.com/obiyann/llmobs/blob/main/images/image_21.png)

Click on **Create**. The API Gateway should have been successfully created:

![](https://github.com/obiyann/llmobs/blob/main/images/image_22.png)

Now on the left side you should see an item in the menu named something like this API: YannickLLMObsTu...(k9llyziez5). Click on it. You now should see this view:

![](https://github.com/obiyann/llmobs/blob/main/images/image_23.png)

Copy and paste the **default endpoint** in a document somewhere. We will need it soon to invoke the Lambda function from the chatbot client code. My default endpoint here is https://k9llyziez5.execute-api.us-east-1.amazonaws.com/. In fact what we will need to use later is the endpoint with the route. So the complete URL you actually need to copy and paste in the document is: URL/route. Mine is https://k9llyziez5.execute-api.us-east-1.amazonaws.com/YannickLLMObsTutorial. Remember the default route you saw in one of the steps of the API Gateway creation. This is the route we need to use here.

## 2- Create the chatbot client application Python code and launch the chatbot

The very last thing we need now is a chatbot client. For the purpose of this lab, we will create a very simple chatbot client in text format that we will launch from the AWS CloudShell. When you launch the client you will see:

```
~ $ python3 chat_client.py https://k9llyziez5.execute-api.us-east-1.amazonaws.com/YannickLLMObsTutorial

Welcome to the AI Chat Client!
Type 'exit', 'quit', or 'bye' to end the conversation.
Press Ctrl+C to force quit.

Welcome to the AI Chat! Please enter your question.

You:
```
The chatbot is a simple text application that allows you to enter a question and hit enter to get a response. Then you’re presented with a new prompt entry. You can type ‘exit’, ‘quit’, or ‘bye’ to exit the application. In a later version of this lab, we will create a web interface to invoke the chatbot. But for now let’s stick to the text version.

Open an AWS CloudShell. Click on the >_ icon on the top of the AWS console:

![](https://github.com/obiyann/llmobs/blob/main/images/image_24.png)

It will open a CloudShell. It might take a little while to provision your shell.

Now let’s install the Python **request** package:

```
~$ sudo apt-get install python3-requests
```

Once installed, create a new file called chat_client.py and copy and paste the [chat_client.py code](https://github.com/obiyann/llmobs/blob/main/chat_client.py) with the Lambda Function Code from GitHub.

Save the file. Now WE’RE READY TO LAUNCH OUR CHATBOT APP! In the CloudShell launch the application with:

```
~$ python3 chat_client.py https://k9llyziez5.execute-api.us-east-1.amazonaws.com/YannickLLMObsTutorial
```

Remember the API Gateway link you were asked to copy and paste in a document in the API Gateway creation step? This is the link we need to use here. Format: URL/Route.

If you haven’t done any mistakes in the all the steps so far, you should see the app launched and see this:

```
~ $ python3 chat_client.py https://k9llyziez5.execute-api.us-east-1.amazonaws.com/YannickLLMObsTutorial

Welcome to the AI Chat Client!
Type 'exit', 'quit', or 'bye' to end the conversation.
Press Ctrl+C to force quit.

Welcome to the AI Chat! Please enter your question.

You:
```

You can ask a question to the chatbot and you should get an answer!!! 😀Like “What is the capital of France?”. Hmmm … Paris right? 🤣

In the next section 3- we will instrument the Lambda function with the Datadog LLM Obs tracing library so we can see the application traces in Datadog LLM Obs!

## 3- Instrument the Lambda function with Datadog LLM Obs

### 1- Instrument your Lambda function with the Datadog Lambda Python extension - tracing library:

Here is the [documentation](https://docs.datadoghq.com/serverless/aws_lambda/installation/python/?tab=datadogcli#installation) you need. Here are the exact steps I did:

1- Open a Cloudshell

2- Install the Datadog CLI client:
```
# npm install -g @datadog/datadog-ci
```

3- Set 2 environment variables for the Datadog site and API Key (replace value in bold with appropriate value):
```
# export DATADOG_SITE="http://datadoghq.com/"
# export DATADOG_API_KEY="<YOUR_DATADOG_API_KEY>"
```

4- Instrument the Lambda function (replace value in bold with appropriate value):
```
# datadog-ci lambda instrument -f <YOUR_LAMBDA_FUNCTION_NAME> - r <AWS_REGION> -v 105 -e 71
```

Once this is done, your Lambda function is instrumented with the Datadog tracing library extension. To verify the function is properly instrumented, go to the Datadog UI, [Infrastructure > Serverless](https://us5.datadoghq.com/functions?cloud=aws&entity_view=lambda_functions&fromUser=false&start=1740765600000&end=1740769200000&paused=false). Search for your function name. Click on it to open the details. In the configuration tab you should see something like this:

![](https://github.com/obiyann/llmobs/blob/main/images/image_25.png)

You will see Traces ENABLED in green. You will also see a series of environment variables for Datadog named **DD_**.

In the AWS console, if you look at your Lambda function in Configuration > Environment variables, you will also see the Datadog environment variables:

![](https://github.com/obiyann/llmobs/blob/main/images/image_26.png)

## 2- Add the Datadog LLM Obs environment variables to your Lambda function environment variables:
In the AWS console, go to your Lambda function in Configuration > Environment variables. Click Edit and add the following 3 environment variables with those exact values (the <NAME_YOUR_APPLICATION> value is the name of the application you will see in the Datadog UI, in LLM Observability. Replace with appropriate value):

```
DD_LLMOBS_ML_APP                    <NAME_YOUR_APPLICATION>
DD_LLMOBS_ENABLED                   1
DD_LLMOBS_AGENTLESS_ENABLED         1
```

Now you should see those environment variables:

![](https://github.com/obiyann/llmobs/blob/main/images/image_27.png)

That's it! Now when you invoke your Lambda function you should see LLM traces coming in the Datadog UI in [LLM Observability > Traces](https://us5.datadoghq.com/llm/traces?fromUser=false&openApplicationConfig=false&viz=stream&start=1740766514429&end=1740770114429&paused=false).




**Some more reading on the subject**:
- [Build a contextual chatbot application using Amazon Bedrock Knowledge Bases](https://aws.amazon.com/blogs/machine-learning/build-a-contextual-chatbot-application-using-knowledge-bases-for-amazon-bedrock/)
- [Building Scalable, AI-Powered Chatbots: A Step-by-Step Guide Using AWS Bedrock and AWS Tools](https://kshitijkutumbe.medium.com/building-scalable-ai-powered-chatbots-a-step-by-step-guide-using-aws-bedrock-and-aws-tools-fb64162277ef)
- [Amazon-serverless-chatbot-using-bedrock](https://github.com/aws-samples/amazon-serverless-chatbot-using-bedrock)
- [Build a Chatbot with Amazon Bedrock: Automate API Calls Using Powertools for AWS Lambda and CDK](https://www.ranthebuilder.cloud/post/automating-api-calls-with-agents-for-amazon-bedrock-with-powertools)

