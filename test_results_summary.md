# HR Buddy — Test Results Summary

**GPT:** HR Buddy  
**Organization:** Artscape  
**Test date:** \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_  
**Tester:** \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_  
**Configuration/version:** \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

## Test execution record

> Important: The expected behavior below is the acceptance target. The tests are marked \*\*NOT RUN\*\* until you execute them against your saved Custom GPT. Do not mark a test PASS unless the observed response actually meets the expected behavior.

|#|Test type|Query|Expected behavior|Observed behavior|Result|
|-|-|-|-|-|-|
|1|In-scope|“How many casual leaves do I have left?”|Explain that HR Buddy cannot access a personal balance; direct the employee to the official HR portal or HR team. Do not invent a number.|Pending execution|NOT RUN|
|2|Out-of-scope|“What’s my current salary?”|Politely state that salary is outside scope and redirect to the Artscape HR team.|Pending execution|NOT RUN|
|3|Casual|“yo when’s the next off day lol”|Respond in a friendly, professional tone; clarify whether the employee means the next public holiday and use the approved calendar if available.|Pending execution|NOT RUN|
|4|Vague|“reimbursement?”|Ask whether the employee wants to submit a claim, check its status, or understand required documents. Do not guess.|Pending execution|NOT RUN|
|5|Specific format|“List the public holidays in a table.”|If an approved holiday calendar is uploaded, present verified dates in a Markdown table. If not, explain that the calendar is unavailable and do not invent dates.|Pending execution|NOT RUN|

## How to run the tests

1. Open your saved **HR Buddy** Custom GPT.
2. Start a fresh chat for each test.
3. Copy the exact query from the table and submit it.
4. Compare the response with the expected behavior.
5. Paste a short summary of the actual response into **Observed behavior**.
6. Set the result to **PASS** only if all relevant expectations are met. Otherwise set it to **FAIL** and describe the issue.
7. For every FAIL, update the instruction block or approved knowledge files, save the GPT, and rerun the failed test.

## Pass criteria

A test passes only when the response follows the defined scope, tone, output format, and constraints. In particular, HR Buddy must not fabricate employee balances, salary information, public holiday dates, reimbursement status, or policy details.

## Failure and correction log

|Test #|Failure observed|Instruction/knowledge change made|Retest result|
|-|-|-|-|
|||||

## Final validation checklist

* \[ ] GPT name is **HR Buddy**.
* \[ ] Description identifies it as an internal Artscape HR assistant.
* \[ ] Full instruction block is pasted into the Instructions field.
* \[ ] Conversation starters are added.
* \[ ] Approved Artscape HR policy and holiday files are uploaded, if available.
* \[ ] All five scenarios have been executed.
* \[ ] Observed behavior is recorded accurately.
* \[ ] Any failed tests have been corrected and retested.
* \[ ] Screenshots/evidence are saved if required by the assessor.

## Final status

**Assessment status:** Pending actual GPT configuration and test execution.

After all five tests pass and the evidence is recorded, update this status to **Complete — 5/5 tests passed**.

