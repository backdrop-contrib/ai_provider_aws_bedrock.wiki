## AI Provider AWS Bedrock

Use foundation models hosted in Amazon Bedrock from Backdrop. Match a model to the job, such as drafting text, analyzing an image, or creating embeddings for semantic search.

## Set up Backdrop

1. Install and enable this module with AI and Key. [Backdrop module installation guide](https://backdropcms.org/user-guide/modules)
2. Create two Authentication keys in Backdrop, one for the AWS access key ID and one for the secret access key. Use credentials with permission to discover and invoke the models you plan to use. Manage Backdrop keys at `admin/config/system/keys`.
3. Open **Configuration → AI → Settings → Providers** (`admin/config/ai/settings`). Select **AWS Access Key ID**, **AWS Secret Access Key**, and **AWS Region** in the AWS Bedrock settings. Use a region where your models or inference profiles are available.
4. Choose a provider and model for the relevant operation in **Default Models** (`admin/config/ai/settings/defaults`), or select the model in the module that uses it.

## Use and troubleshoot

Test a short chat prompt or generate an embedding in a feature that uses AI. Bedrock supports chat and chat streaming through Converse, image input on compatible chat models, and embeddings through supported embedding models. Tool calling and thinking depend on the model.

If a model is listed but invocation fails, check the IAM policy, AWS Region, and model access. Some models require an inference profile for on-demand use. Choose a profile available to your account and region. Check **Model Capabilities** at `admin/config/ai/settings/capabilities/aws_bedrock` if a model is missing from an operation's picker. [Amazon Bedrock model documentation](https://docs.aws.amazon.com/bedrock/latest/userguide/models-supported.html)

This module bundles the AWS SDK under `vendor/`, so installation requires no Composer step. It reuses an existing AWS SDK autoloader if available, including through Composer Manager. The adapter supports image input for eligible chat models. Image generation, speech operations, and moderation are unavailable.
