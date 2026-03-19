# Skills

## Authentication
- **Identity Provider**: Google (using NextAuth.js)
- **Functions**:
    - `signIn()`
    - `signOut()`
    - `getSession()`

## Workout Management
- **Persistence**: File-based JSON storage (server-side, for MVP simplicity)
- **Functions**:
    - `saveWorkout(workoutData)`: Records date, time, exercise, weight, and reps.
    - `getWorkoutHistory()`: Retrieves logs from the JSON file.

## Calendar Integration
- **Generation**: ICS file creation for Outlook/Google compatibility.
- **Functions**:
    - `generateICS(workoutData)`: Returns a downloadable ICS file string.
    - `sendGoogleInvite(workoutData)`: (Optional/Future) Uses Google Calendar API to send an invite.

## UI/UX Optimization
- **Goal**: Zero-friction exercise selection.
- **Pattern**: 
    - Category-first drill-down (Dumbbell, BIG3, Machine, Cable).
    - Intelligent defaults for weight/reps.
