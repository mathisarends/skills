---
name: create-issue
description: >
  Write and file a GitHub or GitLab issue that a person can understand
  without the code or chat. Use when asked to create, write or file an issue,
  including one for another repository.
---

# Create an issue

1. Find the repository that owns the problem. It may be a dependency of
   the current project. Check the behavior against its current version.
2. Search open and closed issues. If one covers the problem, link it and
   offer to add the new evidence there instead.
3. Write one problem per issue, following the repository's template and
   language. Remove secrets and details of private projects.
4. File it when the user asked for that. Otherwise show the draft.
   Return the URL.

## Write for a person

Title: name what goes wrong or what becomes possible, not the code change.
Open with two or three sentences: who is affected, what happens and why
it matters. Someone who stops there should understand the issue.

- **Bug** — What happens, what should happen and the smallest reproduction
  with real output. Add the cause only if verified.
- **Improvement** — What is hard today, a real example and how it would look
  afterwards. Mark the solution as a proposal.

End with "Done when": one to four results a user can observe. Put open
questions and technical detail last. Omit empty sections.
