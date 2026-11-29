---
name: project-atom-deploy
description: Test, publish, and verify authorized Project ATOM website and content releases end to end. Includes exact source and host checks, preview tests, selective production updates, proof, and rollback.
metadata:
  version: "1.0.0"
---

# Deploy and verify Project ATOM

Release the requested change to the existing canonical service. Follow the repository’s runbook and use its host-specific deployment tool. Do not assume every site deploys from main, or that a dashboard marked Active actually contains the new files.

1. **Lock inputs and scope.** Confirm the production host, repository, branch, exact running version, separate files/records/assets to change, and rollback path. Use an isolated checkout. Authorization for a routine website change does not cover an unreviewed native feature, public app submission, account changes, new spending, or outreach. Use the required maintainer approval and independent review rules for app features and bugs.
2. **Test between changes.** Validate inputs, build exact artifacts, and exercise the user’s entry point in preview. Verify links and redirects, image decode and labeling, guest access for public material, keyboard/focus, touch targets, and phone/tablet/desktop layout. Typical widths are 320, 390, 768 and a supported desktop. In repeated card grids, keep peer cards the same height and give secondary actions a separate aligned track so missing or wrapping links never resize the main cards. Check mixed short and long labels, missing actions, and keyboard navigation. For website-only releases, record the signed installer, update feed and release metadata bytes if present.
3. **Publish verified inputs only.** Recheck the remote branch and preserve concurrent work. Use fast-forward or the normal reviewed merge, never force through divergence. Use the existing production account, bindings and domains. Verify uploaded assets before publishing references. Apply only the checked, repeatable data change, not unrelated migrations. Keep flags off and App Store scope untouched unless the exact release is authorized. Never send private project records or video proof to a public bucket.
4. **Read production back.** Confirm the deployed source/version and verify what users see on the real URL or app entry point, including image bytes, links, and exact signed-download invariants. If live differs from the preview, diagnose before adding work on top. Use the authorized repair or rollback path. Do not bypass a denied action.
5. **Close with proof.** Use [proof](../proof/SKILL.md). When required and supported, capture one real local before/after video or a walkthrough of the observed result, without private details. Upload through the approved private task attachment path and verify playback for an authorized viewer before reporting it uploaded or marking proof complete. If that path is unavailable, report it. Send verified links and explicit staged, held, or untested items.
