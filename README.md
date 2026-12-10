# TrueVibe

TrueVibe is an AI-assisted matchmaking web app. This repository contains the initial MVP built in Firebase Studio with Next.js, React, and TypeScript.

**[Open TrueVibe Production](https://studio-kohl-theta-54.vercel.app)**

## MVP features

- **Profiles and sign-in** — Sign up with email and password, verify your email, and edit your profile.
- **Personality interview** — Chat with an AI interviewer that generates a structured personality profile for matching.
- **Match discovery** — Review suggested matches and send connection requests.
- **Messaging** — Chat after a connection request is accepted and you've verified your email and identity.
- **Identity verification prototype** — Submit test images to try the AI-assisted verification flow.

## How it works

Next.js App Router serves the interface. Firebase Authentication handles accounts, and Cloud Firestore stores profile, match, request, and conversation data. Genkit calls Gemini 2.5 Flash for the personality interview, match suggestions, and the verification prototype.

- [Application routes](src/app)
- [Genkit flows](src/ai/flows)
- [Firestore rules](firestore.rules), [Firestore indexes](firestore.indexes.json), and [Storage rules](storage.rules)

## Run locally

1. Use Node.js 20 or later. Clone this repository and run `npm ci` in its root directory.
2. Set up a Firebase test project. Enable email/password authentication, create a Firestore database and Storage bucket, [deploy Firestore](#deploy-firestore), and apply the repository's Storage rules. Replace the web app configuration in `src/firebase/config.ts` with your test project's configuration, including its Storage bucket.
3. For the AI flows, use your own [Gemini API key](https://genkit.dev/docs/js/integrations/google-genai/?lang=js). Add it to the server environment. For local development, use the following entry in an untracked `.env.local` file:

   ```dotenv
   GEMINI_API_KEY=your_key_here
   ```

4. Run `npm run dev` and open [localhost:9002](http://localhost:9002).

Use test accounts and synthetic images when exploring the verification flow.

## Deploy Firestore

Install the [Firebase CLI](https://firebase.google.com/docs/cli) and sign in with `firebase login`. From the repository root, replace `YOUR_PROJECT_ID` with the exact Firebase project ID you intend to update.

```sh
firebase deploy --only "firestore:rules,firestore:indexes" --project YOUR_PROJECT_ID --non-interactive
firebase firestore:indexes --project YOUR_PROJECT_ID --pretty
```

Wait for the `conversations` and `bot_chats` composite indexes to show `READY`. They support the messaging inbox and AI interview history, respectively. The command omits `--force` so existing indexes that aren't declared in this repository are retained.

## Production smoke test

Verified on 10 December 2026 with two temporary accounts and synthetic data.

- A verified free-tier account accepted a connection request and opened the new conversation.
- The account sent a message from the web app. Firestore showed the request as accepted and the message saved to the correct conversation.
- Bot Chat History loaded two seeded interview entries and displayed the newest entry first.

The temporary accounts and test data were removed after verification.
