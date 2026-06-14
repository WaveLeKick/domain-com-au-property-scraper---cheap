[Domain Com Au Property Scraper   Cheap](https://apify.com/scrapestorm/domain-com-au-property-scraper---cheap?fpr=data)

## 🏡 Domain.com.au Property Scraper 📍🏠

The Domain.com.au Property Scraper is a reliable and efficient tool built to extract structured real estate listings directly from Domain.com.au — one of Australia's leading property platforms. Whether you're analyzing property trends, building a property database, or sourcing investment opportunities, this scraper gives you clean and organized real estate data with ease.

## 🔍 What It Does

Simply provide a Domain.com.au search URL and let the scraper do the heavy lifting:

✅ Scrapes all property listings on the search results page (up to a specified limit)

✅ For each property, collects structured details like:
📦 Field Descriptions:

```
🆔 id – Unique property ID

🔗 url – Direct link to the property listing

💰 price – Price information (e.g. For Sale, $1,200,000)

📍 Address:
- street – Street address
- suburb – Suburb name
- state – Australian state
- postcode – Postal code
- latitude, longitude – Geolocation

🛏️ bedrooms – Number of bedrooms

🛁 bathrooms – Number of bathrooms

🚗 parking – Number of parking spots

🏠 property_type – Type of property (House, Apartment, etc.)

🌳 land_size – Size of the land

📏 land_unit – Unit of land size (e.g. ha, m²)

🌾 is_rural – Whether it’s a rural property

🕐 open_time, close_time – Inspection open/close times (if available)

🔨 auction – Auction status or date

🎥 has_video – Whether listing has a video

🏢 agency_name – Real estate agency

👤 agent_name – Listing agent

🖼️ agent_photo – URL to agent’s profile image

🖼️ images – Array of property image URLs

🏷️ promo_type – Listing type (e.g. premiumplus)
```

## 🛠 How to Use the Scraper

This tool is built for ease of use:

```
Deploy the scraper via Apify or your preferred platform

Provide a Domain.com.au search or filter URL

Set max_items to control how many listings to extract

Run the scraper and wait for it to complete

Export the data in:

    JSON

    CSV

    Excel

    XML

    HTML
```

## 💰 Pricing

This scraper uses a monthly subscription model — you're only charged for successful results.

- Price: $19.49 per month

## Related Actors

If you're interested in other social media (Facebook, YouTube, Pinterest & more) or real estate Actors:

- [PropertyFinder Search Scraper 🏡 🏘️ - Cheap](https://apify.com/scrapestorm/propertyfinder-search-scraper---cheap)
- [PropertyFinder Agent - Cheap 🏷️ 🏠👨‍💼](https://apify.com/scrapestorm/propertyfinder-agent---cheap)
- [Bayut Search Scraper 🏠](https://apify.com/scrapestorm/bayut-search-scraper---cheap)
- [🛍️ Dubizzle Search Scraper - Cheap 🏷️](https://apify.com/scrapestorm/dubizzle-search-scraper---cheap)
- [Zillow Agent Scraper (All-in-one) 🏡📧📞🤖](https://apify.com/scrapestorm/zillow-agent-scraper-all-in-one)
- [Facebook Comments Scraper (All-in-One) 💬](https://apify.com/scrapestorm/facebook-comments-scraper-all-in-one)
- [Facebook Likes Scraper (Fast & Cheap) 👍 🌟](https://apify.com/scrapestorm/facebook-likes-scraper-fast-cheap)
- [Pinterest Profiles Search Scraper 🖼️👥🔍](https://apify.com/scrapestorm/pinterest-profiles-search-scraper)
- [Pinterest Boards Search Scraper 🎨🔍](https://apify.com/scrapestorm/pinterest-boards-search-scraper)
- [Pinterest Pins/Videos Search Scraper 🎨🔍](https://apify.com/scrapestorm/pinterest-pins-videos-search-scraper)
- [YouTube Scraper (By Keyword) - ⭐⭐⭐⭐⭐ Fast & cheap](https://apify.com/scrapestorm/youtube)
- [YouTube Scraper (By Keyword) - ⭐ Fast & cheap - Result](https://apify.com/scrapestorm/youtube-scraper-by-keyword---fast-cheap---resultl)
- [Youtube Channel Scraper](https://apify.com/scrapestorm/youtube-channel-scraper)
- [Youtube Shorts Scraper 📺 (Rental) - Fast & cheap](https://apify.com/scrapestorm/youtube-shorts-scraper-rental---fast-cheap)
- [YouTube Transcript Video Scraper 📝 (⚡ Fast & 💸 Cheap)](https://apify.com/scrapestorm/youtube-transcript-videos)
- [Youtube Playlist Scraper 🎵 - Rental (Fast & cheap)](https://apify.com/scrapestorm/youtube-playlist-scraper---rental-fast-cheap)
- [Zillow (Find a Home Improvement Agent) 🛠️)](https://apify.com/scrapestorm/zillow-find-a-home-improvement-agent)

---

## 💡 Why Use This Scraper?

- 📊 Real Estate Analytics – Build a dataset for investment or valuation analysis
- 🏷️ Lead Generation – Monitor agencies, listings, and pricing changes
- 📈 Market Insights – Track rural vs urban properties, prices, and promotional trends
- 📁 Property Cataloging – Build your own internal or public property directory

## ✏️ Input Schema

Example input:

```
{
  "target_url": "https://www.domain.com.au/sale/samford-valley-qld-4520/?excludeunderoffer=1",
  "max_items": 80
}
```

Input Fields:

```
🔗 target_url (string, required) – Full URL to a Domain.com.au search page

🔢 max_items (integer, optional) – Max number of listings to scrape (default: 100)
```

## Output for Jumia Products Scraper

```
{
  "id": "2019609868",
  "url": "https://www.domain.com.au/2-44-glenhaven-close-cedar-creek-qld-4520-2019609868",
  "price": "For Sale",
  "address": {
    "street": "2-44 Glenhaven Close",
    "suburb": "CEDAR CREEK",
    "state": "QLD",
    "postcode": "4520",
    "latitude": -27.335852,
    "longitude": 152.81836
  },
  "features": {
    "bedrooms": 5,
    "bathrooms": 3,
    "parking": 4,
    "property_type": "House",
    "land_size": 2.04,
    "land_unit": "ha",
    "is_rural": true
  },
  "inspection": {
    "open_time": "2025-06-28T12:30:00",
    "close_time": "2025-06-28T13:00:00"
  },
  "auction": "N/A",
  "has_video": true,
  "branding": {
    "agency_name": "Belle Property Samford",
    "agent_name": "Georgie Haug",
    "agent_photo": "https://rimh2.domainstatic.com.au/NXBd_xgNOJH1X1hpAbaneNtiVkM=/90x90/...jpg"
  },
  "images": [
    "https://rimh2.domainstatic.com.au/...jpg",
    "https://rimh2.domainstatic.com.au/...jpg"
  ],
  "promo_type": "premiumplus"
}
```

## 📫 Support

😊 Leave us a star ⭐⭐⭐⭐⭐ if you are satisfied with the product!
🌍 For any questions, specific needs or issues, please reach out through Apify's platform or via email - [Storm_Scraper 🌪️🌩️](https://apify.com/scrapestorm)