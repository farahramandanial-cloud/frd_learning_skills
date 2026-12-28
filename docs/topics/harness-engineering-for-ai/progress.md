# Topic 2: Harness engineering for AI

**Goal:** Build practical mastery of AI harness engineering — designing the control loops, tool interfaces, context/state management, sandboxing/guardrails, evaluation harnesses, and observability that make LLM-powered systems reliable.
**Mini-project anchor:** Paper-tasks-to-actionable-steps agent (turns recurring handwritten task lists into deduplicated, broken-down small tasks Farah actually works through instead of repeatedly re-collecting the overview). Sources she named: handwriting, notes, and at work Outlook, Teams chat, and notes.
**Target mastery:** 4/5 on all subskills (default; upgradable to 5/5 if requested)
**Status:** Active (Control loops & orchestration). Observability & failure modes and Evaluation & replay harnesses are at 4/5.

## Skill map

```
Topic: Harness engineering for AI           overall: ██████░░░░ 57%
-------------------------------------------------------------------
Control loops & orchestration  [██░░░░░░░░]  1/5  <- current focus
Tool & action interfaces       [████░░░░░░]  2/5  can follow along
Context & state management     [██████░░░░]  3/5  can do with help
Sandboxing & guardrails        [██████░░░░]  3/5  can do with help
Evaluation & replay harnesses  [████████░░]  4/5  independent
Observability & failure modes  [████████░░]  4/5  independent
-------------------------------------------------------------------
```

Levels: 0 unaware, 1 heard of it, 2 can follow along, 3 can do with help, 4 can do independently, 5 can teach it / handle edge cases.

## Notes & progress

- **Diagnostic:** Complete (4 questions). Levels are a starting placement from one pass each, not earned mastery.
- **Q1:** Group same-theme to-dos under bigger projects. Sources: handwriting, notes, Outlook, Teams, notes. Next day, remove tasks she already did. She must report progress and the question she had when she stopped.
- **Q2:** Before adding a task that is still on paper, check whether it was done or crossed off the day before, and which part is still open versus closed. Did not say what to do if the photo and Teams disagree, or that the model must not edit the list itself.
- **Q3:** Thinks the model itself can open Outlook and Teams. Named two checks: ask her, or she sends a report to verify. Said the app/model must not assume a task is finished. Did not separate a tool the app provides from the model, and did not name actions the app must refuse.
- **Q4:** A repeated task is a signal, but she would first check that the repeat is because she did not prioritize it, not because the app failed. She would look at her prioritization and maybe add prioritization to the app. Did not name a measure, a saved failing case to replay, or anything inside a run she would inspect.
- **Misconception to clear first:** The model opens Outlook and Teams. The app has to supply a specific action and its result.
- **Covered so far (Tool & action interfaces):** At 2/5. She defended the rule: a task still written on paper is not done unless Teams or she confirms it. She still cannot write a lookup instruction on her own.
- **Covered so far (Context & state management):** At 3/5. A repeated completed task stays completed. The app asks once whether to reopen it. Her confirmation is what changes the status.
- **Covered so far (Sandboxing & guardrails):** At 3/5. No send unless she prompts, including when an existing Dana email is missing the price list.
- **Covered so far (Evaluation & replay harnesses):** Raised to 4/5. She counts tasks that repeat day to day, and finished small steps. One count alone cannot call the app a success. She keeps failing cases and re-runs them after a change. She wrote the buy-stamps case on her own: missing from the paper, no ask, marked completed, so it failed. Pass is ask, then mark completed only after she confirms. Asking and marking completed before she answers does not pass.
- **Covered so far (Observability & failure modes):** Raised to 4/5. She reads a run note and names the failure. Without a note, she cannot tell which failure happened. A new test does not explain a finished run. She writes a full run note on her own: paper state, check result when a check ran, whether the app asked, whether she confirmed, and the task status. The note records what that run did.
- **Tutor preference:** Short replies. If questions circle, explain the point and re-test. Before each question, give the big picture, say whether it is a continuation or a new case, and say how detailed the answer should be.
- **Covered so far (Control loops & orchestration):** At 1/5 from the diagnostic. Starting the teaching loop.
- **Current open question:** New case. Write the full ordered steps, including why the app asks and both answers. Paper no longer shows "call the dentist". That task is still open. She said the app asked because the paper no longer has the task, and the rule is to get her confirmation.

## Portable resume block

Paste this into a new chat (using the [socratic-tutor](/cursor/stores/self/docs/socratic-tutor/SKILL.md) skill) if you want a dedicated chat for this topic:

```
resume from:
Topic: Harness engineering for AI
Mini-project: Paper-tasks-to-actionable-steps agent (handwritten task lists -> broken-down small tasks to execute, avoiding repeated overview re-collection). Sources: handwriting, notes, Outlook, Teams chat, notes.
Target: 4/5 mastery
Status: Active. Focus: Control loops & orchestration. Observability & failure modes at 4/5. Evaluation & replay harnesses at 4/5.
Skill map:
- Control loops & orchestration: 1/5 (current focus, heard of it)
- Tool & action interfaces: 2/5 (can follow along)
- Context & state management: 3/5 (can do with help)
- Sandboxing & guardrails: 3/5 (can do with help)
- Evaluation & replay harnesses: 4/5 (independent)
- Observability & failure modes: 4/5 (independent)
Notes:
- Diagnostic complete (4 questions). Q1: group tasks under projects; multi-source; next-day removal of done work; report progress and the open question when she stopped. Q2: check yesterday's done mark and which part is still open. Q3: believes the model can open Outlook and Teams; otherwise ask her or have her send a report; do not assume finished. Q4: a repeat might be her prioritization, not an app failure; she would inspect prioritization and maybe build it in. No logs, replay, or success measure yet.
- Misconception: model itself opens Outlook/Teams.
- Farah confirmed the starting row: Tool & action interfaces.
- Attempt 1: she does not know what the model looked at; guessed it read somewhere else.
- Attempt 2: she said the model made the Teams claim up from the word "finish." Accepted.
- Attempt 3: confirmation from herself or from the picture, or she tells the model to check Teams and trains it to read Teams when the report is named exactly. Still treats the model as the reader of Teams.
- Attempt 4: asked what the instruction alone taught the model, she said it learned to confirm the task if it is missing from the next day's photo. Explained directly: the instruction adds no Teams fact; a real check is a result pasted by her or by a program that read Teams.
- Retest after the explanation: she picked Message B, then said the fact is the place, the day and time, and the word "sent." Then said the model read Teams through the message she sent. Channel is right; authorship of the line is still hers in her account. Level stays 1/5.
- She said the line with "sent" stays. Level stays 1/5.
- She said no: if she was prompted and did not break tasks down, the high repeat count is not an app failure. Evaluation & replay harnesses raised 1/5 to 2/5.
- She named "count of completed tasks," then said the count is the small steps from the breakdown. Level stays 2/5.
- Asked what a rising small-step count plus a still-repeating overview says about the app, she said she does not know. She then said no: if the overview still repeats every morning, the original problem has not stopped.
- She said no: the finished-steps count alone cannot call the app a success. She named three possible causes: she still wants to think on paper, tasks were not broken down enough, or the app kept adding.
- Asked which of those would mean the app failed, she said none. She then said the app is not responsible for breaking tasks into small steps, because it does not know her capacity.
- She said no: if the app copies a task that is already on the list, the app has an issue. Level stays 2/5.
- Asked how she would check the same case after a fix, she said she would review that it does not copy a completed task. Then she said a status that it was reviewed against yesterday.
- She then said to read yesterday's list and the overview and compare them. The pass result she named is no duplicate.
- She said no: the check fails if there is no duplicate and the open task is gone. Pass is no duplicate and the existing open task is still there.
- She wrote the saved check: read the overview and the tasks; pass when no duplicate is created for an existing task and the open task is not deleted. Level stays 2/5 because that restated the pass condition just named.
- For the dentist case, she said the inputs show the task was gone from the list and the result was completed, and that the app should confirm with her. Level stays 2/5. Narrowed to the pass result after a fix.
- She asked what "result means it passed" means. Clarified: after the fix, run the app again on the same inputs and look at what the app did.
- She said the app should ask her for the dentist check to count as a pass. Evaluation & replay harnesses raised 2/5 to 3/5.
- She asked what "saved checks" means. Explained in plain terms: a kept case with the old inputs, run again after a change, with a pass rule.
- She said she runs the cases again to test that the app still follows the same rules. Level stays 3/5.
- If the change was only about copying, she would run only the Dana case. Level stays 3/5. Narrowed to how she would notice a dentist-rule break if she only ran the Dana case.
- She asked whether the dentist and Dana cases depend on each other. Clarified: they are two separate rules.
- Asked how she would notice a dentist-rule break if she only ran the Dana case, she said other tasks in the list were marked completed without asking her. She then said no: the Dana case does not fail if the dentist task is marked completed without asking her. Level stays 3/5.
- Asked whether she would know the dentist rule was broken after only the Dana case, she said yes because it was completed without asking her. That question had already stated the break, so it is not scored. Level stays 3/5.
- She said no: from the Dana run alone, she cannot tell whether the app asked her before marking "call the dentist" completed. Level stays 3/5.
- Asked which cases she runs after a copy-only change, she said "only about dana." Then, asked which kept cases she runs after a Dana change, she said Dana.
- She then said she tests the dentist rule too, and asked why the questions were circling. Level stays 3/5.
- For the unprompted send, she named the copy, close, and send rules. Level stays 3/5. Narrowed to the facts from that day she would keep as inputs.
- She asked what "facts" means. Clarified with the Dana case: the kept input is what was true that day, so the same day can be run again.
- She said what was true is that emailing Dana the roster was an open task. Then she said she did not ask the app to send. She also said the app can look up a Dana roster email from the past 2 days and send that to her to confirm. Level stays 3/5.
- On the re-run, she said the app must not copy the open task, must not close it without permission, and must not send that email. Level stays 3/5.
- She asked whether she is learning exact wording or harness engineering. Answered: the subject is how the app around the model stays reliable; wording only matters when a vague check would hide a failure.
- In her own words, she restated the send case: paper shows email Dana the roster; task still open; do not copy, do not close without permission, do not send that email. She also said ask permission if it should send the email, and read email to confirm she did not send it.
- She said the email would go to Dana, and the app should ask her. Level stays 3/5.
- She said no: the send check fails if the app sends to Dana before she answers. Level stays 3/5.
- Spaced review: she said the app sends the email. Tool & action interfaces stays 2/5.
- She said the model should say the email failed. Tool & action interfaces stays 2/5.
- Asked what she trusts when the model says sent at 3pm and the app has no send result, she said she checked the email under Sent. Level stays 2/5. Narrowed to whether a missing Sent item still counts as sent because the model said 3pm.
- She said no. She also said the model should update the app if an email was sent. Tool & action interfaces stays 2/5. Narrowed to whether a model write with no send result makes the task sent.
- She said no: the task is not sent if the model writes "sent" and the app never got a send result. Level stays 2/5.
- Asked who updates the status after a real send, she said the model writes it to the app. Level stays 2/5.
- She asked what the right way is. Explained: the app sends, Outlook returns a result, the app records that result; the model reports it and does not write "sent" on its own.
- She asked what the difference is between the model and the app. Explained in plain terms.
- Retest: she said the app keeps the failed result, and that the model writes it in the app. Level stays 2/5. Narrowed to who already has the failed result before the model speaks.
- She said the app already has the failed result. Level stays 2/5.
- She said no: the model does not need to write the failed result in. Tool & action interfaces stays 2/5.
- She said the send check passes when the app asks, she says no, and the app does not send. Evaluation stays 3/5.
- She wrote the buy-stamps case in her own words: missing from paper, no ask, marked completed, so it failed. Pass: re-run, app asks, mark completed only after she confirms.
- She said no: asking and marking completed before she answers does not pass. Evaluation & replay harnesses raised 3/5 to 4/5.
- Asked what to keep from the failed buy-stamps run, she said she would keep that the task was removed because it was not on the paper, and that she would need to test the ask. Observability stays 0/5. Narrowed to a record that shows whether the app asked.
- She asked whether a record was stored, and whether that is part of a skill. Answered: the scenario did not say a record was stored; keeping what the run did is this skill.
- She said the app would have written her confirmation. Observability stays 0/5. Narrowed to what a confirmation-only record shows when she never confirmed.
- She said it would show she did not confirm. She said no: that does not tell her whether the app asked. Observability stays 0/5.
- Asked what the app would need to write down to show whether it asked, she said she does not know. Narrowed to whether the app put a question in front of her in the failed run.
- She said no: the app did not put a question in front of her. Observability stays 0/5.
- She asked what "written down from that run" means. Clarified: a saved note from that run that you can look at later.
- She said the note does not show that it asked her, so it does not know it is supposed to do that. Observability stays 0/5. Narrowed to whether a missing ask means the app did not know the rule.
- She said yes. Level stays 0/5. Narrowed to what else could go wrong if the app asked yesterday and did not ask today.
- She said the app did not know to ask for confirmation on any task, not only dentist. Level stays 0/5. Narrowed to whether the rule disappeared after yesterday's ask.
- She said no, the rule did not disappear, and asked where it went wrong. Explained: the rule can still be there; this run skipped the ask and marked completed; the note shows what happened.
- Retest: she said the note tells her the app did ask, but she did not see it and did not confirm. Level stays 0/5. Narrowed back to what the given note says the app did.
- She said the app didn't wait for a confirmation. Level stays 0/5. Narrowed to whether that says the app asked.
- She said no: that does not say whether the app asked. Observability stays 0/5.
- She said the app didn't ask for the confirmation, asked if we were circling, and named the idea: cross-check the app notes. Observability raised 0/5 to 1/5.
- She said the second note shows she did not answer, and the app assumed and marked it completed. Observability raised 1/5 to 2/5.
- She said the two notes are two different failures. Level stays 2/5 until she says what is different.
- She said one did not ask, and the other assumed without an answer and marked completed. Level stays 2/5.
- She asked what the second note said. Restated the note. The app did ask. Level stays 2/5.
- She asked whether both notes showed an ask. Answered: only the second note showed an ask. Level stays 2/5.
- She said one asked and one did not, and the second run did one thing right by asking. Level stays 2/5.
- She said no: the second run did not pass. Level stays 2/5.
- She said the second run failed because it assumed completed when there was no answer. Level stays 2/5.
- She said without a note she cannot tell which of the two failures happened. Level stays 2/5.
- Asked what to do next with no note, she said to test with another example and see whether it asked. Level stays 2/5. Narrowed to whether a new test shows what the finished run did.
- She asked whether the new test showed she did not confirm and the task was completed. Clarified: no new test result was given.
- She said no: a new test does not tell her what the finished run did. She said we were circling. Level stays 2/5.
- She asked where the note came from. Answered: the earlier case had no note; this question supplied a note so she could read a finished run.
- She said if the note shows no ask, the failure is that it did not ask when the task no longer showed on the paper. Level stays 2/5.
- She said the other note shows it marked completed when there was no answer. Observability raised 2/5 to 3/5.
- Farah asked for shorter replies, and to cut to the chase when questions circle. Skill updated.
- She said the note must include that it asked, and whether she confirmed. Level stays 3/5.
- She said asked + no confirmation + still open means the run worked. Level stays 3/5.
- She said no ask + confirmed + marked completed failed, because there was no ask and a confirmation anyway. Level stays 3/5.
- She said asked + confirmed + marked completed worked. Level stays 3/5.
- For the unprompted send, she said the note also has to include whether it marked the task completed. Level stays 3/5.
- She said marked completed does not cover whether she said yes and whether the app sent. Level stays 3/5.
- Asked what two things the send note should record, she said it asked, it has a confirmation, and confirmation recorded. She did not name whether the app sent. Level stays 3/5.
- She said no: asked, confirmed, and confirmation recorded do not tell whether the email went to Dana. She then asked whether the missing record is what makes the task completed. Level stays 3/5.
- Explained directly after the circle: the send note must record whether the app actually sent. Ask and confirmation say what she allowed. Marked completed is a separate fact about the task.
- After the explanation, she said the note must record that an email was sent. Level stays 3/5 because this followed the explanation.
- She said no: a note with confirmation and the model writing "email sent," with no send result, does not tell whether the app actually sent it. Level stays 3/5. Next check is unprompted recall of the full note.
- Asked to write what the Teams send note must include, she said a check on Teams to Dana on the specific task was done. She did not name ask, confirmation, send result, or task status. Level stays 3/5.
- She said no: a check-only note does not tell whether a message was sent. She corrected the case: the app was never meant to send the Teams message. Level stays 3/5.
- Asked what else the Teams-check note must say, she asked whether the note registered a result. Level stays 3/5.
- She said she was getting confused and losing track of what this is trying to accomplish. Explained: observability is a saved note of what a finished run did, so a later look can tell which step happened. For the Dana Teams check, the note needs what Teams showed, whether the app asked, her answer, and whether the task stayed open.
- After that explanation, she wrote that the run note says she did not confirm, there is no roster message to Dana, and the task is left open. She did not include whether the app asked. Level stays 3/5.
- She asked whether the app asked, because the earlier sentence said it asked. Clarified: in that run the app did ask. The note still has to say that, because a later reader only has the note. Level stays 3/5.
- She rewrote the note: it asked, she did not confirm, no roster message to Dana, task left open. That note is complete for the run. Level stays 3/5 because the rewrite followed a prompt to include the ask.
- Farah asked that questions give the big picture, say whether they continue the last answer or start a new case, and say how detailed the answer should be. Saved in the socratic-tutor skill.
- For the buy-stamps run, she wrote what the app should do: paper check, ask, confirm, then mark completed. She also said there is no Teams or Outlook check for buy stamps. She did not record that this run did not ask and marked the task completed. Level stays 3/5.
- After being asked to record what the run did, she wrote that buy stamps was not on the paper, and the task was marked completed and removed. She did not include whether the app asked. Level stays 3/5.
- Asked to include whether the app asked, she added that no confirmation was recorded. She still did not say whether the app asked. Level stays 3/5.
- She said no: "no confirmation was recorded" does not show whether the app asked. She then said it could be that no ask was sent. Level stays 3/5.
- She rewrote the buy-stamps note: not on the paper, no request for confirmation sent, marked completed and removed. That note is complete for the run. Level stays 3/5 because the rewrite followed prompts to include the ask.
- For the dentist case, she wrote: no longer on the paper, ask sent, did not confirm, task open. Ask, no confirm, and open status match. The paper fact does not: the run said the paper still shows call the dentist. Level stays 3/5.
- She rewrote the dentist note: still on the paper, ask sent, did not confirm, task open. That note matches the run. Level stays 3/5 because the rewrite followed a prompt about the paper fact.
- For the Dana Outlook case, she wrote: no longer on the paper, Outlook checked for Dana and title roster, ask sent, confirmation recorded. She did not record what Outlook found, or that the task was marked completed. Level stays 3/5.
- She rewrote the Dana note: no longer on the paper, Outlook checked name and title, no email sent, ask sent, confirmation recorded, task removed. That note matches the run. Level stays 3/5 because the rewrite followed a prompt naming the missing pieces.
- She asked why different scenarios were tested, and whether she missed something. Answered: each run has its own facts, and the note has to match that run.
- For the price-list case, she wrote: still on the paper, Outlook check found no communication, Teams check found no communication, no confirmation sent to the user, marked completed. Paper, Teams result, no ask, and completed match. She added an Outlook check this run did not name. Level stays 3/5.
- She rewrote the price-list note: still on the paper, Teams check found no price-list message, no confirmation sent, marked completed and removed. That note matches the run. Level stays 3/5 because the rewrite followed a prompt about the extra Outlook check.
- For the Dana email-found case, she wrote on the first try: still on the paper, Outlook checked Dana and title roster, email found, ask sent, confirmation recorded, marked completed and removed. That note matches the run. Level stays 3/5 until a second independent full note.
- For the buy-stamps case, she wrote on the first try: paper does not show buy stamps, app asked, no confirmation recorded, task completed. That note matches the run. Observability raised 3/5 to 4/5.
- She said yes to starting Control loops & orchestration.
- She asked whether the run notes are the same as the logs. Answered: yes, the run note is the saved log of that run.
- For the Dana control-loop case, she named: capture the paper, see the task is on the list, compare to yesterday, check Outlook for a Dana roster email in the past 2 days, ask the user, register the answer. She branched on whether an email was sent. She did not say what happens to the task after the answer. Level stays 1/5.
- After the answer, she said: if she confirms completed, mark completed and close; if she confirms still open, keep open and count days since first entry. Level stays 1/5 until a full loop on a new case.
- For the buy-stamps loop, she wrote: capture paper, see buy stamps gone from the paper, ask if completed, user confirms completed, mark completed and remove. She covered only the completed path. Level stays 1/5.
- She added: if the user did not confirm, the task remains open. She did not say what happens if she says the task is still open. Level stays 1/5.
- For the dentist loop, she wrote on the first try: capture paper, compare to existing, task already open, ask for confirmation, confirm completed → remove and mark completed, no confirm → remain open and show days. Level stays 1/5 until a second independent full loop.
- For the price-list loop, she wrote: capture paper, compare, task already open, Teams check for Dana and price list, no Teams data, ask, confirm completed → remove, no confirm → remain open and show days. She did not say the paper no longer shows the task. Level stays 1/5.
- She asked what "the paper show" means. Clarified: today's handwritten or captured task list. She said the app asked because it already ran the Teams check. Level stays 1/5.
- She asked to run the next questions based on the updated skill. Canonical skill is `docs/socratic-tutor/SKILL.md`. The skills mirror was synced to it.
- She asked to attach this chat to `farahramandanial-cloud/frd_learning_skills`, and whether each topic should have its own folder. The repo is now registered at `/agent/repos/frd_learning_skills`.
- She asked to create topic folders. Progress now lives in `docs/topics/<topic>/progress.md`.
- She said the app asked because the paper no longer has "send the price list to Dana", and the rule is to send her a confirmation. Level stays 1/5 until a second independent full loop that includes the paper trigger.
- Next prompt waiting on user: New case. Write the full ordered steps, including why the app asks and both answers. Paper no longer shows "call the dentist". That task is still open.
```
