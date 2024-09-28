# Overview

Astro utilizes the [YouTube Data API](https://developers.google.com/youtube/v3/docs/?apix=true) for data collection. In order to use the API, you need to create an API key.

# Creating a YouTube API key

The steps I used are:
1. Login to [Google Developers Console](https://console.cloud.google.com/).
2. Create a new project.
3. On the new project dashboard, click Enable APIs and Services.
> <img width="765" alt="Screenshot 2024-09-27 at 10 59 05 PM" src="https://github.com/user-attachments/assets/d3779ae5-07d0-4c30-9120-c59626ecfa7d">
4. In the library, navigate to YouTube Data API v3 under YouTube APIs.
> <img width="697" alt="Screenshot 2024-09-27 at 11 04 11 PM" src="https://github.com/user-attachments/assets/8145921f-5112-4ed1-8bb1-4c20ba8e89bb">
> <img width="796" alt="Screenshot 2024-09-27 at 11 06 01 PM" src="https://github.com/user-attachments/assets/18a4d0d4-45eb-43e0-81ce-697c6b2e610e">
5. Click the YouTube Data API v3 tile, and enable the API on the next screen.
6. Create credentials.
> <img width="991" alt="Screenshot 2024-09-27 at 11 08 44 PM" src="https://github.com/user-attachments/assets/419f99c8-f103-44b6-8646-cff1182a7a85">
7. A screen will appear with the API key.

# Quotas

The YouTube Data API works on a [quota system](https://developers.google.com/youtube/v3/guides/quota_and_compliance_audits), restricting API usage for each user per 24 hour period in order to protect service quality. In a 24 hour period, an API user is not allowed 10,000 quotas. Each API call has a different quota cost, which can be viewed [here](https://developers.google.com/youtube/v3/determine_quota_cost). Astro is currently only performing read (or 'list') operations, which are the cheapest API calls, costing just 1 quota each. Therefore, it is unlikely that data collection with Astro with ever meet/exceed this quota limit.
