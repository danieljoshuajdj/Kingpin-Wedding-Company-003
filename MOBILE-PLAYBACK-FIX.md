# Mobile Intro Playback Fix

Reusable notes from the Joshan & Ramisha invitation. Use this pattern whenever a page must start a muted intro video **and** background music from one tap on iOS Safari, Android Chrome, or an Instagram/WhatsApp in-app browser.

## Symptoms this fixes

- The intro video stays on its poster after tapping “Open invitation”.
- Music only starts after tapping the separate music button.
- Everything works on desktop, so the files and markup look fine.
- The problem appears on some phones but not others.

## Root causes found

1. **Reduce Motion skipped the whole intro.**
   The old handler started with:
   ```js
   if (reduced.matches || video.error) return finishOpening();
   ```
   before starting the music. iPhones with **Settings → Accessibility → Motion → Reduce Motion** enabled skipped both the video and the audio. This is a common setting and matches the “nothing plays until I tap the music button” report.

2. **Audio depended on video.**
   `audio.play()` ran after `video.play()` and was not inside `try/catch`. A synchronous video error aborted the handler before music started.

3. **The open action was bound to `click` only.**
   iOS WebKit treats `touchend` as the reliable media gesture. In-app WebViews can delay or drop the synthetic click on a `<button>`.

4. **The MP4 was H.264 High profile.**
   iOS Safari and some WebViews reject High profile for inline playback. The file is now **H.264 Main, level 4.0, yuv420p, faststart**.

5. **There was no recovery path.**
   A rejected `play()` promise left the intro stuck: no audio retry, no replay button, no automatic fallback.

## The pattern

### 1. Markup

```html
<video id="intro-video" muted playsinline webkit-playsinline x5-playsinline
       preload="metadata" poster="first-frame.webp">
  <source src="intro.mp4" type="video/mp4">
</video>

<audio id="music" src="music.mp3" preload="auto" loop></audio>
```

- `muted` + `playsinline` are required for inline video on iOS.
- Keep the video muted. Play music through a **separate** `<audio>` element.
- `preload="metadata"` avoids downloading the full video before the tap.
- Put the `moov` atom first with `-movflags +faststart`.

### 2. Start audio first, synchronously

```js
let musicWanted = false;

function startMusic() {
  if (!musicUrl) return;
  musicWanted = true;
  try {
    const attempt = audio.play();
    if (attempt && attempt.catch) attempt.catch(() => {});
  } catch {}
}
```

No `await`, no `setTimeout`, and no promise `.then()` before `play()`. The call must happen directly inside the trusted tap handler.

### 3. Open on `touchend` and `click`

```js
['touchend', 'click'].forEach(type =>
  gate.addEventListener(type, onGateGesture, { passive: true })
);

function onGateGesture(event) {
  if (opened || opening) return;
  if (event.target.closest('a, #music-control, #skip-film')) return;
  openInvitation();
}
```

- `touchend` is the event iOS trusts for media.
- `click` covers desktop and WebViews that only send click.
- The `opening` / `opened` flags prevent a double start.

### 4. Never let one media element block the other

```js
function openInvitation() {
  if (opened || opening) return;
  opening = true;

  startMusic(); // first, inside the gesture

  video.muted = true;
  video.defaultMuted = true;

  let attempt;
  try {
    attempt = video.play();
  } catch {
    return finishOpening(); // unsupported source: show the invitation
  }

  if (attempt && attempt.catch) {
    attempt.catch(() => {
      if (!opened) showRetry();
    });
  }
}
```

### 5. Do not skip a user-initiated intro for Reduce Motion

Use `prefers-reduced-motion` for decorative CSS animations only. An explicit tap is consent to play the intro.

### 6. Recovery layers

- **Next tap anywhere:** retry `audio.play()` if `musicWanted && audio.paused`.
- **`canplay`:** retry audio once enough data is buffered.
- **`visibilitychange` / `pageshow`:** resume audio and video after an app switch.
- **Video rejection:** show “Tap to replay animation”; retry uses the same gesture path.
- **10-second fallback:** if the video is still at 0 after a rejection, open the invitation automatically.
- **15-second no-progress guard:** open if `currentTime < 0.05` after the first attempt.
- Keep the music button as a manual play/pause control.

### 7. Encode for iOS

```bash
ffmpeg -i input.mp4 -c:v libx264 -profile:v main -level:v 4.0 \
  -pix_fmt yuv420p -preset slow -crf 23 -an \
  -movflags +faststart output.mp4
```

- Main or Baseline profile, `yuv420p`, faststart.
- Keep the clip short (3–5 seconds) and under roughly 2 MB.
- **Do not use a blob URL for the video on iOS WebKit.** In testing, WebKit rejected the blob with `MEDIA_ERR_SRC_NOT_SUPPORTED` while the same file played normally from the network. Serve the MP4 as a normal file.

### 8. Minimum working example

```html
<button id="open">Open invitation</button>
<video id="intro" muted playsinline webkit-playsinline preload="metadata" poster="poster.webp">
  <source src="intro.mp4" type="video/mp4">
</video>
<audio id="music" src="music.mp3" preload="auto" loop></audio>
<button id="retry" hidden>Tap to replay animation</button>
```

```js
const video = document.getElementById('intro');
const audio = document.getElementById('music');
const retry = document.getElementById('retry');
let opened = false, opening = false, musicWanted = false;

function startMusic() {
  musicWanted = true;
  try {
    const p = audio.play();
    if (p && p.catch) p.catch(() => {});
  } catch {}
}

function finish() {
  if (opened) return;
  opened = true;
  opening = false;
  video.pause();
  retry.hidden = true;
  if (musicWanted && audio.paused) {
    try { audio.play().catch(() => {}); } catch {}
  }
}

function open() {
  if (opened || opening) return;
  opening = true;
  retry.hidden = true;
  startMusic();
  video.muted = true;
  let p;
  try { p = video.play(); }
  catch { return finish(); }
  if (p && p.catch) p.catch(() => {
    if (!opened) {
      opening = false;
      retry.hidden = false;
      setTimeout(() => { if (!opened && video.currentTime < 0.05) finish(); }, 10000);
    }
  });
}

document.getElementById('open').addEventListener('touchend', open, { passive: true });
document.getElementById('open').addEventListener('click', open);
video.addEventListener('ended', finish);
retry.addEventListener('click', open);
retry.addEventListener('touchend', open, { passive: true });

// Retry music on the next tap if the first play was rejected.
document.addEventListener('touchend', () => {
  if (musicWanted && audio.paused && (opening || opened)) {
    try { audio.play().catch(() => {}); } catch {}
  }
}, true);
```

## Testing checklist

- iPhone Safari: first tap on the button starts video **and** music.
- iPhone with Reduce Motion enabled: same.
- Android Chrome: same.
- Instagram/WhatsApp in-app browser: same.
- Tap the gate background, not the button: same.
- Simulate `video.play()` rejection: music still starts, retry appears, retry works, auto-open after 10 seconds.
- Simulate `audio.play()` rejection: video still plays; the next tap starts music.
- 300 px and 390 px viewports: no horizontal overflow; date/venue visible; skip pill and music button do not overlap.

## Why it works

iOS grants media permission per trusted gesture. The tap handler must call `play()` synchronously, and the audio should be the first element started. `touchend` is the gesture WebKit honours. Once the audio element has been started by a gesture, later retries are far more likely to succeed; if not, the next tap retries. Keeping the video muted means its playback does not compete for the audio permission.
