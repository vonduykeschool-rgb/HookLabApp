# Hook Lab

A Drafter website that works as a vault for song fragments. Save lyric and melody ideas tagged by mood, filter them, mark favorites, and shuffle them into random 4-line stanzas.

- **Live site:** https://vonduykeschool-rgb.github.io/HookLabApp/
- **Planning document:** [plan.pdf](plan.pdf)
- **Walkthrough video (original version):** [HookLab: Demo Video](https://youtu.be/CxDDnozqGio)

## How to use it

1. **Add:** type a lyric or melody idea, pick its mood and kind, and click **Save**. Empty text is not saved.
2. **Vault:** choose a mood in the dropdown, then click **Filter**. Click **Open** under a fragment to see it on its own page.
3. **Fragment page:** **Favorite** marks it with a `*`. When it is already a favorite, the button reads **Unfavorite**. **Delete** removes it right away, with no undo.
4. **Stanza:** pick a mood and click **Shuffle**. It picks 4 random fragments with that mood, so you need at least 4 saved in that mood. The mood you picked stays selected for the next shuffle.

## Changes after user testing

- The Vault shows "Choose a mood, then click Filter." above the mood dropdown.
- When a filter has no matches, the Vault says "No Happy fragments yet." (with the mood's name) instead of "No fragments yet."
- The Favorite button reads "Unfavorite" when the fragment is already a favorite.
- The Stanza page remembers the last mood you shuffled (new `stanza_mood` field in `State`).
- The Stanza page explains what Shuffle does and that it needs 4 fragments of one mood.
- Going to the home page clears old messages, so "Text can't be empty." no longer reappears later.

Author: Justin Von Duyke (Justinvd@udel.edu)
