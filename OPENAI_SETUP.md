# OpenAI API Setup Instructions

## Step 1: Add Your API Key

1. Open the `.env.local` file in the root directory
2. Add your OpenAI API key after the `=` sign:
   ```
   OPENAI_API_KEY=sk-your-actual-api-key-here
   ```

## Step 2: Get Your API Key (if you don't have one)

1. Visit https://platform.openai.com/api-keys
2. Sign up or log in to your OpenAI account
3. Click "Create new secret key"
4. Copy the key and paste it in `.env.local`

## Step 3: Restart the Development Server

After adding your API key, restart the server:
```bash
npm run dev
```

## Features with OpenAI Integration

### 1. Mock Test Page (`/mocktest`)
- Generate custom test questions on any topic
- Select difficulty level (Easy, Medium, Hard)
- AI generates 5 relevant questions with multiple choice answers

### 2. Dream Company Page (`/companies`)
- Click "🤖 Get AI Insights" on any selected company
- Get detailed insights about:
  - Company culture and work environment
  - Key skills and technologies
  - Interview tips
  - Growth opportunities
  - What makes candidates stand out

### 3. Required Skills Page (`/skills`)
- Click "🤖 Get AI Recommendations" button
- Get personalized skill recommendations based on:
  - Your selected companies
  - Your academic stream
  - Your interests
  - Your career type (Core/Passion)

## Note

The app will work without an API key but will use sample/fallback data. For full AI functionality, add your API key to `.env.local`.

