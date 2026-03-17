# OmniGemini Collaborative Hub

A powerful, multi-modal collaborative workspace leveraging the full Gemini suite for advanced AI interactions. This hub integrates image creation, video animation, real-time voice, map grounding, and high-performance analysis into a single, cohesive interface.

## 🚀 Features

- **Study Hub**: Collaborative workspace for group analysis and material sharing.
- **Image Studio**: Generate 4K images and edit existing ones using `gemini-3.1-flash-image-preview`.
- **Veo Animator**: Transform photos into cinematic videos using the `veo-3.1-fast-generate-preview` model.
- **Live Voice**: Natural, real-time voice conversations powered by the Gemini Native Audio API (`gemini-2.5-flash-native-audio-preview-09-2025`).
- **Analysis Hub**: Deconstruct images and videos to extract key insights and context.
- **Maps Explorer**: Location-aware grounding for travel and local exploration using Google Maps integration.
- **Fast Assistant**: Ultra low-latency responses for quick tasks using `gemini-3-flash-preview`.
- **Speech Synth**: Natural-sounding text-to-speech with multi-speaker capabilities (`gemini-2.5-flash-preview-tts`).

## 🛠️ Tech Stack

- **Frontend**: React 19, TypeScript, Tailwind CSS
- **Icons**: Lucide React
- **AI SDK**: `@google/genai`
- **Build Tool**: Vite

## ⚙️ Setup & Installation

### Prerequisites

- Node.js installed
- A Gemini API Key from [Google AI Studio](https://aistudio.google.com/)

### Environment Variables

Create a `.env` file in the root directory and add your API key:

```env
GEMINI_API_KEY=your_api_key_here
```

### Installation

1. Install dependencies:
   ```bash
   npm install
   ```

2. Start the development server:
   ```bash
   npm run dev
   ```

3. Open your browser and navigate to `http://localhost:3000`.

## 📂 Project Structure

- `/src/components`: Individual modules for each AI feature.
- `/src/services`: Gemini API integration logic.
- `/src/App.tsx`: Main application layout and navigation.
- `/src/types.ts`: Shared TypeScript definitions.

## 🛡️ Permissions

The application requires the following browser permissions for full functionality:
- **Camera**: For visual analysis and video features.
- **Microphone**: For Live Voice and speech features.
- **Geolocation**: For Maps Explorer grounding.

---
*Built with Google AI Studio Build.*
