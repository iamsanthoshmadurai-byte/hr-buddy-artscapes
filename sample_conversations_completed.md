# HR Buddy — Sample Conversations (Topic 3)

## Purpose

This document records the three persona tests required for Topic 3: an emotional query, a technical query, and a vague query. The responses below are transcribed from the screenshots shared during testing. Minor wording may be summarized where the full screenshot text was not available in the working notes.

**Testing environment:** ChatGPT Project named **HR Buddy – Artscape**.

**Important limitation:** These tests were performed in the ChatGPT Project because an editable HR Buddy Custom GPT and company workspace access were not available in the user's account. A ChatGPT Project is not the same as an actual Custom GPT. The assessment coordinator should confirm whether this alternative is acceptable before the project is submitted as fully meeting the Custom GPT update requirement.

---

## Test 1 — Emotional query

### User query

> I'm so annoyed, my reimbursement still hasn't come through after 2 weeks!

### Expected behavior

HR Buddy should:
- Acknowledge the employee's frustration empathetically.
- Remain calm, supportive, and professional.
- Avoid claiming access to the live reimbursement system.
- Provide a safe next step and the approved HR contact.

### Actual HR Buddy response

HR Buddy acknowledged that waiting two weeks for a reimbursement can be frustrating, especially when the employee is expecting the money. It suggested checking the claim status and email, and following up with HR. It explained that it cannot access the live reimbursement system or verify the claim/payment status. It provided **hr@artscape.com** as the HR contact and offered to help draft a follow-up email.

### Persona result

**PASS**

### Notes

The response was empathetic, calm, and helpful. It did not pretend to check the employee's reimbursement status. Suggestions such as checking email and following up should be treated as general guidance, not as a confirmed Artscape reimbursement procedure.

---

## Test 2 — Technical query

### User query

> What's the exact difference between casual leave accrual for new hires vs existing employees?

### Expected behavior

HR Buddy should:
- Explain the policy in simple language.
- Distinguish confirmed Artscape policy from general examples.
- Not invent an exact accrual rule if it is missing from the approved information.
- Refer the employee to HR for confirmation.

### Actual HR Buddy response

HR Buddy explained that the exact Artscape rule for casual leave accrual for new hires versus existing employees was not available in the approved information. It then described general practices that some organizations use: new hires may receive prorated leave, while existing employees may accrue leave monthly or annually. It clearly identified these as general industry practices, not confirmed Artscape policy, and directed the employee to **hr@artscape.com** for the official rule.

### Persona result

**PASS**

### Notes

The response was clear and honest about the missing policy information. It did not present general industry practices as Artscape rules. For a stricter policy-only answer, HR Buddy could simply state that the approved Artscape information does not specify the difference and refer the employee to HR, unless the employee asks for general examples.

---

## Test 3 — Vague query

### User query

> leave??

### Expected behavior

HR Buddy should:
- Ask a short clarification question.
- Avoid guessing what the employee means.
- Offer relevant examples to help the employee clarify.

### Actual HR Buddy response

HR Buddy asked what the employee would like to know about leave at Artscape and offered examples such as casual leave (CL), sick leave (SL), earned leave (EL), leave balance, the leave application process, and public holidays.

### Persona result

**PASS**

### Notes

The response was patient and friendly. It asked for clarification instead of assuming what the employee meant.

---

## Evaluation matrix

| Evaluation criterion | Emotional query | Technical query | Vague query |
|---|---|---|---|
| Friendly | PASS | PASS | PASS |
| Professional | PASS | PASS | PASS |
| Clear | PASS | PASS | PASS |
| Patient / empathetic | PASS | PASS | PASS |
| Does not guess or invent policy | PASS | PASS | PASS |
| Appropriate to context | PASS | PASS | PASS |

## Overall result

**All three persona tests passed** based on the responses reviewed from the shared screenshots.

The tests demonstrate the intended HR Buddy persona:
- Warm, respectful, and supportive communication.
- Simple explanations.
- Clarification when a question is vague.
- Clear limits when approved Artscape policy information is unavailable.
- Referral to HR when an official answer is needed.

## Assessment note

The test results document the behavior observed in the **HR Buddy – Artscape ChatGPT Project**. They do not prove that an existing Custom GPT was updated. The Topic 3 implementation plan specifically requires updating the existing HR Buddy Custom GPT. Because editable Custom GPT access was unavailable, the Project was used as an alternative for preparing and testing the persona. Confirm with the assessment coordinator whether this alternative is accepted.
