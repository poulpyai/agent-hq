# Agent HQ MVP Specification

## Core Concept

**Input:** Natural language request  
**Processing:** Intelligent routing to appropriate agents  
**Output:** Coordinated, unified response

## User Flow

1. User types: "Write a blog post about Singapore aviation, researched and ready to publish"
2. Agent HQ analyzes intent:
   - Needs research → Route to Research Agent
   - Needs writing → Route to Writer Agent
3. Research Agent:
   - Uses web_search to find Singapore aviation info
   - Summarizes key points
   - Passes to Writer Agent
4. Writer Agent:
   - Takes research summary
   - Generates 800-word blog post
   - Returns formatted content
5. User receives: Complete, researched blog post

**Time:** ~30-60 seconds (user sees progress)

## Technical Architecture

### Backend (Node.js)

```javascript
// Simple routing logic
async function routeRequest(userInput) {
  const intent = analyzeIntent(userInput);
  
  if (intent.needsResearch && intent.needsWriting) {
    const research = await callResearchAgent(intent.topic);
    const content = await callWriterAgent(research, intent.format);
    return content;
  }
  
  if (intent.needsCoding) {
    return await callCodeAgent(intent.task);
  }
  
  // etc.
}
```

### Agents (OpenClaw Skills)

**Research Agent:**
- Uses `web_search` tool
- Summarizes findings
- Returns structured data

**Writer Agent:**
- Takes research/topic
- Generates content (blog, tweet, email)
- Returns formatted text

**Code Agent:**
- Generates code
- Reviews code
- Returns code + explanation

### Frontend (Simple HTML/CSS/JS)

```html
<div class="agent-hq">
  <div class="input-area">
    <textarea placeholder="What do you need?"></textarea>
    <button>Coordinate Agents</button>
  </div>
  
  <div class="status">
    <!-- Shows: "Research Agent working..." -->
    <!-- Then: "Writer Agent working..." -->
    <!-- Then: "Done! Here's your result:" -->
  </div>
  
  <div class="output">
    <!-- Final coordinated result -->
  </div>
</div>
```

## MVP Features (Must Have)

✅ Single text input  
✅ Intent detection (research, write, code)  
✅ 3 working agents (research, writer, coder)  
✅ Progress indication  
✅ Clean output display  
✅ Basic error handling  

## MVP Non-Features (Later)

❌ Multi-user/teams  
❌ History/saved requests  
❌ Agent customization  
❌ API access  
❌ Advanced routing logic  
❌ Finance agent  

**Philosophy:** Ship the simplest thing that solves the core problem.

## Success Criteria

**It works if:**
- User can input a complex request
- Agent HQ routes to 2+ agents correctly
- Output is useful/coherent
- Takes <90 seconds
- Works 80%+ of the time

**It's ready for beta if:**
- 10 example queries work end-to-end
- No critical bugs
- UI feels responsive
- Error messages are helpful

## Example Queries to Support

1. "Write a blog post about AI agents, researched and ready to publish"
2. "Analyze this code and suggest improvements: [code snippet]"
3. "Research the top 5 micro-SaaS ideas and summarize them"
4. "Write a Twitter thread about my Singapore pilot experience"
5. "Generate a Python script that scrapes data from [website]"

## Metrics to Track

- Requests per day
- Success rate (completed vs failed)
- Average time per request
- Which agents are used most
- User feedback/ratings

---

**Keep it simple. Ship fast. Iterate based on real usage.** 🐙
