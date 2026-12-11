Design Document: EchoDiary

Overview

I built EchoDiary to fix my problem with written journaling: taking time to sit down, find my journal, and write slower than my mind can process. By using an audio based design, the app handles the writing for me. This document breaks down how I created the AI code, organized the database, and created the website.

Technical Architecture

1. The AI Pipeline (Transcription to Analysis)
I broke down the process into multiple steps to make it more simple for me to code:

Transcription: I am using the OpenAI library and whisper: tiny model, function to create the transcription. I picked the tiny version specifically to keep things fast however I would prefer if it didn't have a automatic 60 second loggout phase.

Analysis: For the actual analysis, I used gpt-4o-mini. I chose this over other options mainly because it combined the cheapness while still being effective.

Data Extraction: I decided to use Structured Strings and Regular Expressions (Regex) in app.py because it resembled most what we did in previous PSETs, specifically finance. This was partly a learning exercise and partly because it makes the communication between the AI and the app easier for me to read and debug.

2. Database Design

I used SQLite for the database.

Users Table: Has Username, User_id, and Hashed Passwords.

Entries Table: This stores almost all the necessary information. It stores the transcript and the five things the AI outputs: title, summary, mood score, themes, and significant moment.

The two tables are linked by user_id so everyone's data stays private.

Date Indexing: I chose to index entries by entry_date instead of just a timestamp. This was to make the Weekly Navigation feature easier to code, allowing me to pull exactly seven days of data at a time.

3. Frontend and Visualization

Chart (required extensive external research due to my unfimiliarity with it)

Chart.js: I used Chart.js for the mood tracking. Initially I was getting many errors but I solved this by using Hidden HTML Data Attributes to hold the data without showing it.

Navigation State: The week scrolling feature uses a week_offset URL parameter to tell the system what week it is on.

4. File Management

Stateless Audio: Audio files are temporary. They get saved to a temporary folder, processed, and then immediately so the server doesn't get cluttered with heavy files.

Permanent Transcripts: Even though the data is in the database, I decided to save physical .txt files in a transcripts folder. I like this because it acts as a backup and makes it easy for a user to eventually see their journal as if it were a real journal if they ever want to move it somewhere else.

Final Comments

After this course I plan to continue to use this website. My future plans inclue:
- AI weekly overviews
- A visual journal with pages you may flip through so you can acutaly read it
- A Calendar tab so you can see it as a calendar
- Code clean-up and maximization
