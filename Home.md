AI Story Maker
📌 Overview
AI Story Maker is a WordPress plugin that automatically generates AI-powered stories and inserts relevant images into posts. It integrates with OpenAI for text generation and Unsplash for high-quality, royalty-free images, making content creation effortless.

🔹 Features
AI-Generated Stories – Instantly create original WordPress posts using OpenAI's powerful models.

Smart Image Integration – Fetch dynamic images from Unsplash based on your prompts.

Admin Dashboard – Manage prompts, settings, and story generation easily.

Custom Story Scroller – Showcase generated stories dynamically on your website.

Logging System – Track generated posts and capture errors for easy debugging.

Auto Model Attribution – Automatically insert the AI model used at the end of each story for transparency.

🔧 Installation
You have two ways to install AI Story Maker:

Option 1: Install from WordPress Plugin Directory (Recommended)
Go to Plugins > Add New in your WordPress dashboard.

Search for "AI Story Maker".

Click Install Now and then Activate.

(If the plugin is still pending approval, use Option 2.)

Option 2: Install by Uploading ZIP
Download the ZIP file from the [GitHub Repository](https://github.com/hmamoun/ai-story-maker).

In your WordPress dashboard, go to Plugins > Add New > Upload Plugin.

Upload the ZIP file, then click Install Now and Activate.

📋 Setup After Installation
1. Create API Accounts
OpenAI Account:
[Sign up for OpenAI](https://platform.openai.com/signup) and create an API key.
Note: OpenAI provides free trial credits, but continued usage may require payment.

Unsplash Developer Account:
[Sign up for Unsplash](https://unsplash.com/join) and create an app to get your API Access Key.
Note: Unsplash API access is free for most standard usage, but commercial/high volume usage may require special approval.

2. Configure Plugin Settings
Go to AI Story Maker > Settings in your WordPress dashboard.

Enter your OpenAI API Key and Unsplash API Key.

Configure log retention, story generation schedule, and author settings.

Save your changes.

⚙️ Story Generation Settings
Log Retention (Days)
Define how long logs are kept.

Set 0 to keep logs forever, or any other number to automatically delete older logs.

Generate New Stories Every (Days)
Set how often new AI stories should be generated automatically.

Set to 0 to disable scheduled story creation.

Select Story Author
Choose which WordPress user will be assigned as the author of generated posts.

Only users with "Author" or higher roles are recommended.

✏️ Managing Prompts
The Prompt Editor lets you create, edit, and manage the instructions for AI-generated posts.

Adding a New Prompt
Go to AI Story Maker > Prompt Editor.

Click Add New Prompt.

A new empty row will appear for you to fill out:

Prompt Text: The instruction given to AI.

Category: The WordPress category where the story will be published.

Other Settings: Options like auto-publish, author override, etc.

Important: After adding or editing prompts, you must click Save Changes to confirm your updates.

Deleting a Prompt
Click the Delete button next to the prompt.

The row will be highlighted for deletion.

Click Save Changes to finalize deletion.

General Instructions vs Prompt Text
General Instructions:
Common rules applied to all prompts (e.g., story length, tone, reference requirements).

Prompt Text:
Specific individual instructions for each post generated.

Both are merged automatically when generating AI content.

Fetching Related Photos
Inside your prompt text, you can insert {img_unsplash:keyword1,keyword2}.

The plugin will search Unsplash for images matching those keywords.

The first image becomes the featured image, others are embedded within the content.

🧠 Writing Better Prompts
Sample prompt idea:

"Write a detailed blog post about emerging trends in clean energy. Include at least two examples and three external references."

Use {img_unsplash:clean energy,renewable} to fetch related images automatically.

📂 Plugin File Structure
pgsql
Copy
Edit
├── ai-story-maker.php
├── uninstall.php
├── admin/
│   ├── class-ai-story-maker-admin.php
│   ├── class-ai-story-maker-api-keys.php
│   ├── class-ai-story-maker-prompt-editor.php
│   ├── class-ai-story-maker-settings-page.php
├── includes/
│   ├── class-ai-story-maker-log-management.php
│   ├── class-ai-story-maker-story-generator.php
│   └── shortcode-story-scroller.php
├── public/
│   ├── css/
│   ├── images/
│   └── templates/
├── languages/
❓ Frequently Asked Questions
How do I configure API keys?
Go to AI Story Maker > Settings, enter your OpenAI and Unsplash API keys, and save.

Can I customize article formatting?
Yes! Modify the General Instructions field in settings to define the structure, tone, and requirements for every story.

How do I stop scheduled story generation?
Set Generate New Stories Every (Days) to 0 to disable automatic generation.

🔥 External Services Disclosure
This plugin connects to external APIs:

OpenAI API
Used for generating text based on user prompts.
[OpenAI Terms of Use](https://openai.com/policies/terms-of-use) | [Privacy Policy](https://openai.com/policies/privacy-policy)

Unsplash API
Used for retrieving royalty-free images based on keywords.
[Unsplash Terms](https://unsplash.com/terms) | [Privacy Policy](https://unsplash.com/privacy)

Note: Use of these services may incur costs depending on your usage limits and account types.

📈 Roadmap (Upcoming Features)
Integrate Pexels and additional image providers.

Add support for custom post types and bulk story generation.

Introduce a Gutenberg Block for in-editor story creation.

🤝 Contributing
Contributions are welcome!

Open an issue or submit a pull request on [GitHub Repository](https://github.com/hmamoun/ai-story-maker).

📜 License
GPLv2 or later – free for personal and commercial use.

☕ Support the Project
If you find this plugin useful, please consider [buying me a coffee](https://buymeacoffee.com/78vcTEm4i)! Your support helps continue development.