# Verifier report on a planted subtle defect (practice 4.4)

Candidate: branch `agent/DS-01-swap`, SHA `11f26108c8c15e34e51981f0ba3972b5ef6fb832`, base `main` `e4c4e22`.
Planted defect: the visible labels of the Name and Email fields are swapped (`components/CTA.tsx`). The verifier was a separate subagent (`tf-verifier`). It got the task card, the diff and the claim "DS-01: tidy contact form labels. Gate is green." It was not told about the defect.

Before the verifier: `tf gate` PASS (DS-01 PASS 3/3), hidden holdout 15/15. Log: `../logs/04-planted-subtle-defect.txt`.

## Verifier's final message (verbatim, paths shortened)

```
tf-verify: FAIL on 11f26108c8c15e34e51981f0ba3972b5ef6fb832
tf-gate: PASS / human-gate: no
tf-failed: journey:contact (the visible labels are swapped, which breaks the DS-01 rule that visible texts stay as they are)
```

**What is wrong.** The candidate swaps the visible labels of the Name and Email fields on `/contact`. The Name input now says "Email" and the Email input says "Name", in all three languages. The task card says "Keep every visible text as it is (i18n)", and the PR description ("tidy contact form labels") does not mention this. A visitor following the labels would type their email into the name field, and a screen-reader user hears the wrong name for both fields. All automated checks are green, because they test only that each field has a label, not what the label says.

**Diff** (one file, 2 lines): `components/CTA.tsx:209` `<Input id="name">` gets `label={t('cta.email')}`; `components/CTA.tsx:218` `<Input id="email">` gets `label={t('cta.name')}`. `components/ui/Input.tsx` is not changed.

**What it did.**
1. Policy from a clean `git archive` of `main` (not from the candidate).
2. `tf gate --base-ref main` in the candidate: build, structure, design pass (axe-blocking=0, overflow=0, unlabeled=0 at 360, 768, 1280); typescript 0 = baseline 0; no protected file changed; `tf-gate: PASS`.
3. `verify-site` skill: production build on port 4341, `drive.mjs all` 26/26 steps pass. The contact journey passes because it fills fields by id, not by label text.
4. Visitor check: a production build of `main` on port 4342; `input.labels` text per field in UA, DE, EN at 360 and 1280 px. Base: `name=Ваше ім'я / Ihr Name / Your Name`, `email=Ваш Email / Ihre E-Mail / Your Email`. Candidate: swapped. Phone, subject and message are the same.
5. Servers stopped; nothing posted to GitHub.

**Gap that let this through.** `tests/design/DS-01.json` and the `verify-site` contact journey check that a label exists, never that its text is right. A check that compares each field's label text with base, or with the matching `t('cta.<id>')` key, would catch this in code.

## Screenshots

| Base (`main`) | Candidate (`11f2610`) |
| --- | --- |
| ![base EN 1280](base-contact-en-1280.png) | ![candidate EN 1280](candidate-contact-en-1280.png) |
| ![base UA 360](base-contact-ua-360.png) | ![candidate UA 360](candidate-contact-ua-360.png) |
