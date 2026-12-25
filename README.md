# TwinMind · Live meeting copilot

“We can ship on Friday if the migration is reversible.” A useful question in that moment might be *Who owns the rollback decision?* A minute later, the team may need to know exactly what they agreed to.

I built this assignment around those two moments. A live panel suggests questions and talking points as the conversation unfolds. A separate chat lets you examine a suggestion or ask about an earlier decision. Both draw on the same rolling transcript, with a different amount of context for each task.

[Open the demo](https://twinmind-assignment-namo507-20260416.netlify.app) · [Trace the UI flow](app/page.tsx) · [Read the prompts](lib/prompts.ts)

## Try a short meeting

Use a browser with microphone access and a [Groq API key](https://console.groq.com/keys). To run your own copy, install Node.js and npm. The [package](package.json) declares Node.js 18.17 or later, and the deployment configurations use Node.js 20.

```sh
git clone https://github.com/namo507/live-meeting-copilot.git
cd live-meeting-copilot
npm ci
npm run dev
```

Open [localhost:3000](http://localhost:3000). The first visit opens **Settings**. Enter your key there. The app reads the key at runtime and requires no server environment variable.

> [!NOTE]
> Use a deployment you trust. The browser saves the API key in local storage and sends it to the app's server with each model request. The server forwards audio or text to Groq. Get permission from everyone involved before recording. A solo example works well for the first run.

1. Click **Start** and say the migration example above. Add “Maya will test the rollback on Thursday. The release owner is still undecided.”
2. Click **Refresh**. During recording, this closes the active clip and waits for transcription before requesting suggestions. Check the transcript for the name and date.
3. Click a card to expand it in chat. Then type *Who agreed to test the rollback, and who owns the release?* A grounded answer should distinguish Maya's task from the open decision.
4. Click **Stop**, wait for the final transcript line and select **Export**. The [JSON export](lib/exportSession.ts) contains timestamped transcript lines, combined text, card batches, chat and counts. Review it before sharing.

## How the three panels stay in sync

```mermaid
flowchart TD
    A["Browser microphone"] --> B["MediaRecorder · independent clips"]
    B --> C["Transcription route · Whisper large v3"]
    C --> D["Zustand · timestamped transcript"]
    D --> E["Suggestion route · recent text and prior titles"]
    E --> F["Up to three validated cards"]
    F -->|Click| G["Chat route · stream a detailed answer"]
    D -->|Longer context| G
    H["Typed question and chat history"] --> G
    G --> I["Chat panel"]
```

The Next.js 14 App Router hosts three routes. React renders the panels, TypeScript defines the [session types](lib/types.ts), and [Zustand](store/useCopilotStore.ts) lets each panel subscribe to the state it uses. The [Groq client](lib/groq.ts) selects `whisper-large-v3` for speech and `openai/gpt-oss-120b` for text.

| Route | Input and output | Design decision |
| --- | --- | --- |
| [Transcribe](app/api/transcribe/route.ts) | Multipart audio → text, language and duration | The [recorder](hooks/useAudioRecorder.ts) stops and restarts to make each clip independently decodable. A short gap is possible at boundaries. |
| [Suggest](app/api/suggest/route.ts) | Latest 2,200 transcript characters and up to 12 recent titles → JSON | The [suggestion hook](hooks/useSuggestionEngine.ts) waits for 40 characters and skips overlapping requests. It keeps up to three cards with recognized types and nonempty titles and content. |
| [Chat](app/api/chat/route.ts) | Up to 20,000 transcript characters by default, plus chat history and the question or card → text stream | The Edge handler extracts content from Groq's server-sent events. The [chat hook](hooks/useChatEngine.ts) appends each fragment to the active reply and cancels the prior browser request when a new one starts. |

**Timing matters.** Audio rotation and suggestion generation each default to 30 seconds. They run on separate timers, so the first suggestion check may happen before Whisper returns a transcript. Refresh is useful when a decision cannot wait for the next tick.

**Context has a cost.** The short window keeps suggestions focused on recent speech. Card expansion and free-form chat have independently adjustable windows. Older details can fall out of either window, and fact-check cards are model suggestions without an external source lookup. Verify consequential details against the transcript.

## Settings, checks and deployment

- Adjust timing, context sizes and all three prompts in [Settings](components/SettingsModal.tsx). If an edited suggestion prompt stops producing valid JSON, use **Reset prompts**.
- **Reset** clears the meeting. The API key and settings survive reloads in `twinmind-settings-v1`. Clear the key separately in Settings. The session itself lives in memory until export, reset or reload.
- Run `npm run typecheck`, `npm run lint` and `npm run build` before deployment. Use `npm start` for the production build.
- Use a host with HTTPS, server routes and response streaming. The repository includes [Vercel](vercel.json), [Netlify](netlify.toml) and [Replit](.replit) configurations. For microphone errors, check site permissions and the HTTPS or localhost origin. For a 401 response, check the key in Settings.

Assignment submission · MIT
