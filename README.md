# Still Point

A small calming tool by EverydayOS, sold as self-care (not treatment). First open shows a notice the buyer must tick: self-care not treatment, Tele-MANAS 14416 and 112 for help, and notes saved only on this phone. The footer has a "Delete all my notes" button.

Shop version branch. Khushboo's own Still Point stays on `main`.

Originally: a small calming tool. Pick what you're feeling (overwhelmed, anxious, afraid, angry, annoyed, impatient, betrayed, disappointed, jealous, small, unfocused, not enough, tired, bored, sad, lonely) or the good states: enjoying the present and staying focused and get a guided breathing pattern, a short movement and a simple mind reset.

Hard feelings also have an Untangle step: stuck point, core belief, where it may come from, a kinder new belief, tiny efforts and places to use it.

Plain HTML, no build step. Installable on phones and works offline after the first visit.

Hosted on Cloudflare Workers as static assets. The site lives in `public/`; `wrangler.jsonc` tells Cloudflare to serve that folder. Deploy command: `npx wrangler deploy`.
