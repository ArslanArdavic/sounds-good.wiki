## User Profile
**Marca Aurelius**
- Solid listener
- Music taste includes many genres
- Listens on Spotify   
- Open for new ideas 

## Goals
- Looks for new music but doesn't know where to explore.
- Wants to describe what she wants and get a list of coherent recommendations. 

## Pre-conditions
- The authorization process is by-passed.

## Main Flow
- Marca enters the system.
- She clicks on the component for the text entry.
- She writes down the details about the songs she wants to listen.
- After done with writing, she sends the text as an input to the system.
- The UI updates, depicting that the text is received and the process is going on.
- The system processes Marca's text into an LLM prompt.
- The system sends LLM, the prompt.
- The system receives LLM prompt.
- The system parses the tracks from the LLM reply.
- The UI updates, tracks received are listed.

## Criteria

- 1.1.1 A user should be able to enter text to the system.
- 1.2.1.1 The system shall receive a text describing the playlist, from the user. 
- 1.2.1.2 The system should process the text, input by the user, into an LLM prompt suitable for playlist recommendation. 
- 1.2.1.3 The system shall retrieve the details of the tracks to be listed from an LLM instance.
- 1.2.1.4 The system shall show a list of recommended Spotify tracks.  
- 1.2.2.1 The system shall send prompts to an LLM instance.
- 1.2.2.2 The system shall receive prompts from an LLM instance.