# Guide to AI Story Maker Prompt Configuration

## 📌 Overview
AI Story Maker uses a **structured JSON configuration** to generate AI-powered articles with relevant images. This guide explains each field in the JSON format and how to customize it for different use cases.

---

## **🔹 JSON Structure Overview**
The AI Story Maker prompt configuration consists of **two main sections**:
1. **`default_settings`** → Global settings that apply to all prompts unless overridden.
2. **`prompts`** → A list of specific instructions for generating different types of articles.

---

## **🔹 `default_settings` (Global Settings)**
This section defines the default AI model behavior, formatting, and constraints for generating articles.

| **Field**            | **Description** | **Required?** |
|----------------------|----------------|---------------|
| **`model`**         | The AI model to use for generating content (e.g., `"gpt-4o-mini"`). | ✅ Yes |
| **`max_tokens`**    | The maximum number of tokens (words and spaces) that the AI response can have. | ✅ Yes |
| **`timeout`**       | The maximum time (in seconds) to wait for the AI response. | ✅ Yes |
| **`system_content`** | A system message that instructs the AI on how to respond, ensuring the response follows a structured JSON format. | ✅ Yes |

### **Example `system_content` Explanation**
```json
"system_content": "You are an expert writer specializing in immigration topics. Return articles in JSON format. The response must strictly follow this structure: { \"title\": \"Article Title\", \"content\": \"Full article content...\", \"excerpt\": \"A short summary of the article...\", \"references\": [ {\"title\": \"Source 1\", \"link\": \"https:\/\/example.com\/source1\"}, {\"title\": \"Source 2\", \"link\": \"https:\/\/example.com\/source2\"} ] } return the real https tested domain for your references, not example.com"
```
- **Ensures the AI always returns JSON.**
- **Requires valid reference links instead of `example.com`.**
- **Includes key components (`title`, `content`, `excerpt`, and `references`).**

---

## **🔹 `prompts` (Article Generation Instructions)**
Each prompt defines **a specific article topic and behavior**. You can add multiple prompts for different types of content.

| **Field**       | **Description** | **Required?** |
|----------------|----------------|---------------|
| **`text`**     | The actual instruction for the AI to generate the article. | ✅ Yes |
| **`category`** | Defines the category of the article (e.g., `"Policies"`, `"Statistics"`). | ✅ Yes |
| **`max_tokens`** | Overrides the default token limit from `default_settings`. | ❌ No (inherits `default_settings` if omitted) |
| **`active`**   | Determines if the prompt is enabled (`"1"`) or disabled (`"0"`). | ✅ Yes |

---

## **🔹 Example Prompt Breakdown**

### **1️⃣ Immigration Policy Article**
```json
{
    "text": "You are an expert writer specializing in immigration topics. Search the internet for the latest news on Canadian immigration policies and generate a well-structured, SEO-optimized article. Ensure the article is engaging, fact-based, and up to date. Provide a clear and compelling title.",
    "category": "Policies",
    "active": "1"
}
```

### **2️⃣ Immigration Statistics Article**
```json
{
    "text": "Write an article summarizing the latest statistics on Canadian immigration, covering permanent residency, temporary visas, and refugee intake. Ensure readability by structuring the content effectively and integrating insights from official data sources.",
    "max_tokens": "1200",
    "category": "Statistics",
    "active": "0"
}
```

### **3️⃣ Fun Facts Article with Images**
```json
{
    "text": "Write an engaging article with fun facts about a city in Canada. Use simple but captivating language. Within the article, insert a placeholder in the following format {img_unsplash:keyword1,keyword2,keyword3} using the most relevant keywords for fetching related images from Unsplash. We need at least 2 photos in the body of the article, and one as a heading image",
    "max_tokens": "1200",
    "category": "Fun Facts",
    "active": "1"
}
```

---

## **🔹 How the Plugin Searches for Images**
The plugin **automatically detects `{img_unsplash:}` placeholders** and searches for relevant images:
1. **Extracts keywords inside `{img_unsplash:keyword1,keyword2,keyword3}`.**
2. **Queries Unsplash using the extracted keywords.**
3. **Fetches and inserts images at the placeholder positions.**
4. **One image is used as the featured image, and the rest are placed inside the article.**

---

## **🔹 Automatic AI Model Attribution**
At the end of each AI-generated article, the program **automatically appends a note** specifying which AI model was used:
```
Generated with GPT-4o-mini.
```
This ensures transparency and prevents confusion between AI-generated and human-written content.

---

## **🚀 Summary**
- **`default_settings`** defines global AI settings (model, token limit, response format).
- **`prompts`** control different types of articles with categories and activation flags.
- **`{img_unsplash:}` placeholders** allow automatic image fetching.
- **AI Model Attribution** is automatically added to every article.

---

### **✅ Next Steps**
1. **Customize the prompts** to match your content needs.  
2. **Enable (`"active": "1"`) or disable (`"active": "0"`) specific prompts.**  
3. **Modify `{img_unsplash:}` placeholders** for different image topics.  

Would you like an **example of how the final JSON response from OpenAI should look**? 🚀😊
