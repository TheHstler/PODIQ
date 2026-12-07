# PodPlayer 🎙️

A full-stack podcast web application that lets you search, load and listen 
to any podcast — with AI-powered transcripts, knowledge insights, 
smart chapter markers and note-taking built in.

---

## What PodPlayer Does

- Search any podcast by name or paste an RSS feed URL directly
- Browse and play episodes from any podcast in the world
- AI-generated transcripts with real timestamps (click any line to jump there)
- Knowledge Timeline — coloured dots on a progress bar showing where 
  people, books, films and places are mentioned
- Click any dot to get a description and links to Wikipedia, IMDb or Amazon
- Bookmark moments during listening
- Take and save personal notes per episode
- AI-generated chapter markers so you can skip to the interesting parts
- Speaker identification — transcript shows who is speaking

---

## Requirements

Before you start, make sure you have these installed:

- **Node.js** (version 18 or higher) — download from nodejs.org
- **npm** — comes with Node.js automatically
- A modern web browser (Chrome or Firefox recommended)

---

## API Keys You Will Need

PodPlayer uses four external APIs. You will need to sign up for each:

| Service | What it does | Cost |
|---|---|---|
| **Taddy** | Podcast search and transcripts | Free (500 requests/month) |
| **AssemblyAI** | AI audio transcription | Free tier available |
| **Anthropic Claude** | AI insights and chapter generation | Pay as you go (~£0.01 per episode) |

Sign up links:
- Taddy: https://taddy.org/developers
- AssemblyAI: https://www.assemblyai.com
- Anthropic: https://console.anthropic.com

---

## Installation

### Step 1 — Download the project

Either clone it with Git or download the ZIP file and unzip it.

If using Git, open your terminal and run:
```
git clone https://github.com/yourusername/podcast-app.git
cd podcast-app/podcast-app
```

---

### Step 2 — Install frontend dependencies

In your terminal, make sure you are inside the main podcast-app folder, then run:

```
npm install
```

Wait for it to finish — this installs all the React packages.

---

### Step 3 — Install backend dependencies

Now move into the server folder:

```
cd server
npm install
```

---

### Step 4 — Set up your API keys

Inside the server folder, create a file called `.env` — note the dot at the start.

On Mac/Linux:
```
touch .env
```

On Windows (PowerShell):
```
New-Item .env
```

Open the `.env` file and paste this in, replacing each value with your 
actual API keys:

```
TADDY_USER_ID=your_taddy_user_id_here
TADDY_API_KEY=your_taddy_api_key_here
ASSEMBLYAI_API_KEY=your_assemblyai_key_here
ANTHROPIC_API_KEY=your_anthropic_key_here
```

Save the file.

---

### Step 5 — Start the backend server

Make sure you are in the server folder, then run:

```
node index.js
```

You should see:
```
✅ PodPlayer backend running at http://localhost:3001
   Taddy API: YES ✅
   AssemblyAI: YES ✅
   Anthropic: YES ✅
```

If any show NO ❌ — check your .env file and make sure the key is correct.

Keep this terminal window open and running.

---

### Step 6 — Start the React frontend

Open a second terminal window. Navigate to the main podcast-app folder 
(not the server folder) and run:

```
npm start
```

Your browser should automatically open at:
```
http://localhost:3000
```

If it doesn't open automatically, open your browser and go to that address manually.

---

## How to Use PodPlayer

### Finding a podcast

You have two options on the homepage:

**Option 1 — Search by name**
Type any podcast name into the search bar and press Enter or click Search.
A dropdown will appear with matching results. Click any result to load it.

**Option 2 — Paste an RSS URL**
If you know the RSS feed URL of a podcast, paste it into the second input 
and click Load. Every podcast in the world has an RSS URL — you can usually 
find it on the podcast's website.

Example RSS URLs to try:
```
https://feeds.megaphone.fm/darknetdiaries
https://feeds.simplecast.com/54nAGcIl
https://feeds.simplecast.com/Y8lFbOT4
```

You can also click any of the Featured Podcasts tiles on the homepage.

---

### Listening to an episode

1. Click any podcast from the homepage or search results
2. You will see a list of all episodes — click the play button on any episode
3. The player page will open with the episode artwork and controls
4. Use the play/pause button, or rewind/fast forward by 10 seconds

---

### AI Transcript

When you open an episode the transcript generates automatically in the background.
This takes about 1-2 minutes depending on the episode.

While it generates you will see a pulsing indicator at the top.

Once ready:
- Click the **Transcript** tab to see the full transcript
- Click any line to jump the audio to that exact moment
- Click the bookmark icon on any line to save it as a marked moment

---

### Knowledge Timeline

Once the transcript is ready, AI insights are generated automatically.
These appear as coloured dots on a timeline bar above the tabs.

Dot colours:
- Purple — person
- Orange — book
- Red — film or TV show
- Green — place
- Blue — company
- Dark purple — concept

Click any dot to:
- Jump the audio to when that thing is mentioned
- See a description card in the Key Insights tab
- Open Wikipedia, search IMDb or find on Amazon

---

### Key Insights tab

Shows all the entities detected in the episode — people, books, films, 
places and more. Click any card to jump to where it was mentioned in the audio.

Click **Regenerate** to create fresh insights at any time.

---

### My Notes tab

Type anything in the notes area — your thoughts, key points, follow-up 
things to look up. Click **Save Notes** to keep them. Click **Clear** to 
start fresh.

---

## Troubleshooting

**The app won't load / blank white screen**
Make sure both terminals are running — the backend (node index.js) and 
the frontend (npm start).

**Search returns no results**
Check your Taddy API key in the .env file. Make sure there are no spaces 
around the equals sign.

**Transcript fails to generate**
Check your AssemblyAI API key. Make sure you have credit on your account. 
The episode audio URL must be publicly accessible.

**Insights show empty / no dots on timeline**
Check your Anthropic API key and make sure you have billing set up at 
console.anthropic.com. At least £2-3 credit is enough for many episodes.

**Port already in use error**
Something else is using port 3000 or 3001. Either close the other app or 
restart your computer and try again.

---

## Project Structure

```
podcast-app/
├── src/
│   ├── pages/
│   │   ├── EpisodeList.jsx    — Homepage
│   │   ├── RSSPage.jsx        — Episode list
│   │   └── PlayerPage.jsx     — Podcast player
│   ├── utils/
│   │   └── rssParser.js       — Connects frontend to backend
│   ├── data/
│   │   └── episodes.js        — Sample episodes
│   └── App.js                 — Routing
└── server/
    ├── index.js               — Express backend
    ├── .env                   — Your API keys (never share this)
    └── package.json
```

---

## Built With

- React — frontend UI
- React Router — page navigation
- Express — backend server
- AssemblyAI — audio transcription
- Anthropic Claude — AI insights and chapters
- Taddy API — podcast search and data
- Wikipedia REST API — entity information

---

## Notes

- The transcript is a preview of the first 3 minutes of each episode
- Taddy has a limit of 500 API requests per month on the free plan
- Anthropic charges per token — roughly £0.01 per episode for insights
- Your API keys should never be shared or committed to GitHub

---

## License

Built as a final year computing dissertation project.
