# Resume Matching Engine

A TF-IDF based resume-to-job-description matching system built for the Redrob AI Campus Hackathon.

## What It Does

- Normalizes noisy resume skill data using a predefined alias map
- Deduplicates canonical skills per resume
- Builds a shared vocabulary from all resume skills (sorted alphabetically)
- Computes TF-IDF vectors for resumes (TF = 1/N, IDF = ln(10/df), no smoothing)
- Constructs binary vectors for job descriptions over the same vocabulary
- Calculates cosine similarity and ranks the top 3 candidates per JD

## How to Run

```
python main.py
```

No external libraries required. Uses only Python standard library (math).

## Output

```
JD-1 — Kakao (ML Engineer)
Sneha Patel(0.57), Karan Mehta(0.53), Arjun Sharma(0.40)

JD-2 — Naver (Backend Engineer)
Rahul Gupta(0.81), Ananya Krishnan(0.28), Deepika Rao(0.19)

JD-3 — Line (Frontend Engineer)
Aditya Kumar(0.67), Priya Nair(0.58), Ananya Krishnan(0.35)
```

## Files

- `main.py` — single-file implementation with inline data and logic


## Constraints

- No external libraries (numpy, pandas, scikit-learn, etc.)
- SKILL_ALIASES used exactly as provided, unmodified
- Natural logarithm with no smoothing for IDF
- Ties broken alphabetically by candidate name
