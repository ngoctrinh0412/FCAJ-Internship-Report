---
title: "Configure Cognito and backend connections"
weight: 2
chapter: false
pre: "<b>5.9.2. </b>"
---

1. Open frontend configuration and compare variable names with the source.
2. Use the region, pool ID, client ID and domain from section 5.5.
3. Enter the HTTP API endpoint from section 5.8.
4. If WebSocket is implemented, supply the real endpoint according to code.
5. Check DEMO/MOCK mode; switch to real backend only when API and authentication are ready.

Historical discussions reported `VITE_USE_MOCK=true` in .env.example; verify the current file. Do not invent endpoint variable names or expose secrets/tokens in frontend code.

### Evidence screenshots to add

> **Insert screenshot: Configure Cognito and backend connections — evidence 1**

<!-- ![Configure Cognito and backend connections — evidence 1](/images/5-workshop/5.9.2/evidence-01.png) -->
