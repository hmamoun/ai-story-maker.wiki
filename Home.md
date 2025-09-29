

https://github.com/user-attachments/assets/43731e9b-bfe5-49f2-a08a-90109d628e32

<img width="1746" height="899" alt="Screenshot 2025-09-28 at 8 08 19 PM" src="https://github.com/user-attachments/assets/4f5c4e55-1dd3-4548-8bc4-c22d75f8f29a" />
<img width="1746" height="899" alt="Screenshot 2025-09-28 at 8 08 35 PM" src="https://github.com/user-attachments/assets/56296699-32bc-4a9b-b90e-7241cc44ae4d" />
<img width="1746" height="899" alt="Screenshot 2025-09-28 at 8 10 15 PM" src="https://github.com/user-attachments/assets/e3fdbb1e-7cb9-4935-a54d-ea51ff9edaa1" />
# AI Story Maker

## Overview

**AI Story Maker** is a comprehensive WordPress plugin that automatically generates AI-powered stories and fetches relevant images. It integrates with OpenAI for text generation and Unsplash for high-quality royalty-free images, making content creation effortless. The plugin offers both subscription-based access and traditional API key configuration for maximum flexibility.

---

## Features

### Core Features
- **Subscription-Based Access** – Access AI generation through package subscriptions including free options
- **AI-Generated Stories** – Create unique, professional stories and articles using OpenAI
- **Smart Image Integration** – Automatic dynamic, royalty-free images from Unsplash
- **Auto Model Attribution** – Automatically credit the AI model used at the end of articles
- **Logging System** – Monitor and debug AI generations easily

### Advanced Analytics & Insights
- **Analytics Dashboard** – Comprehensive analytics with heatmaps and insights
- **Story Generation Calendar Heatmap** – Visual activity tracking by day to reveal publishing patterns
- **Traffic Logging** – Monitor post views and engagement metrics
- **Data Cards** – Quick snapshot of stories, views, CTR, and top tags
- **Activity by Tag** – Compare topics to uncover audience interests
- **Recent Activity & Clicks** – Track headlines and content performance

### Content Management & Display
- **Posts Display Widget** – Searchable and filterable posts display with analytics
- **Custom Story Scroller** – Display stories dynamically on the frontend
- **Prompt Editor** – Build, customize, and organize your own prompts
- **Widget System** – Dashboard widgets for data cards, activity, and calendar views

### Additional Features
- **AdSense Integration** – Built-in shortcode for easy AdSense placement
- **Multi-language Support** – Translations for Spanish and French Canadian
- **WordPress Timezone Handling** – Proper timezone support for scheduling
- **Enhanced Security** – Input validation and proper data escaping

---

## Installation

### Option 1: Install from WordPress Plugin Directory (Recommended)

- Go to **Plugins > Add New** in your WordPress dashboard.
- Search for "**AI Story Maker**".
- Click **Install Now** and then **Activate**.

### Option 2: Install via ZIP Upload

- Download the ZIP from the [GitHub Repository](https://github.com/hmamoun/ai-story-maker).
- Go to **Plugins > Add New > Upload Plugin**.
- Upload the ZIP file, install, and activate.

---

## Setup After Installation

The plugin operates through two main approaches:

### Option 1: Subscription Packages (Recommended)

1. **Subscribe to Packages** – Choose from various subscription packages including free options
2. **Configure Your Preferences** – Set up story generation settings and select authors
3. **Start Generating** – Begin creating AI-powered content immediately

The plugin saves your domain and email to maintain subscription integrity and communicate important updates.

### Option 2: Use Your Own API Keys

#### 1. Create API Accounts

- **OpenAI Account**  
  [Sign up for OpenAI](https://platform.openai.com/signup) and create an API key.  
  _Note: OpenAI offers free trial credits, but continued usage may require payment._

- **Unsplash Developer Account**  
  [Sign up for Unsplash](https://unsplash.com/join) and create an application to get your API key.  
  _Note: Unsplash's API is free for most common uses, but higher usage may require additional approval._

#### 2. Configure API Keys

- Go to **AI Story Maker > Settings**.
- Enter your **OpenAI API Key** and **Unsplash API Key**.
- Save your settings.

---

## Story Generation Settings

### Log Retention (Days)

- Set how long logs are kept.
- Set `0` to keep logs indefinitely.

### Generate New Stories Every (Days)

- Control how often new AI stories are generated automatically.
- Set to `0` to disable scheduled story creation.

### Select Story Author

- Choose the WordPress user that will be assigned as the author of generated posts.

---

## Managing Prompts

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

### General Instructions vs Prompt Text

- **General Instructions** apply globally to all prompts (tone, length, references, etc.).
- **Prompt Texts** are individual instructions for each post.

Both are merged automatically when generating a story.

### Fetching Related Photos

Use the `{img_unsplash:keyword1,keyword2}` placeholder inside your prompt text:

- The plugin will search Unsplash for relevant images.
- The first image becomes the featured image.
- Others are inserted within the article.

---

## Analytics Dashboard

The comprehensive analytics dashboard provides insights into your content performance:

### Data Cards
- **Total Posts** – Track content volume and growth
- **AI Generated** – Monitor AI adoption rates
- **Stories (6 months)** – View output trends
- **Max/Day** – Identify peak capacity days

### Story Generation Calendar Heatmap
- Visual representation of story generation activity
- Identify patterns and optimal publishing times
- Track consistency and productivity

### Activity Tracking
- **Recent Activity & Clicks** – Monitor headline performance
- **Activity by Tag** – Compare topic performance
- **Traffic Insights** – Analyze engagement metrics

---

## Displaying Generated Stories

AI Story Maker saves AI-generated content as standard WordPress posts, so your stories automatically appear wherever your site shows posts (blog pages, archives, menus).

### Available Shortcodes

#### 1. `[aistma_posts_gadget]` - Advanced Posts Display Widget

Displays a searchable and filterable grid of your AI-generated posts with advanced features:

**Common Options:**
- `posts_per_page`: Number of posts (default: 6)
- `layout`: "grid" or "list"
- `show_search`: true/false
- `show_filters`: true/false
- `categories`: Comma-separated category IDs (e.g., "2,5")
- `date_range`: "today", "week", "month", "year"
- `highlight_new`: true/false (uses new_post_days setting)

**Examples:**
```
[aistma_posts_gadget posts_per_page="8" layout="grid" show_search="true"]
[aistma_posts_gadget categories="3,7" date_range="month" highlight_new="true"]
```

#### 2. `[aistma_scroller]` - Story Scroller

Displays a sticky, auto-scrolling story bar at the bottom of the screen with your latest AI-generated stories.

#### 3. `[aistma_adsense]` - AdSense Integration

Easy AdSense integration with customizable attributes:

**Available Attributes:**
- `client`: Your AdSense publisher ID (default: ca-pub-6861474761481747)
- `slot`: Your AdSense ad slot ID (default: 8915797913)
- `format`: Ad layout format (default: in-article)
- `style`: Custom CSS styles

**Examples:**
```
[aistma_adsense]
[aistma_adsense client="ca-pub-your-id" slot="your-slot-id"]
[aistma_adsense format="in-feed" style="display:block; text-align:center; margin: 20px 0;"]
```

### Usage Instructions

You can use these shortcodes in:
- WordPress pages or posts
- Shortcode blocks
- Widget areas that support shortcodes
- PHP templates: `echo do_shortcode('[shortcode_name]');`

---

## Plugin File Structure

```plaintext
ai-story-maker/
├── ai-story-maker.php
├── LICENSE
├── README.txt
├── uninstall.php
├── admin/
│   ├── class-aistma-admin.php
│   ├── class-aistma-api-keys.php
│   ├── class-aistma-prompt-editor.php
│   ├── class-aistma-settings-page.php
│   ├── index.php
│   ├── css/
│   │   ├── admin.css
│   │   └── index.php
│   ├── js/
│   │   ├── admin.js
│   │   ├── heatmap.js
│   │   └── index.php
│   ├── templates/
│   │   ├── analytics-template.php
│   │   ├── generation-controls-template.php
│   │   ├── index.php
│   │   ├── log-table-template.php
│   │   ├── prompt-editor-template.php
│   │   ├── settings-template.php
│   │   ├── subscriptions-template.php
│   │   └── welcome-tab-template.php
│   └── widgets/
│       ├── data-cards-widget.php
│       ├── posts-activity-widget.php
│       ├── story-calendar-widget.php
│       └── widgets-manager.php
├── docs/
│   └── adsense-shortcode-usage.md
├── includes/
│   ├── class-aistma-log-manager.php
│   ├── class-aistma-plugin.php
│   ├── class-aistma-posts-gadget.php
│   ├── class-aistma-story-generator.php
│   ├── class-aistma-traffic-logger.php
│   ├── index.php
│   └── shortcode-story-scroller.php
├── languages/
│   ├── ai-story-maker-es_ES.mo
│   ├── ai-story-maker-es_ES.po
│   ├── ai-story-maker-fr_CA.mo
│   ├── ai-story-maker-fr_CA.po
│   └── ai-story-maker.pot
└── public/
    ├── index.php
    ├── css/
    │   ├── aistma-style.css
    │   ├── index.php
    │   └── posts-gadget.css
    ├── images/
    │   └── logo.svg
    ├── js/
    │   ├── posts-gadget.js
    │   └── search.js
    └── templates/
        ├── aistma-post-template.php
        └── index.php
```

---

## Sample Prompt Writing

### Example Prompts:
- "Write a news article about the future of renewable energy including at least two references."
- "Create a comprehensive guide about sustainable living practices for beginners."
- "Write an engaging story about the benefits of remote work in 2024."

### Example Image Placeholder:
```
{img_unsplash:solar,wind,renewable}
```

The plugin will automatically search for and insert relevant images based on these keywords.

---

## ❓ Frequently Asked Questions

### How do subscription packages work?
The plugin offers various subscription packages including free options. Packages provide credits for AI story generation and access to premium features.

### Can I use my own API keys instead?
Yes, advanced users can configure their own OpenAI and Unsplash API keys in the settings as an alternative to subscription packages.

### How do I configure API keys?
Go to **AI Story Maker > Settings** and enter your OpenAI and Unsplash API keys.

### Can I control the format of generated articles?
Yes! Modify the **General Instructions** field to adjust the structure and tone.

### How do I disable scheduled generation?
Set **Generate New Stories Every (Days)** to `0`.

### What analytics are available?
The plugin provides comprehensive analytics including story generation heatmaps, post activity tracking, tag click analytics, and traffic insights.

---

## External Services Disclosure

This plugin connects to third-party APIs:

### OpenAI API
- **Purpose**: Generate AI content based on prompts
- **Data sent**: Prompt text and system instructions
- [OpenAI Terms of Service](https://openai.com/policies/terms-of-use)
- [OpenAI Privacy Policy](https://openai.com/policies/privacy-policy)

### Unsplash API
- **Purpose**: Fetch royalty-free images
- **Data sent**: Keywords only (no personal data)
- [Unsplash Terms of Service](https://unsplash.com/terms)
- [Unsplash Privacy Policy](https://unsplash.com/privacy)

### Exedotcom API Gateway
- **Purpose**: Subscription management and package access
- **Data sent**: Domain and subscription email for integrity verification
- **Privacy**: Only domain and email are transmitted for subscription management

### Dynamic Instructions System

AI Story Maker dynamically fetches the general AI system instructions from the Exedotcom API Gateway instead of hardcoding them inside the plugin:

- The plugin makes a secure HTTP request to retrieve the latest best-practice instructions
- If the request fails or returns no data, a default internal fallback is used to ensure smooth operation
- The retrieved instructions are cached temporarily to minimize remote calls and enhance performance
- Allows future improvements and best practices without needing plugin updates
- Ensures the generated articles continue to follow the latest content structure and SEO guidelines

**Privacy Note:**
- No user personal data is sent
- Only the site URL and server IP address are transmitted for simple tracking and security purposes
- Visit this address to see the latest provided instructions: https://exedotcom.ca/wp-json/exaig/v1/aistma-general-instructions

---

## Roadmap (Upcoming Features)

- Add Pexels API support for images
- Support for custom post types
- Introduce a Gutenberg block for in-editor AI story generation
- Bulk content generation scheduler
- Advanced SEO optimization features
- Integration with popular page builders

---

## Contributing

Contributions are welcome!  
Submit issues or pull requests via [GitHub Repository](https://github.com/hmamoun/ai-story-maker).

---

## License

Licensed under **GPLv2 or later** — free for personal and commercial use.

---

## Support the Project

If you like this plugin, consider [buying me a coffee](https://buymeacoffee.com/78vcTEm4i)!

---

## **Extra Pro Debugging Tip**

When troubleshooting AI Story Maker:

1. **Check the Analytics Dashboard** first - it provides comprehensive insights into generation patterns and potential issues
2. **Monitor the Log section** for detailed error messages and generation history
3. **Use the Data Cards** to quickly identify if the issue is with generation frequency, API connectivity, or content quality
4. **Verify subscription status** in the Subscriptions tab if using package-based access
5. **Test with simple prompts** first before using complex instructions with multiple image placeholders

The heatmap calendar is particularly useful for identifying when generation stopped working, helping you correlate issues with specific dates or changes.

---

## **Forward-Thinking Suggestions**

### Related Topics to Explore:
- **AI Content Strategy**: Learn about prompt engineering and content optimization techniques
- **WordPress Performance**: Understand how AI-generated content affects site speed and SEO
- **Analytics Interpretation**: Master the art of reading engagement metrics and user behavior data
- **Subscription Management**: Explore different monetization models for content-driven websites
- **Image Optimization**: Study best practices for automated image selection and placement
- **Content Automation**: Investigate advanced scheduling and bulk generation strategies

### Innovation Opportunities:
- **Voice-to-Text Integration**: Consider adding audio prompt input capabilities
- **Multi-Model Support**: Explore integration with other AI providers beyond OpenAI
- **Advanced Personalization**: Implement user behavior-based content generation
- **Real-time Content Optimization**: Develop dynamic content adjustment based on performance metrics
- **Cross-Platform Publishing**: Extend functionality to social media and other content platforms