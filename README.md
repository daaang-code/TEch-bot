# TEch-bot
a news fetching bot designed to scrape websites and report tech news
it uses a user agent and keyword filter
import requests
from bs4 import BeautifulSoup

def smart_tech_bot():
    url = "https://news.ycombinator.com/"
    
    # IT Tip: This 'Header' helps the bot look like a real person browsing
    headers = {'User-Agent': 'Mozilla/5.0'}
    
    # Define what you actually want to read about
    keywords = ["python", "math", "ai", "data", "it", "software"]
    
    print(f"--- Scanning {url} for your interests... ---\n")
    
    try:
        response = requests.get(url, headers=headers)
        soup = BeautifulSoup(response.text, 'html.parser')
        headlines = soup.find_all('span', class_='titleline')

        found_something = False
        for span in headlines:
            title = span.get_text()
            # Logic: Check if any of our keywords are in the title
            if any(word in title.lower() for word in keywords):
                print(f"⭐ MATCH: {title}")
                print(f"   Link: {span.find('a')['href']}\n")
                found_something = True
        
        if not found_something:
            print("No matches found today. Try adding more keywords!")

    except Exception as e:
        print(f"Error: {e}")

if __name__ == "__main__":
    smart_tech_bot()