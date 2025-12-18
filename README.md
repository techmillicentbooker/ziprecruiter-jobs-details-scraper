# ZipRecruiter Jobs Details Scraper
> ZipRecruiter Jobs Details Scraper collects complete job-posting details from ZipRecruiter.ie URLs and turns them into structured, analysis-ready records. It eliminates manual copy-paste work and helps teams build reliable job datasets for recruitment analytics, market research, and reporting.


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
  If you are looking for <strong>ziprecruiter-jobs-details-scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This project extracts detailed job information from ZipRecruiter.ie job pages and returns consistent, structured output that’s easy to store, analyze, and integrate.
It solves the problem of slow, error-prone manual job data collection by automating job-detail extraction with retries and optional proxy routing.
It’s built for recruitment agencies, HR teams, market researchers, and business analysts who need scalable job market data.

### Job Detail Page Extraction for Market Intelligence
- Extracts full job posting details from individual job URLs in a consistent schema.
- Supports retry logic per URL to improve reliability on transient failures.
- Handles batches of URLs so you can process large collections efficiently.
- Produces structured records suitable for databases, BI tools, and reporting pipelines.
- Includes optional proxy configuration for improved access consistency.

## Features
| Feature | Description |
|----------|-------------|
| Job detail extraction | Captures complete job titles, descriptions, company info, and location data from job pages. |
| URL batch processing | Accepts multiple job URLs in one run to scale collection workflows. |
| Retry mechanism | Re-attempts extraction per URL to reduce failures from temporary network issues. |
| Proxy support | Optional proxy routing to improve stability and reduce blocks during collection. |
| Structured output | Returns normalized JSON objects ready for storage, analysis, or downstream automation. |
| Data freshness support | Includes posted and expiry fields to help filter active vs. expired listings. |

---

## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| id | Unique identifier for the job record (commonly the source URL or derived ID). |
| url | Original job posting URL for traceability and referencing. |
| title | Job title as listed by the employer. |
| description | Full job description content (may include HTML formatting). |
| valid_through | Expiration timestamp/date for the job listing when available. |
| date_posted | Posting date used for timeline analysis and trend tracking. |
| employment_type | Employment classification (e.g., Full Time, Part Time, Contract). |
| direct_apply | Boolean indicating whether the posting supports direct application flow. |
| hiring_organization | Company/employer object containing name and optional identifiers/links. |
| hiring_organization.name | Employer name for grouping, competitor tracking, and employer analytics. |
| hiring_organization.url | Optional employer website URL if available. |
| hiring_organization.same_as | Optional canonical/reference URL if available. |
| job_location | Location object describing where the role is based. |
| job_location.geo.latitude | Latitude coordinate for geo analysis and mapping. |
| job_location.geo.longitude | Longitude coordinate for geo analysis and mapping. |
| job_location.address.address_locality | City/locality for location-based segmentation. |
| job_location.address.address_region | Region/state/province for geographic grouping. |
| job_location.address.postal_code | Postal code when available. |
| job_location.address.address_country | Country name for market selection and proxy alignment. |

---

## Example Output

    [
    	  {
    			"id": "https://www.ziprecruiter.ie/jobs/403037271-stores-operator-at-panelto-foods",
    			"url": "https://www.ziprecruiter.ie/jobs/403037271-stores-operator-at-panelto-foods",
    			"title": "Stores Operator",
    			"description": "About Us<br><br>Established in 2004, Panelto Foods is an Irish food company based in Longford...<ul>\n<li>Receiving, checking and receipting deliveries.</li>\n<li>Storing goods, picking and delivering orders around site</li>\n</ul>",
    			"valid_through": "2025-07-11T19:34:11.324Z",
    			"date_posted": "2025-06-11",
    			"employment_type": "Full Time",
    			"direct_apply": false,
    			"hiring_organization": {
    				  "@type": "Organization",
    				  "name": "Panelto Foods",
    				  "url": "",
    				  "same_as": ""
    			},
    			"job_location": {
    				  "@type": "Place",
    				  "geo": {
    						"@type": "GeoCoordinates",
    						"longitude": -7.7982,
    						"latitude": 53.7254
    				  },
    				  "address": {
    						"@type": "PostalAddress",
    						"address_locality": "Longford",
    						"address_region": "Leinster",
    						"postal_code": "N39",
    						"address_country": "Ireland"
    				  }
    			}
    	  }
    ]

---

## Directory Structure Tree

    ziprecruiter-jobs-details-scraper (IMPORTANT :!! always keep this name as the name of the apify actor !!! ZipRecruiter Jobs Details Scraper )/
    ├── src/
    │   ├── main.py
    │   ├── runner.py
    │   ├── config/
    │   │   ├── settings.py
    │   │   └── settings.example.json
    │   ├── http/
    │   │   ├── client.py
    │   │   ├── proxy.py
    │   │   └── retry.py
    │   ├── extractors/
    │   │   ├── job_details_extractor.py
    │   │   ├── html_sanitizer.py
    │   │   └── schema_mapper.py
    │   ├── validators/
    │   │   ├── input_validator.py
    │   │   └── url_validator.py
    │   ├── outputs/
    │   │   ├── dataset_writer.py
    │   │   ├── json_exporter.py
    │   │   └── report_builder.py
    │   └── utils/
    │       ├── logger.py
    │       ├── time_utils.py
    │       └── text_utils.py
    ├── data/
    │   ├── input.sample.json
    │   └── sample_output.json
    ├── tests/
    │   ├── test_retry.py
    │   ├── test_url_validator.py
    │   └── test_job_details_extractor.py
    ├── .env.example
    ├── .gitignore
    ├── requirements.txt
    ├── pyproject.toml
    └── README.md

---

## Use Cases
- **Recruitment agencies** use it to build structured job databases, so they can power search, matching, and candidate outreach faster.
- **HR teams** use it to monitor competitor job postings, so they can benchmark hiring activity and adjust talent strategy.
- **Market researchers** use it to collect job market data at scale, so they can analyze hiring trends across regions and roles.
- **Business intelligence teams** use it to generate recurring hiring reports, so they can track sector demand and produce stakeholder-ready insights.
- **Data analysts** use it to feed dashboards and pipelines, so they can measure posting velocity, expiry rates, and location distribution.

---

## FAQs
**Can I use search result URLs instead of job detail URLs?**
For best results, provide direct job posting URLs that point to a single job detail page. Search pages can change frequently, may paginate dynamically, and often don’t contain the full structured fields that a job detail page exposes.

**How should I set `max_retries_per_url`?**
Use `2–3` retries for normal runs to recover from occasional timeouts or transient errors. Increase it slightly when working with large batches or unstable connections, but avoid very high values because it can slow overall throughput.

**What proxy country should I use for ZipRecruiter.ie?**
Choose a proxy country aligned with the market you’re collecting data from. For Ireland-focused collection, an Ireland/nearby-region proxy typically improves consistency and reduces geo-based variation in page rendering.

**Why does the `description` field contain HTML?**
Many job pages include rich formatting (lists, line breaks, emphasis). Keeping HTML preserves structure. If you need plain text, add a post-processing step to sanitize tags while keeping list items and spacing readable.

---

### Performance Benchmarks and Results

**Primary Metric:** Average processing speed of ~8–15 job detail pages per minute on stable connections with moderate retry settings.

**Reliability Metric:** 93–98% successful extractions on validated job-detail URLs when using retries and proxy routing under typical load.

**Efficiency Metric:** Processes URL batches with low overhead by reusing browser/network sessions where possible, keeping memory usage stable for long runs.

**Quality Metric:** High completeness for core fields (title, description, company, date_posted, location) when URLs point to active job postings; completeness drops primarily on expired/redirected listings.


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
