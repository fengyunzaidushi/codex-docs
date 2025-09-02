---
url: https://developers.openai.com/codex/cloud/code-review
crawled_at: 2025-09-02 21:22:15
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


  * [Setup](https://developers.openai.com/codex/cloud/code-review#setup)
  * [Usage](https://developers.openai.com/codex/cloud/code-review#usage)
  * [Giving Codex other tasks](https://developers.openai.com/codex/cloud/code-review#giving-codex-other-tasks)


#  Code Review 
Use Codex to review code directly within GitHub. 
Codex can review code. This is great for finding bugs and improving code quality.
## Setup
Before you can use Codex directly inside GitHub, you will need to make sure [Codex cloud](https://developers.openai.com/codex/cloud) is set up.
Afterwards, you can go into the [Codex settings](https://chatgpt.com/codex/settings/code-review) and enable “Code review” on your repository.
![](https://developers.openai.com/images/codex/code-review/code-review-settings.png)
## Usage
After you have enabled Code review on your repository, you can start using it by tagging `@codex` in a comment on a pull request.
To trigger a review by codex you’ll have to specifically write `@codex review`.
![](https://developers.openai.com/images/codex/code-review/review-trigger.png)
Afterwards you’ll see Codex react to your comment with 👀 acknowledging that it started your task.
Once completed Codex will leave a regular code review in the PR the same way your team would do.
![](https://developers.openai.com/images/codex/code-review/review-example.png)
## Giving Codex other tasks
If you mention `@codex` in a comment with anything other than `review` Codex will kick off a [cloud task](https://developers.openai.com/codex/cloud) instead with the context of your pull request.
