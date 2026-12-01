# ARIN121-Assignment3-TravelPlanner

An AI travel planning assistant built as a system prompt in Google AI Studio. It extends my Assignment 2 travel planner with a menu and a new multi-turn activity.

## What the planner can do
- **Plan a trip:** builds a day-by-day itinerary (morning, afternoon, evening) once the destination and number of days are known.
- **Compare destinations (new):** asks which places you are considering and what matters most, compares them, asks about any remaining concern, and uses your response to refine its recommendation.
- **Existing features:** clarifying questions for missing or ambiguous details, a budget feasibility check, a constraint consistency check (such as dietary or mobility needs) with a "What changed" summary, and application boundaries that decline unrelated requests.

## How to use it
1. Open Google AI Studio, create a new chat prompt, and paste the contents of `system-prompt.md` into System instructions.
2. Start with a general message such as "Hi, can you help me with travel?" to see the menu.
3. Reply with a number (1 or 2), the name of an activity, or describe what you need in your own words.
4. To switch activities, say so at any time (for example, "Actually, just plan 3 days in Porto"). Destinations, budget, dietary needs, and other details you already gave are carried forward.
5. To stop an activity, say so and the menu will be shown again.
