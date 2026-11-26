# Week 25 — From an AI API demo to a customer pilot

**Status:** Not started. **Time:** 60–90 minutes. **Environment:** WSL2 Ubuntu and Python 3. The local mock path runs on CPU and needs no API key, GPU, Azure subscription or paid resources.

**Prerequisite:** Complete the HTTP Service accessibility troubleshooting task listed in [Learning Progress](../../PROGRESS.md). Be able to explain which part of the request path you verified and what the evidence showed.

## Scenario

An internal support team wants to try an AI assistant that drafts ticket summaries for an agent to review. Before piloting it, the team needs to see what a successful request looks like, what the operator can observe when a response times out, and what evidence would justify expanding the pilot.

## Lab

1. **Define the pilot (10–15 min).** Choose one task for support agents, who will review the output, and what data the pilot can use. Write down one measurable quality criterion and one measurable operational criterion before running any checks. Use synthetic tickets.
2. **Build and check the demo (25–40 min).** Write a small Python HTTP client with an explicit request timeout. Use a local mock on loopback that can return a normal response or delay long enough to exceed the timeout. Run the two cases against the same client and record the commands, HTTP status when available, elapsed time and the observed result. For optional background on a hosted model API, use [Claude Platform 101](https://academy.claude.com/courses/claude-platform-101). If you also try a hosted API with an existing key, record it separately from the mock run and keep the key out of commands, logs and commits.
3. **Write the pilot plan (15–20 min).** Keep it to one page. Include the users, scope, pilot owner, test method, acceptance thresholds, timeout fallback and the evidence that would trigger a go or no-go decision. Distinguish what the local demo established from what still needs validation with real pilot users and a deployed model.
4. **Practice the customer update and package the evidence (10–15 min).** Do the drill below and record the cleanup steps and cost of the path you used.

## Technical English

Record a 60-second customer update about the demo timeout. State who is affected, what you observed, what you will check next and when you will provide another update. Then answer one follow-up aloud: “Can agents keep working while you investigate?” Add a short transcript and practice corrections one sentence at a time after submitting it.

## Acceptance criteria

- [ ] A reviewer can rerun the client and both cases from the documented commands using synthetic data.
- [ ] Evidence shows a successful HTTP response and a separate client timeout. It includes measured elapsed times, the timeout setting and the client’s observed behavior in each case.
- [ ] The one-page plan identifies users and an owner, gives each acceptance criterion a measurable threshold and verification method, and defines the fallback and go/no-go decision.
- [ ] The spoken update and follow-up answer have a short transcript. Any speaking score is based on spoken evidence.
- [ ] The learner commits a README or evidence note with run instructions, results, the pilot plan, cleanup and cost. Any scripts needed for reproduction are included alongside it.
