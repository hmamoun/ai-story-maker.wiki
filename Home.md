# AI Story Maker

## 📌 Overview

**AI Story Maker** is a WordPress plugin that automatically generates AI-powered stories and fetches relevant images. It integrates with OpenAI for text generation and Unsplash for high-quality royalty-free images, making content creation effortless.

---

## 🔹 Features

- **AI-Generated Stories** – Instantly create original WordPress posts using OpenAI models.
- **Smart Image Integration** – Fetch royalty-free images from Unsplash automatically.
- **Admin Dashboard** – Manage prompts, settings, and story generation.
- **Custom Story Scroller** – Showcase generated stories dynamically on your site.
- **Logging System** – Track AI activity and debug errors.
- **Auto Model Attribution** – Automatically credit the AI model used at the end of articles.

---

## 🔧 Installation

### Option 1: Install from WordPress Plugin Directory (Recommended)

- Go to **Plugins > Add New** in your WordPress dashboard.
- Search for "**AI Story Maker**".
- Click **Install Now** and then **Activate**.

*(Note: If pending approval, use Option 2.)*

### Option 2: Install via ZIP Upload

- Download the ZIP from the [GitHub Repository](https://github.com/hmamoun/ai-story-maker).
- Go to **Plugins > Add New > Upload Plugin**.
- Upload the ZIP file, install, and activate.

---

## 📋 Setup After Installation

### 1. Create API Accounts

- **OpenAI Account**  
  [Sign up for OpenAI](https://platform.openai.com/signup) and create an API key.  
  _Note: OpenAI offers free trial credits, but continued usage may require payment._

- **Unsplash Developer Account**  
  [Sign up for Unsplash](https://unsplash.com/join) and create an application to get your API key.  
  _Note: Unsplash's API is free for most common uses, but higher usage or commercial use may require additional approval._

### 2. Configure API Keys

- Go to **AI Story Maker > Settings**.
- Enter your **OpenAI API Key** and **Unsplash API Key**.
- Save your settings.

---

## ⚙️ Story Generation Settings

### Log Retention (Days)

- Set how long logs are kept.
- Set `0` to keep logs indefinitely.

### Generate New Stories Every (Days)

- Control how often new AI stories are generated automatically.
- Set to `0` to disable scheduled story creation.

### Select Story Author

- Choose the WordPress user that will be assigned as the author of generated posts.

---

## ✏️ Managing Prompts

### Adding a New Prompt

- Go to **AI Story Maker > Prompt Editor**.
- Click **Add New Prompt**.
- A new empty row will appear.
- Fill in:
  - **Prompt Text** (the instruction for AI)
  - **Category** (WordPress category for the post)
  - Additional options (auto-publish, author, image placeholders)

**Important:**  
After adding or editing prompts, you must click **Save Changes** to apply your updates.

### Deleting a Prompt

- Click **Delete** next to any prompt.
- The row will be marked for deletion.
- Click **Save Changes** to finalize.

---

### General Instructions vs Prompt Text

- **General Instructions** apply globally to all prompts (tone, length, references, etc.).
- **Prompt Texts** are individual instructions for each post.

Both are merged automatically when generating a story.

---

### Fetching Related Photos

Use the `{img_unsplash:keyword1,keyword2}` placeholder inside your prompt text:

- The plugin will search Unsplash for relevant images.
- The first image becomes the featured image.
- Others are inserted within the article.

---
# Displaying Generated Stories

AI Story Maker saves AI-generated content as standard WordPress posts.  
This means your stories automatically appear wherever your site shows posts, such as:

- Blog pages
- Post archives
- Menus and featured areas

Additionally, the plugin provides a shortcode to display a scrolling bar of stories at the bottom of any page or post.

## 📜 Shortcode: `[aistma_scroller]`

The shortcode `[aistma_scroller]` displays a dynamic, horizontal scrolling bar showing the latest AI-generated stories.

You can use the shortcode in:

- WordPress pages or posts
- A Shortcode block
- Widget areas that support shortcodes
- PHP templates:

```php
echo do_shortcode('[aistma_scroller]');


## 📂 Plugin File Structure

```plaintext
ai-story-maker
├── ai-story-maker.php
├── LICENSE
├── README.txt
├── uninstall.php
├── admin
│   ├── class-ai-story-maker-admin.php
│   ├── class-ai-story-maker-api-keys.php
│   ├── class-ai-story-maker-prompt-editor.php
│   ├── class-ai-story-maker-settings-page.php
│   ├── index.php
│   ├── css
│   │   ├── admin.css
│   │   └── index.php
│   ├── js
│   │   ├── admin.js
│   │   └── index.php
│   └── templates
│       ├── general-settings-template.php
│       ├── index.php
│       ├── log-table-template.php
│       ├── prompt-editor-template.php
│       └── welcome-tab-template.php
├── includes
│   ├── class-ai-story-maker-log-management.php
│   ├── class-ai-story-maker-story-generator.php
│   ├── index.php
│   └── shortcode-story-scroller.php
├── languages
│   ├── ai-story-maker-es_ES.mo
│   ├── ai-story-maker-es_ES.po
│   ├── ai-story-maker-fr_CA.mo
│   ├── ai-story-maker-fr_CA.po
│   └── ai-story-maker.pot
└── public
    ├── index.php
    ├── css
    │   ├── aistma-style.css
    │   └── index.php
    ├── images
    │   └── logo.svg
    └── templates
        ├── aistma-post-template.php
        └── index.php
```


## 🧠 Sample Prompt Writing

Example prompt:
Write a news article about the future of renewable energy including at least two references.

Example image placeholder inside prompt:
{img_unsplash:solar,wind,renewable}


---

## ❓ Frequently Asked Questions

### How do I configure API keys?

Go to **AI Story Maker > Settings** and enter your OpenAI and Unsplash API keys.

### Can I control the format of generated articles?

Yes! Modify the **General Instructions** field to adjust the structure and tone.

### How do I disable scheduled generation?

Set **Generate New Stories Every (Days)** to `0`.

---

## 🔥 External Services Disclosure

This plugin connects to:

- **OpenAI API**  
  Used for generating text based on prompts.  
  - [OpenAI Terms of Service](https://openai.com/policies/terms-of-use)  
  - [OpenAI Privacy Policy](https://openai.com/policies/privacy-policy)

- **Unsplash API**  
  Used for fetching royalty-free images.  
  - [Unsplash Terms of Service](https://unsplash.com/terms)  
  - [Unsplash Privacy Policy](https://unsplash.com/privacy)

_Note: Use of these services may incur costs depending on usage._

- **AI Story Maker dynamically fetches the general AI system instructions from the Exedotcom API Gateway instead of hardcoding them inside the plugin.**
  - The plugin makes a secure HTTP request to retrieve the latest best-practice instructions.
  - If the request fails or returns no data, a default internal fallback is used to ensure smooth operation.
  - The retrieved instructions are cached temporarily to minimize remote calls and enhance performance.
  - Allows future improvements and best practices without needing plugin updates.
  - Ensures the generated articles continue to follow the latest content structure and SEO guidelines.

Privacy note:
  - No user personal data is sent.
  - Only the site URL and server IP address are transmitted for simple tracking and security purposes.
  - See our API terms of service at https://exedotcom.ca/api-terms (optional link if you plan to add later).


---

## 📈 Roadmap (Upcoming Features)

- Add Pexels API support for images.
- Support for custom post types.
- Introduce a Gutenberg block for in-editor AI story generation.
- Bulk content generation scheduler.

---

## 🤝 Contributing

Contributions are welcome!  
Submit issues or pull requests via [GitHub Repository](https://github.com/hmamoun/ai-story-maker).

---

## 📜 License

Licensed under **GPLv2 or later** — free for personal and commercial use.

---

## ☕ Support the Project

If you like this plugin, consider [buying me a coffee](https://buymeacoffee.com/78vcTEm4i)!


