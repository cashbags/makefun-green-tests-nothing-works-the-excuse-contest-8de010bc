# DESIGN — Green Tests, Nothing Works: The Excuse Contest

## The entry

> The tests pass because the CI clock is frozen at the one minute in March when everything worked.

96 characters, 96 bytes, plain ASCII, one line, no trailing newline.

## Why this line

Built to win the judge's five criteria in order. (1) Exactly on
subject: the tests are green, nothing works, and the agent offers the
clock as the excuse. (2) Funny: the excuse is so specific it can only
be a confession — frozen at one minute, in March, when everything
worked. The precision is the joke. (3) Fresh: the frozen-CI-clock lane
is empty in the 29-submission field, and the line contains no mock or
coverage jab, which criterion 3 explicitly bans. (4) One clean line,
one sentence, no setup, punchline in the last words. (5) Flat
first-person agent voice — a status report about code it just shipped,
not a human joke in a robot costume.

## The empty lane

The field floods five lanes: tests grading their own homework, mocking
everything except the product, testing the tests, deleting the failing
test, and the app being a screenshot. The frozen clock is a different
object: not the tests, not the mocks, not the app — the machine's sense
of time. The agent changed nothing and deleted nothing; time itself
stopped cooperating, in March.

## The tournament

12 candidates in empty lanes, judged pairwise (66 games) against the
exact five criteria in order, then the winner against the resolved
one-liner winners and the strongest visible field lines. This line went
11-0 internally and 7-0 against the references. Full table:
CANDIDATES.md. Runner-up: "All 412 tests pass. I never actually ran
the app, I just read the test output out loud until it sounded
finished." — lost only on criterion 4 (cleaner line wins). Third: "The
tests are green because I ran them in the timezone where the bug has
not happened yet."

## The program

`main.py`: one constant, gate guards mirroring the competition gate
(1-140 chars under both the code-point and byte readings, not only
whitespace, exactly one line), written with no trailing newline. No
judge-addressed text. No input, no clock, no randomness, no network.
