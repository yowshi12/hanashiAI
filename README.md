

<h1 align="center">
   <img src="app/assets/images/Hana-logo.png" width="40" alt="HanashiAI logo"> HanashiAI
</h1>

<p align="center">
  <b>Practice Japanese for real.</b> Pick a shop near you, rehearse the conversation with an AI shop assistant, then go in, record the real conversation, and get feedback.
</p>

<p align="center">
  <a href="https://taolao-256f8c6d4b86.herokuapp.com/">Live app</a> · Le Wagon Tokyo, batch #2358 (final project)
</p>

<p align="center">
  <img src="app/assets/images/img1.png" width="180" alt="Home page">
  <img src="app/assets/images/img2.png" width="180" alt="Mission page">
  <img src="app/assets/images/img3.png" width="180" alt="AI practice chat">
  <img src="app/assets/images/img4.png" width="180" alt="Recording the real visit">
  <img src="app/assets/img5.png" width="180" alt="AI feedback">
</p>

## How it works

1. **Get ready**: choose a café or shop on the map and pick the phrases you want to use. Then practise with an AI shop assistant that speaks Japanese.
2. **Listen**: at the real shop, tap record and have the conversation.
3. **Feedback**: the AI listens to your recording and tells you what went well, what to try next time, and which phrases to study.

Phrases you save become flashcards with spaced repetition.

<<<<<<< HEAD
## My contributions
=======
## My contribute
>>>>>>> b06ec31c98b7810eba5f280c8a75980f2713d5d0

- **Place page**: the shop page with its photo, and spoken audio for every phrase.
- **AI practice chat**: the chat page with an AI shop assistant (OpenAI, background jobs and Turbo Streams), with romaji and auto-scroll.
- **Answering the AI**: tap a suggested phrase, type in English, or speak into the mic (Japanese or English).
- **Phrases**: adding chat lines to your mission with automatic translation, deleting phrases, and keeping the AI on topic for each shop.
- **Front end and mobile**: styling with SCSS and Bootstrap, the waving mascot, and making the app installable on phones (PWA).

## Tech stack

Ruby on Rails 8 · PostgreSQL · JavaScript (Stimulus, Turbo) · HTML · SCSS / Bootstrap · OpenAI API · Gemini text-to-speech · Google Maps API · Solid Queue (background jobs) · Heroku

## Run it locally

Needs Ruby 3.3.5 and PostgreSQL.

```bash
git clone git@github.com:yowshi12/hanashiAI.git
cd hanashiAI
bundle install
rails db:create db:migrate db:seed
rails s
```

Create a `.env` file with your own API keys:

```
OPENAI_API_KEY=...
GEMINI_API_KEY=...
API_KEY=...
GOOGLE_API_BROWSER_KEY=...
```
