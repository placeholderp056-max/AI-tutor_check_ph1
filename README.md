# IRB Tutor

A tutor for Basel IRB credit risk modelling (IIT Patna AIML capstone, Project 1).

Features: Learn, Practice, Quiz, Ask a doubt, three levels, answer grading with hints, progress summary and next-lesson recommendation.

## Architecture
    Learner -> Web page (index.html) -> /api/tutor (api/tutor.js) -> Gemini API
                     |                          |
          progress in the browser      system prompt + topic notes (syllabus.json)

Quiz answers are marked in code. Written answers are graded by the model.

## Deploy (free)
1. Get an API key at https://aistudio.google.com (keep billing off).
2. Create a GitHub repository. Upload index.html, syllabus.json, README.md and the api folder, keeping api/tutor.js inside it.
3. At https://vercel.com choose Add New > Project and import the repository. Framework preset: Other.
4. Add the environment variable GEMINI_API_KEY, then Deploy.
5. Open the URL and try all modes.

Never put the key in index.html or commit it to GitHub. If you add the variable after deploying, redeploy.

The default model is gemini-3.8-flash, with gemini-3.5-flash-lite as fallback. Set GEMINI_MODEL to change the first one.
The public URL has no login or rate limit, so others can use up your free quota.

## Changing the subject
Edit syllabus.json for topics and notes. Also change the tutor description in api/tutor.js.

## Prompts (for the submission report)
- Build request: "I want to go ahead with the AI Tutor project, please build me one" (with the guidelines PDF).
- System prompt: see systemPrompt() in api/tutor.js.
- Mode prompts (learn, question, evaluate, quiz, recommend): see userPrompt() in the same file.
- Level instructions: see LEVELS.
