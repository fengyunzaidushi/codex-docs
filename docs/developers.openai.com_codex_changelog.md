# Codex changelog

**URL**: https://developers.openai.com/codex/changelog
**Crawled**: 1756819014.7687795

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


#  Codex changelog 
  * 2025-08-21
### Mid August update
#### Image inputs
![](https://developers.openai.com/images/codex/changelog/image_input.png)
You can now attach images to your prompts in Codex web. This is great for asking Codex to implement frontend changes or follow up on whiteboarding sessions.
#### Container caching
![](https://developers.openai.com/images/codex/changelog/container_caching.png)
Codex now caches containers to start new tasks and followups 90% faster, dropping the median start time from 48 seconds to 5 seconds. You can optionally configure a maintenance script to update the environment from its cached state to prepare for new tasks. See the docs for more.
#### Automatic environment setup
Now, environments without manual setup scripts automatically run the standard installation commands for common package managers like yarn, pnpm, npm, go mod, gradle, pip, poetry, uv, and cargo. This reduces test failures for new environments by 40%.
  * 2025-06-13
### Best of N
![](https://developers.openai.com/images/codex/changelog/best-of-n.png)
Codex can now generate multiple responses simultaneously for a single task, helping you quickly explore possible solutions to pick the best approach.
#### Fixes & improvements
    * Added some keyboard shortcuts and a page to explore them. Open it by pressing ⌘-/ on macOS and Ctrl+/ on other platforms.
    * Added a “branch” query parameter in addition to the existing “environment”, “prompt” and “tab=archived” parameters.
    * Added a loading indicator when downloading a repo during container setup.
    * Added support for cancelling tasks.
    * Fixed issues causing tasks to fail during setup.
    * Fixed issues running followups in environments where the setup script changes files that are gitignored.
    * Improved how the agent understands and reacts to network access restrictions.
    * Increased the update rate of text describing what Codex is doing.
    * Increased the limit for setup script duration to 20 minutes for Pro, Team, and Business users.
    * Polished code diffs: You can now option-click a code diff header to expand/collapse all of them.
  * 2025-06-03
### June update
#### Agent internet access
![](https://developers.openai.com/images/codex/changelog/internet_access.png)
Now you can give Codex access to the internet during task execution to install dependencies, upgrade packages, run tests that need external resources, and more.
Internet access is off by default. Plus, Pro, and Team users can enable it for specific environments, with granular control of which domains and HTTP methods Codex can access. Internet access for Enterprise users is coming soon.
Learn more about usage and risks in the [docs](https://developers.openai.com/codex/cloud/agent-internet).
#### Update existing PRs
![](https://developers.openai.com/images/codex/changelog/update_prs.png)
Now you can update existing pull requests when following up on a task.
#### Voice dictation
![](https://developers.openai.com/images/codex/changelog/voice_dictation.gif)
Now you can dictate tasks to Codex.
#### Fixes & improvements
    * Added a link to this changelog from the profile menu.
    * Added support for binary files: When applying patches, all file operations are supported. When using PRs, only deleting or renaming binary files is supported for now.
    * Fixed an issue on iOS where follow up tasks where shown duplicated in the task list.
    * Fixed an issue on iOS where pull request statuses were out of date.
    * Fixed an issue with follow ups where the environments were incorrectly started with the state from the first turn, rather than the most recent state.
    * Fixed internationalization of task events and logs.
    * Improved error messages for setup scripts.
    * Increased the limit on task diffs from 1 MB to 5 MB.
    * Increased the limit for setup script duration from 5 to 10 minutes.
    * Polished GitHub connection flow.
    * Re-enabled Live Activities on iOS after resolving an issue with missed notifications.
    * Removed the mandatory two-factor authentication requirement for users using SSO or social logins.
  * 2025-05-22
### Reworked environment page
It’s now easier and faster to set up code execution.
![](https://developers.openai.com/images/codex/changelog/environment_setup.png)
#### Fixes & improvements
    * Added a button to retry failed tasks
    * Added indicators to show that the agent runs without network access after setup
    * Added options to copy git patches after pushing a PR
    * Added support for unicode branch names
    * Fixed a bug where secrets were not piped to the setup script
    * Fixed creating branches when there’s a branch name conflict.
    * Fixed rendering diffs with multi-character emojis.
    * Improved error messages when starting tasks, running setup scripts, pushing PRs, or disconnected from GitHub to be more specific and indicate how to resolve the error.
    * Improved onboarding for teams.
    * Polished how new tasks look while loading.
    * Polished the followup composer.
    * Reduced GitHub disconnects by 90%.
    * Reduced PR creation latency by 35%.
    * Reduced tool call latency by 50%.
    * Reduced task completion latency by 20%.
    * Started setting page titles to task names so Codex tabs are easier to tell apart.
    * Tweaked the system prompt so that agent knows it’s working without network, and can suggest that the user set up dependencies.
    * Updated the docs.
  * 2025-05-19
### Codex in the ChatGPT iOS app
Start tasks, view diffs, and push PRs—while you’re away from your desk.
![](https://developers.openai.com/images/codex/changelog/mobile_support.png)



