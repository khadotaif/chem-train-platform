# Analytical Chemistry Training Platform

## Overview
This project is a modern university training platform for analytical chemistry courses, built with Next.js 14 and TailwindCSS. Its primary purpose is to provide comprehensive training resources, interactive content, and study materials for analytical chemistry students. The platform aims to offer an engaging and secure learning environment with features like student authentication, diverse course options, and multiple interactive training modes.

## User Preferences
- Using JavaScript (not TypeScript) for simplicity
- App Router architecture (not Pages Router)
- TailwindCSS for all styling
- Focus on clean, professional academic UI

## System Architecture
The platform is built on Next.js 14 with the App Router, utilizing React 18 for UI development and JavaScript as the primary language. Styling is managed with TailwindCSS 3.4, including full RTL (Right-to-Left) support for Arabic interfaces.

**UI/UX Decisions:**
- **Language & Aesthetics:** Clean, professional Arabic UI with chemistry-themed colors and gradients.
- **Responsiveness:** Fully responsive design across devices.
- **Interactivity:** Incorporates hover effects, animations, and confetti for engagement.
- **Theming:** Dark mode support is integrated.
- **Iconography:** Chemistry-themed icons from `lucide-react` are used throughout.

**Technical Implementations & Feature Specifications:**
- **Authentication:** Secure, server-side Excel-based authentication system using JWT session cookies (HttpOnly). Student IDs are validated against a protected Excel roster, and sessions are validated for access control.
- **Course Selection:** Provides five distinct chemistry course options, each with dedicated icons and navigation.
- **Training Modes:** For each course, students can choose from four training modes:
    - **Practice Mode:** Loads 25 questions (8 easy, 8 medium, 9 hard) from an Excel bank, filtered by Student Learning Outcome (SLO). Features a 3-attempt system with visual feedback and conditional explanations.
    - **Speed Challenge (تحدي السرعة):** A challenge type selector offering two sub-modes:
        - **Time Challenge (تحدي الوقت):** 10 rapid-fire questions with a 10-second timer per question, instant feedback, and scoring.
        - **Path Challenge (تحدي المسار):** A 5×5 grid game (25 cards) with 120-second timer. Complete a full row or column with correct answers to win. Features sound effects (correct/wrong/tick/victory), attempt counter, and reset functionality. Timer turns red at 10 seconds remaining.
    - **Challenge a Friend (Two-Player Competition):** Allows two players to compete using in-memory sessions with shareable challenge codes, real-time progress updates via 2-second polling, and score-based winner determination with celebratory animations.
    - **Timed Test:** 15 questions in 15 minutes with comprehensive medal-based scoring animations.
- **Implemented Courses:**
    - **General Concepts (مفاهيم عامة):** Uses `data/question_bank.xlsx` (60 questions)
    - **Classical Analytical Chemistry (الكيمياء التحليلية الكلاسيكية):** Uses `data/classical_question_bank.xlsx` (100 questions with 2 Fields: Volumetric/Gravimetric, 3 SLO levels)
    - **Instrumental Analytical Chemistry (الكيمياء التحليلية الآلية):** Uses `data/instrumental_question_bank.xlsx` (150 questions with 3 Fields: Spectroscopy/Chromatography/Electrochemical, 3 SLO levels)
    - **Analytical Chemistry Laboratory (مختبر الكيمياء التحليلية):** Uses `data/laboratory_question_bank.xlsx` (99 questions with 3 Fields: Laboratory Safety/Volumetric/Gravimetric, 3 SLO levels)
    - **All Courses - Comprehensive Training (جميع المقررات - تدريب شامل):** Combines questions equally from General, Classical, and Instrumental courses with SLO-based selection within each course. Located at `/all-courses/`
- **Development Environment:** Configured for Replit, running on port `0.0.0.0:5000`.

**System Design Choices:**
- **Server-Side APIs:** Utilizes Next.js API routes for authentication, question loading, and real-time challenge functionalities.
- **Data Protection:** Critical data like student rosters and question banks are stored in the `/data` directory, preventing public access.
- **Session Management:** JWT tokens are issued with `SESSION_SECRET` environment variable for secure session handling. In-memory maps with auto-cleanup are used for temporary challenge data.
- **Question Bank Structure:** The Excel question bank requires specific columns: `question_id`, `question_text_ar`, `optionA-D`, `correct_option`, `explanation_ar`, `difficulty`, and `SLO`.

## External Dependencies
- **Next.js 14:** Web framework.
- **React 18:** JavaScript library for building user interfaces.
- **TailwindCSS 3.4:** Utility-first CSS framework.
- **`tailwindcss-rtl`:** Plugin for Right-to-Left language support in TailwindCSS.
- **`lucide-react`:** Icon library for chemistry-themed icons.
- **`canvas-confetti`:** Library for confetti animations.
- **Excel files:** For student authentication (`student_list_template.xlsx`) and question banks (`question_bank.xlsx` for General Concepts, `classical_question_bank.xlsx` for Classical Analytical Chemistry, `instrumental_question_bank.xlsx` for Instrumental Analytical Chemistry, `laboratory_question_bank.xlsx` for Laboratory).

## Mobile & Responsive Design
The platform is fully optimized for all device sizes using TailwindCSS responsive breakpoints:

**Responsive Breakpoints:**
- Mobile (base): Single column layouts, smaller text, touch-friendly buttons
- Tablet (sm: 640px+): Two-column grids, medium text sizes
- Desktop (md: 768px+): Full layouts, larger text and icons
- Large desktop (lg: 1024px+): Maximum spacing and sizing

**Key Responsive Features:**
- **Login Page:** Flexible width (max-w-sm), responsive padding, scalable text
- **Course Selection:** Grid changes from 1 → 2 → 3 columns progressively
- **Training Modes:** Single column on mobile, 2 columns on tablet+
- **Path Challenge Grid:** 3 columns on mobile, 4 on tablet, 5 on desktop
- **Challenge Type Selector:** Responsive cards with scalable icons and text
- **Touch Optimization:** `touch-manipulation` class for better mobile performance
- **Active States:** Visual feedback on touch for mobile interaction

## Recent Changes (November 2025)
- **Speed Challenge Split:** Restructured Speed Challenge into two sub-modes:
  - Added ChallengeTypeClient selector page with two cards: "تحدي الوقت" and "تحدي المسار"
  - Created new Path Challenge (تحدي المسار) game with 5×5 grid, 120-second timer
  - Win conditions: Complete a row, column, OR diagonal with correct answers
  - Sound effects: tick sound every second, urgent tick at last 10 seconds, victory melody, and applause on win
  - Confetti celebration animation using canvas-confetti library on victory
  - Added attempt counter and reset functionality
  - Timer turns red and plays urgent ticking sound at 10 seconds remaining
  - Applied to all 3 courses: General, Classical, Instrumental
  - New routes: `/{course}/game/time-challenge` and `/{course}/game/path-challenge`
- Added complete Instrumental Analytical Chemistry course with all 4 training modes
- Created dedicated routes: `/instrumental-analytical/{game|challenge-friend|test}`
- Implemented hierarchical question selection: First distribute equally by Field, then by SLO within each field
- Added 150-question bank for Instrumental course with 3 Fields (Spectroscopy, Chromatography, Electrochemical) and 3 SLO levels
- Field-based selection logic applied to all modes: Practice (25Q), Speed Challenge (10Q), Challenge Friend (10Q), Test (15Q)
- Updated all APIs (game-questions, test-questions, challenge/join, questions) to support 'instrumental' courseId
- Fixed course name display bug on course modes page (now uses server-side mapping instead of URL params)
- Added detailed performance report after test completion for all 3 courses, showing:
  - Each question with student answer vs correct answer
  - Color-coded options (green for correct, red for wrong answer)
  - Question explanation/justification
  - Summary statistics at the top
- Added logout button to test completion page (top-right corner)
- Fixed question duplication issue: Created centralized lib/questionUtils.js with:
  - ensureUniqueQuestions() function to guarantee no duplicate question_ids
  - All question selection functions now use Set-based duplicate prevention
  - Applied to all modes: Test, Speed Challenge, Challenge Friend, Practice
  - Added console logging to verify unique question selection
- Added complete Analytical Chemistry Laboratory course (مختبر الكيمياء التحليلية) with all 4 training modes
  - Created dedicated routes: `/laboratory/{game|challenge-friend|test}`
  - Game mode includes Time Challenge and Path Challenge
  - 99-question bank with 3 Fields (Laboratory Safety, Volumetric, Gravimetric) and 3 SLO levels
  - Added normalizeQuestionData() utility to handle Excel column name variations (`__EMPTY` → `question_text_ar`)
  - Course routing: URL uses 'lab' courseId, API uses 'laboratory' courseId
  - Updated all APIs to support 'laboratory' courseId (game-questions, test-questions, path-challenge-questions, questions, challenge/join)
- Added complete "All Courses" (جميع المقررات) comprehensive training mode:
  - Combines questions equally from General, Classical, and Instrumental courses (310 total questions)
  - Questions distributed by course first, then by SLO within each course using `selectFromMultipleCourses()` utility
  - Created dedicated routes: `/all-courses/{game|challenge-friend|test}`
  - Game mode includes Time Challenge and Path Challenge
  - Added `selectFromMultipleCourses()` function in lib/questionUtils.js for equal distribution across courses
  - Updated all APIs (game-questions, test-questions, path-challenge-questions, questions, challenge/join) to support 'all' courseId
  - Question counts: Practice (25Q = ~8-9 per course), Speed Challenge (10Q = ~3-4 per course), Path Challenge (25Q = ~8-9 per course), Challenge Friend (10Q), Test (15Q = 5 per course)