# Mayflower Law Enforcement Training Institute (LETI)

Officers request LETI certification by opening an issue with the request form. Staff manage the queue with labels.

## Statuses
Each request is a GitHub Issue. Staff change the label:
`pending` → `approved` → `certified`, or `denied`. Close the issue when finished.

## Setup (once)
1. Create a new GitHub repo and push these files to `main`.
2. **Settings → Pages**: deploy from branch `main`, folder `/ (root)`.
3. Open the **Actions** tab and let "Create status labels" run (or run it manually).
4. Give staff **Triage** access or higher so they can set labels. Officers only need a GitHub account.

The site appears at `https://<owner>.github.io/<repo>/`. The repo must be public for the live queue on the page to load. If you need it private, remove the queue section and use the Issues tab instead.
