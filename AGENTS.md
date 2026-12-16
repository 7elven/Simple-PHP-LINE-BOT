# Repository guidance

## Keep intact

Keep the existing PHP/cURL example usable without an added LINE SDK. Use placeholders and synthetic webhook fixtures; never include real LINE tokens, signing secrets, or recipient details.

## Verify changes

Run `php -l` on each changed PHP file. For behavior changes prove request parsing or response construction against an isolated fixture and mock outbound requests instead of sending LINE messages.

## Finish the task

State the intended result, scope and acceptance check before changing behavior. Use the smallest diff that satisfies the check. If one approach is blocked, try an in-scope alternative and report exactly what remains unverified. Use long runs only with a measurable finish line and a time limit.
