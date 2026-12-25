# Itinera

Multi-agent travel planner. You type a trip request in plain English ("5-day temple tour from Chennai under 30k for 2 people"); seven Gemini-backed CrewAI agents pick a destination, research it, plan transport, write a day-by-day itinerary, build an itemised budget and check it against your limit. The result comes back as one JSON plan, rendered by a React frontend.

**Live demo:** https://itinera-rho.vercel.app/ (the backend is on a host that sleeps when idle, so the first request can take about a minute)

## How it works

`backend/flow.py` runs the pipeline as plain Python: each step is a one-agent CrewAI `Crew`, its output is parsed as JSON, and the parsed result is formatted into the next step's prompt. All agents use `gemini/gemini-2.5-flash` at temperature 0.6 (`backend/agents.py`); prompts and expected JSON shapes are in `backend/tasks.py`.

| # | Agent | Job | Input it gets |
|---|-------|-----|---------------|
| 0 | Travel Request Parser | Turn the prompt into `budget`, `duration`, `start_city`, `interests`, `season`, `people` | The raw prompt |
| 1 | City Selection Expert | Pick one destination and explain why | Parsed request |
| 2 | Local Experience Consultant | List attractions, cuisine, customs, transport tips, activities | Destination, season |
| 3 | Transportation Specialist | Long-distance and local transport options | Start city, destination |
| 4 | Itinerary Planner | Day-by-day activities with time, location, transport | Parsed request, step 2 research |
| 5 | Budget Manager | Itemised budget: transport, accommodation, meals, activities, 10% emergency fund | Parsed request, destination |
| 6 | Budget Compliance Checker | Re-add the budget, report `computed_total`, `discrepancy`, `within_budget`, flags | Step 5 budget, budget limit |

No agent has tools. Every fact and price in a plan comes from the model.

### Validation and retries

Before any planning (`validate_inputs`, `validate_feasibility`):

- Missing fields get defaults: budget 50,000, 7 days, 1 traveller, general sightseeing, season from the current month. A missing start city is an error.
- A budget below 1,500 INR per person per day is rejected with a 400 and the minimum it would accept.

After step 6:

- If the checker says the plan is over budget, steps 1-6 run again with the budget given to the agents cut to 85% of the original. If the second attempt is also over, the request fails with the final cost. The retry count is 2.
- Any exception inside an attempt (including a model error) also triggers the second attempt.
- A Python sanity check (`validate_budget_realistic`) flags totals under 1,000 INR per person per day, accommodation under 800 INR per night and meals under 150 INR each. It does not block the plan; the result is stored in `budget.realistic` and `budget.validation_issues`.
- If the model reports "overloaded" or 503, the whole run is retried once after 10 seconds.

## API

`backend/api.py` (FastAPI, port 8000). Interactive docs at `/docs`.

| Method | Path | What it does |
|--------|------|--------------|
| GET | `/` | Health check and endpoint list |
| POST | `/plan/sync` | Run the pipeline and return the plan. Used by the frontend |
| POST | `/plan` | Start the pipeline as a background task; returns 202 with a `job_id` |
| GET | `/job/{job_id}` | Job status: `pending`, `processing`, `completed` (with `plan_id`) or `failed` (with `error`) |
| GET | `/plan/{plan_id}` | Fetch a plan generated since the server started |
| GET | `/plans?limit=10` | Most recent plans in memory |
| DELETE | `/plan/{plan_id}` | Remove a plan from memory and its JSON file |

Both POST endpoints take the same body (10 to 1000 characters):

```bash
curl -X POST http://localhost:8000/plan/sync \
  -H "Content-Type: application/json" \
  -d '{"prompt": "Plan a 5-day temple tour from Chennai under 30k for 2 people"}'
```

The response has `plan_id`, `status`, `destination`, `total_cost`, `budget_limit`, `within_budget`, `created_at` and the full plan under `plan_data`.

## Run it locally

You need Python, Node and a Gemini API key.

1. Install backend dependencies from the repo root:
   ```bash
   pip install -r req.txt
   ```
2. Create `.env` in the repo root or in `backend/`. Both names must be set to your Gemini key: `api.py` refuses to start without `GEMINI_API_KEY`, and the agents read `GOOGLE_API_KEY`.
   ```
   GEMINI_API_KEY=your_key_here
   GOOGLE_API_KEY=your_key_here
   ```
3. Start the API from `backend/`:
   ```bash
   cd backend
   uvicorn api:app --reload
   ```
4. Start the frontend in another terminal. On `localhost` it calls `http://localhost:8000`; on any other hostname it calls the deployed backend (`frontend/src/App.js`).
   ```bash
   cd frontend
   npm install
   npm start
   ```

## Sample output: `generated_plans/`

Ten plans produced by the app in October 2025, kept as examples of the output. Each file is one plan:

- `metadata`: generated time, duration, travellers, currency, start city, attempts used
- `destination`: city, the selector's reasoning, and the step 2 research
- `transportation`: long-distance and local options
- `itinerary`: days, each with a list of activities
- `budget`: the itemised `plan`, the checker's `validation`, `total_cost`, `budget_limit`, `within_budget`, `realistic`, `validation_issues`
- `recommendations`: the checker's suggestions

The server writes every new plan to `generated_plans/<plan_id>.json` relative to the directory it was started from; that path is gitignored, so new plans are not committed.

## Limitations

- **Prices are model estimates.** Nothing is looked up. `backend/tools.py` has a Tavily price-search function (reads `TAVILY_API_KEY`), but nothing calls it yet.
- **The budget check is also the model.** `within_budget` and `computed_total` come from the checker agent; Python does not re-add the line items or compare the total to the limit itself.
- **INR and India are assumed.** The parser is told to return INR, the budget prompt fixes meal prices and sets visa fees to 0 (domestic), the feasibility floor is in INR, and the frontend prints the rupee sign.
- **Steps are loosely connected.** The budget step is not shown the itinerary or the transport options, so it prices a generic trip to the destination, not the exact plan.
- **No persistence, auth or rate limiting.** Plans and jobs live in process memory and are gone on restart. CORS allows every origin.
- **No tests.**

## Status

Working prototype with a deployed demo. Stack: Python, CrewAI, FastAPI, Pydantic, Gemini; React (Create React App), Tailwind CSS, Framer Motion.
