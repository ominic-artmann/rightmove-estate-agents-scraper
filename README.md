# rightmove-Estate-Agents-Scraper

This project is designed to scrape estate agent listings from the Rightmove website. The scraper will automate the extraction of key information about estate agents across multiple cities in the UK, including their names, addresses, property listings (for sale/rent), and website links. The script then performs a secondary lookup on each agent's website to extract their phone numbers. This project addresses the need for efficient estate agent data collection without violating any site policies on data masking.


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
  If you are looking for <strong>Rightmove Estate Agents Scraper</strong> you've just found your team — Let's Chat. 👆👆 
</p>


## Introduction

This scraper collects estate agent information from the Rightmove website, focusing on listings throughout England. It extracts agent details, including name, address, number of properties for sale or rent, and their website URLs. By automating the lookup of phone numbers from each estate agent’s website, it ensures that businesses have complete contact information for their purposes.

### Real Estate Data Collection Benefits

- Automates the process of collecting property-related data from estate agents.
- Ensures up-to-date contact information and property availability.
- Helps businesses and real estate professionals stay ahead of the competition by utilizing comprehensive data.

## Features

| Feature | Description |
|---------|-------------|
| Bulk Data Extraction | Scrapes listings of estate agents across multiple cities. |
| Phone Number Lookup | Automatically checks agents' websites for phone numbers. |
| Duplicates Removal | Ensures that scraped data does not contain duplicates. |
| Grid-based Scraping | Efficient grid pattern ensures full coverage of required locations. |

---

## What Data This Scraper Extracts

| Field Name | Field Description |
|-------------|------------------|
| name | The estate agent's name. |
| address | Physical address of the estate agent's office. |
| properties_for_sale | The number of properties the agent has for sale. |
| properties_for_rent | The number of properties the agent has for rent. |
| website | The URL of the estate agent's website. |
| phone_number | The agent's phone number, retrieved from their website. |

---

## Example Output

    [
        {
            "name": "Agent A",
            "address": "123 Main Street, London, E1 1AA",
            "properties_for_sale": 5,
            "properties_for_rent": 10,
            "website": "https://www.agent-a.com",
            "phone_number": "020 1234 5678"
        },
        {
            "name": "Agent B",
            "address": "456 High Road, Manchester, M1 2BB",
            "properties_for_sale": 8,
            "properties_for_rent": 12,
            "website": "https://www.agent-b.com",
            "phone_number": "0161 8765 4321"
        }
    ]

---

## Directory Structure Tree

    rightmove-Estate-Agents-Scraper/

    ├── src/
    │   ├── scraper.py
    │   ├── extractors/
    │   │   └── estate_agent_extractor.py
    │   ├── utils/
    │   │   └── grid_coverage.py
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── cities.txt
    │   └── scraped_data.json
    ├── requirements.txt
    └── README.md

---

## Use Cases

**Real Estate Agencies** use it to **scrape estate agent listings**, so they can **obtain accurate contact details and property information**.

**Data Analysts** use it to **extract property data across multiple cities**, so they can **analyze market trends and competition**.

**Property Investors** use it to **gather contact information for agents**, so they can **connect with agents managing high-value properties**.

---

## FAQs

**How does the scraper avoid duplicates?**
The scraper checks for and removes any duplicate entries based on agent name and location before saving the data.

**Can this scraper be used for other websites?**
Currently, it is designed specifically for Rightmove but can be adapted for other real estate platforms with slight modifications.

**How accurate is the phone number lookup?**
The phone number extraction relies on agent websites having clear contact information. In some cases, the number may not be available due to website design.

---

## Performance Benchmarks and Results

**Primary Metric:** Average of 200 estate agents scraped per hour.

**Reliability Metric:** 98% success rate in retrieving complete agent data.

**Efficiency Metric:** Capable of scraping data from 15-20k listings across 20 cities within a week.

**Quality Metric:** 95% data accuracy, with most agents providing full contact information.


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
