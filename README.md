# Internship Agent

An AI agent that reads your resume and finds real, currently-open internships ranked by your odds of getting shortlisted.

## How it works

1. Paste your Anthropic API key and resume text, add role/location preferences
2. 2. Claude parses the resume into a structured candidate profile
   3. 3. Claude searches the web (Internshala, Unstop, LinkedIn, Indeed, company pages) for open listings
      4. 4. Each listing gets a shortlist score (0-100) with match reasons, gaps, and a tailoring tip
        
         5. ## Run it
        
         6. No install, no server. Download `index.html`, open it in a browser, paste your API key from console.anthropic.com, and click **Find My Internships**. A full run costs a few cents in API usage.
        
         7. ## Tech
        
         8. Single HTML file - vanilla JS, Claude API (`claude-sonnet-4-5`) with the built-in web search tool, prompt chaining (profile extraction -> grounded search -> JSON rendering).
        
         9. ## Notes
        
         10. - Scores are the model's estimates, not guarantees - use them to prioritize applications
             - - Always verify a listing is real and open before applying
               - - Your API key stays in your browser; it is never stored or sent anywhere except api.anthropic.com
                
                 - Built from scratch as a learning project.
