# CLAUDE.md - AI Assistant Guide for GarminWorkout

## Project Overview

**GarminWorkout** is a FastAPI-based web service that converts natural language workout descriptions into Garmin Connect workouts. It allows users to create structured running workouts using simple text like "10 min warmup, 5x(800m, 400m easy), 10 min cooldown" without needing to manually configure workouts in the Garmin Connect app.

**Key Features:**
- Natural language workout parsing
- Heart rate target support
- Repeat/interval blocks
- Multiple duration formats (time, distance, MM:SS)
- Web UI for easy access
- iOS Shortcuts compatible (CORS enabled)
- OAuth-based Garmin authentication

**Deployment:** Railway (serverless platform)

---

## Repository Structure

```
GarminWorkout/
├── main.py                    # FastAPI application (1165 lines)
├── get_tokens.py              # OAuth token generation script
├── index.html                 # (Deprecated - UI is embedded in main.py)
├── requirements.txt           # Python dependencies
├── procfile                   # Process file for deployment
├── railway.json               # Railway deployment configuration
├── Get_Garmin_Tokens.ipynb    # Jupyter notebook for token generation
├── TOKEN_SETUP.md             # Token setup guide (no 2FA)
├── TOKEN_SETUP_2FA.md         # Token setup guide (with 2FA)
└── .gitignore                 # Git ignore rules (includes tokens.json)
```

---

## Key Files and Components

### main.py (Core Application)

**Lines 1-28:** Imports and FastAPI setup with CORS middleware for iOS Shortcuts

**Lines 29-467:** `WorkoutParser` class - The heart of the application
- `parse()` (45-94): Main entry point, extracts workout name and creates workout structure
- `_parse_steps()` (96-244): Breaks down text into workout steps, handles HR targets
- `_extract_hr_from_text()` (246-270): Extracts heart rate targets from text
- `_parse_single_step()` (272-370): Parses individual steps (duration, distance, intensity)
- `_create_step()` (372-467): Converts parsed data to Garmin JSON format

**Lines 469-581:** `authenticate_garmin()` - OAuth authentication handler
- Creates temporary directory for garth token files
- Loads OAuth1 and OAuth2 tokens from environment variables
- Returns configured Garmin client

**Lines 583-835:** Web UI endpoint (`/` route) - Embedded HTML/CSS/JS

**Lines 837-839:** Health check endpoint

**Lines 841-991:** Help/token setup documentation endpoint

**Lines 993-1039:** Test authentication endpoint

**Lines 1041-1095:** Debug endpoint to examine existing workout structure

**Lines 1097-1160:** `create_workout()` - Main API endpoint for workout creation

---

## Architecture and Design Patterns

### Parsing Strategy

The workout parser uses a **multi-pass parsing strategy**:

1. **First Pass (lines 101-137):** Extract HR targets and identify workout vs metadata lines
2. **Second Pass (lines 139-153):** Associate HR targets with appropriate workout lines
3. **Third Pass (lines 156-243):** Build parts list and handle repeat blocks
4. **Final Pass:** Convert parsed steps to Garmin JSON format

### Key Design Decisions

**Intensity Mapping (lines 33-43):**
```python
self.intensity_map = {
    'warmup': {'stepTypeId': 1, 'stepTypeKey': 'warmup', 'displayOrder': 1},
    'cooldown': {'stepTypeId': 2, 'stepTypeKey': 'cooldown', 'displayOrder': 2},
    'interval': {'stepTypeId': 3, 'stepTypeKey': 'interval', 'displayOrder': 3},
    'recovery': {'stepTypeId': 4, 'stepTypeKey': 'recovery', 'displayOrder': 4},
}
```

**Supported Duration Formats:**
- **Minutes:** "10 min", "5 minutes", "15 mins"
- **Seconds:** "20 seconds", "100 sec", "30 secs"
- **MM:SS:** "1:30", "50:00", "0:20"
- **Distance:** "800m", "5k", "3 miles"

**Repeat Block Formats:**
- `5x(800m, 400m easy)` - Standard repeat syntax
- `Repeat 5 times: 2a) 800m, 2b) 400m easy` - Labeled repeat syntax

---

## API Endpoints

### POST /create-workout
**Purpose:** Create a Garmin workout from natural language text

**Request Body:**
```json
{
  "workout_text": "10 min warmup, 5x(800m, 400m easy), 10 min cooldown",
  "workout_name": "Optional custom name"
}
```

**Response (Success):**
```json
{
  "success": true,
  "message": "Workout created successfully!",
  "workout_name": "10 min warmup, 5x(800m, 400m easy), 10 min cooldown",
  "parsed_workout": { ... },
  "garmin_response": { ... }
}
```

**Response (Error):**
```json
{
  "detail": "Error message"
}
```

### GET /test-auth
**Purpose:** Verify OAuth tokens are configured and valid

### GET /debug-workout
**Purpose:** Fetch an existing workout to examine Garmin's JSON format

### GET /health
**Purpose:** Health check endpoint

### GET /
**Purpose:** Serve the web UI

---

## Environment Variables

**Required for Authentication:**
- `GARMIN_OAUTH_ACCESS_TOKEN` - OAuth2 access token
- `GARMIN_OAUTH_REFRESH_TOKEN` - OAuth2 refresh token
- `GARMIN_OAUTH1_TOKEN` - OAuth1 token for API calls
- `GARMIN_OAUTH1_TOKEN_SECRET` - OAuth1 token secret

**How to Get Tokens:**
1. Run `python get_tokens.py` locally (requires Python)
2. Use `Get_Garmin_Tokens.ipynb` in Google Colab
3. See TOKEN_SETUP.md or TOKEN_SETUP_2FA.md for detailed instructions

---

## Parsing Examples

### Simple Workout
**Input:** `5 miles easy`
**Output:** Single step with 8046.7m distance, interval intensity

### Intervals with Repeats
**Input:** `10 min warmup, 5x(800m, 400m easy), 10 min cooldown`
**Output:** 3 steps:
1. Warmup step - 600 seconds
2. Repeat group (5 iterations):
   - 800m interval
   - 400m recovery
3. Cooldown step - 600 seconds

### Heart Rate Targets
**Input:** `10 min warmup\nHR 120-140 bpm`
**Output:** Warmup step with HR target 120-140 bpm

**Input:** `5 min easy, HR cap 135 bpm`
**Output:** Interval step with HR max 135 bpm (min=0)

### Custom Workout Name
**Input:** `Name: Easy Run\n5 miles easy`
**Output:** Workout named "Easy Run" instead of "5 miles easy"

---

## Code Conventions

### Debugging
- The parser includes extensive debug logging (search for `print(f"DEBUG:`)
- Debug logs help trace HR target extraction and application

### Error Handling
- HTTP exceptions with descriptive error messages
- Helpful suggestions for common authentication errors (401, 403)
- Token expiration guidance

### Regex Patterns
Key regex patterns used throughout:
- **HR Range:** `r'hr\s+(\d+)\s*[-–]\s*(\d+)\s*bpm'`
- **HR Cap:** `r'hr\s+(?:cap|max)\s+(\d+)\s*bpm'`
- **Time MM:SS:** `r'(\d+):(\d+)'`
- **Minutes:** `r'(\d+(?:\.\d+)?)\s*(min|minute|minutes|mins?)'`
- **Distance:** `r'(\d+(?:\.\d+)?)\s*(m|meter|meters|km|k|mile|miles|mi)'`
- **Repeat:** `r'(\d+)\s*x\s*\(([^)]+)\)'`

### JSON Structure
Garmin workouts follow a specific structure:
- **ExecutableStepDTO:** Individual workout steps
- **RepeatGroupDTO:** Repeat blocks containing child steps
- **End Conditions:** time (conditionTypeId: 2) or distance (conditionTypeId: 3)
- **Target Types:** no.target (1) or heart.rate.zone (4)

---

## Development Workflow

### Local Development
```bash
# Install dependencies
pip install -r requirements.txt

# Set environment variables (create .env or export)
export GARMIN_OAUTH_ACCESS_TOKEN="..."
export GARMIN_OAUTH_REFRESH_TOKEN="..."
export GARMIN_OAUTH1_TOKEN="..."
export GARMIN_OAUTH1_TOKEN_SECRET="..."

# Run locally
python main.py
# OR
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

### Testing Authentication
```bash
curl http://localhost:8000/test-auth
```

### Testing Workout Creation
```bash
curl -X POST http://localhost:8000/create-workout \
  -H "Content-Type: application/json" \
  -d '{"workout_text": "5 miles easy"}'
```

### Deployment to Railway
1. Push to git repository
2. Railway auto-deploys from git
3. Environment variables must be configured in Railway dashboard
4. Start command: `uvicorn main:app --host 0.0.0.0 --port $PORT`

---

## Common Tasks for AI Assistants

### Adding New Intensity Types
Edit the `intensity_map` in `WorkoutParser.__init__()` (lines 33-43)

### Adding New Duration Formats
Add regex pattern in `_parse_single_step()` (lines 272-370)

### Modifying HR Target Logic
Edit `_extract_hr_from_text()` (lines 246-270) and `_parse_steps()` (lines 96-244)

### Adding New API Endpoints
Add route decorators and functions after line 1160

### Debugging Parsing Issues
1. Check debug logs in `_parse_steps()`
2. Use `/debug-workout` endpoint to see correct Garmin format
3. Test with `/create-workout` and examine parsed_workout in response

---

## Important Notes for AI Assistants

### Recent Bug Fixes (from git history)
- **PR #18:** Fixed inline HR targets after commas not being applied
- **PR #17:** Fixed HR target extraction for inline targets in repeat blocks
- **PR #16:** Fixed HR target association to apply to previous workout line
- **PR #13:** Added heart rate target parsing and Garmin integration
- **PR #12:** Added support for custom workout names via "Name:" line

### Known Limitations
1. **No 2FA Support in get_tokens.py:** Users with 2FA need to use browser console method (see TOKEN_SETUP_2FA.md)
2. **Single Sport:** Only running workouts supported (sportTypeId: 1)
3. **No Pace Targets:** Currently only supports HR targets, not pace zones
4. **Distance Units:** Internally converts everything to meters

### Security Considerations
- **NEVER commit tokens:** tokens.json is in .gitignore
- **Token stripping:** OAuth tokens are stripped of whitespace (line 474-479) to prevent header errors
- **Temporary token files:** garth uses temp directory that's not persisted (line 509)

### Testing Checklist
When modifying the parser, test:
1. Simple workouts (single step)
2. Multi-step workouts with commas
3. Repeat blocks with multiple inner steps
4. HR targets in various formats
5. Custom workout names
6. MM:SS time format
7. Multi-line workouts
8. Metadata lines (Target:, Notes:, Expect:)

---

## Git Development Practices

### Branch Naming
Claude AI assistants use branches starting with `claude/` followed by a session ID.

**Current branch:** `claude/claude-md-mhy8er28rqnkqvhy-011AYZp6DZYX2KzcbF6myM7u`

### Commit Message Style
Recent commits follow this pattern:
- "Fix [specific issue description]"
- "Add [feature description]"
- "Merge pull request #N from [branch]"

### Pull Request Workflow
1. Develop on claude/* branch
2. Commit with clear, descriptive messages
3. Push to remote branch
4. Create PR to main branch
5. Merge after review

---

## Dependencies

### Python Packages (requirements.txt)
- **fastapi:** Web framework
- **uvicorn:** ASGI server
- **garth:** Garmin authentication library
- **garminconnect:** Garmin Connect API client
- **pydantic:** Data validation

### External Services
- **Garmin Connect API:** Workout creation and management
- **Railway:** Hosting platform

---

## Troubleshooting Guide

### "401 Unauthorized" errors
- OAuth tokens expired
- Run `get_tokens.py` to generate fresh tokens
- Update Railway environment variables

### "403 Forbidden" errors
- OAuth1 tokens incorrect
- Verify GARMIN_OAUTH1_TOKEN and GARMIN_OAUTH1_TOKEN_SECRET

### Workout not parsing correctly
1. Add debug logging in `_parse_steps()`
2. Check regex patterns match your input format
3. Test with `/debug-workout` to see expected Garmin format
4. Verify intensity keywords are in `intensity_map`

### Railway deployment fails
- Check Railway logs for error messages
- Verify start command in railway.json
- Ensure all environment variables are set
- Check requirements.txt for missing dependencies

---

## Quick Reference

### Start the Server
```bash
uvicorn main:app --host 0.0.0.0 --port 8000
```

### Get Fresh Tokens
```bash
python get_tokens.py
```

### Test Endpoints
```bash
# Health check
curl http://localhost:8000/health

# Test auth
curl http://localhost:8000/test-auth

# Create workout
curl -X POST http://localhost:8000/create-workout \
  -H "Content-Type: application/json" \
  -d '{"workout_text": "5 miles easy"}'
```

### Key Files to Edit
- **Parser logic:** main.py lines 29-467
- **Authentication:** main.py lines 469-581
- **API endpoints:** main.py lines 1097+
- **Web UI:** main.py lines 583-835
- **Dependencies:** requirements.txt

---

## Version History

**Latest commit:** 430c097 - Merge PR #18 (Fix inline HR targets after commas)

**Recent development focus:**
- Heart rate target parsing improvements
- Multi-line workout support
- Custom workout name support
- Metadata filtering

---

## Contact & Resources

- **Repository:** p6xt4ftwcv-svg/GarminWorkout
- **Deployment:** Railway
- **Garmin API Docs:** (Use /debug-workout endpoint to see actual API format)
- **Token Setup:** TOKEN_SETUP.md, TOKEN_SETUP_2FA.md

---

*Last updated: 2025-11-14*
*This file is maintained for AI assistants (Claude, etc.) to understand the codebase structure and development practices.*
