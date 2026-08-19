# ⚡ Synchronous AI Support Agent & 12x Latency Optimization Pipeline

An end-to-end automated customer support pipeline built in **n8n**, powered by **Google Gemini** LLMs and **Google Sheets API**. This project demonstrates how to resolve real-world API gateway timeouts and optimize tool-calling latency in AI agents from **~50 seconds down to sub-4 seconds**.
## 📸 Execution Proof & System Canvas

| Execution Speedup (3.86s vs 49.81s) | Workflow Architecture Canvas |
| :---: | :---: |
| ![Executions](<./n8n 3 second workflow.png>) | ![Canvas](<./whole n8n workflow.png>) |

---
---

## 🛠️ Key Technical Highlights

* **12x Latency Reduction:** Optimized tool-calling execution times from **49.81s to 3.86s** by transitioning from standard reasoning models to low-latency Flash variants (`gemini-3-flash-preview`).
* **Gateway Timeout Prevention:** Resolved production `500` / `10028` timeout errors on synchronous client webhooks (e.g., ReqBin, Postman, custom frontends).
* **Dynamic Tool Calling:** Enabled the AI Agent to dynamically format API parameters, query live Google Sheets rows by `order_id`, and synthesize natural language responses.
* **Deterministic Synchronous Output:** Routed response payloads seamlessly through n8n's **Respond to Webhook** node for instant HTTP delivery.

---

## 🏗️ System Architecture & Workflow Flow

```text
[ Incoming Webhook POST ] 
         │
         ▼
    [ AI Agent ] ◄───────► [ Google Gemini Chat Model ]
         │ (Tool Request)
         ▼
[ Google Sheets API ] (Order Lookup)
         │ (Row Data Returned)
         ▼
    [ AI Agent ] ────► [ Respond to Webhook ] ────► [ Client Response (< 4s) ]
