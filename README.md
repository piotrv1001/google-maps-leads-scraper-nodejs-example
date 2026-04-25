# How to Scrape Google Maps Leads in Node.js

A minimal Node.js example showing how to scrape local business leads from Google Maps using the [Local Google Maps Lead Scraper](https://apify.com/piotrv1001/local-google-maps-lead-scraper) Apify actor. This example does **not** implement a scraper from scratch — it calls the existing actor through the official `apify-client` SDK and prints the results.

![Google Maps leads scraper results](./google_maps_leads_results.png)

## What this example does

- Initializes the Apify client with your API token
- Passes a search query and proxy configuration as actor input
- Runs the actor and waits for it to finish
- Fetches the results from the run's dataset
- Prints each enriched lead to the console

## Prerequisites

- [Node.js](https://nodejs.org/) 18 or newer
- An [Apify account](https://console.apify.com/sign-up)
- An Apify API token — get it from your [Apify console integrations page](https://console.apify.com/settings/integrations)

## Installation

```bash
npm install
```

## Environment setup

Copy the example env file and add your Apify API token:

```bash
cp .env.example .env
```

Then edit `.env`:

```env
APIFY_TOKEN=your_apify_token_here
```

## Usage

```bash
npm start
```

## Code example

```js
import { ApifyClient } from 'apify-client';
import 'dotenv/config';

// Initialize the ApifyClient with your Apify API token
// Set APIFY_TOKEN in your .env file (copy .env.example to get started)
const client = new ApifyClient({
    token: process.env.APIFY_TOKEN,
});

// Prepare Actor input
const input = {
    "searchQueries": [
        "dentists in Warsaw"
    ],
    "proxyConfiguration": {
        "useApifyProxy": true,
        "apifyProxyGroups": [
            "RESIDENTIAL"
        ]
    }
};

// Run the Actor and wait for it to finish
const run = await client.actor("piotrv1001/local-google-maps-lead-scraper").call(input);

// Fetch and print Actor results from the run's dataset (if any)
console.log('Results from dataset');
console.log(`💾 Check your data here: https://console.apify.com/storage/datasets/${run.defaultDatasetId}`);
const { items } = await client.dataset(run.defaultDatasetId).listItems();
items.forEach((item) => {
    console.dir(item);
});

// 📚 Want to learn more 📖? Go to → https://docs.apify.com/api/client/js/docs
```

## Example output

See [`sample-output.json`](./sample-output.json) for a realistic shape of the data returned. Each result includes:

- **Business basics** — `businessName`, `category`, `address`, `phone`, `website`, `googleMapsUrl`, `latitude`, `longitude`
- **Reputation** — `rating`, `reviewCount`, `businessStatus`
- **Website enrichment** — `emails`, `socialLinks`, `contactPageUrl`, `hasContactForm`, `detectedTechnologies`
- **Lead signals** — `hasWebsite`, `hasPhone`, `hasEmail`, `hasSocialLinks`, `hasManyReviews`
- **Lead scoring** — `leadScore`, `leadScoreReason`
- **AI insights** — `businessSummary`, `idealCustomerFit`, `pitchAngle`, `painPoints`, `recommendedOffer`

## Use cases

- **Local agency outreach** — find restaurants, dentists, or salons that need a website redesign or SEO services
- **Sales prospecting** — build targeted lead lists for B2B SaaS aimed at small local businesses
- **Market research** — analyze competitor density, ratings, and online presence in a specific city or niche
- **CRM enrichment** — append contact info, emails, and AI-generated pitch angles to existing leads
- **Cold email campaigns** — generate personalized outreach using the AI-suggested `pitchAngle` and `painPoints`

## Try the actor on Apify

**[Open the Local Google Maps Lead Scraper on Apify](https://apify.com/piotrv1001/local-google-maps-lead-scraper)**

## Related resources

- Full guide: [How to find local business leads on Google Maps](https://www.falconscrape.com/blog/how-to-find-local-business-leads-on-google-maps)

## License

MIT
