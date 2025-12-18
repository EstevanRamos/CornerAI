# CornerAI
Corner AI is a modular MMA/UFC fight analysis system powered by Google's Gemini 3.0. It is designed to act as an elite "Corner AI" coach, providing objective, evidence-based tactical intelligence for fighters and coaches.

## Fight Scoring Module
Designed for post-fight analysis and judging.
Multi-Modal Input: Accepts Fight Video, Stat Sheet Images (Tale of the Tape), and Contextual Text Notes simultaneously.
Round-by-Round Scoring: Generates official 10-9/10-8 scorecards based on Unified Rules of MMA (Damage > Dominance > Duration).
Scoring Criteria: Breaks down every round by Striking, Grappling, Aggression, and Control.
Momentum Charting: Visualizes the scoring differential across rounds to show momentum shifts.
Fighter Identification: AI automatically identifies fighters (Red vs. Blue corner) based on uploaded stat sheets or visual cues.
Technical Breakdown: Lists specific Strengths and Weaknesses for both fighters.
Detected Tells: Identifies recurring bad habits or "tells" (e.g., "dips head before overhand right").
Overall Rating: Assigns a 0-100 performance score based on efficiency and Fight IQ.

## Opponent Scout Module
Designed for preparing against a specific opponent.
Two Analysis Modes:
- Full Breakdown: Deep dive into specific habits, ranges, and patterns.
- Quick Scout: Condensed 30-second summary for short-notice fights.

Tactical Decision Tree: Generates a visual "If/Then" logic map (e.g., "IF Opponent Jabs lazily -> THEN Slip outside and overhand right").
Most Utilized Techniques: Identifies the opponent's top 3-5 moves with timestamped evidence.
Strengths & Weaknesses: distinct lists of "5 Things They Do Good" vs. "5 Things They Do Bad."
Timestamped Evidence: Clickable timestamps that jump the video player to the exact moment a habit occurs.
Profile Analysis: Summary of Stance, Range, and Archetype.

## Self-Scout Module
Designed for analyzing your own sparring or fight footage.
Brutal Honesty Engine: System prompt specifically tuned to be a critical coach, not a cheerleader.
Severity Grading: Categorizes errors by severity: Critical (Fix immediately), High, Medium, and Low.
Priority Improvements: Provides actionable "Fixes" and specific "Drill Recommendations" for identified holes.
"If I Were Your Opponent": Generates a game plan against the user, exposing how an opponent would exploit their current style.
Categorized Findings: Tags habits by category (Striking, Grappling, Movement, Cardio, Mental).
Progress Reports: (Architecture in place) capable of comparing multiple sessions to track improvement or regression over time.


## Shared Technical Features
Advanced Video Player:
Frame-by-frame stepping.
Variable playback speed (0.25x - 2.0x).
Visual timestamp markers overlaid on the progress bar.
Local Processing: Video metadata and thumbnail generation handled client-side.
Markdown Report Generation: Generates comprehensive text reports that can be printed or shared.
Gemini 3.0 Integration: Utilizes the latest model for high-context, long-duration video reasoning.

# Link to app
https://aistudio.google.com/apps/drive/1AWN7R9VB4DiYMkWl5O9HN-1VQQo0ma5A?fullscreenApplet=true&showPreview=true&showAssistant=true


# youtube demo
https://youtu.be/JNDPXZEhiRM
