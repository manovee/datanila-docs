# Datanila documentation

This Mintlify site covers using Datanila, managing a workspace, and running a self-hosted instance.

## Preview locally

Install the Mintlify CLI and start the preview from this directory.

```sh
npm install -g mint
mint dev --no-open
```

Open the URL the CLI prints. If port 3000 is in use, run `mint dev --no-open --port 3333`.

## Update the docs

1. Check the behavior in an authorized Datanila checkout. Record the release or source snapshot in the review notes.
2. Update the affected guides when a UI label, permission, or deployment prerequisite changes. If you move a published page, add a redirect from its old URL.
3. Use the [fictional business datasets](examples) for worked examples. Capture a saved result, an active filter, or another decision the reader needs to make in Datanila. Check the visible labels and figures against the downloadable file, active scope, and application release.

Keep review notes, unpublished API exports, and operator-only details outside the files Mintlify serves.

## Verify changes

```sh
mint validate
mint broken-links --check-anchors --check-snippets --check-redirects
```

Run commands and recompute figures independently. Before publishing, record Astra's review of each page and asset. Send any item you change after sign-off back for review.
