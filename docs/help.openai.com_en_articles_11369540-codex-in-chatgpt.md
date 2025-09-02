---
url: https://help.openai.com/en/articles/11369540-codex-in-chatgpt
crawled_at: 2025-09-02 21:22:13
---
[![OpenAI](https://help.openai.com/logo.png)](https://help.openai.com/)
  1. [All Collections](https://help.openai.com/en)
  2. [Codex](https://help.openai.com/en/collections/14937394-codex)
  3. Using Codex with your ChatGPT plan


# Using Codex with your ChatGPT plan
How to access and get started with Codex
Updated: 4 days ago
** _Note:_**_This document is meant to serve as a general overview. For additional technical details, please view our[Codex page](https://developers.openai.com/codex/)._
_Codex is included with ChatGPT Plus, Pro, Business, Edu, and Enterprise plans._
# What is Codex?
Codex is an AI coding agent that helps you write, review, and ship code faster. You can pair with it in your local tools or delegate work for it to complete in the cloud.
## Pair with Codex in your terminal or IDE
Starting from a prompt or spec, Codex navigates your repo to edit files, run commands, and execute tests. Ship new features, fix bugs, brainstorm solutions, or tackle whatever’s next with the Codex CLI and IDE extension—available in VSCode, Cursor, and Windsurf.
## Delegate to Codex in the cloud
Codex runs in the background so you can stay in flow and get more done. It runs each task in an isolated sandbox with your repo and environment, generating code you can review, merge, or pull down to your computer to keep working.
# Getting started
## How to connect Codex with your ChatGPT account
To start using Codex with your Plus, Pro, Business, Edu, or Enterprise plan:
  * Ensure you have an active ChatGPT subscription
  * If you’re not already subscribed, upgrade in your ChatGPT account settings


** _Note:_**_Logging into Codex CLI and Codex IDE with a ChatGPT**Enterprise or Edu** account is still rolling out and is currently not available. Enterprise or Edu users may receive an error upon trying to sign in to Codex with ChatGPT._
Launch your preferred Codex client and follow the instructions to sign in with ChatGPT:
  * [Codex CLI](https://developers.openai.com/codex/cli)
  * [Codex IDE extension](http://developers.openai.com/codex/ide)
  * [Codex web](https://chatgpt.com/codex)
    * Requires connecting ChatGPT to your GitHub account


Visit the [Codex documentation page](https://developers.openai.com/codex/) to download and follow specific setup instructions.
**_Note:_**_If you’ve previously used the Codex CLI via API key, check for updates using your preferred package manager, then run `codex logout` then `codex` to switch to subscription-based access._
## Enterprise setup and controls
### Setup
For an in-depth guide to get your workspace up and running with Codex, please refer to our guide here: [Enterprise Admin Guide](https://developers.openai.com/codex/enterprise)
### RBAC (Role-based access control)
Access to Codex is able to be granted to specific user roles. For more information on setting up RBAC, please refer to our guide here: [RBAC](https://help.openai.com/en/articles/11750701-rbac)
### Data residency and Compliance API
Codex usage, when used on the web or delegated to the cloud, is available in the [Compliance API](https://chatgpt.com/admin/api-reference#tag/Codex-Tasks). Usage in local environments is **not** available.
Codex is compliant with Data Retention & Residency policies. 
# Usage limits by plan
Codex usage limits depend on your plan and where you execute tasks. The number of Codex messages you can send within these limits varies based on the size and complexity of your coding tasks. Small scripts or simple functions may only consume a fraction of your allowance, while larger codebases, multi-file projects, or extended sessions that require Codex to hold more context will use significantly more per message.
## Plus, Business, Enterprise, and Edu
  * **Local tasks:** Average users can send 30-150 messages every 5 hours with a weekly limit.
  * **Cloud tasks:** Generous limits for a limited time.
  * **Best for:** Developers looking to power a few focused coding sessions each week.


## Pro
  * **Local tasks:** Average users can send 300-1,500 messages every 5 hours with a weekly limit.
  * **Cloud tasks:** Generous limits for a limited time.
  * **Best for:** Developers looking to power their full workday across multiple projects.


## Enterprise and Edu plans using flexible pricing
When developers use Codex, usage draws down from your workspace’s shared credit pool. For a limited time, Codex credits are waived for flexible Enterprise & Edu pricing plans.
## What happens when you hit usage limits?
When you hit your usage limit, you won’t be able to use Codex until your usage window resets.
If you need more usage, you may use an API key to run additional local tasks (API credits billed accordingly).
# FAQ
## What model do the Codex CLI or IDE extension use?
The Codex CLI and IDEextension automatically select the best default model for your setup. We currently recommend GPT-5 with medium or high reasoning, but you can customize this choice in the app.
## Does OpenAI train on my Codex usage?
### Business, Enterprise, and Edu
By default, OpenAI does not use any inputs or outputs from our products for business users, including ChatGPT Business, ChatGPT Enterprise, and the API, to improve our models. However, API organization owners can choose to opt-in to share API data with OpenAI. This setting is not available to certain organizations, including Enterprise and customers with Zero Data Retention enabled.
Learn more about [Sharing feedback, evaluation and fine-tuning data, and API inputs and outputs with OpenAI](https://help.openai.com/en/articles/10306912-sharing-feedback-evaluation-and-fine-tuning-data-and-api-inputs-and-outputs-with-openai).
### Pro and Plus
Conversations may be used to improve models unless you turn off training in [ChatGPT data controls](https://chatgpt.com#settings/DataControls). For more information, see [how your data is used to improve model performance](https://help.openai.com/en/articles/5722486-how-your-data-is-used-to-improve-model-performance).
## Can I run Codex in my IDE?
Yes, the Codex VS Code extension is compatible with most VS Code forks. For other IDEs, you can also run the Codex CLI in the IDE’s terminal.
## Was this article helpful?
Submit
![OpenAI Logo](https://help.openai.com/favicon.png)[ChatGPT](https://chatgpt.com)[API](https://platform.openai.com/docs/)[Service Status](https://status.openai.com)Cookie Preferences
