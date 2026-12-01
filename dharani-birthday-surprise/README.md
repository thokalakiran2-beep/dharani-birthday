# Dharani's Birthday Surprise 💗

A mobile-first birthday surprise website inspired by the supplied reference video. It includes:
- Gift reveal screen
- Blooming wishes screen
- Interactive birthday cake and candle effect
- Four pop-to-reveal balloon wishes
- Voice recording (requires microphone permission and HTTPS or localhost)
- Photo uploads for a temporary memory gallery
- Final birthday letter and replay
- Optional background music/audio upload

## Run locally
1. Extract this ZIP.
2. Open the folder in VS Code.
3. Use the VS Code Live Server extension and open `index.html`.
   - Microphone recording works on `localhost` or a secure HTTPS website.
4. Tap **Music off** and choose an audio file to add background music. Browser autoplay is intentionally avoided.

## Add your photos and audio
- Use **Add your photos** on the Memories screen to preview your sister's pictures.
- Use **Upload audio** on the voice screen to add a recorded birthday message or song.
- These previews use browser object URLs and are not permanently uploaded. For a shareable public site, put media files in the project (for example `assets/photos/`) and reference them in the HTML, or use a storage service.

## Publish and share
Upload the extracted folder to Netlify Drop (https://app.netlify.com/drop) or deploy it with GitHub Pages. Share the published HTTPS link with your sister.

## Personalize
Edit the wishes and final letter in `index.html`. Change colours and layout in `style.css`.
