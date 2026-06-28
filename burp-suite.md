# Burp Suite - Real-World Usage

## What it is
A web proxy that sits between your browser and the server, allowing you to view, modify, and replay HTTP requests.

## Real-World Use Cases
- Intercept login requests and test for SQL injection or privilege escalation.
- Replay requests with modified parameters (e.g., price tampering, IDOR).
- Brute-force login forms using Intruder.
- Map out all endpoints of a web application (Spider/Scoping).
- Use Repeater to manually tweak and resend requests without navigating the browser again.

## Common Workflow
1. Enable FoxyProxy to route traffic through Burp.
2. Turn Intercept ON.
3. Submit a form or click a link.
4. Examine the captured request.
5. Right-click → Send to Repeater or Intruder.
6. Modify parameters and analyze the response.

## Quick Tip
- Use FoxyProxy to quickly toggle Burp on/off.
- Use `CTRL+I` to send a request to Intruder.
- Use `CTRL+R` to send a request to Repeater.
- Burp is your best friend in web pentesting — practice with it on intentionally vulnerable sites (like Juice Shop or PortSwigger labs).
