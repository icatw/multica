# Review fixture

This document describes a fictional export service.

## Export response

A completed export returns HTTP 200 with the file. Requests for unknown
exports return HTTP 404.

Acceptance checklist:

- A completed export returns HTTP 200 with the file.
- An unknown export returns HTTP 404.
