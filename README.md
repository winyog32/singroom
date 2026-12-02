# SingRoom Karaoke

A free browser karaoke site in one file (`index.html`). No server, no database: songs, lyrics and recordings stay in the visitor's browser.

## Features
- Synced lyrics from `.lrc` files (line-timed or word-timed), word-by-word gold fill, countdown dots before each verse
- Singer queue with "Next singer", drag-and-drop a song + `.lrc` with the same name
- Vocal cut (centre-channel removal), tempo control, lyrics timing nudge
- Mic with reverb, level meter, optional monitoring
- Record your performance (music + mic) and download it
- Tap-to-sync: turn plain lyrics into an `.lrc` file
- Built-in original demo song generated in the browser
- Full-screen mode for a TV

## Host it free on GitHub Pages
1. Create a public repo, e.g. `singroom`, and upload `index.html` (and this README).
2. Repo → Settings → Pages → Source: "Deploy from a branch", branch `main`, folder `/ (root)` → Save.
3. After a minute the site is live at `https://<your-user>.github.io/singroom/`.

## Add a free domain

### Option A: DigitalPlat (yourname.dpdns.org / .us.kg / .qzz.io)
1. Register at https://dash.domain.digitalplat.org/ and claim a name.
2. Point its nameservers to a free Cloudflare account (add the domain as a site in Cloudflare, copy the two NS values into DigitalPlat).
3. In Cloudflare DNS add: `CNAME  @  <your-user>.github.io` (DNS only / grey cloud while GitHub issues the certificate).
4. In the repo: Settings → Pages → Custom domain → enter the domain → Save → tick "Enforce HTTPS" once available.

### Option B: is-a.dev (yourname.is-a.dev)
1. Fork https://github.com/is-a-dev/register and add `domains/yourname.json`:
```json
{
  "owner": { "username": "your-github-username" },
  "records": { "CNAME": "your-github-username.github.io" }
}
```
2. Open a pull request (write it yourself; they reject AI-generated PRs) and wait for the merge.
3. Set `yourname.is-a.dev` as the custom domain in the repo's Pages settings.

Note: is-a.dev expects a personal/developer site; check their rules before using it for a karaoke site. DigitalPlat has no such restriction.

## Alternative host: Cloudflare Pages
Cloudflare dashboard → Workers & Pages → Create → Pages → upload the folder. Free plan has unlimited bandwidth and lets you attach the free domain directly if its DNS is on Cloudflare.

## Microphone and recording
Browsers only allow the mic on `https://` sites, which both hosts give you automatically.
