# Vipin & Aiswarya Wedding Invitation

Static Vercel project. The wedding MP3 is served as a same-origin file at:
`/assets/wedding-song.mp3`

## Deploy to Vercel
1. Extract this ZIP.
2. Create a new GitHub repository, e.g. `vipin-aiswarya-invitation`.
3. Upload `index.html`, `vercel.json`, and the `assets` folder to the repository root.
4. In Vercel, choose **Add New → Project**, import that GitHub repository, and deploy.
5. No build command is needed. Use the project root as the Root Directory.
6. Open the deployed HTTPS URL on iPhone Safari and Android Chrome to test.

## Music behaviour
The invitation requests audio playback synchronously from the guest's tap on the VA seal.
Mobile browsers may still reject autoplay in some contexts; if so, the floating music control
or native player fallback lets the guest start playback with another tap.
WhatsApp's restricted HTML attachment viewer is not a reliable playback environment;
share the deployed HTTPS website URL in WhatsApp instead.
