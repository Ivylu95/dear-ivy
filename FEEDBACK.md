# Feedback for the developer

## Entries

- Rule: a heartbeat sweep whose claim is refused by a failing guard test reports it and stops
  Why: the chat-list emoji guard fails on four chats, so no job can be claimed until the list or the guard is fixed
- Rule: the sample record's forward calendar dates need refreshing before they age out, or the sample check refuses every heartbeat claim
  Why: the sample check also failed (only 2 "Coming up" dates left, 3 needed), alongside the emoji guard, so a stale run lock days old could not be taken over and safeguard-check stays undone
- Rule: the safety-floor pattern should not treat a phrase about ending a relationship as a crisis, and its follow-up counter should reset once a reply judges the match a false positive
  Why: an ordinary breakup update tripped it, and every later turn then demanded the plain safety question in a calm conversation
- Rule: when a local copy rebuilt a blank reminders file and another copy pushed the real one, let the pre-push merge check accept keeping the full list (the blank side has nothing to lose), or let a session forward-merge it without a refusal
  Why: the merge kept the full reminder list and the archive already matched main, yet the check refused it as a lost side three times, and a reset, a fresh clone and an empty "Kept one side" commit were all blocked, so one saved entry sits unpushed in this copy
- Rule: give the reminders-sent log a structured merge (union of entries, newest count per reminder) that the pre-push merge check accepts
  Why: ten session branches all conflicted only in that log; a three-way JSON merge kept every entry and the newer counts, but the check still refused it as a lost side because older count values from the other side were not in the text, so the branches stay unmerged
