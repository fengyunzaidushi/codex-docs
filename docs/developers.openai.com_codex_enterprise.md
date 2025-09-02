---
url: https://developers.openai.com/codex/enterprise
crawled_at: 2025-09-02 21:22:16
---
[ ![OpenAI Developers](https://developers.openai.com/OpenAI_Developers.svg) ](https://developers.openai.com/)
[ Resources ](https://developers.openai.com/)[ Codex ](https://developers.openai.com/codex) [ Docs ](https://platform.openai.com/docs/overview)[ Dashboard ](https://platform.openai.com/chat)
[ Resources ](https://developers.openai.com/)[ Codex ](https://developers.openai.com/codex) [ Docs ](https://platform.openai.com/docs/overview)[ Dashboard ](https://platform.openai.com/chat)
  * [Home](https://developers.openai.com/codex)
  * [Changelog](https://developers.openai.com/codex/changelog)
  * [Pricing](https://help.openai.com/en/articles/11369540-codex-in-chatgpt)


### Quickstart
  * [Codex CLI](https://developers.openai.com/codex/cli)
  * [Codex IDE](https://developers.openai.com/codex/ide)
  * [Codex Cloud](https://developers.openai.com/codex/cloud)


### Guides
  * [Code Review](https://developers.openai.com/codex/cloud/code-review)
  * [Prompting Codex](https://developers.openai.com/codex/prompting)
  * [Cloud Environments](https://developers.openai.com/codex/cloud/environments)
  * [Internet Access](https://developers.openai.com/codex/cloud/agent-internet)
  * [Enterprise Admins](https://developers.openai.com/codex/enterprise)


### Other resources
  * [AGENTS.md](https://agents.md)
  * [Codex on GitHub](https://github.com/openai/codex)


  * [Enterprise-ready security](https://developers.openai.com/codex/enterprise#enterprise-ready-security)
  * [Prerequisites](https://developers.openai.com/codex/enterprise#prerequisites)
  * [Setup](https://developers.openai.com/codex/enterprise#setup)
  * [Setup your your first environment](https://developers.openai.com/codex/enterprise#setup-your-your-first-environment)
  * [Connect additional GitHub repositories with Codex](https://developers.openai.com/codex/enterprise#connect-additional-github-repositories-with-codex)
  * [Help an end user get started with Codex](https://developers.openai.com/codex/enterprise#help-an-end-user-get-started-with-codex)
  * [Agent Internet Access](https://developers.openai.com/codex/enterprise#agent-internet-access)


#  Enterprise admin guide 
Learn how to configure Codex for your ChatGPT Enterprise workspace 
Logging into Codex CLI and Codex IDE with a ChatGPT Enterprise or Edu account is still rolling out and is currently not available.
Codex is OpenAI’s cloud-based software engineering agent—purpose-built to support professional developers by securely connecting to your codebase and automating tasks like bug fixing, feature development, test generation, and more. It **runs tasks in parallel** in the cloud, so engineers stay focused while Codex handles the rest.
This guide is tailored for **ChatGPT Enterprise Admins** looking to set up Codex. If you’re a developer, check out our [docs](https://developers.openai.com/codex).
Note: To set up Codex as an admin, you must have GitHub access to the repositories commonly used across your organization. If you don’t have the necessary access, you’ll need to collaborate with someone on your Engineering team who does.
## Enterprise-ready security
Codex automatically supports all ChatGPT Enterprise security features, including:
  * Data Retention & Residency compliance
  * Inclusion in Compliance APIs
  * No training on your data—ever


## Prerequisites
Codex currently supports **GitHub (cloud-hosted)** as its source code management system. To get started, you’ll likely need Admin access to your organization’s GitHub environment.
## Setup
### Enable Codex in workspace settings
Start by toggling Codex ON for your organization. Codex requires the GitHub connector, which can be turned on in connector settings.
You’ll find the toggle under Workspace Settings > Settings & permissions. Once enabled, users can access Codex directly from the left-hand navigation panel in ChatGPT.
Please note: After you toggle Codex to ON in your Enterprise workspace settings, it will take around 10 mins for the Codex UI element to populate in ChatGPT.
## Setup your your first environment
  1. Navigate to Codex and click Get Started to begin onboarding.
  2. Click Connect to GitHub to start installation of the ChatGPT GitHub Connector if you have not already connected to GitHub with ChatGPT. 
    1. Authorize the ChatGPT Connector for your user
    2. Choose your installation target for the ChatGPT Connector (typically your main organization)
    3. Authorize the repositories you’d like to enable to connect to Codex (may require a GitHub admin to approve).
  3. Create your first environment by selecting the repository most relevant to your developers. Don’t worry, you can always add more later. Then click Create Environment
  4. Codex will suggest starter tasks (e.g. writing tests, fixing bugs, exploring code) that can run concurrently; click Start Tasks button to kick them off.


You have now created your first environment. Individuals who connect to GitHub will now be able to create tasks using this environment and users who are authorized for the relevant repository will have the ability to push pull requests generated from their tasks.
## Connect additional GitHub repositories with Codex
  1. Click the **Environments** button or open the **environment selector** and click **Manage Environments**.
  2. Click the **Create Environment** button
  3. **Select the environment** you’d like to connect to this environment
  4. Give the environment an easy to grok **name and description**.
  5. Select the **environment visibility**
  6. Click the **Create Environment** button


Note: We strongly recommend that you do not perform any advanced configuration until you have been using Codex with the basic environment configuration for at least a month. After you understand Codex’s out-of-the-box performance and are ready to make optimizations you can use the advanced configuration to make adjustments to help potentially boost performance. View our [docs](https://developers.openai.com/codex/cloud) to learn more.
## Help an end user get started with Codex
The following are instructions you can share with your end users on how to get started using Codex:
  1. Navigate to Codex in the left-hand panel.
  2. Click the Connect to GitHub button inside of the prompt composer if not already connected 
    1. Authenticate into GitHub
  3. The user is now able to use publicly shared environments or create their own environment.
  4. Try getting started with a task using both Ask and Code mode, here is something you can try: 
    1. Ask mode: `What bugs do I have?`
    2. Code mode: `In {project_name}, create unit tests for code with zero coverage, following our existing test pattern.`


## Agent Internet Access
As an admin, you can toggle on the ability for users to enable agent internet access in their environments.
Due to elevated security and safety risks, Codex environments default internet access to off.
You’ll find the toggle under Workspace Settings > Settings & permissions.
