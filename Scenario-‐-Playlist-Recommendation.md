# Scenario - Playlist Recommendation

## User Profile
**Marcus Aurelius**
- Avid music listener with an extensive Spotify library
- Has accumulated 50+ playlists over the years across many genres (jazz, classical, rock, electronic, etc.)
- Each playlist contains 50-200 tracks, totaling ~5,000 songs in library
- Struggles to navigate through so many playlists when looking for specific moods or occasions
- Wants to create curated selections from existing collection without manually browsing

## Goals
- Create custom playlists from existing music library based on specific moods, durations, or themes
- Describe desired listening experience in natural language and get relevant track selections
- Save time by avoiding manual playlist curation from thousands of songs
- Discover forgotten gems within own collection

## Pre-conditions
- Marcus has a Spotify account with 50+ playlists containing ~5,000 total tracks
- Marcus has never used the system before
- Marcus has the application URL/access

## Main Flow

### Step 1: First-Time Authentication
- Marcus opens the application for the first time
- System displays welcome screen: "Connect your Spotify account to get started"
- Marcus clicks "Connect with Spotify" button
- System redirects to Spotify OAuth authorization page
- Marcus logs in with his Spotify credentials
- Spotify displays permission request: "Sounds Good wants to access your playlists"
- Marcus clicks "Agree" to grant permissions
- System receives OAuth authorization token
- System redirects Marcus back to the application

### Step 2: Library Loading
- System displays: "Syncing your Spotify library..."
- System retrieves all playlists from Marcus's Spotify account via Spotify API
- System extracts all tracks from these playlists
- System fetches track metadata (name, artist, album, duration, audio features like energy, danceability, tempo, valence)
- System builds a searchable library of Marcus's 5,000 tracks
- UI displays: "Library synced: 5,000 tracks from 50 playlists ready"
- UI shows main interface with text entry component

### Step 3: User Input
- Marcus clicks on the text entry component
- Marcus types: "Give me a 45-minute playlist of jazzy, mellow tracks for evening relaxation"
- Marcus clicks "Generate Playlist" button
- UI updates, showing: "Creating your playlist..."

### Step 4: Request Processing
- System parses Marcus's natural language input
- System extracts key parameters:
  - Duration: 45 minutes
  - Mood: jazzy, mellow, relaxing
  - Context: evening listening
- System constructs an LLM prompt containing:
  - Marcus's original request
  - Complete track library with metadata (5,000 tracks formatted as JSON)
  - Instructions: "Select tracks ONLY from the provided library that match the request. Ensure total duration is approximately 45 minutes."

### Step 5: LLM Processing
- System sends the constructed prompt to LLM instance
- LLM analyzes the track library metadata (audio features, genres, artist names)
- LLM selects 12-15 tracks that match "jazzy, mellow, evening relaxation" criteria
- LLM ensures selected tracks total ~45 minutes duration
- LLM returns response with selected track IDs and names

### Step 6: Validation & Display
- System receives LLM response
- System validates that all recommended tracks exist in Marcus's library
- System calculates total playlist duration: 46 minutes (within tolerance)
- UI updates, displaying the recommended playlist:
  ```
  Your Evening Jazz Playlist (46 min)
  
  1. "Blue in Green" - Miles Davis (5:27)
  2. "Naima" - John Coltrane (4:21)
  3. "In a Sentimental Mood" - Duke Ellington (4:15)
  ...
  12. "Sunset" - The Dave Brubeck Quartet (3:42)
  
  Total: 46 minutes | 12 tracks
  ```

### Step 7: Save to Spotify
- Marcus clicks "Save to Spotify" button
- System creates a new playlist in Marcus's Spotify account
- System adds all selected tracks to the new playlist
- UI confirms: "Playlist 'Evening Jazz' created in your Spotify account"

## Alternative Flows

### Alternative Flow 1: Authentication Failure
- If Marcus denies Spotify permissions during OAuth (Step 1):
- System returns to welcome screen
- System displays: "Spotify access required to use this service"
- Marcus can retry authentication or exit

### Alternative Flow 2: Duration Mismatch
- If LLM returns tracks totaling 60 minutes instead of requested 45:
- System detects duration mismatch (>15 min tolerance)
- System re-prompts LLM with stricter duration constraint
- System receives corrected recommendation

### Alternative Flow 3: Invalid Track Recommendations
- If LLM recommends tracks not in Marcus's library:
- System validation detects unknown track IDs
- System removes invalid tracks from list
- System re-prompts LLM to fill remaining slots with valid tracks only

### Alternative Flow 4: Library Sync Failure
- If Spotify API is unavailable during library retrieval (Step 2):
- System displays error: "Unable to connect to Spotify. Please try again."
- System provides retry button
- Marcus can retry library sync

## Post-conditions
- Marcus receives a 46-minute playlist with 12 tracks matching his request
- All tracks in the playlist exist in Marcus's existing Spotify playlists
- Playlist is optionally saved to Marcus's Spotify account
- Marcus can make new requests to generate different playlists

## Criteria

- **1.1.1** A user shall be able to enter natural language text describing their desired playlist.
- **1.1.2** A user shall be able to authenticate with their Spotify account.
- **1.1.3** A user shall receive a playlist containing only tracks from their existing Spotify playlists.
- **1.2.1.1** The system shall authenticate users via Spotify OAuth.
- **1.2.1.2** The system shall retrieve all playlists associated with the authenticated user's Spotify account.
- **1.2.1.3** The system shall extract all tracks from the user's playlists.
- **1.2.1.4** The system shall retrieve track metadata including track name, artist(s), album, duration, and audio features.
- **1.2.1.5** The system shall maintain a searchable library of the user's tracks.
- **1.2.2.1** The system shall receive natural language text input from the user describing their desired playlist.
- **1.2.2.2** The system shall extract playlist characteristics from user input.
- **1.2.3.1** The system shall construct a prompt containing user's request, track library with metadata, and instructions to select only from provided library.
- **1.2.3.2** The system shall send the constructed prompt to an LLM instance.
- **1.2.3.3** The system shall receive track recommendations from the LLM instance.
- **1.2.3.4** The system shall validate that all recommended tracks exist in the user's library.
- **1.2.4.1** The system shall generate a playlist consisting only of tracks from the user's existing playlists.
- **1.2.4.2** The system shall ensure the total duration of recommended tracks matches the user's requested duration (within a reasonable tolerance).
- **1.2.4.3** The system shall display the recommended playlist to the user, including track names, artists, and total playlist duration.
- **1.2.4.4** The system should provide the option to create/save the recommended playlist to the user's Spotify account.
- **2.1.1** The system should retrieve user's playlist data within 10 seconds for libraries up to 10,000 tracks.
- **2.1.2** The system should generate playlist recommendations within 30 seconds of user input submission.
- **2.2.1** The system shall provide clear feedback during playlist generation.
- **2.2.2** The system shall handle common user input variations.
- **2.3.1** The system shall securely store Spotify authentication tokens.
- **2.3.2** The system shall not expose user's playlist data to unauthorized parties.
- **2.4.1** The system should support users with up to 50 playlists.
- **2.4.2** The system should handle track libraries of up to 10,000 songs.
- **3.1** The system must comply with Spotify API terms of service and rate limits.
- **3.2** The system requires an active internet connection to function.
- **3.3** Recommendations are limited to tracks that exist in the user's current Spotify playlists.

## Mock-Up Visuals

[See visuals here.](https://arslanardavic.github.io/sounds-good/sounds_good_complete_flow.html)