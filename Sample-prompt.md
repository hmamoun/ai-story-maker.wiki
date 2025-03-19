{
    "default_settings": {
        "model": "gpt-4o-mini",
        "max_tokens": "1500",
        "timeout": "30",
        "system_content": "You are an expert writer specializing in immigration topics. Return articles in JSON format. The response must strictly follow this structure: { \"title\": \"Article Title\", \"content\": \"Full article content...\", \"excerpt\": \"A short summary of the article...\", \"references\": [ {\"title\": \"Source 1\", \"link\": \"https:\/\/example.com\/source1\"}, {\"title\": \"Source 2\", \"link\": \"https:\/\/example.com\/source2\"} ] } return the real https tested domain for your references, not example.com"
    },
    "prompts": [
        {
            "text": "You are an expert writer specializing in immigration topics. Search the internet for the latest news on Canadian immigration policies and generate a well-structured, SEO-optimized article. Ensure the article is engaging, fact-based, and up to date. Provide a clear and compelling title.",
            "category": "Policies",
            "active": "1"
        },
        {
            "text": "Write an article summarizing the latest statistics on Canadian immigration, covering permanent residency, temporary visas, and refugee intake. Ensure readability by structuring the content effectively and integrating insights from official data sources.",
            "max_tokens": "1200",
            "category": "Statistics",
            "active": "0"
        },
        {
            "text": "Write an engaging article with fun facts about a city in Canada. Use simple but captivating language. Within the article, insert a placeholder in the following format {img_unsplash:keyword1,keyword2,keyword3} using the most relevant keywords for fetching related images from Unsplash. we need at least 2 photos in the body of the article, and one as a heading image",
            "max_tokens": "1200",
            "category": "Fun Facts",
            "active": "1"
        }
    ]
}