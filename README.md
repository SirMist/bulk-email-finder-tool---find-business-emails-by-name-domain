[Bulk Email Finder Tool   Find Business Emails By Name Domain](https://apify.com/davidsharadbhatt/bulk-email-finder-tool---find-business-emails-by-name-domain?fpr=data)

📧 Email Finder — Find Professional Emails by Name & Company Domain

Easily find verified professional email addresses using first name, last name, and company domain.

This Apify actor is built for sales, marketing, recruiting, and business development professionals who need accurate email data at scale.

🚀 Overview

The Email Finder actor searches and extracts valid business email addresses based on the provided names and company domains.

Simply enter the details manually or upload a file — the actor handles the rest.

It’s the perfect tool for:

Lead generation and sales outreach

Recruitment and talent sourcing

Marketing automation

Data enrichment and email list building

⚙️ Configuration

🔹 Input Parameters

You can provide input in two ways — as text or a file upload.

1. Text Input

Enter the details in the textarea in the format:

First Name, Last Name, Domain

For multiple entries, add each record on a new line, for example:

John, Doe, example.com

Jane, Smith, testdomain.com

1. File Upload

Alternatively, upload a file in one of the following formats:

CSV (.csv)

Excel (.xlsx)

JSON (.json)

When uploading files, click the File Upload button in the Apify input UI.

Note:

Domain names will be automatically sanitized (removing http://, https://, [www](http://www)., etc.) before processing.

🧩 Sample JSON Input

You can also provide structured input using JSON format:

{

"entries_text": "fname,lname,example.com\nfname1,lname1,example1.com"

}

OR

{

"entries_file": "[https://api.apify.com/v2/key-value-stores/kvs-id/records/list20.csv](https://api.apify.com/v2/key-value-stores/kvs-id/records/list20.csv)"

}

📊 Output Format

The actor generates an Apify dataset containing the following fields:

Field Name	Description

first_name	Given name of the person

last_name	Surname of the person

domain	Company domain

email_id	Found professional email address

Only entries with valid email addresses will be included in the output.

⚡ Performance, Timeout & Memory

Typical run time: 20 seconds to 5 minutes (depending on input size and search complexity)

Minimum memory: 100 MB

Recommended memory: 1024 MB for optimal performance

Ensure sufficient memory allocation when running large datasets.

💰 Pricing

Usage charges: $10 per 1000 leads.

Only available leads will be charged.

Usage: Unlimited leads (if available)

Standard Apify platform usage charges apply based on your plan.

🧠 Use Cases

Build accurate B2B contact lists

Automate cold email campaigns

Enrich CRM records with verified emails

Improve sales intelligence and lead qualification

🤝 Support

Need assistance or want to report an issue?

Open an issue on the “Issues” tab

Or contact: [msvpitservices@gmail.com](mailto:msvpitservices@gmail.com)

We’re happy to help you get the most out of the Email Finder actor.

🧱 Built With ❤️ for Sales & Marketing Professionals

Designed to save you time and effort while ensuring high-quality, verified business contact data.