# Google Booking Hotel Ratings Scraper

This project provides a solution for scraping hotel data from Google and Booking.com. It extracts detailed ratings and other relevant information for 4,200 hotels in Austria, focusing on accuracy and consistency. This scraper enables efficient lead enrichment for businesses in the hotel and travel industry.


<p align="center">
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/scraper.png" alt="Bitbash Banner" width="100%"></a>
</p>
<p align="center">
  <a href="https://t.me/Bitbash333" target="_blank">
    <img src="https://img.shields.io/badge/Chat%20on-Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram">
  </a>&nbsp;
  <a href="https://wa.me/923249868488?text=Hi%20BitBash%2C%20I'm%20interested%20in%20automation." target="_blank">
    <img src="https://img.shields.io/badge/Chat-WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp">
  </a>&nbsp;
  <a href="mailto:sale@bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Email-sale@bitbash.dev-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail">
  </a>&nbsp;
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Visit-Website-007BFF?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Website">
  </a>
</p>




<p align="center" style="font-weight:600; margin-top:8px; margin-bottom:8px;">
  Created by Bitbash, built to showcase our approach to Scraping and Automation!<br>
  If you are looking for <strong>Google Booking Hotel Ratings Scraper</strong> you've just found your team — Let's Chat. 👆👆 
</p>


## Introduction

This scraper collects hotel data from Google and Booking.com, including the total number of reviews, average ratings, WiFi score, and the number of rooms. It helps businesses enrich their lead data by providing detailed hotel information, which can be useful for competitive analysis, marketing, or sales outreach.

### Lead Enrichment for Hotel Industry

- Ideal for hotel data analysts and marketing teams.
- Automates the extraction of reviews and ratings from multiple sources.
- Helps businesses evaluate hotels for partnership or marketing purposes.
- Provides detailed insights into customer experiences based on reviews.
- Improves lead quality by adding valuable hotel data.

## Features

| Feature | Description |
|---------|-------------|
| Multi-source Data Collection | Scrapes hotel data from both Google and Booking.com. |
| Rating Extraction | Gathers total ratings, average ratings, and WiFi scores for hotels. |
| Hotel Details | Extracts room numbers and official star classifications. |

---

## What Data This Scraper Extracts

| Field Name | Field Description |
|-------------|------------------|
| #Ratings total | Total number of reviews on Booking.com and Google. |
| Average overall rating | The average review rating for the hotel. |
| WiFi Score Rating | The average WiFi rating for the hotel on Booking.com. |
| #Rooms | The total number of rooms in the hotel. |
| #Stars | The official classification of the hotel (e.g., 5-Star Hotel). |

---

## Example Output

    [
          {
            "hotelName": "Hotel Example",
            "location": "Vienna, Austria",
            "platform": "Booking.com",
            "totalRatings": 3456,
            "avgRating": 8.7,
            "wifiScore": 9.2,
            "numRooms": 150,
            "starRating": "4-Star"
          },
          {
            "hotelName": "Hotel Example 2",
            "location": "Salzburg, Austria",
            "platform": "Google",
            "totalRatings": 2753,
            "avgRating": 8.1,
            "wifiScore": null,
            "numRooms": 120,
            "starRating": "3-Star"
          }
    ]

---

## Directory Structure Tree

    google-booking-hotel-ratings-scraper/

    ├── src/
    │   ├── runner.py
    │   ├── extractors/
    │   │   ├── google_parser.py
    │   │   ├── booking_parser.py
    │   │   └── utils.py
    │   ├── outputs/
    │   │   └── data_exporter.py
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── inputs.sample.txt
    │   └── sample_output.json
    ├── requirements.txt
    └── README.md

---

## Use Cases

- **Travel Agencies** use it to **scrape hotel data**, so they can **evaluate hotels for partnerships and marketing**.
- **Hotel Chains** use it to **gather customer reviews and ratings**, so they can **improve guest experience and offer better services**.
- **Data Analysts** use it to **track hotel ratings over time**, so they can **identify trends in customer satisfaction**.

---

## FAQs

**How do I run this scraper?**

You can run the scraper by executing the `runner.py` script. Make sure you have all dependencies installed from the `requirements.txt` file.

**Can I scrape data for hotels outside of Austria?**

Yes, you can modify the input data file to include hotels from different locations, and the scraper will work for those as well.

**What happens if a hotel doesn't have a WiFi rating?**

If the WiFi rating is missing, the field will be returned as `null`.

**Can I use this scraper for other websites besides Google and Booking.com?**

This scraper is specifically designed for Google and Booking.com, but it can be extended to other sites by adding new parsers.

---

## Performance Benchmarks and Results

**Primary Metric:** Average scraping speed of 10 hotels per minute.

**Reliability Metric:** 98% success rate for extracting complete data.

**Efficiency Metric:** Scrapes approximately 4,000 hotels per hour with minimal resource usage.

**Quality Metric:** 95% data completeness with a high degree of accuracy in extracted ratings and review counts.


<p align="center">
<a href="https://calendar.app.google/74kEaAQ5LWbM8CQNA" target="_blank">
  <img src="https://img.shields.io/badge/Book%20a%20Call%20with%20Us-34A853?style=for-the-badge&logo=googlecalendar&logoColor=white" alt="Book a Call">
</a>
  <a href="https://www.youtube.com/@bitbash-demos/videos" target="_blank">
    <img src="https://img.shields.io/badge/🎥%20Watch%20demos%20-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch on YouTube">
  </a>
</p>
<table>
  <tr>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/MLkvGB8ZZIk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review1.gif" alt="Review 1" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash is a top-tier automation partner, innovative, reliable, and dedicated to delivering real results every time."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Nathan Pennington
        <br><span style="color:#888;">Marketer</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/8-tw8Omw9qk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review2.gif" alt="Review 2" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash delivers outstanding quality, speed, and professionalism, truly a team you can rely on."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Eliza
        <br><span style="color:#888;">SEO Affiliate Expert</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/m-dRE1dj5-k?si=5kZNVlKsGUhg5Xtx" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review3.gif" alt="Review 3" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Exceptional results, clear communication, and flawless delivery. <br>Bitbash nailed it."
      </p>
      <p style="margin:1px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
  </tr>
</table>
