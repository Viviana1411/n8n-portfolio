# n8n Automation Portfolio

Production-style n8n workflows I've built. Each file can be imported straight into n8n
(**Workflows → Import from File**).

All credentials, API keys, webhook URLs and account IDs have been removed and replaced with
`YOUR_...` placeholders, so you can look at how each build is put together.

| Workflow | What it does |
|---|---|
| [AI Email Categorisation](workflows/ai-email-categorisation.json) | Sorts each new email into labels with AI, archives the noise and leaves what needs a human in the inbox. |
| [Cyclic Article Generator](workflows/cyclic-article-generator.json) | Takes a keyword, checks what already ranks, writes and illustrates each section, then emails a link to the finished article. |
| [Automatic Invoice Collection](workflows/automatic-invoice-collection.json) | Every weekday it finds overdue invoices, writes the right follow-up for each stage and logs it. |
| [Podcast Repurposing Engine](workflows/podcast-repurposing-engine.json) | Turns one podcast or YouTube episode into platform-native posts and publishes them. |
| [Lead Engine: Job Posts → Cold Email](workflows/lead-engine-job-posts-to-cold-email.json) | Finds companies hiring for repetitive roles, enriches them and writes personalised cold emails. |
| [Multi-Tier Appointment Reminders](workflows/multi-tier-appointment-reminders.json) | Sends confirmation and timed reminders for every booking to cut no-shows. |
| [No-Show AI Re-Engagement](workflows/no-show-ai-re-engagement.json) | Follows up with people who missed their appointment using an AI-written message. |
| [Social Media Auto-Poster](workflows/social-media-auto-poster.json) | Drop a video in a Google Drive folder and it gets a caption and is posted to a Facebook Page. |
| [Lead Scoring & Qualification](workflows/lead-scoring-qualification.json) | Scores each new lead, routes hot ones instantly and nurtures the rest. |

Built with n8n, OpenAI / Claude APIs, Google Workspace, Apify and REST APIs.
