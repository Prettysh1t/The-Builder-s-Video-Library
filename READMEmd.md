# Fieldnote: The Builder’s Video Library

Fieldnote is a YouTube-style video discovery platform focused on entrepreneurship, business, money, investing, AI, productivity, communication, leadership, freelancing and high-income skills.

Instead of showing random entertainment content, Fieldnote helps ambitious learners discover high-value educational videos from YouTube and open them directly on YouTube.

The core philosophy:

> Less Entertainment. More Education. More Skills. More Money. More Opportunities.

---

## Project Idea

YouTube is full of useful business, entrepreneurship, finance and self-improvement content, but it is also mixed with entertainment, distractions, drama, gaming and random recommendations.

Fieldnote solves this by creating a focused discovery experience for people who want to:

- Start a business
- Learn money skills
- Understand investing and finance
- Discover online income opportunities
- Learn marketing and sales
- Build with AI and technology
- Improve communication and leadership
- Develop productivity and discipline
- Learn freelancing and career skills
- Find startup and founder lessons

The platform works like a curated YouTube homepage for ambitious people.

Users can browse educational videos by topic, search for learning content, save videos, favourite videos and revisit recently discovered videos. When they click a video, they are taken directly to the original YouTube video.

Fieldnote does not embed or play videos inside the website. It acts as a clean, focused discovery layer on top of YouTube.

---

## Product Vision

The goal of Fieldnote is to become a premium learning discovery platform where users can build their personal education feed.

The product is designed for people who want their screen time to produce real-world outcomes:

- Better business ideas
- Better financial decisions
- Better skills
- Better career opportunities
- Better productivity
- Better execution

Fieldnote is not a course platform. It is not a replacement for YouTube. It is a filtered, intentional discovery engine for valuable videos.

The user should feel like they are opening YouTube, but only for useful content.

---

## Core Philosophy

Fieldnote is built around one simple belief:

> The internet has enough entertainment. Ambitious people need better discovery for education, skills, money and opportunity.

The product encourages productive watching by:

- Removing unrelated entertainment
- Organising videos by practical categories
- Highlighting useful learning topics
- Saving videos for later
- Helping users revisit useful discoveries
- Making educational browsing feel modern and addictive in a positive way

The platform should feel premium, fast, focused and distraction-free.

---

## Main Features

### 1. YouTube-Style Homepage

The homepage is inspired by YouTube’s familiar interface but redesigned with a darker, more premium look.

It includes:

- Sticky top navigation
- Brand logo
- Search bar
- Theme toggle
- Profile/info button
- Sidebar navigation
- Category filter bar
- Responsive video grid
- Featured hero section
- Local user library

---

### 2. Curated Video Feed

The video feed displays educational videos related to:

- Entrepreneurship
- Startups
- Business ideas
- Making money online
- Investing
- Finance
- Marketing
- Sales
- Artificial intelligence
- Automation
- Productivity
- Leadership
- Communication
- Freelancing
- Career skills

Each video card includes:

- YouTube thumbnail
- Video title
- Channel name
- View count
- Duration
- Category label
- Watch Later button
- Favourite button

When the user clicks a video card, the original YouTube video opens directly on YouTube.

---

### 3. Search Functionality

Users can search the catalogue by:

- Video title
- Channel name
- Topic
- Skill
- Category
- Business keyword
- Creator name

Example searches:

- `AI business`
- `startup`
- `productivity`
- `business plan`
- `make money`
- `marketing`
- `entrepreneurship`

The current version searches through the local sample video catalogue.

In a production version, this can be connected to the YouTube Data API v3 to search real-time video results.

---

### 4. Category Filters

Fieldnote includes a horizontal filter bar for quick browsing.

Available filters include:

- All
- Entrepreneurship
- Business
- Make Money
- Investing
- Finance
- Marketing
- AI & Technology
- Skills
- Self Improvement
- Startups
- Productivity

Selecting a category updates the video feed instantly.

---

### 5. Sidebar Navigation

The sidebar provides deeper browsing categories.

Categories include:

1. Home
2. Entrepreneurship
3. Make Money Online
4. Business Ideas
5. Investing & Finance
6. Marketing & Sales
7. Personal Development
8. Technology & AI
9. Programming & Coding
10. Communication Skills
11. Productivity & Discipline
12. Leadership
13. Startups & Founders
14. Freelancing
15. Career & High-Income Skills

Library sections include:

- Watch Later
- Favourites
- Recently Discovered
- Daily Picks
- Founder Interviews
- Most Popular

---

### 6. Watch Later

Users can save videos to a Watch Later list.

This helps them create a learning queue without needing to immediately open every video.

The Watch Later list is stored locally in the user’s browser using local storage.

---

### 7. Favourites

Users can mark videos as favourites.

This is useful for saving high-value videos, business lessons, founder interviews or skill-based content they want to revisit.

Favourites are also stored locally in the browser.

---

### 8. Recently Discovered

When a user opens a video, Fieldnote remembers it in the Recently Discovered section.

This allows users to return to videos they clicked earlier.

This feature helps create a lightweight personal learning history.

---

### 9. Recommendation Logic

The current version includes a simple local recommendation system.

When a user interacts with certain topics, Fieldnote tracks their category preference locally.

For example, if a user often clicks or saves AI and startup videos, those categories receive a higher preference score.

The video feed can then prioritise videos related to the user’s preferred topics.

This creates a more personalised experience without requiring an account or backend database.

---

### 10. Dark and Light Mode

Fieldnote uses dark mode by default to create a premium, focused viewing experience.

Users can switch between:

- Dark mode
- Light mode

The selected theme is stored locally in the browser.

---

## Productivity Value

Fieldnote is designed to improve digital productivity by changing how users discover content.

Most video platforms are designed to maximise watch time. Fieldnote is designed to maximise useful learning time.

### How Fieldnote Improves Productivity

#### 1. Reduces Distraction

Users are not exposed to random entertainment, drama, shorts, gaming or viral content.

The feed is intentionally focused on practical education.

#### 2. Encourages Skill Development

The categories are built around skills that can improve a person’s career, income and decision-making.

Examples:

- Sales
- Marketing
- Coding
- Communication
- AI tools
- Business planning
- Investing basics
- Productivity systems

#### 3. Supports Intentional Learning

Instead of opening YouTube and getting distracted, users open Fieldnote with a clear purpose:

- Learn one useful business idea
- Watch one founder interview
- Study one money concept
- Learn one high-income skill
- Save one video for later

#### 4. Builds a Personal Learning Queue

The Watch Later and Favourite systems help users organise useful content instead of losing it.

#### 5. Saves Time

Users do not need to manually search through unrelated content. Fieldnote gives them a pre-filtered learning environment.

#### 6. Promotes Actionable Education

The product prioritises practical videos that can help users take action, not passive entertainment.

---

## Target Users

Fieldnote is built for:

- Students who want to learn business and money skills
- Aspiring entrepreneurs
- Startup founders
- Freelancers
- Creators
- Marketers
- Sales professionals
- People learning AI tools
- People interested in investing and finance
- Young professionals building high-income skills
- Anyone who wants to replace entertainment scrolling with productive learning

---

## Current Version

The current version is a working front-end prototype built as a single HTML file.

It includes:

- Fully responsive layout
- Sidebar navigation
- Search system
- Category filtering
- Video cards
- Clickable YouTube links
- Watch Later feature
- Favourite feature
- Recently Discovered feature
- Local recommendation logic
- Dark/light mode
- Local storage support
- Mobile navigation
- Data and privacy modal
- Sample-data mode

The current version uses a fixed catalogue of real YouTube video IDs and thumbnails.

It does not currently use the live YouTube Data API.

---

## Sample Data Mode

Because this version does not include backend API credentials, it runs in sample-data mode.

Sample-data mode means:

- The app uses a predefined list of real YouTube videos
- The video URLs are valid YouTube links
- Thumbnails are loaded from YouTube thumbnail URLs
- Search and filtering work on the local video catalogue
- Watch Later, Favourites and Recently Discovered work in the browser
- No private API key is exposed in the frontend

This allows the project to run safely without requiring a backend server.

---

## YouTube Behaviour

Fieldnote follows this behaviour:

- Videos are not embedded
- Videos do not play inside Fieldnote
- Clicking a video opens the original YouTube page
- Each video links to `https://www.youtube.com/watch?v=VIDEO_ID`
- YouTube thumbnails are loaded using the video ID
- The platform acts as a discovery layer, not a video hosting platform

---

## Tech Stack

The current prototype uses:

- HTML
- CSS
- JavaScript
- Local Storage
- YouTube thumbnail URLs
- Google Fonts

Suggested production stack:

- Frontend: React or Next.js
- Styling: Tailwind CSS
- Backend: Next.js API routes or Node.js
- Video data: YouTube Data API v3
- Database: Supabase
- Authentication: Supabase Auth
- Hosting: Vercel, Netlify or similar
- Analytics: Plausible, PostHog or Google Analytics
- Cron jobs: Vercel Cron or server scheduled jobs

---

## Project Structure

For the current single-file version:

```text
fieldnote/
├── index.html
└── README.md
```

For a future Next.js version:

```text
fieldnote/
├── app/
│   ├── page.tsx
│   ├── layout.tsx
│   ├── globals.css
│   └── api/
│       └── videos/
│           └── route.ts
├── components/
│   ├── Header.tsx
│   ├── Sidebar.tsx
│   ├── CategoryBar.tsx
│   ├── VideoCard.tsx
│   ├── VideoGrid.tsx
│   └── LibraryControls.tsx
├── lib/
│   ├── youtube.ts
│   ├── storage.ts
│   └── categories.ts
├── data/
│   └── sampleVideos.ts
├── public/
│   └── icons/
├── .env.local
├── package.json
└── README.md
```

---

## Installation

### Current HTML Version

No installation is required.

1. Download or clone the project.
2. Open `index.html` in a browser.
3. Use the app locally.

Example:

```bash
git clone https://github.com/your-username/fieldnote.git
cd fieldnote
open index.html
```

Or simply double-click `index.html`.

---

## Running the Project Locally

Because the current version is a static HTML file, it can be opened directly in the browser.

For a better local development experience, you can run a simple local server.

Using Python:

```bash
python -m http.server 3000
```

Then open:

```text
http://localhost:3000
```

Using Node.js:

```bash
npx serve .
```

---

## How to Use

1. Open the website.
2. Browse the homepage video feed.
3. Use the sidebar to select a topic.
4. Use the horizontal filter bar for quick categories.
5. Search for a topic, creator or skill.
6. Click a video card to open the video on YouTube.
7. Save useful videos to Watch Later.
8. Mark important videos as Favourites.
9. Revisit opened videos from Recently Discovered.
10. Switch between dark and light mode if needed.

---

## Connecting the YouTube Data API

The current prototype does not expose any API key in the frontend. This is intentional.

For a production version, YouTube Data API v3 should be connected through a secure backend.

### Required YouTube API Features

Use the YouTube Data API v3 to fetch:

- Video titles
- Video IDs
- Channel names
- Thumbnails
- View counts
- Upload dates
- Durations
- Channel profile images where available

### Recommended API Flow

1. Store the API key securely on the backend.
2. Use environment variables for credentials.
3. Create predefined search queries for each category.
4. Use `search.list` to discover videos.
5. Use `videos.list` to fetch statistics and durations.
6. Use `channels.list` to fetch channel details.
7. Cache approved results in a database.
8. Serve filtered video data to the frontend through your own API endpoint.

### Example Environment Variable

```bash
YOUTUBE_API_KEY=your_youtube_api_key_here
```

### Important Security Rule

Never place the YouTube API key directly inside frontend code.

API keys should be stored securely on the server using environment variables.

---

## Recommended Search Queries for Production

The production version can use curated search queries such as:

```text
entrepreneurship lessons
how to start a business
business ideas 2026
make money online skills
financial literacy for beginners
investing basics
startup founder interview
marketing strategy for small business
sales training for entrepreneurs
AI tools for business
business automation with AI
freelancing skills
personal branding strategy
productivity for entrepreneurs
communication skills for business
leadership skills
high income skills
```

These queries should be reviewed and tuned to avoid unrelated entertainment content.

---

## Database Ideas

A future version can use a database to store:

- Approved videos
- Categories
- User accounts
- Watch Later videos
- Favourite videos
- Recently watched videos
- User topic preferences
- Creator profiles
- Trending topic scores
- Admin-curated playlists

Example `videos` table:

```text
videos
├── id
├── youtube_video_id
├── title
├── channel_name
├── channel_id
├── thumbnail_url
├── duration
├── view_count
├── published_at
├── youtube_url
├── categories
├── tags
├── quality_score
├── created_at
└── updated_at
```

Example `user_saved_videos` table:

```text
user_saved_videos
├── id
├── user_id
├── video_id
├── saved_type
├── created_at
└── updated_at
```

---

## Authentication

Authentication is optional in the current version.

A future version can support sign-in using:

- Supabase Auth
- Google OAuth
- Email magic links

With authentication, users can sync their learning library across devices.

Without authentication, local storage can continue to support private, browser-only usage.

---

## User Data and Privacy

The current version stores data only in the user’s browser.

Stored local data may include:

- Watch Later video IDs
- Favourite video IDs
- Recently opened video IDs
- Topic preference scores
- Theme preference

The current version does not:

- Collect personal information
- Send user data to a backend
- Track video playback
- Store passwords
- Require sign-in

If authentication and backend storage are added later, the project should include a full privacy policy.

---

## Design Direction

Fieldnote uses a premium dark interface inspired by YouTube, but with a more focused and intentional learning feel.

Design principles:

- Dark mode first
- Minimal clutter
- Clear spacing
- Strong typography
- Responsive layout
- Subtle borders
- Smooth interactions
- Clear category structure
- Fast access to useful content

The interface should feel like:

- YouTube for builders
- A learning dashboard
- A business knowledge feed
- A personal education library

---

## Responsive Design

The project is designed to work across:

- Desktop
- Laptop
- Tablet
- Mobile

Responsive behaviour includes:

- Collapsible sidebar
- Flexible video grid
- Mobile-friendly search bar
- Stacked hero section on small screens
- Touch-friendly buttons
- Horizontal category scrolling

---

## Accessibility

The project includes basic accessibility improvements:

- Semantic HTML structure
- Search form with role
- Button labels
- Keyboard focus styles
- Accessible dialog
- Responsive layout
- Clear contrast between text and background

Future improvements can include:

- Better screen reader labels
- Skip-to-content link
- Reduced-motion preference
- Improved ARIA states
- Full keyboard navigation testing

---

## Performance Considerations

The current version is lightweight and fast because it uses:

- Static HTML
- Minimal JavaScript
- CSS without heavy frameworks
- Lazy-loaded thumbnails
- Local storage
- No frontend API calls

Future performance improvements:

- Cache YouTube API responses
- Use image optimisation
- Use pagination or infinite scrolling
- Preload critical fonts
- Add skeleton loading states
- Use server-side rendering for SEO pages
- Use edge caching for video catalogue responses

---

## SEO Opportunities

A production version can include SEO-friendly pages for:

- Entrepreneurship videos
- Business ideas videos
- Investing education videos
- AI tools for business
- Marketing and sales videos
- Productivity videos
- Founder interviews
- Freelancing skills
- High-income skills

Each page can include:

- SEO title
- Meta description
- Structured video data where compliant
- Internal links
- Category descriptions
- Curated video lists

Example page URL structure:

```text
/categories/entrepreneurship
/categories/make-money-online
/categories/investing-finance
/categories/ai-technology
/categories/productivity
/videos/startup-founder-interviews
```

---

## Future Features

Possible future features include:

- User accounts
- Cloud-synced Watch Later list
- Personalised recommendations
- AI-generated video summaries
- Skill-based learning paths
- Founder interview section
- Topic playlists
- Weekly learning plans
- Progress tracking
- Notes for each video
- Video quality scoring
- Admin dashboard for curation
- Creator pages
- Trending business videos
- Daily recommended videos
- Newsletter integration
- Chrome extension
- Mobile app

---

## Possible AI Features

Fieldnote can become more powerful by adding AI features such as:

- Summarising videos using transcripts
- Extracting key lessons
- Creating action steps from videos
- Grouping videos into learning paths
- Recommending videos based on user goals
- Detecting low-quality or clickbait videos
- Generating quizzes from videos
- Creating business idea boards from watched videos

Example user goal:

```text
I want to start a freelancing business in 30 days.
```

The app could recommend:

1. Freelancing basics
2. Skill selection
3. Portfolio building
4. Outreach and sales
5. Pricing
6. Client communication
7. Productivity systems

---

## Production Roadmap

### Phase 1: Frontend Prototype

Status: Complete

Includes:

- Static working website
- Search
- Category filtering
- Local storage
- Watch Later
- Favourites
- Recently Discovered
- Responsive design

### Phase 2: Real API Integration

Add:

- Backend API routes
- YouTube Data API v3
- Secure environment variables
- Cached video catalogue
- Real upload dates
- Real durations
- Real view counts
- Channel avatars

### Phase 3: User Accounts

Add:

- Authentication
- Cloud-saved Watch Later
- Cloud-saved Favourites
- User preferences
- Cross-device sync

### Phase 4: Personalisation

Add:

- Better recommendation engine
- Topic scoring
- Learning goals
- User onboarding
- Daily recommendations

### Phase 5: Learning System

Add:

- Learning paths
- Notes
- Progress tracking
- Video summaries
- Weekly plans
- Skill roadmaps

### Phase 6: Admin and Curation

Add:

- Admin dashboard
- Manual video approval
- Category management
- Quality scoring
- Featured video controls
- Creator management

---

## Quality Rules for Content

Fieldnote should prioritise videos that are:

- Educational
- Practical
- Actionable
- Relevant to business or skills
- Useful for career or income growth
- Clear and high-quality
- From credible creators or channels

Fieldnote should avoid videos that are:

- Pure entertainment
- Drama-based
- Misleading
- Scammy
- Overly clickbait
- Irrelevant to learning
- Low-quality or spammy
- Unrelated to business, money or skills

---

## Limitations of the Current Version

The current version has some limitations:

- It uses a fixed sample catalogue
- It does not fetch live YouTube results
- View counts are not automatically updated
- Upload dates are not included
- Channel profile images are not included
- User data is stored only in the browser
- No account system exists
- No backend database exists
- No admin panel exists

These limitations can be solved in the production version.

---

## Deployment

The current static version can be deployed on:

- GitHub Pages
- Netlify
- Vercel
- Cloudflare Pages

For static deployment:

1. Upload `index.html`
2. Upload `README.md`
3. Deploy as a static site

For a future Next.js version, deploy to Vercel or another Node-compatible hosting platform.

---

## Example Deployment Commands

Using Vercel:

```bash
npm install -g vercel
vercel
```

Using Netlify CLI:

```bash
npm install -g netlify-cli
netlify deploy
```

Using GitHub Pages:

```bash
git init
git add .
git commit -m "Initial Fieldnote project"
git branch -M main
git remote add origin https://github.com/your-username/fieldnote.git
git push -u origin main
```

Then enable GitHub Pages from the repository settings.

---

## Success Metrics

Possible product success metrics:

- Number of videos opened
- Number of videos saved
- Number of favourite videos
- Returning users
- Average session length
- Searches per user
- Category clicks
- Watch Later usage
- Daily active users
- Weekly active users
- Learning path completion in future versions

The most important product metric is not just watch time.

The better metric is:

> Useful learning actions per session.

Examples of useful learning actions:

- Saving a useful video
- Opening a relevant video
- Completing a learning path
- Taking notes
- Returning to a saved video
- Searching for a practical skill

---

## Brand Positioning

Fieldnote can be positioned as:

> A focused video discovery platform for people who want to build skills, businesses and financial opportunities.

Alternative positioning lines:

- YouTube for builders.
- A learning feed for ambitious people.
- Less entertainment. More education.
- Discover videos that improve your skills, income and thinking.
- A curated video library for business, money and self-improvement.

---

## Name Meaning

The name Fieldnote suggests practical learning from the field.

It feels useful, grounded and action-oriented.

A field note is not theory only. It is something observed, recorded and used.

That matches the goal of the product: collect useful lessons from entrepreneurs, creators, founders and experts, then help users turn those lessons into action.

---

## Contributing

Future contributors can help with:

- Improving the UI
- Adding new categories
- Connecting the YouTube API
- Building the backend
- Adding user accounts
- Improving recommendations
- Adding accessibility improvements
- Creating learning paths
- Testing responsiveness
- Improving performance
- Adding admin curation tools

Before contributing, make sure the project stays focused on its core purpose: useful educational video discovery.

---

## Development Principles

When developing Fieldnote, follow these principles:

1. Keep the interface focused.
2. Avoid unnecessary distractions.
3. Do not autoplay videos.
4. Do not embed videos unless the product direction changes.
5. Always open videos on YouTube.
6. Prioritise useful educational content.
7. Keep API keys secure.
8. Respect YouTube’s terms and branding rules.
9. Make the app fast on mobile.
10. Design for action, not endless scrolling.

---

## License

This project can be released under the MIT License.

Example:

```text
MIT License

Copyright (c) 2026 Fieldnote

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files, to deal in the Software
without restriction, including without limitation the rights to use, copy,
modify, merge, publish, distribute, sublicense and/or sell copies of the
Software, subject to the conditions of the MIT License.
```

Add the full MIT License text in a separate `LICENSE` file if the project is published publicly.

---

## Final Objective

The final goal of Fieldnote is to create a fully functional, premium video discovery platform for ambitious learners.

It should feel like opening a smarter version of YouTube where every recommendation has a purpose.

Users should come to Fieldnote when they want to:

- Learn business
- Learn money
- Learn skills
- Learn AI
- Learn productivity
- Learn from founders
- Build better opportunities

Fieldnote is built for people who want their time online to make them smarter, more skilled and more capable.

The mission is simple:

> Turn video discovery into productive learning.