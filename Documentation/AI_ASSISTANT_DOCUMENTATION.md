# Gemini AI Assistant Documentation

## Implementation
- **Endpoint:** `POST /api/ai/assistant` (`server/src/module/ai/ai.controller.js`)
- **SDK:** `@google/genai` (`GoogleGenAI`, model `gemini-3.5-flash-lite`) — runs **exclusively on Express**.
- **Database Grounding:** Before calling Gemini, the backend parses budget, location, and keywords from the user prompt and queries `listings` (`status: 'approved'`) and `categories` (`isActive: true`) in MongoDB.
- **Privacy & Accuracy:** Only public listing fields (`id`, `title`, `price`, `condition`, `location`, `description`) are sent to Gemini; zero private user data is included. When `GEMINI_API_KEY` is not configured, the endpoint returns a safe `database_fallback` response with matching database listings.
