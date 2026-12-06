# Permission request to Nation Media Group (The Citizen, Mwananchi)

**Send to:** the digital or editorial team at Nation Media Group Tanzania (Mwananchi Communications Ltd).
Find the current address on the "Contact us" page of thecitizen.co.tz or mwananchi.co.tz, or ask by phone
which address handles syndication and data access.

**Subject:** Permission to read The Citizen and Mwananchi RSS feeds for a road safety data project

---

Dear Mwananchi Communications team,

I run Ajali TZ (https://mickamwamba.github.io/ajali-tz/), a free, non-commercial public dashboard that
tracks road crashes in Tanzania. It puts official Police/NBS figures and WHO estimates side by side with a
log of individual crashes reported in the news, so that the public, journalists and road safety
organisations can see the full scale of road deaths.

Until 2 December, our system read the RSS feeds of The Citizen and Mwananchi a few times a day to find
reports of road crashes. Since your sites changed their robots.txt to allow only search engines, we have
paused this, and we would like to ask for your permission to continue.

What we do, and what we do not do:

- We read only the RSS feed (/tanzania/rss.xml and /mw/rss.xml), at most once an hour, and then only the
  individual articles that report a road crash, a handful per week.
- We record facts only: date, place, vehicles involved, number of deaths and injuries, and the reported
  cause. We never store or republish article text, photos or the names of victims.
- Every record links back to your original article, with your outlet named, so readers go to your site
  for the story.
- Our crawler identifies itself as `ajali-tz-research/0.1 (road safety data project)`.

If you agree, the simplest way would be to allow that user agent in your robots.txt, for example:

```
User-agent: ajali-tz-research
Allow: /tanzania/
Allow: /mw/
```

or simply to reply with written permission. We are also happy to follow any other conditions you set,
such as a lower frequency, or to credit The Citizen and Mwananchi more prominently on the dashboard.

Thank you for your reporting on road safety. Your coverage is the most complete in the country, and we
would be glad to keep pointing readers to it.

Kind regards,

[Your name]
Ajali TZ
[Your contact email or phone]

---

*Notes before sending: fill in your name and contact details; if you decide on hourly collection (see the
pipeline schedule), keep "at most once an hour", otherwise change it to "every three hours".*
