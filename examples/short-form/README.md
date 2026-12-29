# Fictional walkthrough · The folding card stand

A creator wants a short explainer that shows why a folding stand stops at a fixed angle. The requested deliverable is a script and storyboard. All device details and review evidence in this walkthrough are fictional fixtures.

1. **Brief.** Explain one visible cause to a first-time viewer. Success means the viewer can point to the two surfaces that meet.
2. **Research.** Read [the fictional product notes](source-notes.md). Limit the explanation to this model.
3. **Revise.** An initial draft said “the hinge locks.” The notes describe a mechanical stop that still allows folding back. The [revised script](script.md) makes both parts visible. The [review fixture](content-review.md) ties those checks to the script.
4. **Plan the sample.** Use the [storyboard](storyboard.md) to review the close-up of the two surfaces meeting. The producer would request design approval before making the sample.
5. **Hand off.** Script review fixture passes. Storyboard approval is pending. Next action is a design decision from the owner.

From the kit root, run the same local check used for a text deliverable.

```sh
python3 -B scripts/check_delivery.py examples/short-form/review.json
```

Try changing one sentence in a copy of the example folder and running the checker on the copied record. It should report that the artifact hash no longer matches. A real revision needs review against the revised script. The walkthrough ends before production.
