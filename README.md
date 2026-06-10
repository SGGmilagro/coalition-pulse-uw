# Coalition Pulse — Underwriter Workspace

MGT-5605 A2 · Agentic AI prototype interface for the Aisha Khan underwriter persona.

To wire in the live agents, edit the `CONFIG` block at the top of `index.html`:

```js
const CONFIG = {
  copilotEmbedUrl: '',  // Rashad's Copilot Studio iframe src
  geminiShareUrl:  '',  // Google AI Studio share URL
};
```

Then push to GitHub — Vercel auto-deploys.
