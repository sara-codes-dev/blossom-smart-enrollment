# Blossom – Smart Enrollment Assistant

**Portfolio demo by Sara Aharipour | n8n · AI agents · Human-in-the-loop**

Blossom demonstrates an enrollment workflow for an online language academy. It replaces manual registration, preliminary placement and demo scheduling with a guided intake form, a personalized study recommendation, and explicit approval by both the learner and the teacher.

> Demonstration only. These exports are sanitized and inactive. They require configuration and are not ready for production. The three workflows include the branded form designs and a separate welcome page.

## How it works
## Preview

### Welcome page
![Blossom welcome page](welcome.png)

### Student registration
![Blossom registration form](registration.png)

```mermaid
flowchart TD
  W[Welcome page] --> A[Registration form]
  A --> B[Normalize and check duplicates]
  B --> C[Save registration]
  C --> D[30-question language placement test]
  D --> E[Deterministic grading and provisional level]
  E --> F[AI study plan + read-only calendar check]
  F --> G[Validate candidate slots]
  G --> H{Learner confirms a slot?}
  H -- Yes --> I[Recheck availability and eligibility]
  H -- No --> J[End without booking]
  I --> K[Save pending request]
  K --> L[Telegram teacher approval]
  L --> M{Approved?}
  M -- No --> N[Mark not approved]
  M -- Yes --> O[Reload request and recheck calendar]
  O --> P{Slot still available?}
  P -- Yes --> Q[Create Google Calendar event and save booking]
  P -- No --> R[Mark unavailable]
  Q --> S[Send test notification]
  N --> S
  R --> S
```

- Four language tracks: English, Turkish, French and German.
- Placement uses 30 multiple-choice questions per language, with five per CEFR-inspired level (A1–C2). Results are provisional, not a certified CEFR assessment.
- Groq-powered educational advisor returns a structured short study plan and suggested time slots. Booking is handled by deterministic nodes rather than AI.
- Google Calendar availability is checked before the learner's request and again after the teacher's approval.
- Telegram approval is asynchronous, allowing the form to finish with a pending status.
- The approval workflow creates a calendar event, stores its ID, and sends a test email only after the appropriate branch completes.

## Files

| File | Purpose |
| --- | --- |
| welcome.json | Branded welcome page and redirect to enrollment |
| smart-enrollment.json | Intake, placement, recommendation, learner confirmation |
| teacher-approval.json | Telegram teacher review, final availability, booking, notification |

Original registration data, the actual question bank and its answer keys are deliberately excluded. No API keys, account references, personal email, chat IDs or original webhook IDs are included.

## Import and configure

1. Import all three JSON files into a test n8n workspace. Leave them unpublished.
2. Create the two Data Tables described below. Load your own synthetic question bank; actual records and private answer keys are not distributed.
3. In each Data Table node reselect the correct table in the dropdown (the exports contain placeholder IDs).
4. Connect your Groq, Google Calendar, Telegram and Gmail credentials. Create a dedicated test calendar and select it consistently across all calendar nodes.
5. Start your Telegram bot from the teacher's own private chat and enter that test chat ID. Keep approval access restricted to the intended teacher.
6. In the main workflow's **Request Teacher Approval** node, select the imported teacher-approval workflow. Confirm its registration_id input and leave wait-for-completion off.
7. Replace test-inbox@example.com with an inbox you control. Do not send real student emails during testing.
8. In the **welcome** workflow's Form Ending node, replace the placeholder URL with the main workflow's Form Trigger **Test URL**.
9. With the main workflow listening for a test submission, execute the welcome workflow and click Proceed. If the test listener expires, execute the main workflow again and refresh the redirected page. Use fictional student data only. The booking eligibility and teacher's pending-request gates intentionally require form_mode = test.

### Data tables

**blossom_registrations**: registration_key, full_name, email, language, age_group, current_level, learning_goal, start_time, submitted_at, form_mode, status, placement_level, slot_id, requested_start_at, requested_end_at (String); placement_score (Number). n8n supplies id, createdAt, updatedAt.

**placement_questions**: question_id, language, level, skill, question, option_a, option_b, option_c, option_d, correct_option (String); points (Number); active (Boolean). Use exactly 30 active questions per language: five per level A1 through C2. correct_option is A, B, C or D; each item is worth one point in the current grading code. Keep answers private.

## Test evidence and known limitations

- Demonstrated: separate welcome screen and redirect to the registration Test URL (with the main test listener active).
- Demonstrated: successful synthetic learner registration, placement, slot selection, teacher approval, recheck, calendar event creation, saved booking ID and a test email.
- Demonstrated: teacher rejection reaches Mark Not Approved without creating an event. The rejection email connection was added subsequently; it still needs end-to-end testing.
- Still to verify: learner decline, no available slots, expired or changed request, teacher timeout, duplicate enrollment, and simultaneous requests for the same time. The date/changed-request guard currently stops on its false branch without sending a notification. This sanitized copy explicitly requires all conditions (registration ID, pending status, and test mode) for Mark Not Approved; that small safety correction has not been run end to end.
- The final availability check reduces conflicts, but it does not guarantee atomic reservation across simultaneous requests. A production deployment needs transactional or serialized booking, stronger approval authorization, retry/error handling, privacy and retention policies, and verified notification delivery.
- The three supplied JSON files were checked for valid syntax, connection references, and removal of private account locators after sanitization. The sanitized exports have not been imported or executed with replacement credentials. Four disconnected experimental nodes were omitted from the main workflow.

## Design

The welcome page uses a plum floral mark, serif title and a soft pastel gradient. The registration page includes an illustrated sakura backdrop and responsive pastel cards. The placement questionnaire uses multi-color cards in a two-column desktop layout with a single-column mobile breakpoint. Slot-selection and completion forms use the same branded palette. Appearance of the welcome and placement screens was checked visually; mobile behavior and the final styled completion screen still need verification.

The welcome screen is a separate workflow to preserve the enrollment logic. It is intended for the test-form journey; production publishing and live student notification are not included.

## Technology

n8n Forms, Data Tables, JavaScript, Groq chat model, Structured Output Parser, Google Calendar, Telegram and Gmail.

Official n8n references: [Form Trigger](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.formtrigger/) · [Multi-step Form](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.form/)
