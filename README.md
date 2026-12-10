# TrueVibe

TrueVibe is an AI-assisted matchmaking web app. This repository contains the initial MVP built in Firebase Studio with Next.js, React, and TypeScript.

## MVP features

- **Profiles and sign-in** — Sign up with email and password, verify your email, and edit your profile.
- **Personality interview** — Chat with an AI interviewer that generates a structured personality profile for matching.
- **Match discovery** — Review suggested matches and send connection requests.
- **Messaging** — Chat after a connection request is accepted.
- **Identity verification prototype** — Submit test images to try the AI-assisted verification flow.

## How it works

Next.js App Router serves the interface. Firebase Authentication handles accounts, and Cloud Firestore stores profile, match, request, and conversation data. Genkit calls Gemini 2.5 Flash for the personality interview, match suggestions, and the verification prototype.

- [Application routes](src/app)
- [Genkit flows](src/ai/flows)
- [Firestore rules](firestore.rules) and [Storage rules](storage.rules)

## Run locally

1. Use Node.js 20 or later. Clone this repository and run `npm ci` in its root directory.
2. Set up a Firebase test project. Enable email/password authentication, create a Firestore database and Storage bucket, and apply the repository's rules to the test project. Replace the web app configuration in `src/firebase/config.ts` with your test project's configuration, including its Storage bucket.
3. For the AI flows, use your own [Gemini API key](https://genkit.dev/docs/js/integrations/google-genai/?lang=js). In your local checkout, change the Google plugin initialization in `src/ai/genkit.ts` to `googleAI()` so it reads the key from the environment. Add the following entry to an untracked `.env.local` file:

   ```dotenv
   GEMINI_API_KEY=your_key_here
   ```

4. Run `npm run dev` and open [localhost:9002](http://localhost:9002).

Use test accounts and synthetic images when exploring the verification flow.
