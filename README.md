# AI FITYSTYLE

**Discover Your Style. Wear Your Confidence.**

AI FITYSTYLE is a consent-first personal AI fashion stylist, color analysis atelier, and virtual try-on evaluation platform for men's, women's, and unisex Western and Indian wardrobes. All garment catalogs and outfit pairings are strictly for fashion inspiration and styling guidance—no e-commerce, cart, or purchasing features are included.

## Features
- **Authentication & Private Storage**: Firebase Authentication (Google Sign-In + Email/Password & password reset) and owner-isolated Firestore collections (`users`, `user_profiles`, `user_photos`, `face_analyses`, `body_analyses`, `skin_analyses`, `saved_outfits`, `virtual_tryon_jobs`, `chat_conversations`).
- **11-Step Onboarding Wizard**: Photo upload with local resolution/exposure checks and CIELAB K-Means skin-region sampling, height (`cm` / `ft_in`), body type reference, skin tone & undertone, 20 fashion aesthetics, 13 clothing fits, Western & Indian categories, spectacles, accessories, footwear, and 15 occasions.
- **Gemini Multimodal Analysis & Styling (`gemini-4-hydrogen`)**:
  - Face shape & eyewear/hairstyle estimates with confidence and lighting notes
  - Full-body silhouette proportion & fit suggestions (never claiming exact measurements)
  - Skin tone, undertone, and 10-category personal color palette with manual override
  - Complete Western & Indian outfit generator, comparison, and saving
  - AI Stylist multi-turn chat grounded in user profile & analyses
- **Virtual Try-On Studio**: Real job queue (`queued`, `processing`, `completed`, `failed`, `cancelled`), explicit category support gating (flagging complex multi-layer Indian drapes like sarees/lehengas as unsupported), Gemini silhouette compatibility evaluation, and optional external VTON GPU worker dispatch via `VTON_PROVIDER_URL`.

## Environment Variables
See `.env.example`:
- `GEMINI_API_KEY`: Server-side Gemini API key (configured via Secrets panel).
- `VTON_PROVIDER_URL` / `VTON_API_KEY`: Optional external GPU worker endpoint (e.g., FastAPI running IDM-VTON / FASHN VTON) for photorealistic pixel-level garment warping.

## Scripts
- `npm run dev` — Starts the Express + Vite full-stack server on port `3000`.
- `npm run build` — Builds the Vite client bundle into `dist/`.
- `npm run lint` — Runs TypeScript type-checking (`tsc --noEmit`).
- `npx eslint firestore.rules` — Validates `firestore.rules` with `@firebase/eslint-plugin-security-rules`.
