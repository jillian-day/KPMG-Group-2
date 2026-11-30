# Lab 10: AI Strategy and Outsourcing Decision

**Author:** Aiden Kortze (Risk and Governance Lead)
**Course:** IS 3060, Fall 2026
**Completed:** November 17, 2026

## Summary

An executive proposal on whether Decathlon should use AI to speed up first-stage sorting of returned or second-life sneakers and bags that are missing product identification. A camera model suggests a broad category, and an employee confirms it before the item is routed.

**Recommendation:** approve a limited, supervised pilot (planning budget of $13,662), not an enterprise rollout. The pilot uses a hybrid sourcing model. Process ownership, data, integration, QA and final approval stay internal. Specialist model engineering and image labeling are outsourced.

## Artifacts in this folder

| File | Contents |
|------|----------|
| `AI_Prototype_and_Outsourcing_Evidence.pdf` | The full Lab 10 proposal (business opportunity, proof of concept, project planning, outsourcing analysis, executive recommendation, sources and AI disclosure). The appendix has the evidence screenshots. |
| `WOC_Track_B_Pilot_and_Governance.md` | Track B transfer of the classroom proof of concept: CRM/analytics use case, proposed implementation, cost assumptions, acceptance gates and responsible-AI controls. |

### Evidence included in the PDF

- **Appendix Figure 1:** Trained Teachable Machine image model (Sneaker and Bag classes, 100 samples each) and held-out test 1. The sneaker image was classified as Sneaker 100%.
- **Appendix Figure 2:** Held-out test 2. The bag image was classified as Bag 100%.
- **Appendix Figure 3:** Upwork Image/Object Recognition freelancer search used for the outsourcing analysis and cost estimate (viewed November 17, 2026).

## Prototype details

- Tool: Google Teachable Machine, image model (https://teachablemachine.withgoogle.com/train/image)
- Data: Fashion-MNIST (Zalando Research), the first 100 training examples each of Sneaker and Bag, upscaled to 224 × 224
- Training: 50 epochs, batch size 16, learning rate 0.001
- Result: 2 of 2 held-out test cases correct. This shows feasibility only and does not establish production accuracy.
- The original hosted model/share link was not saved in the available evidence. The training interface link is not a link to the trained model. The PDF contains the trained model and two independent test screenshots, so reviewers do not need a Teachable Machine account.

## Outsourcing and cost

- Search keywords: "computer vision image classification" and "image/object recognition"
- Shortlisted candidates: Muhammad Tariq S. ($35/hr, ML engineering), Syed Fakhr E A. ($10/hr, data annotation), Waylon F. ($130/hr, higher-cost ML alternative)
- Estimate: $10,880 in staffing ($7,680 internal plus $3,200 contractor), plus $1,000 in non-labor costs and 15% contingency, for a total of **$13,662**

## Connection to the WOC project

This lab provides the AI and outsourcing evidence for the team's governance and implementation work. It shows how to test an AI idea with a small proof of concept, estimate staffing and sourcing costs, and keep human oversight and data-privacy controls in place before any rollout. The Decathlon model is a transferable demonstration of supervised category suggestions, not a validated WOC customer-support model. See [the WOC Track B pilot and governance plan](WOC_Track_B_Pilot_and_Governance.md) for the proposed adaptation, independent validation, and build/buy/outsource decision.

## Canvas artifact checklist

| Required evidence | Location |
|---|---|
| Trained model screenshot and two test results | Evidence PDF, appendix figures 1–2 (pages 5–6) |
| Outsourcing candidate search and estimated costs | Evidence PDF, page 3 and appendix figure 3 (page 7) |
| Business case, project roles, outsourcing recommendation, risks and sources | Evidence PDF, pages 1–4 |
| Project/model share link, if available | Not available; evidence is included directly in the PDF |
| WOC implementation and governance connection | WOC Track B pilot and governance plan |
