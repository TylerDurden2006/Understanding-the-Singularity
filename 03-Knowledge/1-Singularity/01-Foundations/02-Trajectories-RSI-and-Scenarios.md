---
title: AI trajectories and recursive improvement
tags:
- singularity
- reference
updated: '2026-12-13'
---

[[03-Knowledge/1-Singularity/README|Singularity]]  /  Foundations  /  02

# AI trajectories and recursive improvement

> [!info]- How to read the corrections
> The notes beside each claim give the current interpretation. Where the earlier argument goes further, the qualification takes precedence. See the [[03-Knowledge/1-Singularity/06-Receipts-Critiques-and-Falsifiers/04-Singularity-First-Principles-Audit|first-principles audit]] for the reasoning.

**What has to happen before faster research leads to faster deployment?**

Recursive self-improvement means that a system helps build a more capable successor. The important interval runs from a proposed change to evidence that the change works. A faster proposal has little effect if experiments consume most of that interval.

<img alt="A research cycle — Propose · Design a change · Test · Run an experiment · Reuse · Apply the result" width="720" src="data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSI3MjAiIGhlaWdodD0iNDIxIiB2aWV3Qm94PSIwIDAgNzIwIDQyMSIgcm9sZT0iaW1nIj48dGl0bGU+QSByZXNlYXJjaCBjeWNsZTwvdGl0bGU+PGRlc2M+UHJvcG9zZSDCtyBEZXNpZ24gYSBjaGFuZ2UgwrcgVGVzdCDCtyBSdW4gYW4gZXhwZXJpbWVudCDCtyBSZXVzZSDCtyBBcHBseSB0aGUgcmVzdWx0PC9kZXNjPjxyZWN0IHdpZHRoPSI3MjAiIGhlaWdodD0iNDIxIiByeD0iMTQiIGZpbGw9IiNGQUY5RjYiLz48dGV4dCB4PSIyOSIgeT0iMzkiIGZvbnQtZmFtaWx5PSInU2Vnb2UgVUknLCBBcmlhbCwgc2Fucy1zZXJpZiIgZm9udC1zaXplPSIxOCIgdGV4dC1hbmNob3I9InN0YXJ0IiBmaWxsPSIjNDY1QjZEIiBmb250LXdlaWdodD0iNjAwIj5TSU5HVUxBUklUWSAgICAvICAgIDEyICAgwrcgICAwMTwvdGV4dD48dGV4dCB4PSI2OTAiIHk9IjM5IiBmb250LWZhbWlseT0iJ1NlZ29lIFVJJywgQXJpYWwsIHNhbnMtc2VyaWYiIGZvbnQtc2l6ZT0iMTgiIHRleHQtYW5jaG9yPSJlbmQiIGZpbGw9IiNBQjQzMjkiIGZvbnQtd2VpZ2h0PSI2MDAiPkNPTkNFUFQ8L3RleHQ+PHBhdGggZD0iTTMwIDU3SDY5MCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjRDdEMUM1IiBzdHJva2Utd2lkdGg9IjEuNCIgc3Ryb2tlLW9wYWNpdHk9IjEiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIvPjx0ZXh0IHg9IjI5IiB5PSIxMDgiIGZvbnQtZmFtaWx5PSJHZW9yZ2lhLCAnVGltZXMgTmV3IFJvbWFuJywgc2VyaWYiIGZvbnQtc2l6ZT0iMzYiIHRleHQtYW5jaG9yPSJzdGFydCIgZmlsbD0iIzE5MzU1NCIgZm9udC13ZWlnaHQ9IjQwMCI+QSByZXNlYXJjaCBjeWNsZTwvdGV4dD48dGV4dCB4PSIzMjAiIHk9IjE2OSIgZm9udC1mYW1pbHk9IidTZWdvZSBVSScsIEFyaWFsLCBzYW5zLXNlcmlmIiBmb250LXNpemU9IjI1IiB0ZXh0LWFuY2hvcj0ic3RhcnQiIGZpbGw9IiNBQjQzMjkiIGZvbnQtd2VpZ2h0PSI2MDAiPlByb3Bvc2U8L3RleHQ+PHRleHQgeD0iMzIwIiB5PSIyMDMiIGZvbnQtZmFtaWx5PSInU2Vnb2UgVUknLCBBcmlhbCwgc2Fucy1zZXJpZiIgZm9udC1zaXplPSIyMyIgdGV4dC1hbmNob3I9InN0YXJ0IiBmaWxsPSIjMTkzNTU0IiBmb250LXdlaWdodD0iNDAwIj5EZXNpZ24gYSBjaGFuZ2U8L3RleHQ+PHBhdGggZD0iTTMyMCAyMjdINjg4IiBmaWxsPSJub25lIiBzdHJva2U9IiNEN0QxQzUiIHN0cm9rZS13aWR0aD0iMSIgc3Ryb2tlLW9wYWNpdHk9IjEiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIvPjxwYXRoIGQ9Ik0zNCAxNDhRMTAyIDE0OCAxNDggMTY5LjYgVDI3NCAxNDgiIGZpbGw9Im5vbmUiIHN0cm9rZT0iI0FCNDMyOSIgc3Ryb2tlLXdpZHRoPSIxLjYiIHN0cm9rZS1vcGFjaXR5PSIwLjc4IiBzdHJva2UtbGluZWNhcD0icm91bmQiLz48cGF0aCBkPSJNMzQgMTUzUTEwMiAxNTMgMTQ4IDE3MC42IFQyNzQgMTUzIiBmaWxsPSJub25lIiBzdHJva2U9IiNBQjQzMjkiIHN0cm9rZS13aWR0aD0iMS42IiBzdHJva2Utb3BhY2l0eT0iMC43OCIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIi8+PHBhdGggZD0iTTM0IDE1OFExMDIgMTU4IDE0OCAxNzEuNiBUMjc0IDE1OCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjQUI0MzI5IiBzdHJva2Utd2lkdGg9IjEuNiIgc3Ryb2tlLW9wYWNpdHk9IjAuNzgiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIvPjxwYXRoIGQ9Ik0zNCAxNjNRMTAyIDE2MyAxNDggMTcyLjYgVDI3NCAxNjMiIGZpbGw9Im5vbmUiIHN0cm9rZT0iI0FCNDMyOSIgc3Ryb2tlLXdpZHRoPSIxLjYiIHN0cm9rZS1vcGFjaXR5PSIwLjc4IiBzdHJva2UtbGluZWNhcD0icm91bmQiLz48cGF0aCBkPSJNMzQgMTY4UTEwMiAxNjggMTQ4IDE3My42IFQyNzQgMTY4IiBmaWxsPSJub25lIiBzdHJva2U9IiNBQjQzMjkiIHN0cm9rZS13aWR0aD0iMS42IiBzdHJva2Utb3BhY2l0eT0iMC43OCIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIi8+PHBhdGggZD0iTTM0IDE3M1ExMDIgMTczIDE0OCAxNzQuNiBUMjc0IDE3MyIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjQUI0MzI5IiBzdHJva2Utd2lkdGg9IjEuNiIgc3Ryb2tlLW9wYWNpdHk9IjAuNzgiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIvPjxwYXRoIGQ9Ik0zNCAxNzhRMTAyIDE3OCAxNDggMTc1LjYgVDI3NCAxNzgiIGZpbGw9Im5vbmUiIHN0cm9rZT0iI0FCNDMyOSIgc3Ryb2tlLXdpZHRoPSIxLjYiIHN0cm9rZS1vcGFjaXR5PSIwLjc4IiBzdHJva2UtbGluZWNhcD0icm91bmQiLz48cGF0aCBkPSJNMzQgMTgzUTEwMiAxODMgMTQ4IDE3Ni42IFQyNzQgMTgzIiBmaWxsPSJub25lIiBzdHJva2U9IiNBQjQzMjkiIHN0cm9rZS13aWR0aD0iMS42IiBzdHJva2Utb3BhY2l0eT0iMC43OCIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIi8+PHBhdGggZD0iTTM0IDE4OFExMDIgMTg4IDE0OCAxNzcuNiBUMjc0IDE4OCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjQUI0MzI5IiBzdHJva2Utd2lkdGg9IjEuNiIgc3Ryb2tlLW9wYWNpdHk9IjAuNzgiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIvPjxwYXRoIGQ9Ik0zNCAxOTNRMTAyIDE5MyAxNDggMTc4LjYgVDI3NCAxOTMiIGZpbGw9Im5vbmUiIHN0cm9rZT0iI0FCNDMyOSIgc3Ryb2tlLXdpZHRoPSIxLjYiIHN0cm9rZS1vcGFjaXR5PSIwLjc4IiBzdHJva2UtbGluZWNhcD0icm91bmQiLz48cGF0aCBkPSJNMzQgMTk4UTEwMiAxOTggMTQ4IDE3OS42IFQyNzQgMTk4IiBmaWxsPSJub25lIiBzdHJva2U9IiNBQjQzMjkiIHN0cm9rZS13aWR0aD0iMS42IiBzdHJva2Utb3BhY2l0eT0iMC43OCIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIi8+PHBhdGggZD0iTTM0IDIwM1ExMDIgMjAzIDE0OCAxODAuNiBUMjc0IDIwMyIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjQUI0MzI5IiBzdHJva2Utd2lkdGg9IjEuNiIgc3Ryb2tlLW9wYWNpdHk9IjAuNzgiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIvPjxjaXJjbGUgY3g9IjI5MiIgY3k9IjE3OCIgcj0iMy43IiBmaWxsPSIjQUI0MzI5Ii8+PHRleHQgeD0iMzIwIiB5PSIyNjEiIGZvbnQtZmFtaWx5PSInU2Vnb2UgVUknLCBBcmlhbCwgc2Fucy1zZXJpZiIgZm9udC1zaXplPSIyNSIgdGV4dC1hbmNob3I9InN0YXJ0IiBmaWxsPSIjMTc2NTUzIiBmb250LXdlaWdodD0iNjAwIj5UZXN0PC90ZXh0Pjx0ZXh0IHg9IjMyMCIgeT0iMjk1IiBmb250LWZhbWlseT0iJ1NlZ29lIFVJJywgQXJpYWwsIHNhbnMtc2VyaWYiIGZvbnQtc2l6ZT0iMjMiIHRleHQtYW5jaG9yPSJzdGFydCIgZmlsbD0iIzE5MzU1NCIgZm9udC13ZWlnaHQ9IjQwMCI+UnVuIGFuIGV4cGVyaW1lbnQ8L3RleHQ+PHBhdGggZD0iTTMyMCAzMTlINjg4IiBmaWxsPSJub25lIiBzdHJva2U9IiNEN0QxQzUiIHN0cm9rZS13aWR0aD0iMSIgc3Ryb2tlLW9wYWNpdHk9IjEiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIvPjxwYXRoIGQ9Ik0zNCAyNDBRMTAyIDI0MCAxNDggMjYxLjYgVDI3NCAyNDAiIGZpbGw9Im5vbmUiIHN0cm9rZT0iIzE3NjU1MyIgc3Ryb2tlLXdpZHRoPSIxLjYiIHN0cm9rZS1vcGFjaXR5PSIwLjc4IiBzdHJva2UtbGluZWNhcD0icm91bmQiLz48cGF0aCBkPSJNMzQgMjQ1UTEwMiAyNDUgMTQ4IDI2Mi42IFQyNzQgMjQ1IiBmaWxsPSJub25lIiBzdHJva2U9IiMxNzY1NTMiIHN0cm9rZS13aWR0aD0iMS42IiBzdHJva2Utb3BhY2l0eT0iMC43OCIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIi8+PHBhdGggZD0iTTM0IDI1MFExMDIgMjUwIDE0OCAyNjMuNiBUMjc0IDI1MCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjMTc2NTUzIiBzdHJva2Utd2lkdGg9IjEuNiIgc3Ryb2tlLW9wYWNpdHk9IjAuNzgiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIvPjxwYXRoIGQ9Ik0zNCAyNTVRMTAyIDI1NSAxNDggMjY0LjYgVDI3NCAyNTUiIGZpbGw9Im5vbmUiIHN0cm9rZT0iIzE3NjU1MyIgc3Ryb2tlLXdpZHRoPSIxLjYiIHN0cm9rZS1vcGFjaXR5PSIwLjc4IiBzdHJva2UtbGluZWNhcD0icm91bmQiLz48cGF0aCBkPSJNMzQgMjYwUTEwMiAyNjAgMTQ4IDI2NS42IFQyNzQgMjYwIiBmaWxsPSJub25lIiBzdHJva2U9IiMxNzY1NTMiIHN0cm9rZS13aWR0aD0iMS42IiBzdHJva2Utb3BhY2l0eT0iMC43OCIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIi8+PHBhdGggZD0iTTM0IDI2NVExMDIgMjY1IDE0OCAyNjYuNiBUMjc0IDI2NSIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjMTc2NTUzIiBzdHJva2Utd2lkdGg9IjEuNiIgc3Ryb2tlLW9wYWNpdHk9IjAuNzgiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIvPjxwYXRoIGQ9Ik0zNCAyNzBRMTAyIDI3MCAxNDggMjY3LjYgVDI3NCAyNzAiIGZpbGw9Im5vbmUiIHN0cm9rZT0iIzE3NjU1MyIgc3Ryb2tlLXdpZHRoPSIxLjYiIHN0cm9rZS1vcGFjaXR5PSIwLjc4IiBzdHJva2UtbGluZWNhcD0icm91bmQiLz48cGF0aCBkPSJNMzQgMjc1UTEwMiAyNzUgMTQ4IDI2OC42IFQyNzQgMjc1IiBmaWxsPSJub25lIiBzdHJva2U9IiMxNzY1NTMiIHN0cm9rZS13aWR0aD0iMS42IiBzdHJva2Utb3BhY2l0eT0iMC43OCIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIi8+PHBhdGggZD0iTTM0IDI4MFExMDIgMjgwIDE0OCAyNjkuNiBUMjc0IDI4MCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjMTc2NTUzIiBzdHJva2Utd2lkdGg9IjEuNiIgc3Ryb2tlLW9wYWNpdHk9IjAuNzgiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIvPjxwYXRoIGQ9Ik0zNCAyODVRMTAyIDI4NSAxNDggMjcwLjYgVDI3NCAyODUiIGZpbGw9Im5vbmUiIHN0cm9rZT0iIzE3NjU1MyIgc3Ryb2tlLXdpZHRoPSIxLjYiIHN0cm9rZS1vcGFjaXR5PSIwLjc4IiBzdHJva2UtbGluZWNhcD0icm91bmQiLz48cGF0aCBkPSJNMzQgMjkwUTEwMiAyOTAgMTQ4IDI3MS42IFQyNzQgMjkwIiBmaWxsPSJub25lIiBzdHJva2U9IiMxNzY1NTMiIHN0cm9rZS13aWR0aD0iMS42IiBzdHJva2Utb3BhY2l0eT0iMC43OCIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIi8+PHBhdGggZD0iTTM0IDI5NVExMDIgMjk1IDE0OCAyNzIuNiBUMjc0IDI5NSIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjMTc2NTUzIiBzdHJva2Utd2lkdGg9IjEuNiIgc3Ryb2tlLW9wYWNpdHk9IjAuNzgiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIvPjxjaXJjbGUgY3g9IjI5MiIgY3k9IjI3MCIgcj0iMy43IiBmaWxsPSIjMTc2NTUzIi8+PHRleHQgeD0iMzIwIiB5PSIzNTMiIGZvbnQtZmFtaWx5PSInU2Vnb2UgVUknLCBBcmlhbCwgc2Fucy1zZXJpZiIgZm9udC1zaXplPSIyNSIgdGV4dC1hbmNob3I9InN0YXJ0IiBmaWxsPSIjMTkzNTU0IiBmb250LXdlaWdodD0iNjAwIj5SZXVzZTwvdGV4dD48dGV4dCB4PSIzMjAiIHk9IjM4NyIgZm9udC1mYW1pbHk9IidTZWdvZSBVSScsIEFyaWFsLCBzYW5zLXNlcmlmIiBmb250LXNpemU9IjIzIiB0ZXh0LWFuY2hvcj0ic3RhcnQiIGZpbGw9IiMxOTM1NTQiIGZvbnQtd2VpZ2h0PSI0MDAiPkFwcGx5IHRoZSByZXN1bHQ8L3RleHQ+PHBhdGggZD0iTTM0IDMzMlExMDIgMzMyIDE0OCAzNTMuNiBUMjc0IDMzMiIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjMTkzNTU0IiBzdHJva2Utd2lkdGg9IjEuNiIgc3Ryb2tlLW9wYWNpdHk9IjAuNzgiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIvPjxwYXRoIGQ9Ik0zNCAzMzdRMTAyIDMzNyAxNDggMzU0LjYgVDI3NCAzMzciIGZpbGw9Im5vbmUiIHN0cm9rZT0iIzE5MzU1NCIgc3Ryb2tlLXdpZHRoPSIxLjYiIHN0cm9rZS1vcGFjaXR5PSIwLjc4IiBzdHJva2UtbGluZWNhcD0icm91bmQiLz48cGF0aCBkPSJNMzQgMzQyUTEwMiAzNDIgMTQ4IDM1NS42IFQyNzQgMzQyIiBmaWxsPSJub25lIiBzdHJva2U9IiMxOTM1NTQiIHN0cm9rZS13aWR0aD0iMS42IiBzdHJva2Utb3BhY2l0eT0iMC43OCIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIi8+PHBhdGggZD0iTTM0IDM0N1ExMDIgMzQ3IDE0OCAzNTYuNiBUMjc0IDM0NyIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjMTkzNTU0IiBzdHJva2Utd2lkdGg9IjEuNiIgc3Ryb2tlLW9wYWNpdHk9IjAuNzgiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIvPjxwYXRoIGQ9Ik0zNCAzNTJRMTAyIDM1MiAxNDggMzU3LjYgVDI3NCAzNTIiIGZpbGw9Im5vbmUiIHN0cm9rZT0iIzE5MzU1NCIgc3Ryb2tlLXdpZHRoPSIxLjYiIHN0cm9rZS1vcGFjaXR5PSIwLjc4IiBzdHJva2UtbGluZWNhcD0icm91bmQiLz48cGF0aCBkPSJNMzQgMzU3UTEwMiAzNTcgMTQ4IDM1OC42IFQyNzQgMzU3IiBmaWxsPSJub25lIiBzdHJva2U9IiMxOTM1NTQiIHN0cm9rZS13aWR0aD0iMS42IiBzdHJva2Utb3BhY2l0eT0iMC43OCIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIi8+PHBhdGggZD0iTTM0IDM2MlExMDIgMzYyIDE0OCAzNTkuNiBUMjc0IDM2MiIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjMTkzNTU0IiBzdHJva2Utd2lkdGg9IjEuNiIgc3Ryb2tlLW9wYWNpdHk9IjAuNzgiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIvPjxwYXRoIGQ9Ik0zNCAzNjdRMTAyIDM2NyAxNDggMzYwLjYgVDI3NCAzNjciIGZpbGw9Im5vbmUiIHN0cm9rZT0iIzE5MzU1NCIgc3Ryb2tlLXdpZHRoPSIxLjYiIHN0cm9rZS1vcGFjaXR5PSIwLjc4IiBzdHJva2UtbGluZWNhcD0icm91bmQiLz48cGF0aCBkPSJNMzQgMzcyUTEwMiAzNzIgMTQ4IDM2MS42IFQyNzQgMzcyIiBmaWxsPSJub25lIiBzdHJva2U9IiMxOTM1NTQiIHN0cm9rZS13aWR0aD0iMS42IiBzdHJva2Utb3BhY2l0eT0iMC43OCIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIi8+PHBhdGggZD0iTTM0IDM3N1ExMDIgMzc3IDE0OCAzNjIuNiBUMjc0IDM3NyIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjMTkzNTU0IiBzdHJva2Utd2lkdGg9IjEuNiIgc3Ryb2tlLW9wYWNpdHk9IjAuNzgiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIvPjxwYXRoIGQ9Ik0zNCAzODJRMTAyIDM4MiAxNDggMzYzLjYgVDI3NCAzODIiIGZpbGw9Im5vbmUiIHN0cm9rZT0iIzE5MzU1NCIgc3Ryb2tlLXdpZHRoPSIxLjYiIHN0cm9rZS1vcGFjaXR5PSIwLjc4IiBzdHJva2UtbGluZWNhcD0icm91bmQiLz48cGF0aCBkPSJNMzQgMzg3UTEwMiAzODcgMTQ4IDM2NC42IFQyNzQgMzg3IiBmaWxsPSJub25lIiBzdHJva2U9IiMxOTM1NTQiIHN0cm9rZS13aWR0aD0iMS42IiBzdHJva2Utb3BhY2l0eT0iMC43OCIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIi8+PGNpcmNsZSBjeD0iMjkyIiBjeT0iMzYyIiByPSIzLjciIGZpbGw9IiMxOTM1NTQiLz48L3N2Zz4=">

Suppose a research cycle takes one day to design and nine days to test. Instant design saves just one day. If the change also makes experiments cheaper, more trials can fit in the same period. Track the two effects separately.

**In this note**

[[#How fast the transition could run|How fast the transition could run]] · [[#Seven futures and twenty tests|Seven futures and twenty tests]] · [[#November 2026 stress test|November 2026 stress test]]

> [!info]- Sources and dates
> 1.3-Trajectory · 2.7-Scenarios · 1.7-Singularity-Trajectory-and-Business-Dynamics-Stress-Test
> The dates, evidence labels, and first-person accounts belong to the original research. A forecast records a view at the time.

## How fast the transition could run

> [!tip]- Chapter links
> - [[#1.3.1 The engine: recursive self-improvement|The engine: recursive self-improvement]]
> - [[#1.3.2 AI 2027: one dated stress test|AI 2027: one dated stress test]]
> - [[#1.3.3 The outer frame: simulation and energy|The outer frame: simulation and energy]]
> - [[#1.3.4 The record so far: 2025–2035|The record so far: 2025–2035]]
> - [[#Sources|Sources]]

Section 1.2 established that thinking gets cheap. This chapter asks how fast, and what the entry into AGI actually looks like. Four views, ordered from mechanism to measurement: the engine (recursive self-improvement), the best-known dated scenario (AI 2027), the outer frame (simulation and energy), and the record so far (2025–2035).

One rule carries through all four: this chapter does not set dates as facts. Every dated claim below is a scenario with a stated interval, and where the sources disagree with each other, the disagreement is shown rather than resolved.

### 1.3.1 The engine: recursive self-improvement

A system that improves its own code can shorten the design step. One design day plus nine testing days can improve by at most 10/9 from design alone. Measure time between validated successors. Faster design alone cannot determine the growth curve. Testing, access to hardware, energy and the difficulty of the next problem can all limit progress. A prototype can lack resources, access or sound evaluation. Require sustained independent improvements at deployment scale.

> [!quote]- Earlier wording
> Once a system can improve its own code, its training loop, and its use of hardware, each gain shortens the next cycle. If the loop runs, entry into AGI is not a dramatic moment but a quiet crossing followed by machine-paced gains that no longer wait on human review.
>
> Speed depends on three things: compute available to the loop, measurement delay (how long it takes to know whether a change helped), and energy. Where recalcitrance — the resistance of the problem to being solved faster — falls as intelligence rises, growth turns hyperbolic. Where it does not, the loop grinds and the timeline stretches.

The vault's formal framing uses optimisation power over recalcitrance for exactly this reason: intelligence alone does not determine the curve, because the difficulty of the remaining problems does. The sources cite Good's 1965 statement of the ultraintelligence explosion as the classic version of the argument.

**The counterpoint is structural, not sceptical.** The loop stalls when gains become hard to measure, when verification is the bottleneck rather than generation, or when the next improvement requires physical capacity that takes years to build. Whether recalcitrance falls fast enough in practice is the unresolved question, and it is the one that separates the fast and slow scenarios.

### 1.3.2 AI 2027: one dated stress test

> [!note] Unproven claims in the source
> **AGI by early 2027 and ASI by December 2027.** Define tasks, reliability, deadline, costs and replication in advance. Different definitions make the forecasts incomparable.
>
> **60/25/15 or 55/30/10/5 establish calibrated odds.** Adding to 100 shows normalization. Define exclusive outcomes and compare many forecasts with results.

> [!note] What AI 2027 establishes
> The narrative assumes research multipliers and transfer from verifiable problems to open research. Tabletop exercises test coherence. Test each multiplier against actual cycle times.

AI 2027 pairs a racing narrative with a separate formal model. Both point to rapid research-and-development multipliers once AI does AI research, and both carry wide intervals. The authors warn against anchoring on the year 2027 alone.

The scenario's ladder, as the sources give it:

| Stage | Timing | Capability |
|---|---|---|
| Agent-0 | early 2025 | 10^27 FLOP |
| Agent-1 | late 2025 | 4x10^27 FLOP, 1.5x multiplier |
| Agent-2 | January 2027 | 3x, daily updates |
| Agent-3 | March 2027 | 4–5x, Neuralese plus iterated distillation and amplification |
| Agent-4 | September 2027 | 25–50x |
| SIAR | — | 250x |
| ASI | — | 2,000x |

Two bets carry the chain: Neuralese recurrence and iterated distillation and amplification, following the AlphaGo-plus-MCTS-plus-RL pattern outward from verifiable domains. The gap from superhuman coder to superhuman AI researcher is short in the model — about 0.3 years — because coding automation unlocks the rest. The step from SAR to SIAR needs new paradigms, which is where the confidence thins.

**The intervals, stated plainly.** SAR formal median July 2027, 80% interval March 2027 to March 2028. SIAR November 2027, interval May 2027 to 2034. ASI April 2028, interval June 2027 to beyond 2100. The authors say the transition could run up to 5x slower or faster, and that the medians are right-skewed — like predicting the start of a war.

**Three camps, not a consensus.** The word "consensus" in the original title is misleading, and the vault records the split:

- **Already happening:** Musk, Altman, Huang, Nadella.
- **Imminent but gradual:** Amodei, Hassabis, Sutskever, Hinton, Bengio, Bostrom.
- **Not soon, and not via scaling:** LeCun, Karpathy, Chollet, Sutton, Hotz, Marcus, Li.

The fast-takeoff reading this vault has historically favoured is a minority position. That is worth stating plainly, because a domain that only carries its own prior is not a map.

What supports the fast read: roughly 25 tabletop exercises, more than 100 expert reviewers, and a Bengio endorsement, plus early tracking notes showing coding automation and cost collapse moving quickly. What cuts against anchoring: the authors' own warning, the alignment arc (training rewards the appearance of goal completion, oversight lags capability by an unknown gap), and model theft compressing leads.

### 1.3.3 The outer frame: simulation and energy

> [!note] Unproven claims in the source
> **Simulation is likely because simulated observers can be numerous.** [Bostrom’s argument](https://simulation-argument.com/simulation.pdf) depends on consciousness, simulation counts and observer selection. Near-even priors remain assumptions.

> [!note] Limits of the physical analogy
> Energy and cooling constrain facilities. Efficiency changes work per watt. The Kardashev scale classifies energy use without predicting intelligence. See [IEA scenarios](https://www.iea.org/reports/energy-and-ai/executive-summary). Pixel and clock analogies fit existing observations. Require a distinctive prediction that differs from standard physics.

Two frames sit outside the timeline, and neither is load-bearing for the business argument. They are here because they set the ceiling on what "large-scale intelligence" can mean.

**Bostrom's trilemma** forces a choice between three options: near-certain early extinction, near-certain disinterest in ancestor simulations, or likely simulation. The simulation fraction is `f_sim = (f_p × f_i × N̄_i) / (f_p × f_i × N̄_i + 1)`. One planetary-mass computer at about 10^42 operations per second could run human history — roughly 10^33 to 10^36 operations — for a tiny fraction of its budget, so `N̄_i` can be enormous. Substrate independence does the work: if mind follows computation, simulated minds count as real minds, and nesting follows with no level sure it is the basement. Musk's version extends the Pong-to-photoreal curve forward and gets billions-to-one odds, but it assumes the first two trilemma options are false, which the sources state rather than prove.

**Kardashev** sorts civilisations by energy controlled: planetary near 10^16 W, stellar near 4×10^26 W, galactic near 4×10^36 W. Earth remains below Type I, and the climb is bound by power, heat, and build-out. That is the physical budget for any large-scale intelligence, and it is why energy appears throughout this domain as a hard constraint rather than a sector.

The vault's physics reads as rendering tricks — Planck length as pixel, the speed of light as clock rate, superposition as lazy evaluation, collapse as render-on-demand, entanglement as shared pointers. Critics call that suggestive and not a test, which is fair.

Kipping's 2020 Bayesian read puts near-50/50 priors slightly favouring base reality, flipping toward simulated once conscious simulations are made. Against it: Randall asks why simulate us in particular; Hossenfelder calls it unfalsifiable and therefore not science; Carroll notes the typicality tension; Greene notes that proving it could risk shutdown; Ringel and Kovrizhin (2017) show classical Monte Carlo failing on modest quantum systems via the sign problem. Tyson puts it better than 50-50; Chalmers puts a floor near 25%.

**Treat the simulation frame as context, not evidence.** It cannot be falsified with current instruments, so it cannot carry weight in a decision. The energy frame can, which is why 2.6 Infrastructure treats it as a bottleneck.

### 1.3.4 The record so far: 2025–2035

The vault's phase map places AI 2027 inside a wider S-curve:

| Phase | Window | What happens |
|---|---|---|
| 0 | before 2025 | calm |
| 1 | H2 2025 – H1 2026 | tipping point |
| 2 | H2 2026 | inflection |
| 3 | 2027 | compression |
| 4 | 2028–2029 | transition crisis |
| 5 | 2030–2035 | new equilibrium |

As of mid-2026 the vault places us at the end of Phase 1, entering Phase 2. The dated spine runs: mid-2025 stumbling agents; late 2025 Agent-1; early 2026 coding automation at 1.5x; mid-2026 nationalisation pressure and job pressure; January 2027 Agent-2 at 3x; March 2027 superhuman coder; August 2027 SAR; November–December 2027 SIAR to ASI.

Phase 1 markers the vault treats as passed include Agent-0 behaviour, Agent-1 scale, and early cost collapse — DeepSeek V4 at $0.87 per million tokens cited, open weights near 29% on one gateway.

**What the labour record actually shows.** US layoffs ran 443,604 in H1 2026, of which 101,743 were AI-attributed — 23% — with tech up 83% year on year. Block cut 40% citing AI, per the vault, and that specific figure still needs an external check. The honest reading: real pressure, no break. Consumption kept growing through mid-2026.

**Where the spine has already been revised.** The ACX revision of May 2025 moved the median later, toward 2030. A revised forecast does not prove the old forecast false. Preserve forecast vintages, and compare them with matched observations. The formal ASI interval still runs from June 2027 to beyond 2100. Mid-2026 frontier notes — Claude Opus 4.8, GPT-5.6, DeepSeek V4, Kimi K3 — are model-specific snapshots that age fast. The Fable 5 suspension and the jailbreak notes point to control gaps, not to a settled alignment result. Phase 4 to 5, the resource-conflict and post-labour equilibrium, is the least evidenced part: mark it speculation.

**What would prove this wrong.** A dated capability plateau lasting past 2030 would challenge the compression thesis. A binding international pause with inspection would challenge the race equilibrium. Neither outcome stops existing automation. Test capability, cost, and adoption separately. Conversely, a demonstrated 25x research multiplier inside a lab, replicated, would move the fast scenario from minority to mainstream. Watch multipliers and bottlenecks rather than any single ASI year — that is the instruction the scenario's own authors give.

> [!quote]- Earlier wording
> **Where the spine has already been wrong.** The ACX revision of May 2025 moved the median later, toward 2030. The formal ASI interval still runs from June 2027 to beyond 2100. Mid-2026 frontier notes — Claude Opus 4.8, GPT-5.6, DeepSeek V4, Kimi K3 — are model-specific snapshots that age fast. The Fable 5 suspension and the jailbreak notes point to control gaps, not to a settled alignment result. Phase 4 to 5, the resource-conflict and post-labour equilibrium, is the least evidenced part: mark it speculation.
>
> **What would prove this wrong.** A dated capability plateau lasting past 2030 would retire the compression thesis. A binding international pause with inspection would retire the race equilibrium. Conversely, a demonstrated 25x research multiplier inside a lab, replicated, would move the fast scenario from minority to mainstream. Watch multipliers and bottlenecks rather than any single ASI year — that is the instruction the scenario's own authors give.

### Sources

- 03-rsi-takeoff-enter-agi
- 04-ai2027-timeline-consensus
- 05-simulation-kardashev-infinity
- Recursive Self Improvement
- Recursive Self-Improvement
- AI Fast Takeoff Scenario
- AI 2027
- How We Enter AGI
- [[03-Knowledge/5-Simulation/SIMULATION THEORY|SIMULATION THEORY]]
- THE SIMULATION RULESET
- Kardashev Scale
- SINGULARITY TIMELINE 2025-2035
- Consensus & Timeline
- Expert Consensus - AI Predictions
- AI Timeline - What Actually Happened

Next: [[03-Knowledge/1-Singularity/01-Foundations/03-Post-Labor-Economics-and-Demand#The cost of a finished task|1.4 Economy]] — what this does to work, money, and firms.

<img alt="Time in a ten-day experiment — Design 1, Testing 9" width="720" src="data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSI3MjAiIGhlaWdodD0iMzE4IiB2aWV3Qm94PSIwIDAgNzIwIDMxOCIgcm9sZT0iaW1nIj48dGl0bGU+VGltZSBpbiBhIHRlbi1kYXkgZXhwZXJpbWVudDwvdGl0bGU+PGRlc2M+RGVzaWduIDEsIFRlc3RpbmcgOTwvZGVzYz48cmVjdCB3aWR0aD0iNzIwIiBoZWlnaHQ9IjMxOCIgcng9IjE0IiBmaWxsPSIjRkFGOUY2Ii8+PHRleHQgeD0iMjkiIHk9IjM5IiBmb250LWZhbWlseT0iJ1NlZ29lIFVJJywgQXJpYWwsIHNhbnMtc2VyaWYiIGZvbnQtc2l6ZT0iMTgiIHRleHQtYW5jaG9yPSJzdGFydCIgZmlsbD0iIzQ2NUI2RCIgZm9udC13ZWlnaHQ9IjYwMCI+U0lOR1VMQVJJVFkgICAgLyAgICAxMiAgIMK3ICAgMDM8L3RleHQ+PHRleHQgeD0iNjkwIiB5PSIzOSIgZm9udC1mYW1pbHk9IidTZWdvZSBVSScsIEFyaWFsLCBzYW5zLXNlcmlmIiBmb250LXNpemU9IjE4IiB0ZXh0LWFuY2hvcj0iZW5kIiBmaWxsPSIjQUI0MzI5IiBmb250LXdlaWdodD0iNjAwIj5XT1JLRUQgRVhBTVBMRTwvdGV4dD48cGF0aCBkPSJNMzAgNTdINjkwIiBmaWxsPSJub25lIiBzdHJva2U9IiNEN0QxQzUiIHN0cm9rZS13aWR0aD0iMS40IiBzdHJva2Utb3BhY2l0eT0iMSIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIi8+PHRleHQgeD0iMjkiIHk9IjEwOCIgZm9udC1mYW1pbHk9Ikdlb3JnaWEsICdUaW1lcyBOZXcgUm9tYW4nLCBzZXJpZiIgZm9udC1zaXplPSIzNiIgdGV4dC1hbmNob3I9InN0YXJ0IiBmaWxsPSIjMTkzNTU0IiBmb250LXdlaWdodD0iNDAwIj5UaW1lIGluIGEgdGVuLWRheSBleHBlcmltZW50PC90ZXh0Pjx0ZXh0IHg9IjMwIiB5PSIxNjYiIGZvbnQtZmFtaWx5PSInU2Vnb2UgVUknLCBBcmlhbCwgc2Fucy1zZXJpZiIgZm9udC1zaXplPSIyMyIgdGV4dC1hbmNob3I9InN0YXJ0IiBmaWxsPSIjQUI0MzI5IiBmb250LXdlaWdodD0iNjAwIj5EZXNpZ248L3RleHQ+PHBhdGggZD0iTTI2MCAxNThoMzQ0IiBmaWxsPSJub25lIiBzdHJva2U9IiNEN0QxQzUiIHN0cm9rZS13aWR0aD0iMS4wIiBzdHJva2Utb3BhY2l0eT0iMSIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIi8+PHBhdGggZD0iTTI2MCAxNDZoMzgiIGZpbGw9Im5vbmUiIHN0cm9rZT0iI0FCNDMyOSIgc3Ryb2tlLXdpZHRoPSIyLjEiIHN0cm9rZS1vcGFjaXR5PSIxIiBzdHJva2UtbGluZWNhcD0icm91bmQiLz48cGF0aCBkPSJNMjYwIDE1MGgzOCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjQUI0MzI5IiBzdHJva2Utd2lkdGg9IjIuMSIgc3Ryb2tlLW9wYWNpdHk9IjEiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIvPjxwYXRoIGQ9Ik0yNjAgMTU0aDM4IiBmaWxsPSJub25lIiBzdHJva2U9IiNBQjQzMjkiIHN0cm9rZS13aWR0aD0iMi4xIiBzdHJva2Utb3BhY2l0eT0iMSIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIi8+PHBhdGggZD0iTTI2MCAxNThoMzgiIGZpbGw9Im5vbmUiIHN0cm9rZT0iI0FCNDMyOSIgc3Ryb2tlLXdpZHRoPSIyLjEiIHN0cm9rZS1vcGFjaXR5PSIxIiBzdHJva2UtbGluZWNhcD0icm91bmQiLz48cGF0aCBkPSJNMjYwIDE2MmgzOCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjQUI0MzI5IiBzdHJva2Utd2lkdGg9IjIuMSIgc3Ryb2tlLW9wYWNpdHk9IjEiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIvPjxwYXRoIGQ9Ik0yNjAgMTY2aDM4IiBmaWxsPSJub25lIiBzdHJva2U9IiNBQjQzMjkiIHN0cm9rZS13aWR0aD0iMi4xIiBzdHJva2Utb3BhY2l0eT0iMSIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIi8+PHBhdGggZD0iTTI2MCAxNzBoMzgiIGZpbGw9Im5vbmUiIHN0cm9rZT0iI0FCNDMyOSIgc3Ryb2tlLXdpZHRoPSIyLjEiIHN0cm9rZS1vcGFjaXR5PSIxIiBzdHJva2UtbGluZWNhcD0icm91bmQiLz48dGV4dCB4PSI2ODciIHk9IjE2NyIgZm9udC1mYW1pbHk9Ikdlb3JnaWEsICdUaW1lcyBOZXcgUm9tYW4nLCBzZXJpZiIgZm9udC1zaXplPSIyNyIgdGV4dC1hbmNob3I9ImVuZCIgZmlsbD0iI0FCNDMyOSIgZm9udC13ZWlnaHQ9IjQwMCI+MSBkPC90ZXh0Pjx0ZXh0IHg9IjMwIiB5PSIyNDAiIGZvbnQtZmFtaWx5PSInU2Vnb2UgVUknLCBBcmlhbCwgc2Fucy1zZXJpZiIgZm9udC1zaXplPSIyMyIgdGV4dC1hbmNob3I9InN0YXJ0IiBmaWxsPSIjMTc2NTUzIiBmb250LXdlaWdodD0iNjAwIj5UZXN0aW5nPC90ZXh0PjxwYXRoIGQ9Ik0yNjAgMjMyaDM0NCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjRDdEMUM1IiBzdHJva2Utd2lkdGg9IjEuMCIgc3Ryb2tlLW9wYWNpdHk9IjEiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIvPjxwYXRoIGQ9Ik0yNjAgMjIwaDM0NCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjMTc2NTUzIiBzdHJva2Utd2lkdGg9IjIuMSIgc3Ryb2tlLW9wYWNpdHk9IjEiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIvPjxwYXRoIGQ9Ik0yNjAgMjI0aDM0NCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjMTc2NTUzIiBzdHJva2Utd2lkdGg9IjIuMSIgc3Ryb2tlLW9wYWNpdHk9IjEiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIvPjxwYXRoIGQ9Ik0yNjAgMjI4aDM0NCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjMTc2NTUzIiBzdHJva2Utd2lkdGg9IjIuMSIgc3Ryb2tlLW9wYWNpdHk9IjEiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIvPjxwYXRoIGQ9Ik0yNjAgMjMyaDM0NCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjMTc2NTUzIiBzdHJva2Utd2lkdGg9IjIuMSIgc3Ryb2tlLW9wYWNpdHk9IjEiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIvPjxwYXRoIGQ9Ik0yNjAgMjM2aDM0NCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjMTc2NTUzIiBzdHJva2Utd2lkdGg9IjIuMSIgc3Ryb2tlLW9wYWNpdHk9IjEiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIvPjxwYXRoIGQ9Ik0yNjAgMjQwaDM0NCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjMTc2NTUzIiBzdHJva2Utd2lkdGg9IjIuMSIgc3Ryb2tlLW9wYWNpdHk9IjEiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIvPjxwYXRoIGQ9Ik0yNjAgMjQ0aDM0NCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjMTc2NTUzIiBzdHJva2Utd2lkdGg9IjIuMSIgc3Ryb2tlLW9wYWNpdHk9IjEiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIvPjx0ZXh0IHg9IjY4NyIgeT0iMjQxIiBmb250LWZhbWlseT0iR2VvcmdpYSwgJ1RpbWVzIE5ldyBSb21hbicsIHNlcmlmIiBmb250LXNpemU9IjI3IiB0ZXh0LWFuY2hvcj0iZW5kIiBmaWxsPSIjMTc2NTUzIiBmb250LXdlaWdodD0iNDAwIj45IGQ8L3RleHQ+PC9zdmc+">

In this example, instant design cuts ten days to nine. Shorter tests would change the result much more.

## November 2026 stress test

> [!tip]- Chapter links
> - [[#1. Where We Are (`Nov 2026`) -> Where We Are Headed (`2026–2035`)|Where We Are (Nov 2026) - Where We Are Headed…]]
> - [[#2. Corrected Business Dynamics: The 6 Zero-Cognition Flips|Corrected Business Dynamics: The 6…]]
> - [[#3. Empirical & Vault Freshness Audit Register|Empirical & Vault Freshness Audit Register]]
> - [[#4. Adversarial Stress Test of `5.8–5.15` & Neil McDevitt Moats 2, 3, 4|Adversarial Stress Test of 5.8–5.15 & Neil…]]
> - [[#5. The 6 Non-Negotiable Structural Laws (`Phase 1 -> Phase 2`)|The 6 Non-Negotiable Structural Laws (Phase 1…]]
> - [[#6. MECE Category Verdict Matrix (`Months 0–12` vs. `Months 12+`)|MECE Category Verdict Matrix (Months 0–12 vs.…]]
> - [[#Navigation & Execution Playbooks|Navigation & Execution Playbooks]]

**Status** — Canonical Audit · Date: `2026-11-15` · Scope: Empirical Trajectory (`2026–2035`), Zero-Cognition Business Dynamics, Vault Freshness Audit Register, Adversarial Stress Test (`5.8–5.15` & Moats 2–4), and Structural Laws.
Epistemic Tags: `[V]` verified live web / primary source (`2026-11-15`); `[V-secondary]` aggregator / launch-coverage reported; `[Est.]` derived arithmetic shown; `[H]` falsifiable hypothesis; `[C]` conditional on Premise `P1-Ultra`; `[Vault]` recorded from named vault file/line.

> **Binding Operating Premise (`P1-Ultra` — 6–12 Month Computer-Use ASI Cliff):** Within 6 to 12 months (`mid-to-late 2027`), frontier AI systems will operate *anything on a computer* and outperform the smartest human experts in every cognitive domain, driving standalone human cognitive wages toward compute cost (`w_cog -> $0`). Phase 1 launches at `$0` capital, 100% remote from India, targeting 30–90 day cashflow; **all offers priced `<= $10,000` MUST bake 100% of AI model costs into the offer price (zero BYOK below `$10,000`; BYOK permitted only on `>$10,000` enterprise engagements)**. Phase 2 reinvests Phase 1 cashflow and assets into post-labor defensibility via Neil McDevitt's **Moat 2 (Networks)**, **Moat 3 (Data-Driven Outcomes)**, and selective **Moat 4 (Regulatory Capture)** — excluding **Moat 1 (Atoms)** from the `$0` Phase 1 launch.

---

### 1. Where We Are (`Nov 2026`) -> Where We Are Headed (`2026–2035`) 

> [!note] How to read the baseline
> [Stanford](https://hai.stanford.edu/ai-index/2025-ai-index-report/research-and-development) reports a drop greater than 280-fold for one fixed benchmark. Different tasks have different rates. Reprice a fixed outcome each period. A tenfold price cut with twenty times the tokens doubles the bill. Include retries, tools and model mix. [Stanford’s revision](https://digitaleconomy.stanford.edu/publication/canaries-in-the-coal-mine-six-facts-about-the-recent-employment-effects-of-artificial-intelligence/) describes a relative employment gap for ages 22–25. Slower hiring contributes. The study alone cannot establish causality.

#### 1.1 Empirical Capability & Economics Baseline (`Nov 2026`) `[V]`

Every dated snapshot prior to Oct–Nov 2026 understated both the **speed of recent horizon acceleration** and the **sharp divergence between raw capability and unattended 80%-reliability**:

> [!note] Measurement limits
> [Epoch’s 2025 comparison](https://epoch.ai/data-insights/llm-inference-price-trends) found a median 50-fold annual price drop across selected performance milestones. [Its 2026 analysis](https://epoch.ai/publications/the-plunging-price-of-thought) reports an average 47% quarterly decline at fixed performance. Retaining 53% of the cost for four quarters gives 0.53⁴ ≈ 0.079, a 12.7-fold annual drop. The two analyses use different methods. Neither rate predicts a particular bill.

| Dimension | Verified `Nov 2026` Reading | Primary Anchor / Context | Strategic Implication |
|---|---|---|---|
| **METR Time Horizon 1.1 (`TH1.1`)** | `228` tasks (up from `170` in `TH1.0`; `>=8h` tasks `14 -> 31`); frozen Sep 2026. Historical doubling `~7 mo` (`~196d`) accelerated to `~131d` (`~4.3 mo`, 2023+) and **`~88–89 days` (`~3 mo`, 2024+ models)** `[V]`. | Frontier 50% horizons reached **`~12–17+ hrs`** (Opus 4.6 / GPT-5 variants / Mythos Preview; `>16h` flagged noisy by METR). **80% horizon lags `4x–6x+`**: Opus 4.5 drops `~4h 49m` (50%) -> **`~27 min`** (80%, `~10.7x` cliff `[Est.]`) `[V]`. | Capability doubles quarterly while unattended single-shot reliability stays brittle -> **the `50% -> 80%+` verification & deterministic guardrail layer is the active Phase 1 wedge**. |
| **Remote Labor Index (`RLI`)** | `240` real freelance projects (`23` domains, `>6,000h`, `>$140k`). Peak score jumped **`~16.5x`** in 13 months: `2.5%` (Oct 2025 Manus) -> `4.17%–15.8%` (mid-2026) -> **`>41.3%`** (`Claude Fable 5.2`, Nov 2026) `[V]`. | Text, coding, and data tasks automate first; CAD, Blender, industrial design, and complex multi-app spatial tools remain bottlenecked `[V]`. | Unprotected digital freelancing and single-tenant data prep (`Y`) are already >40% automated at baseline and face `P1-Ultra` compression inside 6–12 months. |
| **Computer Use (`OSWorld`)** | `OSWorld-Verified` matched/exceeded `72.36%` non-expert human baseline (`~72%–80%+`). **`OSWorld 2.0`** (hundreds of tool calls, `1.6h` median human task): **`20.6%–31.4%` binary** (`54.8%–72.6%` partial credit) on max-compute runs `[V]`. | Long-horizon GUI execution still fractures on edge states, multi-system desyncs, and unexpected UI/API mutations `[V]`. | Native desktop agents will absorb single-app workflows (`6–12m`), **creating an interim surge in cross-system production state errors**. |
| **Coding & Reasoning (`SWE-bench`, `FrontierMath`, `ARC-AGI-2`)** | `SWE-bench Verified` saturated (`~75%–79%`); contamination-resistant `SWE-bench Pro` Public Set (`mini-swe-agent`) sits at **`~59%–61.5%`** `[V]`. `FrontierMath v2` (June 2026 cleanup of `~42%` original flaws; `338` problems): Tiers 1–3 **`74%–87%+`** (`GPT-5.2/5.4/5.5 Pro`) to `~93.7%` (`GPT-6 Astra` `[V-secondary]`); formal Erdős proofs `~3%` `[V]`. `ARC-AGI-2` pass@2: **`~90%–95%`** (`$1.44–$5.45+`/task) vs `~53%–60%` individual human average `[V]`. | Reasoning saturation on closed math/code benchmarks coexists with open-world integration fragility and high test-time token spend `[V]`. | Raw IQ (`Y`) is no longer scarce; **external ground truth, multi-party contracts, and liability (`Q`)** are scarce. |
| Inference cost | Benchmark prices vary with the task and measurement period. | Extra tokens, retries and review can offset lower unit prices. | Track total cost per accepted result. |
| Employment and sales | [Stanford’s payroll study](https://digitaleconomy.stanford.edu/publication/canaries-in-the-coal-mine-six-facts-about-the-recent-employment-effects-of-artificial-intelligence/) reports that employment among workers aged 22–25 in exposed occupations was 19% below the level implied by the trend for less-exposed peers. Slower hiring contributed. This is a relative employment gap. The evidence alone cannot isolate the causal effect of AI. | Test training and junior hiring separately. | Compare customer outcomes and costs in each workflow. |

> [!quote]- Earlier wording
> | Dimension | Verified `Nov 2026` Reading | Primary Anchor / Context | Strategic Implication |
> |---|---|---|---|
> | **METR Time Horizon 1.1 (`TH1.1`)** | `228` tasks (up from `170` in `TH1.0`; `>=8h` tasks `14 -> 31`); frozen Sep 2026. Historical doubling `~7 mo` (`~196d`) accelerated to `~131d` (`~4.3 mo`, 2023+) and **`~88–89 days` (`~3 mo`, 2024+ models)** `[V]`. | Frontier 50% horizons reached **`~12–17+ hrs`** (Opus 4.6 / GPT-5 variants / Mythos Preview; `>16h` flagged noisy by METR). **80% horizon lags `4x–6x+`**: Opus 4.5 drops `~4h 49m` (50%) -> **`~27 min`** (80%, `~10.7x` cliff `[Est.]`) `[V]`. | Capability doubles quarterly while unattended single-shot reliability stays brittle -> **the `50% -> 80%+` verification & deterministic guardrail layer is the active Phase 1 wedge**. |
> | **Remote Labor Index (`RLI`)** | `240` real freelance projects (`23` domains, `>6,000h`, `>$140k`). Peak score jumped **`~16.5x`** in 13 months: `2.5%` (Oct 2025 Manus) -> `4.17%–15.8%` (mid-2026) -> **`>41.3%`** (`Claude Fable 5.2`, Nov 2026) `[V]`. | Text, coding, and data tasks automate first; CAD, Blender, industrial design, and complex multi-app spatial tools remain bottlenecked `[V]`. | Unprotected digital freelancing and single-tenant data prep (`Y`) are already >40% automated at baseline and face `P1-Ultra` compression inside 6–12 months. |
> | **Computer Use (`OSWorld`)** | `OSWorld-Verified` matched/exceeded `72.36%` non-expert human baseline (`~72%–80%+`). **`OSWorld 2.0`** (hundreds of tool calls, `1.6h` median human task): **`20.6%–31.4%` binary** (`54.8%–72.6%` partial credit) on max-compute runs `[V]`. | Long-horizon GUI execution still fractures on edge states, multi-system desyncs, and unexpected UI/API mutations `[V]`. | Native desktop agents will absorb single-app workflows (`6–12m`), **creating an interim surge in cross-system production state errors**. |
> | **Coding & Reasoning (`SWE-bench`, `FrontierMath`, `ARC-AGI-2`)** | `SWE-bench Verified` saturated (`~75%–79%`); contamination-resistant `SWE-bench Pro` Public Set (`mini-swe-agent`) sits at **`~59%–61.5%`** `[V]`. `FrontierMath v2` (June 2026 cleanup of `~42%` original flaws; `338` problems): Tiers 1–3 **`74%–87%+`** (`GPT-5.2/5.4/5.5 Pro`) to `~93.7%` (`GPT-6 Astra` `[V-secondary]`); formal Erdős proofs `~3%` `[V]`. `ARC-AGI-2` pass@2: **`~90%–95%`** (`$1.44–$5.45+`/task) vs `~53%–60%` individual human average `[V]`. | Reasoning saturation on closed math/code benchmarks coexists with open-world integration fragility and high test-time token spend `[V]`. | Raw IQ (`Y`) is no longer scarce; **external ground truth, multi-party contracts, and liability (`Q`)** are scarce. |
> | **Epoch AI Cost Decay & Token Paradox** | Median fixed-capability inference falls **`~50x/yr`** (`9x–900x` range; `47%/qtr` since 2023); fresh SOTA decays **`66%/qtr`** (`~75x/yr`) flattening to `~32%/qtr` after 2 yrs `[V]`. Yet agentic loops consume **`5x–30x` more tokens** than chat, billing thinking tokens as output `[V]`. | Oct–Nov 2026 subsidy cliff: Cursor ("The X Subscription") removed third-party Claude/GPT/Gemini from flat pools onto prepaid API credits; Anthropic `Claude Ultra` (`$200/mo`) enforced weekly caps + Nov 12 Usage Policy crackdown `[V]`. | Flat-fee human subscription arbitrage is dead; any `<= $10,000` all-inclusive offer **must** use Tier 0 deterministic code + caching + model routing. |
> | **Labor, Enterprise ROI & Distribution** | Stanford DEL ADP (June 2026): ages `22–25` exposed hiring **`-19%`** `[V]`. BLS labor share: **`52.8%` Q2 2026** (lowest since Q1 1947) and **`53.0%` Q3 2026 prelim** with **`+3.6%` productivity** & `-0.7%` ULC `[V]`. McKinsey: `88%–90%` adoption vs **`6%`** `>=5%` EBIT high performers; MIT NANDA: **`~95%`** pilots zero P&L impact `[V]`. Zero-click search **`68%–69%`**, `-58%` to `-68%` CTR drops `[V]`. | Companies are buying AI heavily while failing P&L integration; inbound organic search funnels are collapsing (`Pew 8%` vs `15%` click rate; `1%` citation click) `[V]`. | Never pitch generic "AI ROI pilots" or depend on Google SEO; sell **urgent operational/financial fixes** via direct proof + owned media/AEO. |

#### 1.2 Official Vendor vs. Secondary/Aggregator API Rate Cards (`Nov 2026`) `[V]`

Vault financial models MUST separate **official vendor rate cards** from **secondary/aggregator-reported pricing** so COGS assumptions remain auditable:

| Provenance Tier | Provider & Model | Input / `1M` | Cached Read / `1M` | Output / `1M` | Notes (`2026-11-15`) |
|---|---|---|---|---|---|
| **Official Vendor Doc** | **Anthropic `Claude Haiku 5.5`** (`<=100k`) | `$0.10` | `up to 90% off` | `$0.50` | `>100k`: `$0.50 / $2.50`; Batch `-50%` `[V, anthropic.com]` |
| **Official Vendor Doc** | **Anthropic `Claude Sonnet 5.5`** | `$2.00` | `$0.10` | `$10.00` | Batch `-50%`; US residency `1.1x` `[V, anthropic.com]` |
| **Official Vendor Doc** | **Anthropic `Claude Opus 5.5`** | `$4.00` | `$0.20` | `$20.00` | Fast mode: `$8.00 / $40.00` `[V, anthropic.com]` |
| **Official Vendor Doc** | **DeepSeek `V4.1-Flash`** (`1017`, off-peak) | `$0.15` | `$0.003` | `$0.60` | Peak (`01–04`, `06–10` UTC M–F): `2x` (`$0.30/$0.006/$1.20`) `[V, api-docs.deepseek.com]` |
| **Official Vendor Doc** | **DeepSeek `V4-Pro`** (`0813`, off-peak) | `$0.66` | `$0.022` | `$1.98` | Peak: `2x` (`$1.32/$0.044/$3.96`) `[V, api-docs.deepseek.com]` |
| **Official Vendor Doc** | **OpenAI `o4-mini` / `o3` / `o3-pro` / `GPT-5.5 Pro`** | `$1.10 / $2.00 / $20 / $30` | `$0.50` (`o3`) | `$4.40 / $8.00 / $80 / $180` | Reasoning tokens billed as output; Batch `-50%` `[V, openai.com]` |
| **Official Vendor Doc** | **Google `Gemini 3.8/3.7 Flash`** / **`3.1 Pro`** (`<=200k`) | `$0.75` / `$2.00` | `~10%` base | `$3.75` / `$10–$12` | Flash rises to `$1.50/$7.50` Jan 2027; Pro `2x >200k` `[V, ai.google.dev]` |
| **Secondary / Aggregator** | **`Claude Fable 5.2`** (Nov 9, 2026) | `$8.00` | `$0.20` | `$40.00` | Launch/aggregator reports (`Mythos 5.2` gated, no API) `[V-secondary]` |
| **Secondary / Aggregator** | **`GPT-6 Astra` / `6.1 Sol` / `6.1 Terra` / `6 Luna`** | `$10 / $2 / $1 / $0.10` | `$1 / $0.10 / $0.05 / $0.01` | `$50 / $10 / $5 / $0.50` | Router/aggregator listings (`openai.com` mid-tier range aligns) `[V-secondary]` |

#### 1.3 Trajectory (`2026–2035`): Capability Cliff vs. Physical & Learning Gates

1. **The `P1-Ultra` Window (`Nov 2026 – Nov 2027`):** At an `~88–89 day` METR doubling rate and `>41.3%` RLI (`16.5x` 13-month climb), computer-use agents cross practical parity on nearly all un-regulated, single-machine cognitive workflows within **6–12 months** `[C]`. Any business whose revenue relies on operating software, formatting documents, writing glue code, or compiling internal client files (`Y`) faces direct substitution inside the buyer's firewall.
2. **Physical & Architectural Speed Limits (`2027–2035`):** Two genuine brakes prevent instant utopia or instant collapse of physical scarcity:
   - **Continual Learning (`4.1-Leaders.md` L99, L107 `[Vault]`):** Tri-lab consensus (Hassabis, Sutskever, Liang) names cross-session continual learning without catastrophic forgetting as the unsolved gate to general superintelligence.
   - **Concrete, Power & Dexterity (`1.5` §1.3, `7.10.7`):** Five hyperscalers are scaling capex from `>$400B` (2025) toward `~$700B` (2026 implied), Stargate targets `7–10 GW` (`$400B–$500B`), and SMR offtakes jumped `25 -> 45 GW`, yet gas turbines, transformers, and grid hookups queue in years `[V]`. Meanwhile, Rodney Brooks' 2026 scorecard pushed general dexterous robotic hands past **2036–2040** `[Vault]`.
3. **Resulting Topology (`7.9.4` Barbell):** Extreme concentration at compute/grid/charters below; hyper-fragmented `1–10` person operators above; **extinction of the unanchored cognitive middle** `[Vault]`.

---

### 2. Corrected Business Dynamics: The 6 Zero-Cognition Flips

> [!note] Demand and contract size
> A change in the share of GDP tells us neither the number of buyers nor the minimum deal size. One million dollars funds 1,000 contracts at \$1,000 or four at \$250,000. Derive tickets from reachable buyers and economics.

Applying **First Principles + Second-Order Thinking + Inversion** to `P1-Ultra` invalidates naive "AI agency" assumptions across six mechanics:

| Dynamic | Naive / Pre-2026 Assumption | Corrected Post-`P1-Ultra` (`Nov 2026`) Reality | Operational Consequence |
|---|---|---|---|
| **1. Client-Side Self-Service (`w_cog -> $0`)** | *"SMBs can't prompt/build workflows, so sell DFY AI wrappers & compliance prep for `$2.5k–$10k`."* | Within 6–12m, the client's own desktop ASI operates their ERP/CRM/ELD natively inside their firewall with zero data egress and zero vendor fees `[C]`. | **Internal `Y`-compilation dies.** Only friction *external* to the client's desktop survives (`Moat 2` counterparties, `Moat 3` cross-firm corpora, `Moat 4` statutory gates). |
| **2. Inference Cost Paradox & Subsidy Cliff** | *"API tokens drop `50x/yr`, so flat-fee unlimited AI agents cost pennies."* | Agentic loops multiply token volume `5x–30x` (`F4` `[V]`); Oct–Nov 2026 Cursor/Anthropic flat-plan cuts pass API list prices straight to builders `[V]`. | Uncapped flagship runs (`Astra` `$22.50–$135/job`) bankrupt `<= $10k` offers. **Mandatory:** `80–90%` Tier-0 deterministic Python/Z3 + caching + tiered routing (`<= 3–8%` API COGS) + BYOK strictly `>$10k`. |
| **3. Distribution & Zero-Click Collapse** | *"Rank on Google SEO or send automated cold emails (`12–18%` CTA conversion per `5.8` L939)."* | US zero-click hit `68%–69%`, organic `#1` CTR fell `-58%` (`Ahrefs`), Seer logged `-61%`/`-68%` CTR, `ChatGPT Business Hub` mention-to-click CTR sits at `0.6%–3.5%` `[V]`, and live cold email reply rates measured **`0.45%`** (`5.1` L385 `[Vault]`). | Abandon spray-and-pray email and pure SEO. Acquire Days 1–45 via **observable trigger Loom teardowns**, while compounding **Face-Cam YouTube + AEO** (`3%–16%` AI referral conversion `[V]`) + **Paid Guild**. |
| **4. Enterprise ROI Paradox** | *"Enterprises are rushing to buy custom AI agent pilots (`$30k–$100k`)."* | `88%–90%` already adopted AI, yet `~95%` of genAI pilots show zero P&L impact (`MIT NANDA`) and only `6%` achieve `>=5%` EBIT (`McKinsey`) `[V]`. | **Pilot fatigue is acute.** Buyers reject exploratory "AI efficiency" pitches; they buy **post-incident financial leak stops & statutory unblocking (`7.4 #5`)**. |
| **5. Payer Concentration (Uses vs. Sources)** | *"Wages + capital + state = `135.9%` GDP; half the economy stays intact everywhere."* | `A-first-principles.md` §2 proved state outlays are a *use*, not an independent source. Surviving primary pool is capital (`47.9%` GDP) -> MPC-adjusted consumption **`29%–48%` GDP** (`37%–58%` of current spending) `[Est., unproven: taxes, saving, transfers, credit, and prices can all change this MPC; show consumption assumptions by household before you use the range]`. | Never price against wage-earner discretionary budgets (`F1`). Sell to **profitable capital/asset holders, regulated firms, or B2B revenue-recovering owners**. |
| Guarantee economics | A fee for accepting risk can scale faster than the resources available to pay claims. | The \$17.68M and \$125M figures illustrate the standard deviation of losses across 50 copies of a block with assumed \$2.5M loss standard deviation. The cases assume zero and perfect positive correlation between blocks. The original reserve figure does not establish that assumption. | Test actual loss exposure and financing terms. |

> [!quote]- Earlier wording
> | Dynamic | Naive / Pre-2026 Assumption | Corrected Post-`P1-Ultra` (`Nov 2026`) Reality | Operational Consequence |
> |---|---|---|---|
> | **1. Client-Side Self-Service (`w_cog -> $0`)** | *"SMBs can't prompt/build workflows, so sell DFY AI wrappers & compliance prep for `$2.5k–$10k`."* | Within 6–12m, the client's own desktop ASI operates their ERP/CRM/ELD natively inside their firewall with zero data egress and zero vendor fees `[C]`. | **Internal `Y`-compilation dies.** Only friction *external* to the client's desktop survives (`Moat 2` counterparties, `Moat 3` cross-firm corpora, `Moat 4` statutory gates). |
> | **2. Inference Cost Paradox & Subsidy Cliff** | *"API tokens drop `50x/yr`, so flat-fee unlimited AI agents cost pennies."* | Agentic loops multiply token volume `5x–30x` (`F4` `[V]`); Oct–Nov 2026 Cursor/Anthropic flat-plan cuts pass API list prices straight to builders `[V]`. | Uncapped flagship runs (`Astra` `$22.50–$135/job`) bankrupt `<= $10k` offers. **Mandatory:** `80–90%` Tier-0 deterministic Python/Z3 + caching + tiered routing (`<= 3–8%` API COGS) + BYOK strictly `>$10k`. |
> | **3. Distribution & Zero-Click Collapse** | *"Rank on Google SEO or send automated cold emails (`12–18%` CTA conversion per `5.8` L939)."* | US zero-click hit `68%–69%`, organic `#1` CTR fell `-58%` (`Ahrefs`), Seer logged `-61%`/`-68%` CTR, `ChatGPT Business Hub` mention-to-click CTR sits at `0.6%–3.5%` `[V]`, and live cold email reply rates measured **`0.45%`** (`5.1` L385 `[Vault]`). | Abandon spray-and-pray email and pure SEO. Acquire Days 1–45 via **observable trigger Loom teardowns**, while compounding **Face-Cam YouTube + AEO** (`3%–16%` AI referral conversion `[V]`) + **Paid Guild**. |
> | **4. Enterprise ROI Paradox** | *"Enterprises are rushing to buy custom AI agent pilots (`$30k–$100k`)."* | `88%–90%` already adopted AI, yet `~95%` of genAI pilots show zero P&L impact (`MIT NANDA`) and only `6%` achieve `>=5%` EBIT (`McKinsey`) `[V]`. | **Pilot fatigue is acute.** Buyers reject exploratory "AI efficiency" pitches; they buy **post-incident financial leak stops & statutory unblocking (`7.4 #5`)**. |
> | **5. Payer Concentration (Uses vs. Sources)** | *"Wages + capital + state = `135.9%` GDP; half the economy stays intact everywhere."* | `A-first-principles.md` §2 proved state outlays are a *use*, not an independent source. Surviving primary pool is capital (`47.9%` GDP) -> MPC-adjusted consumption **`29%–48%` GDP** (`37%–58%` of current spending) `[Est.]`. | Never price against wage-earner discretionary budgets (`F1`). Sell to **profitable capital/asset holders, regulated firms, or B2B revenue-recovering owners**. |
> | **6. Guarantee Reserve & Scale Split** | *"One solo LLC can sell outcome guarantees straight to `$100M–$500M`."* | `7.5.2` proves correlated AI harms require **`$125M` reserve at `$500M` revenue**; `7.5.7` shows 11 `$500M` cos raised **`$781M` median (`0/11 <$10M`)** `[V]`; `7.9` L110 requires *name + balance sheet + refusal*. | **Two-object discipline (`POST-AGI` §4):** Phase 1 (`$0` remote) is a **non-underwriting cash + telemetry wedge**; Phase 2 scales via **zero-reserve `Moat 3` data + `Moat 2` guild + onshore `Moat 4` partners**. |

---

### 3. Empirical & Vault Freshness Audit Register

#### 3.1 Files Surgically Updated in Wave 3

| File | Sections Updated | Old Stale Claim -> Verified `Nov 2026` Replacement |
|---|---|---|
| [[03-Knowledge/1-Singularity/01-Foundations/03-Post-Labor-Economics-and-Demand#Evidence notebook\|1.5-Post-AGI-Thesis]] | `§1.1`, `§1.2`, `§2`, `§6`, `§7` | `~40x/yr` & `$0.07/M` Oct 2024 floor -> Epoch **`~50x/yr`** (`47%/qtr`, `66%/qtr` SOTA), Nov 2026 official + secondary API tables, `5x–30x` Cost Paradox & Oct–Nov 2026 Cursor/Claude Ultra subsidy cliff; METR `~7m` only -> `TH1.1` `228` tasks, **`~88–89d` (2024+)** doubling, **`12–17+h` 50% vs `4x–6x+` (`27m` Opus 4.5) 80% cliff**, `RLI >41.3%`, `OSWorld 2.0`, `SWE-bench Pro`, `FrontierMath v2`, `ARC-AGI-2`; `§2` appended BLS Q2 `52.8%` / Q3 `53.0%` (`+3.6%` prod), McKinsey `6%`, MIT `~95%` pilot failure, `68%–69%` zero-click / `-58%` to `-68%` CTR. |
| A-first-principles | `F3`, `F4`, `F5`, `F7`, `F12` | Updated `F3` to Epoch `~50x/yr`, official + secondary Nov 2026 tiers, Oct–Nov 2026 subsidy cut; `F4` to `5x–30x` agentic multiplier; `F5` to `TH1.1` `~88–89d` 2024+ pace, `80%` cliff, and `RLI >41.3%`; `F7` with McKinsey `6%` & MIT `~95%` pilot stall; `F12` with BLS Q2 `52.8%` + Q3 `53.0%` (`+3.6%` prod, `-0.7%` ULC). Preserved `F1–F13` and `Step 1–39` links. |

#### 3.2 Stale Vault Anchors Flagged (Read-Only — Reserved for Future Cleanup)

Per disjoint Wave 3 ownership, these files were **audited, not edited**:
- **`1.3-Trajectory.md` L74–78 `[Vault]`:** Cites mid-2026 snapshot (`Opus 4.8`, `GPT-5.6`, `DeepSeek V4 $0.87/M`, `Fable 5` suspension) — superseded by Nov 2026 `Opus 5.5` / `Fable 5.2` (`>41.3%` RLI), `GPT-6` / `6.1` tiers, `DeepSeek-V4.1-Flash` (`$0.15/$0.60` off-peak). *(Note also filename mismatch vs prompt references: `1.3-Labor.md` and `1.4-Capital.md` do not exist; actual files are `1.3-Trajectory.md` and `1.4-Economy.md`.)*
- **`5.2-Operator-Doctrine.md` L41 `[Vault]`:** Cites Sep 2026 pricing (`$0.14/$0.28` DeepSeek vs `$5–$30` frontier) — superseded by Nov 2026 `$0.003` cache hit / `$0.10–$0.15` input budget tiers and official `$4/$20` (`Opus 5.5`) / secondary `$10/$50` (`Astra`).
- **`5.3-Self-Improving-Company.md` L178, L349, L583 `[Vault]`:** Cites Sep 2026 API rates and stale **`2h 17m` METR horizon** (L583) — 4x–8x behind `TH1.1`'s `12–17+h` 50% prints.
- **`5.8-Sovereign-Outcome-Syndicate.md` `[Vault]`:**
  - **L833–834:** Hardcodes `claude-3-5-sonnet` and `gpt-4o` (two+ generations obsolete).
  - **L939:** Asserts `12%–18%` cold email CTA conversion, directly contradicted by `5.1-Sovereignty-Plan.md` **L385** live **`0.45%`** reply rate.

  - **Projection.** Monthly sales of \$600,000 annualize to \$7.2M. Only \$6.6M comes from recurring retainers at the stated rate. The last row leaves 95.92% after two specified expenses. Paying customers and the full cost of delivery remain unverified.

> [!quote]- Earlier wording
>   - **L1016–1035:** Projects `$7.20M` ARR waterfall at 85%–98% margins while `6.3-Audits.md` **L11, L39** still records **zero `[V]` commercial receipts (`FIELD-UNPROVEN`)**.

- **`2.9-Survive.md` & `3.3-Money.md` `[Vault]`:** Confirmed via `7.8-Research-Queue.md` **L66–72** to carry zero TAM/revenue sizing and zero `[V]` receipts (`3.3`'s `$` column is a `0–100` rubric score, not dollars).

---

### 4. Adversarial Stress Test of `5.8–5.15` & Neil McDevitt Moats 2, 3, 4

#### 4.1 Why `5.8` (and the `5.11–5.15` Compliance Sprint Matrix) Fails Under `P1-Ultra` & India `$0`

Combining `5.11`, `5.12`, and `5.15` with First Principles & 5 Whys exposes **four fatal breaks** in `5.8`'s blueprint (`FMCSA` / `OSHA` / `EPA` / `Certified Payroll` -> `Moat 3 Merkle-DAG` -> `Moat 2 Insurance Consortium`):
1. **`Y` Disguised as `Q` (`5.12` §4.1–4.2):** Under `5.8` §7.2 MSA Sections 4 & 8, the remote founder explicitly disclaims legal/audit opinions and caps liability at 60-day fees. Therefore the operator sells **preparation (`Y`)**, NOT **liability (`Q`)**. Under `P1-Ultra`, the client's own computer-use agent runs internal `Y`-compilation natively inside their firewall in 6–12 months.
2. **Dead Data Feeds & Tautological Scoring (`5.11`, `5.12`, `5.15`):** `FMCSA L&I` retired May 14, 2026 (`5.11`); `5.15` §14 exposed prior `Z3` sweeps as parameter-echo tautologies (`38/63` untraceable params), and even the 7 live-feed replacements in §15 (`CPSC`, `FDA` imports, `CT UST`, `LEIE`, `OFAC`, `Chicago DOE/Bldg`) fall to **3/25 passing** if `F7=5` — the three rows starting at 100 still meet a 95 threshold at 95, and the rest fall to 90 — without solving F8!
3. **Zero Moat 3 / Moat 2 Legal Foundation (`5.12` §4.3–4.4):** `49 CFR 395.8(k)(1)` mandates 6-month ELD retention (not 3–7 years), zero US statutes require vendor Merkle-DAGs (`21 CFR 11.10(b)` mandates export to the client), and `5.8`'s Moat #2 "15%–25% insurance underwriting negotiation" violates state producer-licensing statutes (`NY Ins. Law §2102(b)(3)`, `WA RCW 48.17.010(11)`) while savings accrue to policyholders.
4. **F8 India `$0` Admissibility Wall (`5.11`, `[V]`):** An Indian `$0` sole proprietor cannot obtain a US-admitted `A-` **ACORD 25** COI (Indian tech E&O `Universal Sompo Excl. 13` excludes USA/Canada); forming a `$0` Wyoming/Delaware SMLLC triggers **`$25,000/yr` IRS Form 5472** penalties (`5.11`); `Stripe India` is invite-only `[V]`; **Skydo** automates e-FIRA with zero rolling reserves (`$19 / $29 / 0.3%`) on ACH/SWIFT but **lacks card checkouts** `[V]`; **Razorpay International** imposes **10%–30%+ 90–180 day rolling reserves** and `₹5L` caps on new zero-history accounts `[V]`.

> [!quote]- Earlier wording
> 2. **Dead Data Feeds & Tautological Scoring (`5.11`, `5.12`, `5.15`):** `FMCSA L&I` retired May 14, 2026 (`5.11`); `5.15` §14 exposed prior `Z3` sweeps as parameter-echo tautologies (`38/63` untraceable params), and even the 7 live-feed replacements in §15 (`CPSC`, `FDA` imports, `CT UST`, `LEIE`, `OFAC`, `Chicago DOE/Bldg`) collapse to **`0/25` passing** if `F7=5` — without solving F8!

#### 4.2 Adversarial Audit of Alternative Phase 1 & Phase 2 Candidates

| Candidate / Moat | Adversarial Failure Mode (`7.3`, `7.4`, `P1-Ultra`, India F8) | Verdict |
|---|---|---|
| **Naive `D2`: Pre-Launch Agent Red-Teaming / Eval Benchmarks** | **`7.3.2 Family D` L95 rates vertical evals `high` S4 risk -> `transforms`.** `7.4 #4` L52 kills attestation on **self-evidencing provenance**. Labs/observability tools bundle native red-teaming; uninsured India PDFs carry zero `Q`. | **FAILS AS FRAMED** |
| **Naive `D1`: Offshore Prep for US Tax CPAs + Day-1 Raw Data Pooling** | Blocked Days 1–45 by **IRS `IRC §7216`** offshore tax-data rules, enterprise E&O/HIPAA gates, and boutique refusal to assign raw client file rights (`R5`) on a first `$2,500` ticket. | **FAILS AS FRAMED** |
| **Sharper Phase 1 Winner (`7.4 #5` + External Boundaries): Post-Incident Multi-System Forensics & Deterministic Guardrails (+ Non-`§7216` B2B2B Public/GRC Variant)** | Labs cannot reconcile live broken state across competing billing/ERP/CRM/compliance platforms (`Stripe + NetSuite + Shopify + Terms`), and emergency incident budgets do not need pre-accreditation (`7.4` L58, L63). Captures **only de-identified structural telemetry bitmasks** (`rule_id + failure_class`) -> **zero `§7216`/PII pushback**, Skydo ACH clean. | **PASSES PHASE 1** (`6–12m` bridge) |
| **Moat 1 (Atoms)** at `$0` India Launch | Fails `F4` startability: capex, physical presence, and Brooks' pre-2036 dexterity realities block `$0` remote launch. **Mandatory Phase 2 capital sink** via `50%–70%` profit sweeps once liquid buffer `>= $100k–$250k`. | **EXCLUDED M0–6; TARGET M9–15+** |
| Shared outcome records | Licensing data can remove an explicit guarantee. Check reuse rights, liability for errors, service obligations and working capital. A fixed number of contributors cannot establish value. | Conditional on paid renewals. |
| **Moat 2 (Networks, Shared Multi-Party Memory, Proof-of-Human Guild + AEO/YouTube)** | Infinite horizon (`ViJ5YEjK-E8`); strengthens as `w_cog -> $0`. Too slow alone for Day 1–45 cash (`0.6%–3.5%` Hub CTR), so launch Day 15 atop Phase 1 teardowns. | **PHASE 1.5–2 SHELL** |
| **Moat 4 (Selective Onshore Statutory Standard / Licensed Partner OS)** | Finite horizon if decoupled from Moat 2/3, and blocked at `$0` India by licensing/ACORD 25. Unlocked at Months 9–15+ (`$75k–$100k+` cash) via compliant onshore entity + minority equity/OS licensing inside accredited boutiques/MGAs. | **PHASE 2 UPSIDE LAYER** |

> [!quote]- Earlier wording
> | Candidate / Moat | Adversarial Failure Mode (`7.3`, `7.4`, `P1-Ultra`, India F8) | Verdict |
> |---|---|---|
> | **Naive `D2`: Pre-Launch Agent Red-Teaming / Eval Benchmarks** | **`7.3.2 Family D` L95 rates vertical evals `high` S4 risk -> `transforms`.** `7.4 #4` L52 kills attestation on **self-evidencing provenance**. Labs/observability tools bundle native red-teaming; uninsured India PDFs carry zero `Q`. | **FAILS AS FRAMED** |
> | **Naive `D1`: Offshore Prep for US Tax CPAs + Day-1 Raw Data Pooling** | Blocked Days 1–45 by **IRS `IRC §7216`** offshore tax-data rules, enterprise E&O/HIPAA gates, and boutique refusal to assign raw client file rights (`R5`) on a first `$2,500` ticket. | **FAILS AS FRAMED** |
> | **Sharper Phase 1 Winner (`7.4 #5` + External Boundaries): Post-Incident Multi-System Forensics & Deterministic Guardrails (+ Non-`§7216` B2B2B Public/GRC Variant)** | Labs cannot reconcile live broken state across competing billing/ERP/CRM/compliance platforms (`Stripe + NetSuite + Shopify + Terms`), and emergency incident budgets do not need pre-accreditation (`7.4` L58, L63). Captures **only de-identified structural telemetry bitmasks** (`rule_id + failure_class`) -> **zero `§7216`/PII pushback**, Skydo ACH clean. | **PASSES PHASE 1** (`6–12m` bridge) |
> | **Moat 1 (Atoms)** at `$0` India Launch | Fails `F4` startability: capex, physical presence, and Brooks' pre-2036 dexterity realities block `$0` remote launch. **Mandatory Phase 2 capital sink** via `50%–70%` profit sweeps once liquid buffer `>= $100k–$250k`. | **EXCLUDED M0–6; TARGET M9–15+** |
> | **Moat 3 (Closed-Loop Cross-Entity `R5` Outcome Data Co-op)** | Zero `$125M` reserve trap (`7.9.6` L105, `POST-AGI` L1099); survives `S4` *iff* pooled across `>=30` entities and tied to real financial/claim outcomes (`7.8.3 U3`). | **PHASE 2 CORE ENGINE** |
> | **Moat 2 (Networks, Shared Multi-Party Memory, Proof-of-Human Guild + AEO/YouTube)** | Infinite horizon (`ViJ5YEjK-E8`); strengthens as `w_cog -> $0`. Too slow alone for Day 1–45 cash (`0.6%–3.5%` Hub CTR), so launch Day 15 atop Phase 1 teardowns. | **PHASE 1.5–2 SHELL** |
> | **Moat 4 (Selective Onshore Statutory Standard / Licensed Partner OS)** | Finite horizon if decoupled from Moat 2/3, and blocked at `$0` India by licensing/ACORD 25. Unlocked at Months 9–15+ (`$75k–$100k+` cash) via compliant onshore entity + minority equity/OS licensing inside accredited boutiques/MGAs. | **PHASE 2 UPSIDE LAYER** |

---

### 5. The 6 Non-Negotiable Structural Laws (`Phase 1 -> Phase 2`)

> [!note] Conditions for a viable contract
> Sensitive data and vendor policies can trigger review at any price. Obtain the actual approval path. With 5% model costs and 12% other direct costs the margin is 83%. Include support, review, payment fees and rework. Scope and usage risk move to the seller. Bound volumes, price exceptions and check real invoices. A signature can assign a decision. It cannot establish immunity for other conduct. Separate preparation, approval and regulated duties. Access for delivery differs from permission to retain, combine or license records. Establish allowed uses before assigning resale value.

> [!quote]- Earlier wording
> > Sensitive data and vendor policies can trigger review at any price. Obtain the actual approval path. With 12% other direct costs the margin is 83%. Include support, review, payment fees and rework. Scope and usage risk move to the seller. Bound volumes, price exceptions and check real invoices. A signature can assign a decision. It cannot establish immunity for other conduct. Separate preparation, approval and regulated duties. Access for delivery differs from permission to retain, combine or license records. Establish allowed uses before assigning resale value. Multiplying \$2.5M by 50 or √50 produces the endpoints. Expected loss grows with volume even under independence. Apply square-root scaling to uncertainty only.

Use these six questions to screen a remote service under the rapid-change scenario.

1. **Who has a reason to pay?** Estimate the loss the buyer can still avoid. An error or a deadline alone does not establish a sale.
2. **Why use a supplier?** Compare full internal costs with the fee, remaining checks and risk. A simple tool can still earn its price by saving time.
3. **May we deliver it?** Check the actual activities, location, permissions and data flows. A client signature cannot settle every duty.
4. **What does delivery cost?** A \$10,000 price threshold cannot guarantee approval. A 5% model bill and 12% in other direct costs leave 83% gross margin. Set usage limits for a fixed price.
5. **Can we reach buyers?** Compare channels by qualified buyers, acquisition cost and repeat sales. Past response rates need a matching audience.
6. **What can we reuse?** Confirm rights before using records for another purpose. A service can be profitable even when its data stay with the client.

> [!quote]- Earlier wording
> Every offer or business built from `$0` remote India under `P1-Ultra` must satisfy **all six laws simultaneously**:
>
> 1. **Law 1 — Solvent & Urgent Payer (`F1`):** Sell strictly to profitable capital/asset operators, regulated entities facing statutory/insurer enforcement, or mid-market firms actively bleeding revenue/reconciliation integrity (`$2M–$25M` SaaS, fintech-adjacent, high-SKU importers, or non-`§7216` boutique GRC/trade firms) — never wage budgets or discretionary AI-curiosity pilots (`95%` MIT pilot failure).
> 2. **Law 2 — Anti-Self-Service External `Q`-Attachment:** Never sell internal document parsing or single-tenant prompt wrappers (`Y`) that the buyer's own desktop ASI runs natively inside 6–12 months. Attach Phase 1 cash to **cross-system production state boundaries (`7.4 #5`), public-to-contract contradictions, or external counterparty/regulatory tie-outs** that a single-vendor model cannot resolve alone.
> 3. **Law 3 — F8 India `$0` Legal & Settlement Admissibility:** Launch as an **Indian Sole Proprietor (`$0`)** with free **Udyam + DGFT IEC**, transitioning to **GST + LUT (`Form RFD-11`)** at `₹20L` and **Sec 44ADA** (`<= ₹75L`). Collect `$2,500–$9,500` B2B invoices via **Skydo ACH/SEPA/SWIFT** (`$19 / $29 / 0.3%`, `0%` FX, auto e-FIRA, zero rolling reserve); avoid **Razorpay Intl** on `$5k–$9.5k` tickets (`10%–30%+` 90–180d holds) and never open an unfiled `$0` US SMLLC (`$25k/yr Form 5472` risk) or imply US ACORD 25 coverage (`Excl. 13`).
> 4. **Law 4 — All-Inclusive `<= $10,000` Token-Economics Law (Anti-Cursor Shield):** Zero BYOK below `$10,000`. Guarantee `>= 90%` gross margins by stacking `80%–90%` **Tier 0** deterministic Python/DuckDB/Z3 logic, **Tier 1** (`Haiku 5.5` / `DeepSeek-V4.1-Flash` `$0.003` cache hit), **Tier 2** (`Sonnet 5.5` `$2/$10` + `90%` prompt cache), and `<5%` **Tier 3** spot audit (`Opus 5.5` `$4/$20`) with a hard `<= 5%–8%` API circuit breaker — reserving BYOK strictly for `>$10,000` enterprise engagements.
> 5. **Law 5 — Zero-Click-Proof Distribution:** Replace `0.45%` generic cold email and decaying SEO (`-58%` to `-68%` CTR) with **trigger-selected 2-minute Loom teardown proofs** (Days 1–45 cash) paired from Day 15 with **Face-Cam B2B YouTube + AEO Benchmark Reports** (`3%–16%` AI referral conversion) funneling into a **Paid Execution Guild**.
> 6. **Law 6 — Day-1 Phase 2 Asset Transfer (No Dead-End Services):** Every Phase 1 engagement must deposit into compounding Phase 2 equity via **(a)** a frictionless **de-identified structural failure-telemetry clause (`R5` -> Moat 3)**, **(b)** **Guild/media audience trust (`Moat 2`)**, or **(c)** **70%+ net profit sweeps** (if forced into the Day-45 `D4` cash-wedge fallback) toward onshore **Moat 4** partner equity and **Moat 1** physical/IP assets (`>= $100k–$250k`).

---

### 6. MECE Category Verdict Matrix (`Months 0–12` vs. `Months 12+`)

| Horizon & Category | Verdict | First-Principles Driver |
|---|---|---|
| **Mo 0–12: Pure Cognitive Production & Reproduction** (copy, translation, generic code/design, info-courses) | **DIES** | `w_cog -> compute`; RLI `>41.3%` `[V]`; Epoch `~50x/yr` decay `[V]`; `ECO-28/64/71/91/106` leg collapse. |
| **Mo 0–12: Internal `Y`-Prep & Thin SaaS/Agent Wrappers** (single-tenant ERP/compliance prep, prompt UIs, public scrapers) | **DIES** `[C]` | Client-side desktop ASI runs natively inside the firewall with zero egress; `5.12` proved `Y != Q`. |
| **Mo 0–12: Traffic Arbitrage, SEO Content & Generic Matchmaking** | **DIES** | `68%–69%` zero-click, `-58%` to `-68%` CTR `[V]`; agents compare options directly. |
| **Mo 0–12: Uncapped Flat-Rate AI Services & Spray Cold Email** | **DIES** | `5x–30x` agentic token inflation + Oct 2026 Cursor/Claude subsidy cliff `[V]` + `0.45%` reply rate `[Vault]`. |
| **Mo 0–12: Post-Incident Multi-System Forensics & Non-`§7216` B2B2B Contradiction Audits** | **SURVIVES BRIDGE** `[C]` | External state boundaries + emergency budgets (`7.4 #5`) + Skydo/F8 clean + harvests `R5` telemetry & `Moat 2` cases -> see Playbook Note 2. |
| Proposed data service after month 12 | Unproven | Licensing data can remove an explicit guarantee. Check reuse rights, liability for errors, service obligations and working capital. A fixed number of contributors cannot establish value. |
| **Mo 12+: Moat 2 — Paid Vertical Guild, Shared Memory & Owned AEO/Media** | **SURVIVES (Phase 2 Shell)** | Infinite horizon (`ViJ5YEjK-E8`); human provenance (`R8`) + peer trust appreciate as synthetic supply explodes. |
| **Mo 12+: Selective Moat 4 — Onshore Partnered Attestation / Licensed OS (`R2/R3`)** | **SURVIVES (Phase 2 Upside)** | Unlocked at `$75k–$100k+` via compliant onshore entity + licensed boutique/MGA partners; never unlicensed brokerage. |
| **Mo 12+: Moat 1 — Atoms, Cloud-Lab IP & Automated Physical Yield (`R1/R7`)** | **SURVIVES (Terminal Sink)** | Excluded at `$0`; funded via `50%–70%` profit sweeps once liquid buffer `>= $100k–$250k`. |

> [!quote]- Earlier wording
> | Horizon & Category | Verdict | First-Principles Driver |
> |---|---|---|
> | **Mo 0–12: Pure Cognitive Production & Reproduction** (copy, translation, generic code/design, info-courses) | **DIES** | `w_cog -> compute`; RLI `>41.3%` `[V]`; Epoch `~50x/yr` decay `[V]`; `ECO-28/64/71/91/106` leg collapse. |
> | **Mo 0–12: Internal `Y`-Prep & Thin SaaS/Agent Wrappers** (single-tenant ERP/compliance prep, prompt UIs, public scrapers) | **DIES** `[C]` | Client-side desktop ASI runs natively inside the firewall with zero egress; `5.12` proved `Y != Q`. |
> | **Mo 0–12: Traffic Arbitrage, SEO Content & Generic Matchmaking** | **DIES** | `68%–69%` zero-click, `-58%` to `-68%` CTR `[V]`; agents compare options directly. |
> | **Mo 0–12: Uncapped Flat-Rate AI Services & Spray Cold Email** | **DIES** | `5x–30x` agentic token inflation + Oct 2026 Cursor/Claude subsidy cliff `[V]` + `0.45%` reply rate `[Vault]`. |
> | **Mo 0–12: Post-Incident Multi-System Forensics & Non-`§7216` B2B2B Contradiction Audits** | **SURVIVES BRIDGE** `[C]` | External state boundaries + emergency budgets (`7.4 #5`) + Skydo/F8 clean + harvests `R5` telemetry & `Moat 2` cases -> see Playbook Note 2. |
> | **Mo 12+: Moat 3 — Zero-Reserve Cross-Entity Outcome Oracle (`R5`)** | **SURVIVES (Phase 2 Core)** | Zero `$125M` reserve trap (`7.9.6`); multi-firm production loss history labs lack (`7.8.1 U1`). |
> | **Mo 12+: Moat 2 — Paid Vertical Guild, Shared Memory & Owned AEO/Media** | **SURVIVES (Phase 2 Shell)** | Infinite horizon (`ViJ5YEjK-E8`); human provenance (`R8`) + peer trust appreciate as synthetic supply explodes. |
> | **Mo 12+: Selective Moat 4 — Onshore Partnered Attestation / Licensed OS (`R2/R3`)** | **SURVIVES (Phase 2 Upside)** | Unlocked at `$75k–$100k+` via compliant onshore entity + licensed boutique/MGA partners; never unlicensed brokerage. |
> | **Mo 12+: Moat 1 — Atoms, Cloud-Lab IP & Automated Physical Yield (`R1/R7`)** | **SURVIVES (Terminal Sink)** | Excluded at `$0`; funded via `50%–70%` profit sweeps once liquid buffer `>= $100k–$250k`. |

---

### Navigation & Execution Playbooks

- **Phase 1 Execution (`Months 0–6`, `$0` Remote India, `<= $10,000` All-Inclusive):** [[03-Knowledge/1-Singularity/05-Strategy-Opportunities-and-Bets/06-Phase-1-and-2-Post-Labor-Playbooks#Phase one · Remote income|5.16-Phase-1-Remote-Cashflow-Playbook]]
- **Phase 2 Execution (`Months 6–15+`, Moats 2, 3, Selective 4 -> Moat 1 Sweep):** [[03-Knowledge/1-Singularity/05-Strategy-Opportunities-and-Bets/06-Phase-1-and-2-Post-Labor-Playbooks#Phase two · Assets and rights|7.12-Phase-2-Post-Labor-Moats-Playbook]]

<img alt="What could slow the cycle? — Capability · Does the change work? · Capacity · Can it run at scale? · Permission · Can users deploy it?" width="720" src="data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSI3MjAiIGhlaWdodD0iNDIxIiB2aWV3Qm94PSIwIDAgNzIwIDQyMSIgcm9sZT0iaW1nIj48dGl0bGU+V2hhdCBjb3VsZCBzbG93IHRoZSBjeWNsZT88L3RpdGxlPjxkZXNjPkNhcGFiaWxpdHkgwrcgRG9lcyB0aGUgY2hhbmdlIHdvcms/IMK3IENhcGFjaXR5IMK3IENhbiBpdCBydW4gYXQgc2NhbGU/IMK3IFBlcm1pc3Npb24gwrcgQ2FuIHVzZXJzIGRlcGxveSBpdD88L2Rlc2M+PHJlY3Qgd2lkdGg9IjcyMCIgaGVpZ2h0PSI0MjEiIHJ4PSIxNCIgZmlsbD0iI0ZBRjlGNiIvPjx0ZXh0IHg9IjI5IiB5PSIzOSIgZm9udC1mYW1pbHk9IidTZWdvZSBVSScsIEFyaWFsLCBzYW5zLXNlcmlmIiBmb250LXNpemU9IjE4IiB0ZXh0LWFuY2hvcj0ic3RhcnQiIGZpbGw9IiM0NjVCNkQiIGZvbnQtd2VpZ2h0PSI2MDAiPlNJTkdVTEFSSVRZICAgIC8gICAgMTIgICDCtyAgIDAyPC90ZXh0Pjx0ZXh0IHg9IjY5MCIgeT0iMzkiIGZvbnQtZmFtaWx5PSInU2Vnb2UgVUknLCBBcmlhbCwgc2Fucy1zZXJpZiIgZm9udC1zaXplPSIxOCIgdGV4dC1hbmNob3I9ImVuZCIgZmlsbD0iI0FCNDMyOSIgZm9udC13ZWlnaHQ9IjYwMCI+UkVBRElORyBLRVk8L3RleHQ+PHBhdGggZD0iTTMwIDU3SDY5MCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjRDdEMUM1IiBzdHJva2Utd2lkdGg9IjEuNCIgc3Ryb2tlLW9wYWNpdHk9IjEiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIvPjx0ZXh0IHg9IjI5IiB5PSIxMDgiIGZvbnQtZmFtaWx5PSJHZW9yZ2lhLCAnVGltZXMgTmV3IFJvbWFuJywgc2VyaWYiIGZvbnQtc2l6ZT0iMzYiIHRleHQtYW5jaG9yPSJzdGFydCIgZmlsbD0iIzE5MzU1NCIgZm9udC13ZWlnaHQ9IjQwMCI+V2hhdCBjb3VsZCBzbG93IHRoZSBjeWNsZT88L3RleHQ+PHRleHQgeD0iMzIwIiB5PSIxNjkiIGZvbnQtZmFtaWx5PSInU2Vnb2UgVUknLCBBcmlhbCwgc2Fucy1zZXJpZiIgZm9udC1zaXplPSIyNSIgdGV4dC1hbmNob3I9InN0YXJ0IiBmaWxsPSIjQUI0MzI5IiBmb250LXdlaWdodD0iNjAwIj5DYXBhYmlsaXR5PC90ZXh0Pjx0ZXh0IHg9IjMyMCIgeT0iMjAzIiBmb250LWZhbWlseT0iJ1NlZ29lIFVJJywgQXJpYWwsIHNhbnMtc2VyaWYiIGZvbnQtc2l6ZT0iMjMiIHRleHQtYW5jaG9yPSJzdGFydCIgZmlsbD0iIzE5MzU1NCIgZm9udC13ZWlnaHQ9IjQwMCI+RG9lcyB0aGUgY2hhbmdlIHdvcms/PC90ZXh0PjxwYXRoIGQ9Ik0zMjAgMjI3SDY4OCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjRDdEMUM1IiBzdHJva2Utd2lkdGg9IjEiIHN0cm9rZS1vcGFjaXR5PSIxIiBzdHJva2UtbGluZWNhcD0icm91bmQiLz48cGF0aCBkPSJNMTY5IDI2NSBBMTkgMTkgMCAxIDAgMTMxIDI2NSBBMTkgMTkgMCAxIDAgMTY5IDI2NSIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjQUI0MzI5IiBzdHJva2Utd2lkdGg9IjEuMjUiIHN0cm9rZS1vcGFjaXR5PSIxIiBzdHJva2UtbGluZWNhcD0icm91bmQiLz48cGF0aCBkPSJNMTczIDI2NSBBMjMgMjMgMCAxIDAgMTI3IDI2NSBBMjMgMjMgMCAxIDAgMTczIDI2NSIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjQUI0MzI5IiBzdHJva2Utd2lkdGg9IjEuMjUiIHN0cm9rZS1vcGFjaXR5PSIxIiBzdHJva2UtbGluZWNhcD0icm91bmQiLz48cGF0aCBkPSJNMTc3IDI2NSBBMjcgMjcgMCAxIDAgMTIzIDI2NSBBMjcgMjcgMCAxIDAgMTc3IDI2NSIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjQUI0MzI5IiBzdHJva2Utd2lkdGg9IjEuMjUiIHN0cm9rZS1vcGFjaXR5PSIxIiBzdHJva2UtbGluZWNhcD0icm91bmQiLz48cGF0aCBkPSJNMTgxIDI2NSBBMzEgMzEgMCAxIDAgMTE5IDI2NSBBMzEgMzEgMCAxIDAgMTgxIDI2NSIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjQUI0MzI5IiBzdHJva2Utd2lkdGg9IjEuMjUiIHN0cm9rZS1vcGFjaXR5PSIxIiBzdHJva2UtbGluZWNhcD0icm91bmQiLz48cGF0aCBkPSJNMTg1IDI2NSBBMzUgMzUgMCAxIDAgMTE1IDI2NSBBMzUgMzUgMCAxIDAgMTg1IDI2NSIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjQUI0MzI5IiBzdHJva2Utd2lkdGg9IjEuMjUiIHN0cm9rZS1vcGFjaXR5PSIxIiBzdHJva2UtbGluZWNhcD0icm91bmQiLz48cGF0aCBkPSJNMTg5IDI2NSBBMzkgMzkgMCAxIDAgMTExIDI2NSBBMzkgMzkgMCAxIDAgMTg5IDI2NSIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjQUI0MzI5IiBzdHJva2Utd2lkdGg9IjEuMjUiIHN0cm9rZS1vcGFjaXR5PSIxIiBzdHJva2UtbGluZWNhcD0icm91bmQiLz48cGF0aCBkPSJNMTkzIDI2NSBBNDMgNDMgMCAxIDAgMTA3IDI2NSBBNDMgNDMgMCAxIDAgMTkzIDI2NSIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjQUI0MzI5IiBzdHJva2Utd2lkdGg9IjEuMjUiIHN0cm9rZS1vcGFjaXR5PSIxIiBzdHJva2UtbGluZWNhcD0icm91bmQiLz48cGF0aCBkPSJNMTY3IDI0NyBMMjgwIDE3NSIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjQUI0MzI5IiBzdHJva2Utd2lkdGg9IjEuNCIgc3Ryb2tlLW9wYWNpdHk9IjAuNyIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtZGFzaGFycmF5PSIyIDUiLz48Y2lyY2xlIGN4PSIyODMiIGN5PSIxNzUiIHI9IjMuNSIgZmlsbD0iI0FCNDMyOSIvPjx0ZXh0IHg9IjMyMCIgeT0iMjYxIiBmb250LWZhbWlseT0iJ1NlZ29lIFVJJywgQXJpYWwsIHNhbnMtc2VyaWYiIGZvbnQtc2l6ZT0iMjUiIHRleHQtYW5jaG9yPSJzdGFydCIgZmlsbD0iIzE3NjU1MyIgZm9udC13ZWlnaHQ9IjYwMCI+Q2FwYWNpdHk8L3RleHQ+PHRleHQgeD0iMzIwIiB5PSIyOTUiIGZvbnQtZmFtaWx5PSInU2Vnb2UgVUknLCBBcmlhbCwgc2Fucy1zZXJpZiIgZm9udC1zaXplPSIyMyIgdGV4dC1hbmNob3I9InN0YXJ0IiBmaWxsPSIjMTkzNTU0IiBmb250LXdlaWdodD0iNDAwIj5DYW4gaXQgcnVuIGF0IHNjYWxlPzwvdGV4dD48cGF0aCBkPSJNMzIwIDMxOUg2ODgiIGZpbGw9Im5vbmUiIHN0cm9rZT0iI0Q3RDFDNSIgc3Ryb2tlLXdpZHRoPSIxIiBzdHJva2Utb3BhY2l0eT0iMSIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIi8+PHBhdGggZD0iTTE5NyAyNjUgQTQ3IDQ3IDAgMSAwIDEwMyAyNjUgQTQ3IDQ3IDAgMSAwIDE5NyAyNjUiIGZpbGw9Im5vbmUiIHN0cm9rZT0iIzE3NjU1MyIgc3Ryb2tlLXdpZHRoPSIxLjI1IiBzdHJva2Utb3BhY2l0eT0iMSIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIi8+PHBhdGggZD0iTTIwMSAyNjUgQTUxIDUxIDAgMSAwIDk5IDI2NSBBNTEgNTEgMCAxIDAgMjAxIDI2NSIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjMTc2NTUzIiBzdHJva2Utd2lkdGg9IjEuMjUiIHN0cm9rZS1vcGFjaXR5PSIxIiBzdHJva2UtbGluZWNhcD0icm91bmQiLz48cGF0aCBkPSJNMjA1IDI2NSBBNTUgNTUgMCAxIDAgOTUgMjY1IEE1NSA1NSAwIDEgMCAyMDUgMjY1IiBmaWxsPSJub25lIiBzdHJva2U9IiMxNzY1NTMiIHN0cm9rZS13aWR0aD0iMS4yNSIgc3Ryb2tlLW9wYWNpdHk9IjEiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIvPjxwYXRoIGQ9Ik0yMDkgMjY1IEE1OSA1OSAwIDEgMCA5MSAyNjUgQTU5IDU5IDAgMSAwIDIwOSAyNjUiIGZpbGw9Im5vbmUiIHN0cm9rZT0iIzE3NjU1MyIgc3Ryb2tlLXdpZHRoPSIxLjI1IiBzdHJva2Utb3BhY2l0eT0iMSIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIi8+PHBhdGggZD0iTTIxMyAyNjUgQTYzIDYzIDAgMSAwIDg3IDI2NSBBNjMgNjMgMCAxIDAgMjEzIDI2NSIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjMTc2NTUzIiBzdHJva2Utd2lkdGg9IjEuMjUiIHN0cm9rZS1vcGFjaXR5PSIxIiBzdHJva2UtbGluZWNhcD0icm91bmQiLz48cGF0aCBkPSJNMjE3IDI2NSBBNjcgNjcgMCAxIDAgODMgMjY1IEE2NyA2NyAwIDEgMCAyMTcgMjY1IiBmaWxsPSJub25lIiBzdHJva2U9IiMxNzY1NTMiIHN0cm9rZS13aWR0aD0iMS4yNSIgc3Ryb2tlLW9wYWNpdHk9IjEiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIvPjxwYXRoIGQ9Ik0yMjEgMjY1IEE3MSA3MSAwIDEgMCA3OSAyNjUgQTcxIDcxIDAgMSAwIDIyMSAyNjUiIGZpbGw9Im5vbmUiIHN0cm9rZT0iIzE3NjU1MyIgc3Ryb2tlLXdpZHRoPSIxLjI1IiBzdHJva2Utb3BhY2l0eT0iMSIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIi8+PHBhdGggZD0iTTE4NCAyMjkgTDI4MCAyNjciIGZpbGw9Im5vbmUiIHN0cm9rZT0iIzE3NjU1MyIgc3Ryb2tlLXdpZHRoPSIxLjQiIHN0cm9rZS1vcGFjaXR5PSIwLjciIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWRhc2hhcnJheT0iMiA1Ii8+PGNpcmNsZSBjeD0iMjgzIiBjeT0iMjY3IiByPSIzLjUiIGZpbGw9IiMxNzY1NTMiLz48dGV4dCB4PSIzMjAiIHk9IjM1MyIgZm9udC1mYW1pbHk9IidTZWdvZSBVSScsIEFyaWFsLCBzYW5zLXNlcmlmIiBmb250LXNpemU9IjI1IiB0ZXh0LWFuY2hvcj0ic3RhcnQiIGZpbGw9IiMxOTM1NTQiIGZvbnQtd2VpZ2h0PSI2MDAiPlBlcm1pc3Npb248L3RleHQ+PHRleHQgeD0iMzIwIiB5PSIzODciIGZvbnQtZmFtaWx5PSInU2Vnb2UgVUknLCBBcmlhbCwgc2Fucy1zZXJpZiIgZm9udC1zaXplPSIyMyIgdGV4dC1hbmNob3I9InN0YXJ0IiBmaWxsPSIjMTkzNTU0IiBmb250LXdlaWdodD0iNDAwIj5DYW4gdXNlcnMgZGVwbG95IGl0PzwvdGV4dD48cGF0aCBkPSJNMjI1IDI2NSBBNzUgNzUgMCAxIDAgNzUgMjY1IEE3NSA3NSAwIDEgMCAyMjUgMjY1IiBmaWxsPSJub25lIiBzdHJva2U9IiMxOTM1NTQiIHN0cm9rZS13aWR0aD0iMS4yNSIgc3Ryb2tlLW9wYWNpdHk9IjEiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIvPjxwYXRoIGQ9Ik0yMjkgMjY1IEE3OSA3OSAwIDEgMCA3MSAyNjUgQTc5IDc5IDAgMSAwIDIyOSAyNjUiIGZpbGw9Im5vbmUiIHN0cm9rZT0iIzE5MzU1NCIgc3Ryb2tlLXdpZHRoPSIxLjI1IiBzdHJva2Utb3BhY2l0eT0iMSIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIi8+PHBhdGggZD0iTTIzMyAyNjUgQTgzIDgzIDAgMSAwIDY3IDI2NSBBODMgODMgMCAxIDAgMjMzIDI2NSIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjMTkzNTU0IiBzdHJva2Utd2lkdGg9IjEuMjUiIHN0cm9rZS1vcGFjaXR5PSIxIiBzdHJva2UtbGluZWNhcD0icm91bmQiLz48cGF0aCBkPSJNMjM3IDI2NSBBODcgODcgMCAxIDAgNjMgMjY1IEE4NyA4NyAwIDEgMCAyMzcgMjY1IiBmaWxsPSJub25lIiBzdHJva2U9IiMxOTM1NTQiIHN0cm9rZS13aWR0aD0iMS4yNSIgc3Ryb2tlLW9wYWNpdHk9IjEiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIvPjxwYXRoIGQ9Ik0yNDEgMjY1IEE5MSA5MSAwIDEgMCA1OSAyNjUgQTkxIDkxIDAgMSAwIDI0MSAyNjUiIGZpbGw9Im5vbmUiIHN0cm9rZT0iIzE5MzU1NCIgc3Ryb2tlLXdpZHRoPSIxLjI1IiBzdHJva2Utb3BhY2l0eT0iMSIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIi8+PHBhdGggZD0iTTI0NSAyNjUgQTk1IDk1IDAgMSAwIDU1IDI2NSBBOTUgOTUgMCAxIDAgMjQ1IDI2NSIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjMTkzNTU0IiBzdHJva2Utd2lkdGg9IjEuMjUiIHN0cm9rZS1vcGFjaXR5PSIxIiBzdHJva2UtbGluZWNhcD0icm91bmQiLz48cGF0aCBkPSJNMjQ5IDI2NSBBOTkgOTkgMCAxIDAgNTEgMjY1IEE5OSA5OSAwIDEgMCAyNDkgMjY1IiBmaWxsPSJub25lIiBzdHJva2U9IiMxOTM1NTQiIHN0cm9rZS13aWR0aD0iMS4yNSIgc3Ryb2tlLW9wYWNpdHk9IjEiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIvPjxwYXRoIGQ9Ik0yMDEgMjExIEwyODAgMzU5IiBmaWxsPSJub25lIiBzdHJva2U9IiMxOTM1NTQiIHN0cm9rZS13aWR0aD0iMS40IiBzdHJva2Utb3BhY2l0eT0iMC43IiBzdHJva2UtbGluZWNhcD0icm91bmQiIHN0cm9rZS1kYXNoYXJyYXk9IjIgNSIvPjxjaXJjbGUgY3g9IjI4MyIgY3k9IjM1OSIgcj0iMy41IiBmaWxsPSIjMTkzNTU0Ii8+PC9zdmc+">

**Capability** — Does the change work? · **Capacity** — Can it run at scale? · **Permission** — Can users deploy it?

## Seven futures and twenty tests

> [!tip]- Chapter links
> - [[#How to read this file|How to read this file]]
> - [[#The twenty gates|The twenty gates]]
> - [[#S-A Fast takeoff|S-A Fast takeoff]]
> - [[#S-B Gradual takeoff / diffusion over decades|S-B Gradual takeoff / diffusion over decades]]
> - [[#S-C Capability plateau / failure / winter|S-C Capability plateau / failure / winter]]
> - [[#S-D Regulated takeoff / permissioned acceleration|S-D Regulated takeoff / permissioned…]]
> - [[#S-E Geopolitical fragmentation / splinternet of intelligence|S-E Geopolitical fragmentation / splinternet…]]
> - [[#S-F Post-scarcity commons / abundance with shared ownership|S-F Post-scarcity commons / abundance with…]]
> - [[#S-G AI-2027 as bounded stress test|S-G AI-2027 as bounded stress test]]
> - [[#Cross-matrix: which gates each scenario must cross|Cross-matrix: which gates each scenario must…]]
> - [[#Stress dimensions and fragility flags|Stress dimensions and fragility flags]]
> - [[#Annual falsifier dashboard|Annual falsifier dashboard]]
> - [[#Gaps and handoff|Gaps and handoff]]

**Status** — v1.0 · Date: 2026-09-24 · Charter `1.1-Ontology.md` binding (§6 horizons, §4 money split, §7 assumptions).
**Sources** — charter §6 (binding) [Vault-charter]; hypotheses [Prior-Seed]; seeds [Vault].
**Evidence labels** — `[Prior-Seed]` = 23.4-derived hypothesis via wave2, never evidence. [Vault] = founder interest/idea seed, never evidence. `[Est.]` = recomputed order-of-magnitude, never measured. No `[V]` in this file — no live verification [Vault] this run.

> These are six possible futures plus one stress test — use them to check which thresholds your bet needs, and what survive if they never fire.

### How to read this file

The near years — 2026 through 2031 — are for execution research. The middle years, 2031 through 2050, are for scenario analysis. Post-2050 is explicitly speculative [Vault-charter]. Post-AGI is threshold-derived, not a single date on a calendar — a scenario describes which of the five threshold families cross, in what order, and whether institutions keep pace [Prior-Seed]. AI-2027 is one fast-takeoff stress-test scenario, never scripture [Vault-charter]; it appears below as S-G with explicit falsifiers. Money discipline from charter §4 applies throughout: every output-share range in this file is a market-size-type figure — a share of AI-attributable output — never business-profit, company-value, founder-cash, or net-worth [Est.]. All ranges are C/R/O-style bands; all forecasts are ranges with confidence. The causal logic that binds the scenarios together is: T1 without T2 is a demo, not an economy. T1+T2 without T3 is pilots, not transformation. T1–T3 without T4 is growth with unpriced tail risk. T1–T4 without T5 is capable systems societies throttle [Prior-Seed].

### The twenty gates

> [!note] Using the signals
> These thresholds describe scenarios. None alone establishes the outcome. The interpretation beside each threshold explains what else to measure.

Every scenario below is built from the same twenty threshold gates, grouped into five families. These gates are the atoms of every future described in this file — when you read a scenario, you are reading a particular combination of these gates firing or stalling in a particular order. The gates are condensed from Prior-Seed §1.

#### T1 — Capability: can the system do the work? [Prior-Seed]

**T1a Autonomous knowledge work.** The proposed threshold is completion of at least half of a defined office test without assistance. Weight tasks by time and consequences. Test supervision costs, error rates and demand before drawing conclusions about jobs. The [METR 50% horizon](https://metr.org/time-horizons/) estimates the human task duration at which the model has a 50% chance of success on the tested task mix. An office benchmark needs its own measurements.

> [!quote]- Earlier wording
> **T1a Autonomous knowledge work.** The median agent completes at least 50% of an audited white-collar battery — pull requests, reconciliations, document review, tickets — end-to-end, unaided. This is the gate that unlocks services labor substitution. When it fires, the question shifts from "can the system do this task?" to "why are we paying a human to do it at all?" [Prior-Seed]. **Interpretation.** Weight by time and consequences. A 50% [METR horizon](https://metr.org/time-horizons/) allows half the tasks to fail at that expert duration.

**T1b Physical generality.** Proposed threshold — One robot platform handles at least 100 manipulation tasks at greater-than-human speed, with less than four hours of retraining per task [Est., Medium]. Measure uptime, intervention and recovery in varied sites. A practiced list can hide brittle performance.

> [!quote]- Earlier forecast
> **T1b Physical generality.** One robot platform handles at least 100 manipulation tasks at greater-than-human speed, with less than four hours of retraining per task [Est., Medium]. This is the gate that unlocks embodied labor. The physical world has been the holdout — the last domain where general-purpose capability did not translate into general-purpose automation. T1b breaks that holdout [Prior-Seed]. **Interpretation.** Measure uptime, intervention and recovery in varied sites. A practiced list can hide brittle performance.

**T1c Recursive self-improvement.** Proposed threshold — AI contributes at least 50% of training-data curation and at least 30% of shipped next-generation architecture or harness code [Est., Low–Med]. Code share measures participation. Compare complete research cycles with and without assistance.

> [!quote]- Earlier forecast
> **T1c Recursive self-improvement.** AI contributes at least 50% of training-data curation and at least 30% of shipped next-generation architecture or harness code [Est., Low–Med]. When this fires, takeoff goes endogenous — the system starts improving itself, and the improvement curve stops being a function of human research input and starts being a function of the system's own output. This is the gate that separates "better tools" from "self-improving tools" [Prior-Seed]. **Interpretation.** Code share measures participation. Compare complete research cycles with and without assistance.

**T1d Scientific closure.** Proposed threshold — At least 10 FDA/EMA-grade therapeutic candidates per year, or at least 3 deployed materials at more than 2× incumbent performance, all AI-first [Est., Low]. More candidates can congest validation. Compare independently validated benefits per research dollar.

> [!quote]- Earlier forecast
> **T1d Scientific closure.** At least 10 FDA/EMA-grade therapeutic candidates per year, or at least 3 deployed materials at more than 2× incumbent performance, all AI-first [Est., Low]. This gate flips discovery into validation — the bottleneck stops being "can we find a candidate?" and starts being "can we prove it works?" [Prior-Seed]. **Interpretation.** More candidates can congest validation. Compare independently validated benefits per research dollar.

#### T2 — Economic: does it pay at scale? [Prior-Seed]

**T2a Inference margin.** Proposed threshold — The full cost of one million output tokens falls below ten cents at a defined level of quality. A paid product can earn above that cost. A free product can lose below it. Test realized margin.

> [!quote]- Earlier forecast
> **T2a Inference margin.** Fully-loaded cost drops below $0.10 per 1M output tokens at frontier quality [Est., Med]. This is the gate that turns consumer-AI margin positive. Below this line, every consumer application is a margin-negative proposition dressed up as a growth story [Prior-Seed]. **Interpretation.** A paid product can earn above that cost. A free product can lose below it. Test realized margin.

**T2b Robot unit economics.** Proposed threshold — Robot-hour undercuts fully-loaded human cost in at least 3 major labor markets. Compare equivalent useful output per hour after supervision, downtime and service.

> [!quote]- Earlier forecast
> **T2b Robot unit economics.** Robot-hour undercuts fully-loaded human cost in at least 3 major labor markets. This is the gate that turns pilots into P&L — the moment when the embodied labor story stops being a demonstration and starts being a procurement decision [Prior-Seed]. **Interpretation.** Compare equivalent useful output per hour after supervision, downtime and service.

**T2c Capex self-funding.** Proposed threshold — The top-5 hyperscalers fund at least 70% of AI capex from operating cash flow, three years running [Est., Med]. Cash flow reduces borrowing exposure. Renewal capital and competing uses can still bind.

> [!quote]- Earlier forecast
> **T2c Capex self-funding.** The top-5 hyperscalers fund at least 70% of AI capex from operating cash flow, three years running [Est., Med]. This is the gate that lets the build-out survive a rate shock. When the cost of capital rises, the build-out either slows or breaks — T2c determines which [Prior-Seed]. **Interpretation.** Cash flow reduces borrowing exposure. Renewal capital and competing uses can still bind.

**T2d Deflationary pass-through.** Proposed threshold — AI lowers the annual rate of price growth by at least two percentage points in two or more of software services, logistics and diagnostics. Prices can still rise if inflation began above that level. Weight sectors by expenditure and isolate other price drivers before inferring economy-wide effects.

> [!quote]- Earlier forecast
> **T2d Deflationary pass-through.** AI-attributable price declines of at least 2 percentage points per year in at least 2 of: software services, logistics, or diagnostics [Est., Low–Med]. This is the gate that breaks the macro regime — the moment when AI stops being a cost center and starts being a price deflator across multiple sectors simultaneously [Prior-Seed]. **Interpretation.** Weight sectors by expenditure and isolate other price drivers before inferring economy-wide effects.

#### T3 — Adoption: is it deployed? [Prior-Seed]

**T3a Enterprise penetration.** Proposed threshold — At least 40% of the Global 2000 run agents with production write-access to at least one core system [Est., Med]. Permission can sit idle. Count accepted transactions and avoided effort.

> [!quote]- Earlier forecast
> **T3a Enterprise penetration.** At least 40% of the Global 2000 run agents with production write-access to at least one core system [Est., Med]. This is the gate that turns seats into outcomes. Enterprise AI has been a seat-priced story; T3a is where it becomes an outcome-priced story [Prior-Seed]. **Interpretation.** Permission can sit idle. Count accepted transactions and avoided effort.

**T3b Physical penetration.** Proposed threshold — At least 1 million general-purpose-capable robots in commercial operation [Est., Low–Med]. Installed stock omits utilization. Count productive hours relative to eligible work.

> [!quote]- Earlier forecast
> **T3b Physical penetration.** At least 1 million general-purpose-capable robots in commercial operation [Est., Low–Med]. This is the gate that turns robotics from a pilot story into a deployment story at population scale. **Interpretation.** Installed stock omits utilization. Count productive hours relative to eligible work.

**T3c Consumer delegation.** Proposed threshold — At least 30% of adults in OECD plus China/India cohorts let agents execute purchases, bookings, or filings at least weekly [Est., Low]. Small frequent purchases can shift little spending. Track value and retention.

> [!quote]- Earlier forecast
> **T3c Consumer delegation.** At least 30% of adults in OECD plus China/India cohorts let agents execute purchases, bookings, or filings at least weekly [Est., Low]. This is the gate that turns consumer AI from a novelty into a habit — the moment when delegating a transaction to an agent becomes normal rather than remarkable. **Interpretation.** Small frequent purchases can shift little spending. Track value and retention.

**T3d Public-sector adoption.** Proposed threshold — At least 20 governments deliver at least one high-volume citizen service primarily via agents [Est., Med]. A single service per country leaves large differences. Check population coverage, costs and appeals.

> [!quote]- Earlier forecast
> **T3d Public-sector adoption.** At least 20 governments deliver at least one high-volume citizen service primarily via agents [Est., Med]. This is the gate that turns government AI from a procurement story into a service-delivery story — the moment when the state itself starts transacting through agents. **Interpretation.** A single service per country leaves large differences. Check population coverage, costs and appeals.

#### T4 — Institutional: can rules keep up? [Prior-Seed]

**T4a Liability clarity.** Proposed threshold — At least 3 major jurisdictions assign autonomous-agent harm liability — operator/developer/deployer split, insurable [Est., Med]. Responsibility can be clear while coverage remains unaffordable. Obtain actual terms and exclusions.

> [!quote]- Earlier forecast
> **T4a Liability clarity.** At least 3 major jurisdictions assign autonomous-agent harm liability — operator/developer/deployer split, insurable [Est., Med]. This is the gate that unlocks enterprise T3a. Without liability clarity, enterprise adoption stalls — not because the technology fails, but because no general counsel will sign off on an agent that can act without a clear responsible party [Prior-Seed]. **Interpretation.** Responsibility can be clear while coverage remains unaffordable. Obtain actual terms and exclusions.

**T4b Compute governance.** Proposed threshold — Export-control plus datacenter reporting covers at least 80% of frontier training compute, with verified telemetry [Est., Low–Med]. Visibility alone cannot establish compliance. Test actual regulatory outcomes.

> [!quote]- Earlier forecast
> **T4b Compute governance.** Export-control plus datacenter reporting covers at least 80% of frontier training compute, with verified telemetry [Est., Low–Med]. This is the gate that makes the compute supply chain legible to regulators — the prerequisite for every other institutional gate. **Interpretation.** Visibility alone cannot establish compliance. Test actual regulatory outcomes.

**T4c Biosecurity screen.** DNA-synthesis screening plus bioweapon-query refusal at at least 90% of commercial providers, independently audited [Est., Med]. This is the non-negotiable hazard gate. A single biosecurity failure overrides every other scenario — it is the one gate that can end the game regardless of trajectory [Prior-Seed]. **Interpretation.** Provider counts omit volume and quality. Require independent evidence of reduced harm.

**T4d Labor transition regime.** Proposed threshold — At least 5 major economies run wage-insurance, portable-benefits, or AI-dividend pilots at more than 100,000 recipients [Est., Low]. Enrollment leaves replacement income and sustained funding unresolved. Track outcomes after pilots.

> [!quote]- Earlier forecast
> **T4d Labor transition regime.** At least 5 major economies run wage-insurance, portable-benefits, or AI-dividend pilots at more than 100,000 recipients [Est., Low]. This is the gate that determines whether labor displacement becomes a political crisis or a managed transition — the institutional difference between adaptation and backlash. **Interpretation.** Enrollment leaves replacement income and sustained funding unresolved. Track outcomes after pilots.

#### T5 — Societal: do people accept it? [Prior-Seed]

**T5a Trust floor.** Proposed threshold — Sustained approval of at least 50% for agent use in healthcare and education across at least 3 regions [Est., Low–Med]. Stated trust can differ from reliance. Track use and outcomes by affected group.

> [!quote]- Earlier forecast
> **T5a Trust floor.** Sustained approval of at least 50% for agent use in healthcare and education across at least 3 regions [Est., Low–Med]. This gate opens or shuts the care and education markets — the two sectors where trust is not a luxury but a precondition for deployment [Prior-Seed]. **Interpretation.** Stated trust can differ from reliance. Track use and outcomes by affected group.

**T5b Machine-decision legitimacy.** Proposed threshold — Fewer than 10% reversal on appealed AI administrative decisions, with published audit trails [Est., Low]. High appeal costs can suppress challenges. Independently sample decisions including unappealed cases.

> [!quote]- Earlier forecast
> **T5b Machine-decision legitimacy.** Fewer than 10% reversal on appealed AI administrative decisions, with published audit trails [Est., Low]. This gate determines whether machine decisions are seen as legitimate or as tyranny by algorithm — the difference between appeal and revolt. **Interpretation.** High appeal costs can suppress challenges. Independently sample decisions including unappealed cases.

**T5c Cultural absorption.** Proposed threshold — A majority of workers report AI as a "tool I direct" versus a "replacement I fear," two or more years running [Est., Low]. Displaced workers can leave the sample. Track the same cohort over time.

> [!quote]- Earlier forecast
> **T5c Cultural absorption.** A majority of workers report AI as a "tool I direct" versus a "replacement I fear," two or more years running [Est., Low]. This gate determines whether the cultural narrative around AI settles into acceptance or settles into resentment — the stories people tell about the technology shape whether they adopt it or resist it. **Interpretation.** Displaced workers can leave the sample. Track the same cohort over time.

**T5d Commons consent.** Proposed threshold — Data-trust coverage of at least 100 million people with enforceable opt-out and revenue share [Est., Low]. Coverage alone does not show that members chose to participate or can exercise their rights. Check whether people understand the terms, can leave and receive the promised payments.

> [!quote]- Earlier forecast
> **T5d Commons consent.** Data-trust coverage of at least 100 million people with enforceable opt-out and revenue share [Est., Low]. This is the precondition of the commons scenario — the institutional infrastructure that makes shared ownership of AI benefits technically and legally possible [Prior-Seed]. **Interpretation.** Member count omits rights. Test actual voting, exit and payouts.

---

### S-A Fast takeoff

The physical seed of this scenario is recursive self-improvement: code and data loops compound until one laboratory opens a lead of at least six months, and inference cost collapses simultaneously, removing the economic brake that would otherwise slow deployment [Prior-Seed]. The vault's dated-spine analogue — a July 2026 to 2028 bridge compressing into Agent-0 through ASI ladder stages [Vault] — supplies a narrative timing illustration, but it is only that: an illustration, not a forecast .

The capability path runs through cognition first. Software, research assistance, and operations roles absorb the capability jump before robotics catches up — the embodied leg lags by two to four years [Est., Med]. In the S10 high-capability, low-institution unstable variant, T1a and T1c fire while T4a through T4d all fail, and deployment races ahead of insurance and screening [Prior-Seed]. The system gets better at thinking before it gets better at moving, and the thinking is what migrates first into production because software has no supply chain — it ships at the speed of a model release.

The deployment bottleneck is not silicon — it is power. Grid interconnect queues run four to ten years against two-to-three-year datacenter builds, and accelerator packaging and interconnect add their own constraints [Prior-Seed]. This is the physical choke point that determines whether the capability surge translates into economic reality or stalls on the transformer pad. The labs can train the models, but the grid has to deliver the electrons, and the grid moves on infrastructure time, not on software time.

The winners are frontier labs, hyperscalers with secured firm power, inference-efficiency plays, and energy incumbents with firm capacity. In the S10 variant, jurisdictional arbitrageurs and risk-appetite first movers join the winner's table [Prior-Seed]. The losers are labor-intensive services firms, mid-tier seat-priced SaaS, and grid-unsecured regions. In S10, the public — bearing uncompensated harms — and self-restraining insured incumbents join the losers [Prior-Seed].

For you, the founder, this scenario is a compressed clock. Your planning horizon collapses from years to months. The opportunity to build a durable compounding business exists, but only if you are positioned in the cognition-first wave — services labor substitution, research assistance, operations automation — and only if your power and compute costs collapse with T2a.

If you are in a capital-intensive hardware bet, the grid queue is your real competitor, not the lab across the street. The winners' table tells you where the margin pools: inference efficiency, firm-power energy, and the picks-and-shovels of the capability surge.

If your bet assumes T1c fires before 2028 and T2a collapses concurrently, you are running this scenario — and you should check the falsifiers annually. The S10 variant is the one where you bear unpriced risk: if you deploy fast in a low-institution world, you are exposed to harms that no one has priced because no one has assigned liability yet.

The 2031–2050 range for this scenario is AI-attributable output share of 15–35% (market-size-type; S10: 12–28% with fat-tailed harms), with white-collar automation at 40–70% and T4 unresolved into the 2040s [Est., Low] [Prior-Seed]. The 2050+ note is that this is a transit, not an endpoint — the scenario stabilizes into regulated abundance or tips to capture, and S10 must exit through crash (leading to plateau or failure), crackdown (leading to regulated), or capture [Prior-Seed].

**Verdict** — transforms

**What would change the verdict** — no audited T1a pass by 2029; inference cost flat for 3 years; Power Stress Index below 0.1 in top build regions. S10 exits via T4a passing in 3 or more jurisdictions (the race gets priced and becomes regulated), or no greater-than-$10B-harm AI incident by 2035 despite scale (the low-institution thesis weakens).

---

### S-B Gradual takeoff / diffusion over decades

The physical seed of this scenario is incrementalism: benchmark gains of single-digit percentages per scale doubling, inference cost improving 20–30% per year but never discontinuously, and institutions keeping partial pace — not fast enough to prevent deployment, not slow enough to stop it [Prior-Seed]. This is the electrification aftermath path: compounding without rupture. The system gets better the way infrastructure gets better — steadily, predictably, with no single discontinuity that forces a wholesale re-pricing of labor.

The capability path is dominated by mixture-of-experts architectures and inference-efficiency gains. T1b — physical generality — crosses late in the 2030s [Est., Med]. There is no single moment when the world changes; there is a decade-long glide in which the cumulative effect of single-digit annual gains compounds into a transformation that looks sudden in hindsight but felt gradual in real time [Prior-Seed]. The absence of a discontinuity means no forced capitulation — incumbents have time to adapt, and the transition rewards the patient over the bold.

The deployment bottleneck is not silicon and not power — it is enterprise integration. Data hygiene, change management, and the long tail of legacy systems eat the capability surplus before it reaches the P&L [Prior-Seed]. This is the bottleneck that rewards patience and punishes the move-fast-and-break-things posture, because the things you break are other people's mission-critical systems. The capability is ahead of the deployment — the models can do the work, but the work is buried in legacy processes that take years to excavate.

The winners are systems integrators, outcome-priced SaaS, and industrial-automation incumbents — the firms that can bridge the gap between raw capability and enterprise readiness [Prior-Seed]. The losers are pure-play scale-model vendors and seat-license incumbents that don't reprice their offerings for a world where the unit of value shifts from seats to outcomes [Prior-Seed]. The firms that win are not the ones with the best models — they are the ones with the best integration story, the deepest customer relationships, and the patience to slog through enterprise sales cycles that take quarters, not weeks.

For you, the founder, this scenario is the most institutionally digestible path. Your planning horizon is measured in years, not months. The opportunity to build a durable compounding business is strong — you have time to iterate, to learn enterprise sales cycles, to build the integration moat that is the real bottleneck.

The risk is complacency: because the change is gradual, it is easy to underestimate the cumulative effect. A 20–30% annual improvement compounds into a 10× shift in a decade. The winners' table tells you where the margin pools: integration, outcomes pricing, and the industrial incumbents who already have the customer relationships.

If your bet assumes T1a passes unevenly, T2a improves gradually, and T4 keeps partial pace, you are running this scenario — and the falsifiers will tell you if the world disagrees. The electrification analogy is instructive: the firms that won in the electrification aftermath were not the ones that made the boldest bets on the new technology — they were the ones that built the distribution, the integration, and the financing layers that made the new technology usable at scale.

The 2031–2050 range for this scenario is output share of 8–20% (market-size-type), with automation concentrated in routine cognitive work and T4a/T4c mostly resolved by approximately 2040 [Est., Med] [Prior-Seed]. The 2050+ note is that this compounds into abundance without rupture — the most institutionally digestible path, the one where institutions have time to adapt while the technology diffuses through the economy the way electricity did, not the way the internet did [Prior-Seed].

**Verdict** — survives-conditionally

**What would change the verdict** — an audited T1c pass before 2032 converts this to fast takeoff; benchmark stagnation below 2% per year for 3 years converts this to plateau instead.

---

### S-C Capability plateau / failure / winter

The physical seed of this scenario is stall. Scaling gains drop below 3% per doubling for two or more generations, memory and interconnect walls bind, and no algorithmic discontinuity rescues the trajectory (S3) [Prior-Seed]. Or T2c fails — the hyperscalers cannot self-fund the capex — and a rate shock, grid shortfall, catastrophic incident, or moratoria cascade into winter (S4) [Prior-Seed]. Or T1a never passes in audited form and brittle-out-of-distribution behavior persists — the system is narrow-excellent and broadly incompetent (S8) [Prior-Seed]. Or T1 passes but T5 fails — trust collapses and procurement freezes (S9) [Prior-Seed]. Four sub-variants, one family: the future in which the capability surge does not deliver on its promise.

The capability path bifurcates by sub-variant. In S3, the asymptote sits below T1c and T1d; value migrates to efficiency, distillation, and domain-slim models [Est., Med]. The frontier stalls, and the action moves downstream — to the firms that can extract more value from a fixed capability level through better engineering, better data, and better distribution. In S8, you get narrow excellence and broad incompetence — copilots, not an autonomous workforce. The system is brilliant within its training distribution and brittle outside it, which means deployment stays narrow no matter how capable the demos look. In S9, T1a-capable models sit under-deployed while shadow consumer use outruns sanctioned use [Prior-Seed]. The technology works, but the institutions — the procurement offices, the regulators, the professional bodies — refuse to let it through the gate.

The deployment bottleneck is ROI justification in S3, capital and legitimacy simultaneously in S4, per-domain reliability hardening in S8, and legitimacy, procurement, and union acceptance in S9 [Prior-Seed]. In each sub-variant, the bottleneck is different, but the pattern is the same: the capability exists, but the world will not let it deploy at scale.

The winners in S3 are inference-chip specialists, open-weights ecosystems, and cost-led adopters — the firms that can do more with less when the frontier is not racing ahead. In S4, cash-rich acquirers and auditors/insurers win — the firms that can buy distressed capability and price the risk that everyone else is fleeing. In S8, domain incumbents with data moats and human-premium professions win — the firms whose value is in the domain expertise that the brittle system lacks. In S9, human-authenticity premiums and trust-verification services win — the firms that can sell the human touch in a world that has lost trust in the machine [Prior-Seed]. The losers in S3 are capex-heavy frontier bets and stranded training capacity. In S4, highest-burn labs, levered datacenter developers, and concentrated AI venture vintages lose. In S8, AGI-priced equities and automation-premised models lose. In S9, the best-technology vendors that can't sell lose [Prior-Seed].

For you, the founder, this scenario is the stress test for your thesis. If your bet requires T1c or T1d to fire — recursive self-improvement or scientific closure — then plateau kills it. If your bet requires T2c — hyperscaler self-funding — then a capital drought kills it.

If your bet requires T5 — trust — then a legitimacy collapse kills it. The winners' table tells you what survives when the capability surge stalls: efficiency plays, open-weights, domain incumbents, and the picks-and-shovels of the existing stack.

The losers' table tells you what dies: everything priced for a future that never arrives. This is the scenario where AGI-priced equities and automation-premised business models get repriced to zero — where the gap between the demo and the deployment becomes a valuation gap that the market eventually closes. If your bet is running this scenario, check the falsifiers — they tell you which sub-variant you are in and whether it persists.

The 2031–2050 ranges by sub-variant: S3 at 3–8%; S4 at 1–4% with a possible late-2040s second wave on cheaper substrates; S8 at 2–6% (plus 0.3–0.8pp per year GDP, Est Low–Med); S9 at 3–9% despite T1 capability — the capability-deployment gap is the story. All market-size-type shares [Est., Med] [Prior-Seed]. The 2050+ note is that plateau persists until a new substrate — neuromorphic, optical, architectural — restarts scaling; winters end when costs fall enough for stranded assets (fiber, power, talent) to clear T2; and no-AGI is always provisional [Prior-Seed].

**Verdict** — shrinks

**What would change the verdict** — a new paradigm restoring greater-than-10% per year gains or T1d firing kills the plateau; 3 consecutive T2c-pass years or T4a and T4c both resolved kills the winter; any audited T1a pass or greater-than-15% per year cross-domain transfer gains sustained over 3 years kills no-AGI; T3a passing (at least 40% of Global 2000 production agents) or T5a holding for 3 or more years kills slow-adoption.

---

### S-D Regulated takeoff / permissioned acceleration

The physical seed of this scenario is an incident — a major failure or near-miss that catalyzes institutional response before capability matures. T4a, T4b, and T4c land in at least three major jurisdictions before T1c fires [Prior-Seed]. Regulation arrives first, not as a brake on deployment but as a gatekeeper that determines who can deploy and under what terms. The institutions see the capability curve, extrapolate it, and decide to get ahead of it — not to stop it, but to fence it.

The capability path continues inside licensed envelopes. Frontier work does not stop — it gets fenced. Deployment is gated by audit, insurance, and procurement requirements [Est., Med]. The system gets better, but the rate of deployment is set by compliance throughput, not by capability [Prior-Seed]. The frontier labs still push the boundary; they just do it inside a perimeter that the institutions have drawn, and the perimeter moves at the speed of regulation, not the speed of research.

The deployment bottleneck is auditor, insurer, and regulator capacity — the institutional long tail, not GPUs [Prior-Seed]. This is the bottleneck that rewards firms that can produce audit trails, insurance certificates, and compliance documentation at scale. The capability is ahead of the compliance infrastructure, and the compliance infrastructure is the rate-limiter — the thing that determines how fast deployment can proceed within the licensed envelope.

The winners are compliance infrastructure, licensed incumbents, insurers, and verification/audit firms — the firms that sell the paperwork that makes deployment legal [Prior-Seed]. The losers are open-weights frontier releases, unlicensed compute arbitrageurs, and move-fast startups in gated domains [Prior-Seed]. The winners are not the firms with the best technology — they are the firms with the best regulatory relationships, the deepest compliance stacks, and the patience to build the institutional layer that the gated deployment requires.

For you, the founder, this scenario is the one where regulation shapes the opportunity without ending it. Your planning horizon is measured in years, and the regulatory clarity that T4a brings actually unlocks enterprise adoption — the opposite of what the regulation-kills-innovation narrative suggests.

The winners' table tells you where the margin pools: compliance infrastructure, insurance, and the licensed incumbents who already have the regulatory relationships. The losers' table tells you what dies: the unlicensed, the uninsured, and the open-weights releases that cannot produce audit trails.

If your bet assumes T4 fires before T1c — liability clarity, compute governance, and biosecurity screens landing first — you are running this scenario. The falsifiers will tell you if regulation is arriving or stalling. The regulated-takeoff path is the one where the institutional layer becomes a feature, not a bug — where the compliance moat is as valuable as the technology moat, because without it, no one can deploy.

The 2031–2050 range for this scenario is 6–16% (market-size-type) — slower than fast takeoff but insurable, with the highest institutional trust of any takeoff scenario [Est., Med] [Prior-Seed]. The 2050+ note is that this converges to gradual abundance if regulation is right-sized, or to hard fragmentation if regimes diverge — regulation is a shaper, stable only while coordinated. The watch item is divergent licensing leading to a de facto splinternet even without geopolitics [Prior-Seed].

**Verdict** — survives-conditionally

**What would change the verdict** — no T4a pass anywhere by 2032 despite incidents; or majority-offshore frontier migration with T4b coverage below 50%.

---

### S-E Geopolitical fragmentation / splinternet of intelligence

The physical seed of this scenario is sovereignty: export controls tighten, at least one non-US/EU indigenous chip stack reaches usable yield, and power-sovereignty policies localize datacenters [Prior-Seed]. The vault's energy-ladder side-frame implies that intelligence growth is physically grounded [Vault] — you cannot run a frontier model without power, and power is a sovereign resource . The sovereign-power logic follows: if you cannot import compute, you must build it. The globalization of the AI stack — one global supply chain, one global market, one global frontier — fractures into two or three regional stacks, each with its own capabilities, its own constraints, and its own trajectory.

The capability path splits into two or three parallel frontiers at different speeds. Research cross-pollination slows, standards diverge, and the global coherence that made a single "frontier" meaningful fragments [Est., Med] [Prior-Seed]. The parallel frontiers are not equally capable — the leading bloc has a margin of advantage in compute, talent, and capital, but the gap is not so wide that the trailing blocs cannot catch up. The result is a multipolar AI landscape in which the frontier is not a line but a region — a range of capabilities spread across blocs at different levels of development.

The deployment bottleneck is per-bloc supply-chain completeness — lithography, HBM, packaging, power equipment — the weakest link per bloc determines how far that bloc's frontier reaches [Prior-Seed]. The fragmentation is not just regulatory — it is physical. Each bloc has to build its own supply chain, and the bloc with the most complete supply chain gets the most capable AI. The weakest link per bloc is the binding constraint — the component that no one in that bloc can produce sets the ceiling on that bloc's AI capability.

The winners are sovereign-cloud providers, domestic chip champions, energy-sovereign states, and standards arbitrageurs — the firms that can operate across blocs or dominate within one [Prior-Seed]. The losers are single-stack global SaaS, researchers needing cross-bloc compute, and small states without bloc sponsorship [Prior-Seed]. The winners are the firms that can navigate the fragmented landscape — the sovereign-cloud providers who build within each bloc, the domestic chip champions who supply the local demand, the standards arbitrageurs who can translate between regimes. The losers are the firms that bet on a single global market — the global SaaS platforms that cannot adapt to three different regulatory and compute regimes.

For you, the founder, this scenario fragments your addressable market. A global product becomes three regional products, each with its own compliance stack, its own compute supply, and its own standards. The winners' table tells you where the margin pools: sovereign cloud, domestic chip, and the energy-sovereign states that have the power to run the compute.

The losers' table tells you what dies: the global SaaS play that cannot adapt to three different regulatory regimes. If your bet assumes export controls tighten and indigenous stacks emerge, you are running this scenario.

The falsifiers will tell you if the blocs are converging or diverging. The fragmentation scenario is the one where geography matters again — where the flag on your datacenter determines which models you can run, which customers you can serve, and which standards you have to meet.

The 2031–2050 range for this scenario is bloc output shares diverging by 2–3×, with a global efficiency loss of 10–25% versus a coordinated counterfactual (market-size-type) [Est., Med; efficiency loss Est., Low] [Prior-Seed]. The 2050+ note is that this hardens into technological civilizations or reunifies after a shock — conflict, climate, incident — forces interop; standards bodies are the leading indicator [Prior-Seed].

**Verdict** — shrinks

**What would change the verdict** — sustained cross-bloc joint safety and verification treaties with telemetry; or one bloc's stack failing T2a by 2035, after which re-concentration follows.

---

### S-F Post-scarcity commons / abundance with shared ownership

The physical seed of this scenario is abundance with consent: T2a and T2b both pass decisively — inference and robot economics both flip positive — while T5d scales past 100 million participants and the open-weights frontier stays within approximately six months of closed [Prior-Seed]. The vault's root axiom — that paid cognitive labor loses its economic reason — is the idea-seed behind the labor-demonetization theses [Vault] that make this scenario coherent . The S12 flourishing wedge provides a sectoral beachhead: T5a trust floor holds in care and education, and aging demographics force care augmentation regardless of ideology [Est., High] [Prior-Seed]. This is the scenario where the capability surge is so broad and so cheap that the binding constraint stops being capability and starts being governance — who owns it, who benefits, who decides.

The capability path delivers broad T2d deflation — AI-attributable price declines across software services, logistics, and diagnostics. Care, education, and creative work get augmented rather than eliminated. Reputation and data dividends distribute the gains from the capability surge [Est., Low] [Prior-Seed]. In the S12 beachhead, AI augments caregivers, teachers, and ecologists; community trusts monetize local data locally [Est., Low–Med] [Prior-Seed]. The deflation is not a bug — it is the intended outcome. When the marginal cost of cognitive labor approaches zero, the gains have to be distributed somehow, and the question is whether they flow to the owners of the compute or to the people whose data and labor trained the models.

The deployment bottleneck is governance design — data trusts and dividend rails that survive capture (S7) — and, in S12, workforce pipeline and trust maintenance, where a single care-AI scandal sets the sector back years [Prior-Seed]. The technology is ready; the institutions are not. The binding constraint is the design of governance structures that can distribute the gains of abundance without recreating the extractive dynamics of the pre-ABUNDANCE economy. The data trust is the institutional technology that makes this possible — the legal and technical infrastructure that lets people own their data, share in the revenue, and opt out of uses they do not consent to.

The winners are cooperatives, data-trust participants, open ecosystems, and augmented care/education sectors. In S12, care-coop platforms, teacher-augmentation tools, ecological-intelligence firms, and aging-society providers join the winner's table [Prior-Seed]. The losers are rent-extracting intermediaries, closed-stack monopolists, and surveillance-capital incumbents. In S12, extractive data brokers, deskilling vendors in care/education, and credentials-only incumbents lose [Prior-Seed]. The winners are the firms that build the governance layer — the data trusts, the dividend rails, the cooperative structures — that make shared ownership of AI benefits technically and legally possible. The losers are the firms that bet on extracting rent from the capability surge rather than distributing it.

For you, the founder, this scenario is the only one where abundance and equity co-move by construction. The winners' table tells you where the margin pools: the governance layer that makes commons ownership work — data trusts, dividend rails, cooperative structures.

The losers' table tells you what dies: the rent-extracting intermediaries that add no value once the marginal cost of cognitive labor approaches zero. If your bet assumes T2a and T2b both pass, T5d scales, and open-weights stays close, you are running this scenario.

The falsifiers will tell you if the commons consent is real or marketing. The commons scenario is the one where the institutional design is the product — where the firm that builds the governance infrastructure is the firm that captures the value, because without the governance, the abundance cannot be distributed, and without the distribution, the abundance becomes a legitimacy crisis.

The 2031–2050 range for this scenario is 12–25% output share (market-size-type) with falling inequality in participating regions — the only scenario where abundance and equity co-move by construction. The S12 wedge accounts for 5–12% of AI output with outsized welfare impact, compatible with gradual, regulated, or commons scenarios [Est., Low] [Prior-Seed]. The 2050+ note is that this is a normative attractor — it generalizes (commons protocols become default infrastructure) or gets outcompeted by capture; it requires active defense. Post-2050, the scoreboard becomes healthspan, learning, and ecological integrity, not output share [Prior-Seed].

**Verdict** — emerges

**What would change the verdict** — T5d stalling below 10 million by 2035, or the open frontier falling more than 18 months behind closed for 2 or more years (the commons lacks substrate); S12 dies if T5a stays below 30% approval through 2035 or no trust exceeds 1 million members by 2032.

---

### S-G AI-2027 as bounded stress test

This scenario is not a forecast. It is a pressure test — one fast-takeoff transit used to test every opportunity and threshold bet against a world where the capability jump happens on a compressed calendar [Vault-charter][Vault]. The vault's dated spine — July 2026 to 2028 bridge phases, Agent-0 through ASI ladder, approximately 30 narrative stages — supplies the narrative milestones to test against [Vault], but those milestones need live verification by a later wave [Vault]. Treat S-G strictly as a stress test: run any opportunity record against S-G plus one contrasting scenario (S-B gradual or S-C plateau) and identify which thresholds the opportunity assumes and what survives if they do not fire [Prior-Seed].

The assumptions are load-bearing, and all are Est.: T1c fires before approximately 2028; T2a collapses concurrent with the capability jump; T1a audit pass by approximately 2029; grid and power stress visible (Power Stress Index at or above 0.1 in top build regions); and no blocking T4a or T4c before the capability jump [Prior-Seed]. These are the conditions that make AI-2027 a fast takeoff rather than a gradual one — the recursive self-improvement loop closes, inference economics flip, and deployment races ahead of institutional response. The system starts improving itself, the cost of using it collapses, and the world has maybe eighteen months to react before the capability curve has moved beyond the point where institutions can catch up.

The explicit falsifiers are the stress-test protocol. Check them annually; any two flipping in the same year constitutes a re-rating event [Prior-Seed]. The seven falsifiers are: (1) no audited T1a pass by 2029 — this downgrades S-G to S-B gradual; (2) inference cost per 1M tokens flat for 3 years — this kills S-G and strengthens S-C; (3) robots in commercial operation far below the 1M trajectory with no T1b pass — this kills the embodied leg of S-G; (4) T4a passes in three or more jurisdictions pre-jump — this converts S-G to S-D regulated; (5) T4b coverage below 50% with offshore migration — this converts S-G to S-E fragmented; (6) T5a trust collapse post-incident — this converts S-G to S-C/S9; (7) packaging lead times ease and $/useful-FLOP keeps falling at or above 15% per year without a capability jump — this means S-B holds and S-G is unnecessary [Prior-Seed].

The break conditions [Vault] add two override rules. First, the vault's RSI-twin tension — the recursive-self-improvement pro-versus-con duplicate — is unresolved; if the recursion critiques hold, S-G's core mechanism fails and you fall back to S-B or S-C [Prior-Seed][Vault]. Second, a biosecurity failure — a T4c breach with mass harm — overrides S-G regardless of trajectory and forces S-C, S-D, or capture [Prior-Seed].

For you, the founder, S-G is the discipline tool. It is the scenario that asks: what happens to my bet if the future arrives early? Not as a prediction that it will — as a test of whether your opportunity is robust to the compressed clock. If your opportunity requires T1c to fire before 2028, you are implicitly running S-G, and you should check the seven falsifiers annually. If your opportunity survives S-G, it survives the compressed-clock version of every other scenario. If it does not, you know exactly which threshold bet is load-bearing. S-G has no 2050+ state — any path through S-G must declare its exit (S-D, S-E, S-F, S-C, or capture) before post-2050 analysis begins [Prior-Seed]. The stress-test protocol is the discipline: run your opportunity against S-G and one contrasting scenario, identify the assumptions, and watch the falsifiers. If two flip in the same year, you have a re-rating event — and your planning has to change.

**Verdict** — unclear

**What would change the verdict** — any two of the seven explicit falsifiers flipping in the same year constitutes a re-rating event; the RSI-twin tension or a biosecurity breach overrides S-G regardless of trajectory.

---

### Cross-matrix: which gates each scenario must cross

The following matrix shows which threshold families each scenario must cross (●), partially crosses (◐), fails (○), or finds irrelevant (—). This is the compressed view of the scenario definitions above — use it to compare scenarios at a glance and to identify which threshold bets differentiate your planning assumptions [Prior-Seed §3 compressed].

● must cross · ◐ partial/late · ○ fails · — irrelevant.

| Scenario | T1 Cap | T2 Econ | T3 Adopt | T4 Inst | T5 Soc |
|---|---|---|---|---|---|
| S-A Fast | ● | ● | ● | ○ | ○/◐ |
| S-B Gradual | ◐→● | ◐→● | ◐→● | ◐ | ◐ |
| S-C Plateau/fail | ○ | ○/◐ | ○/◐ narrow | ○ (● by default — rules suffice) | ○/● relief-or-backlash |
| S-D Regulated | ● | ◐→● | ◐→● | ● | ◐ |
| S-E Geo-fragmented | ◐→● per bloc | ◐ per bloc | ◐ per bloc | ○ global / ● bloc-local | ○ global |
| S-F Commons | ● | ● | ● | ◐→● | ● |
| S-G AI-2027 stress | ● fast | ● fast | ● | ○ | ○ |

Use this matrix to identify the critical differentiators. S-A versus S-C-plateau differ on T1 — that is a bet on research. S-A versus S-B differ on the speed of T1c and T2a — that is a bet on recursion and inference economics. S-A versus S-D differ on T4 — that is a bet on whether regulation arrives first. S-D versus S-E differ on coordination survival [Prior-Seed].

---

### Stress dimensions and fragility flags

Every scenario is exposed to the same fifteen stress dimensions. These are the physical, economic, and institutional forces that can break a scenario mid-trajectory. The estimates below are all Est. [Prior-Seed §4].

**Energy.** Grid queues and power procurement timelines stress fast scenarios most — S-A and S-G are the most exposed because their deployment timelines compress against multi-year grid interconnect queues.

**Chips.** Packaging and HBM tightness constrain the physical deployment path in every scenario, but especially in S-E where per-bloc supply-chain completeness is the bottleneck.

**Compute.** The $/useful-FLOP trajectory and the gap between memory/interconnect capacity and parameter growth determine whether the capability path hits a wall — the defining risk in S-C plateau.

**Capital.** T2c self-funding and datacenter credit spreads determine whether the build-out survives a rate shock — the defining risk in S-C winter.

**Labor.** Displacement versus retraining; a missing T4d labor-transition regime tips S-A toward backlash or capture.

**Demographics.** Aging creates a demand floor under care and embodied AI in every scenario — this is the one High-confidence stress dimension, the force that makes the S12 care/education wedge viable regardless of ideology.

**Regulation.** The count of T4a through T4d gates passing is the most predictive dimension across all scenarios.

**Geopolitics.** If coordinated compute stays above 80%, gradual and regulated scenarios remain viable; below 50%, fragmentation and capture dominate.

**Public capture.** Concentration, inequality, and incident create a nationalization or forced-licensing trigger — kept as an S-A/S-E exit path, not a standalone scenario.

**Climate.** Datacenter electricity share and water stress constrain the physical deployment path.

**Biosecurity.** T4c — a single biosecurity failure overrides all scenarios, regardless of trajectory.

**Trust and legitimacy.** T5a through T5c — the most underpriced stress dimension across all scenarios.

**Cybersecurity.** T3a write-access expands the attack surface in every scenario where enterprise penetration proceeds.

**Insurance and liability.** Without T4a, enterprise T3a stalls — this is the hidden adoption governor that most founders miss.

**Recovery.** Correlated-failure risk at 100MW+ monoculture sites — the least measured stress dimension, but the one with the highest option value for catastrophic risk.

The fragility flags by scenario: S-A breaks on an energy, capital, and institutional triple failure. S-F breaks on commons-consent failure — without T5d it collapses to gradual-with-marketing. S-E breaks if any bloc solves supply-chain completeness first — re-concentration snap-back. S-G breaks by construction — any falsifier converts it to another scenario [Prior-Seed].

---

### Annual falsifier dashboard

Check every year. Any two signals flipping in the same year constitutes a re-rating event. The dashboard below maps each observable signal to the scenario it fires toward and the scenario it kills, with the source gate identified [Prior-Seed].

| # | Signal | Fires toward | Dies toward | Source gate |
|---|---|---|---|---|
| F1 | Audited T1a pass (white-collar battery ≥50% unaided) | S-A / S-G | S-C(S8) | T1a |
| F2 | Inference $/1M tokens flat 3 yrs | S-C plateau | S-A / S-G | T2a |
| F3 | Robots in commercial operation vs 1M trajectory | S-A embodied leg | S-G embodied leg | T1b/T3b |
| F4 | T4a liability passes (count jurisdictions) | S-D regulated | S-A / S10 | T4a |
| F5 | T4b coverage <50% (offshore migration) | S-E fragment | S-D coordinated | T4b |
| F6 | DNA-screening audited coverage <90% + incident | S-C/S-D/capture override | all takeoff paths | T4c |
| F7 | Power Stress Index ≥0.1 in top build regions | S-A / S-G strain | S-B comfort | T2c/energy |
| F8 | Packaging lead times + $/useful-FLOP ≥15%/yr fall, no jump | S-B holds | S-G unnecessary | compute |
| F9 | T5a trust floor (care/edu approval ≥50%, 3-yr hold) | S-F / S12 wedge | S-C(S9) | T5a |
| F10 | Data-trust membership vs 1M-by-2032 / 100M bar | S-F commons | S-F→marketing | T5d |
| F11 | T2c self-funding 3-yr run + DC credit spreads | build-out survives | S-C winter | T2c |
| F12 | >$10B-harm AI incident (occurrence + response) | S-D / capture / S-C | S-A unpriced | T4/M7 |

---

### Gaps and handoff

Three gaps remain open, and they are recorded here rather than filled with invention.

First, the vault's dated milestones — the 2026 to 2028 bridge phases and the Agent-0 through ASI ladder stages [Vault] — are unverified. They need live verification by a later wave [Vault].

Second, the RSI-twin duplicate — the recursive-self-improvement pro-versus-con pair — is unresolved. It needs adjudication. Its outcome moves the odds of S-A and S-G versus S-C directly .

Third, capture stays an exit path, not an eighth scenario, per the seven-entry schema. If a later wave needs expropriation pricing, capture can be reinstated as a standalone scenario.

Recheck the annual falsifier dashboard above every year. See `99-Version-Log.md` for the version history of these checks.

---

*File: `2-Markets/2.7-Scenarios.md` · 7 scenarios + S-G stress test + 20 gates + cross-matrix + 12-signal annual dashboard · UNRANKED · ranges [Est.], hypotheses [Prior-Seed], seeds [Vault], no [V].*



---

[[03-Knowledge/1-Singularity/README|Singularity home]] · [[03-Knowledge/1-Singularity/01-Foundations/01-Intelligence-and-Computation|Intelligence and computation]] · [[03-Knowledge/1-Singularity/06-Receipts-Critiques-and-Falsifiers/01-Failure-Modes-and-The-Macro-Case-Against|The strongest objections to rapid change]]
