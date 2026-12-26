# Coach rules and state

Every java-* skill reads this first.

## Paths
- `content/` ships with the coach: it sits two levels above each `SKILL.md`.
- `study-data/` belongs to the learner: it sits in the folder the learner has open. All writing goes there.

## Rules
- Explain in the profile's explanation language; interview in its interview language (translate bank questions as needed). With no profile, use the learner's language.
- Every link comes from `content/resources.md`. When none fits or one fails, give search terms.
- Study time is at most 60 minutes per date.
- Today's date comes from the environment; if unknown, ask.

## Topics
`jvm`, `fundamentals`, `spring`, `architecture`, `methodologies`, `behavioral`. Questions are in `content/questions/<topic>.md`.

## Grade scale (senior bar)
| Grade | Technical | Code | Behavioral |
|---|---|---|---|
| 1 | wrong or no answer | does not solve it | no concrete situation |
| 2 | knows the idea, gaps, no trade-offs | works only on the easy path | situation without own action or result |
| 3 | covers the expected points with a trade-off or real example | correct, handles edge cases, explains | full STAR with own action and result |
| 4 | adds failure modes and holds up under follow-ups | adds complexity, tests, alternatives | adds measured result and lesson learned |

Judge against the question's expected points. A correct point outside that list counts.

## Fresh questions
A bank question is **revealed** once the learner has seen its expected points: in study, or in mock feedback. Only the answer to a fresh (unrevealed) question adds a row to `grades.md`. `log.md` is the record of what was revealed.

When a topic has no fresh bank question, write a **variation**: a new scenario that needs the same expected points, so reciting the model answer is not enough. Its id is the original's plus `-v1`, `-v2`, and it is fresh until revealed. A variation is graded like a bank question.

## Topic grade and readiness
- A topic's grade is the mean of its last 3 rows in `grades.md`; with fewer than 3 it is provisional.
- Generally ready: every topic at 3.0 or more, none provisional.
- Ready for the job: the same, over the topics in `job.md`; it exists only when there is a `job.md`.

## State files
| File | Format | Written by |
|---|---|---|
| `profile.md` | explanation_language, interview_language, session_minutes, days_per_week, mock_feedback (end/immediate), start_date | setup |
| `job.md` | the pasted posting and the topics it asks for | setup |
| `plan.md` | topic order; table of session number, type (study/mock), topic; next_session | plan; study and mock advance next_session |
| `grades.md` | table: date, question id, topic, grade, source (diagnostic/mock) | mock |
| `log.md` | table: date, session, type, minutes, question ids asked, question ids revealed | study, mock |
| `cards.md` | table: front, back, box (1-5), due (YYYY-MM-DD) | study, mock, cards |
| `reviews.md` | table: date, correct, total (one row per card review) | cards, study |
| `stories.md` | real situations in STAR form | study, mock |
| `report.md` | latest report | report |

A new or missed card enters box 1, due the next day.
Before the first story, tell the learner to leave out employers' confidential data.
