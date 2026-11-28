# Topic 2 Assessment — Custom GPT Hands-On

## Deliverables

* `use\_case\_document.md` — HR Buddy use case and scope.
* `instruction\_block.md` — complete Custom GPT instructions to paste into ChatGPT.
* `test\_results\_summary.md` — five required test cases and a results log.

## Configure HR Buddy

1. Sign in to ChatGPT.
2. Open **Explore GPTs** (or the GPTs area) and choose **Create**.
3. Open the Configure/settings view.
4. Set the name to **HR Buddy**.
5. Set the description to: `An internal Artscape HR assistant that helps employees with leave, public holidays, and reimbursement procedures.`
6. Open `instruction\_block.md`, copy its full contents, and paste them into the GPT's **Instructions** field.
7. Add these conversation starters:

   * How do I apply for leave?
   * Where can I check my leave balance?
   * What are the upcoming public holidays?
   * How do I submit a reimbursement?
8. If you have approved Artscape HR policy, reimbursement procedure, and public holiday calendar documents, upload them under **Knowledge**. Do not upload confidential employee records or personal data.
9. Save/Create the GPT. Choose the sharing setting permitted by your organization and account. Do not make internal HR material public.
10. Run the five tests in `test\_results\_summary.md`, record the actual observed responses, and correct any failures.

## Important notes

* This package does not create or save a GPT inside your account. You must complete the configuration steps above.
* The screenshots refer to a Topic 1 use-case document, but that source file was not included in the uploads. The use case here is reconstructed only from the Artscape / HR Buddy details visible in the assessment screenshots.
* No actual Artscape policy handbook or holiday calendar was supplied. Therefore, the instructions explicitly prevent HR Buddy from inventing policy details or holiday dates.
* The test results are intentionally marked **NOT RUN** until you test your own saved GPT. Never report unexecuted tests as passed.

