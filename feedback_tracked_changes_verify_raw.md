---
name: feedback-tracked-changes-verify-raw
description: "Before reporting any tracked-change deletion/insertion in a .docx, list each w:ins/w:del separately (never merge adjacent ones) and check the exact deleted text; a deleted bracket is not a deleted word"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 7951d522-f3e0-48cc-b735-b7905ae93e02
  modified: 2026-12-11T15:56:12.860Z
---

When reviewing a redlined .docx, list every `w:ins` and `w:del` as its own item with its exact text, and quote that text for each claim in the review. Never collapse adjacent change markers into one span.

**Why:** On 2026-12-11, in the EG term sheet review (ARF 8 Dec markup), I reported that ARF had deleted "gross" (Row 15) and "reproduce" (Row 9). Neil Lane had only deleted the square brackets around those words, which accepts them. My extraction script merged neighbouring changes, and I stated the result as fact without checking the raw XML. The review was built on two wrong risks. Vas asked how he could trust me. This was a breach of [[feedback_never_invent_unflagged]].

**How to apply:** For any change that moves a risk ranking or reaches Greg, check it against the unmerged list of changes before writing it down. Deletions of 1 or 2 characters (brackets, punctuation) mean a term was accepted or tidied, not removed. Related: [[feedback_verify_claims]], [[feedback_never_count_from_partial_read]].
