# Mahak Jain — portfolio website

A static website with no build step: one `index.html` plus an `assets/` folder.

```
index.html
assets/
  Mahak_Jain_Resume.pdf
  img/    portrait + video poster frames (540×960 JPG)
  video/  six campaign films (H.264 MP4, 540×960, web-optimised)
```

## Deploy (free, about 5 minutes)

**Netlify (easiest):** go to app.netlify.com/drop and drag the whole unzipped folder onto the page. You get a live link straight away. Later you can add a custom domain (for example mahakjain.in) in Site settings → Domain management.

**GitHub Pages:** create a public repository, upload every file (keep the folder structure), then open Settings → Pages → Deploy from branch → `main` / root. The site goes live at `https://<username>.github.io/<repo>/`.

**Vercel:** vercel.com → Add New → Project → import the GitHub repository → Deploy. No settings to change.

Test locally: open a terminal in this folder, run `python3 -m http.server`, then visit http://localhost:8000. (Opening `index.html` by double-clicking also works, but videos may not play from some browsers' file:// mode.)

## Update the content

Everything you'll want to change is plain text in `index.html`:

| What | Where in index.html |
|---|---|
| Headline, intro, "Open to" roles | the `<header class="hero">` block |
| 30-second facts | `<section class="facts">` |
| Overview, industries, education | `<section id="overview">` |
| Expertise rows | `const EXP=[...]` in the script |
| Jobs | `const JOBS=[...]` |
| Case studies | `const CASES=[...]` — each has `own` (contribution + label), `dl` (brief rows) and optional `extra` |
| Contribution labels | `ind` = independently executed, `team` = with the team, `coord` = coordinated, `sup` = contributed to |
| Videos and captions | `const VIDS={...}` — the key must match the file names in `assets/img` and `assets/video` |
| Calendar data | `const PSL=[...]`, `JOURNEY`, `MAY`, `JUN` |
| Value points, tools, certifications | `VALS`, `TOOLS`, `CERTS` |
| Email / LinkedIn / phone | `<section id="contact">` |

**Replace the resume:** save the new PDF as `assets/Mahak_Jain_Resume.pdf` (same name) and redeploy.

**Add a video:** compress it first so the page stays fast:

```
ffmpeg -i new.mp4 -vf scale=540:960 -c:v libx264 -preset veryfast -crf 27 -c:a aac -b:a 96k -movflags +faststart assets/video/my-new-film.mp4
ffmpeg -ss 3 -i new.mp4 -frames:v 1 -vf scale=540:960 -q:v 5 assets/img/my-new-film.jpg
```

then add `'my-new-film':{t:'Title',ev:'Campaign',dur:'0:20',mine:'What I did.'}` to `VIDS`.

**Add outcome numbers:** if you get read rates, footfall or redemption figures you're allowed to share, add them to the matching case study as an `['Outcome','…']` row in its `dl` list. Only add numbers you can show on request.

## Maintenance

- Check every 3–6 months that the LinkedIn link and email still work.
- Keep the total video size under ~40 MB so the site loads quickly on mobile.
- Before sharing publicly, make sure Phoenix Palladium is comfortable with its campaign films appearing in your portfolio.
