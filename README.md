
import requests
from bs4 import BeautifulSoup
import json

# Step 1: Website URL
url = "https://news.ycombinator.com/"

# Step 2: Send HTTP request
response = requests.get(url)

# Step 3: Check response
if response.status_code == 200:

    # Step 4: Parse HTML content
    soup = BeautifulSoup(response.text, "html.parser")

    # Step 5: Extract headlines
    headlines = []

    for item in soup.select(".titleline > a"):
        title = item.get_text(strip=True)
        link = item.get("href")

        headlines.append({
            "headline": title,
            "link": link
        })

    # Step 6: Display headlines
    print("WEB SCRAPER - HEADLINES")
    print("------------------------")

    for i, news in enumerate(headlines, 1):
        print(i, news["headline"])
        print("Link:", news["link"])
        print()

    # Step 7: Save into text file
    with open("headlines.txt", "w", encoding="utf-8") as f:
        for news in headlines:
            f.write(news["headline"] + "\n")
            f.write(news["link"] + "\n\n")

    # Step 8: Save into JSON file
    with open("headlines.json", "w", encoding="utf-8") as f:
        json.dump(headlines, f, indent=4)

    print("Headlines saved successfully!")

else:
    print("Failed to fetch website")
# Web-Scraper-for-Headlines-Quotes