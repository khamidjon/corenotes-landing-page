# CoreNotes — Product Context

## Overview
CoreNotes is an AI-powered mobile app that helps students extract structured study materials from textbook pages. Snap a photo, and the app turns it into organized notes, flashcards, and quizzes.

## How It Works
1. **Capture** — Take a photo of a textbook page or pick from gallery
2. **Extract** — OCR reads the text from the image (Google ML Kit)
3. **Analyze** — AI processes the text and extracts structured content
4. **Study** — Review organized notes, flashcards, and quizzes

## Features
- Scan textbook pages with camera or gallery
- AI-powered content extraction and analysis
- Auto-generated flashcards for active recall
- Multiple-choice and short-answer quizzes
- Structured notes with main points, definitions, and key properties
- Supports multiple academic subjects (Computer Science, Medicine, Law, Business, etc.)
- Cloud sync across devices

## Pricing
| | Free | Pro |
|---|---|---|
| Daily scans | 5 per day | Unlimited |
| AI model | GPT-4o-mini | GPT-4o (higher quality) |
| Flashcards & quizzes | Yes | Yes |
| PDF export | — | Coming soon |

## Platforms
- iOS (15.5+)
- Android (API 26+)

## Tech Stack
- Flutter (cross-platform)
- Google ML Kit (OCR)
- OpenAI GPT-4o / GPT-4o-mini (AI analysis)
- Supabase (backend / cloud storage)
- Superwall (subscription management)

## Brand Assets
- App icon: `assets/app_icon.png` in the main repository
- Primary colors: Deep indigo to soft purple gradient

## Target Audience
Students (university and high school) who want to quickly convert textbook content into study-ready materials without manual note-taking.

## Value Proposition
Stop spending hours copying notes by hand. CoreNotes turns any textbook page into structured study materials in seconds — main points, definitions, flashcards, and quizzes, all powered by AI.
