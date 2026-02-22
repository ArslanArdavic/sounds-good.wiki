# Requirements

## Glossary
- **Playlist :** List of Spotify tracks curated under a coherent topic, e.g. listening mood, cultural era.
## 1 Functional Requirements
### 1.1 User Requirements
- 1.1.1 A user should be able to enter text to the system.

### 1.2 System Requirements

- 1.2.1 Playlist Recommendation
   - 1.2.1.1 The system shall receive a text describing the playlist, from the user. 
   - 1.2.1.2 The system should process the text, input by the user, into an LLM prompt suitable for playlist recommendation. 
   - 1.2.1.3 The system shall retrieve the details of the tracks to be listed from an LLM instance.
   - 1.2.1.4 The system shall show a list of recommended Spotify tracks.  

- 1.2.2 LLM Integration
   - 1.2.2.1 The system shall send prompts to an LLM instance.
   - 1.2.2.2 The system shall receive prompts from an LLM instance.

## 2 Non-functional Requirements