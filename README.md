🔐 Web Application Security Practice – PortSwigger Labs
📌 Overview

This repository documents my hands-on practice and learning from the PortSwigger Web Security Academy, focusing on core real-world web application vulnerabilities.
The goal of this practice is to build practical pentesting skills that translate directly to real-world web application testing, not just lab completion.

<img width="1920" height="1080" alt="Screenshot at 2025-12-20 15-32-34" src="https://github.com/user-attachments/assets/5a06dd32-ef3d-4b34-be52-eddbff22e814" />
<img width="1920" height="1080" alt="Screenshot at 2025-12-20 15-32-59" src="https://github.com/user-attachments/assets/38d3910a-cf8a-4909-8c8b-8e952a6440a0" />
<img width="1920" height="1080" alt="Screenshot at 2025-12-20 15-37-59" src="https://github.com/user-attachments/assets/c14fdd7d-a4af-4f9d-bfad-2f43c6f08da8" />
<img width="1920" height="1080" alt="Screenshot at 2025-12-20 15-38-22" src="https://github.com/user-attachments/assets/2a88f3ad-86bd-4faf-88fd-af3329ff08c3" />
<img width="1920" height="1080" alt="Screenshot at 2025-12-20 15-47-50" src="https://github.com/user-attachments/assets/e3c252e4-65ea-4c61-b7aa-44e812f14494" />
<img width="1920" height="1080" alt="Screenshot at 2025-12-20 15-47-58" src="https://github.com/user-attachments/assets/bf30ffc4-8b40-4aa1-a0fb-1997cf69e94b" />
<img width="1920" height="1080" alt="Screenshot at 2025-12-21 10-19-50" src="https://github.com/user-attachments/assets/186400e3-1624-446d-805f-d1c7ba89b20d" />
<img width="1920" height="1080" alt="Screenshot at 2025-12-21 10-20-00" src="https://github.com/user-attachments/assets/83f61b3e-6485-4580-b8f6-6ded25f43a92" />
<img width="1920" height="1080" alt="Screenshot at 2025-12-21 10-28-54" src="https://github.com/user-attachments/assets/6e92d405-92a2-4d88-929f-4aa69ec5ab08" />
<img width="1920" height="1080" alt="Screenshot at 2025-12-21 10-29-16" src="https://github.com/user-attachments/assets/0a2517cb-b081-4ef8-9e9e-b73e3b0bf499" />
<img width="1920" height="1080" alt="Screenshot at 2025-12-21 10-29-29" src="https://github.com/user-attachments/assets/73864cfe-150e-43e8-8574-e041c1f1a10e" />
<img width="1920" height="1080" alt="Screenshot at 2025-12-21 21-33-42" src="https://github.com/user-attachments/assets/b39325a0-0604-4258-a8c7-befd02fbfe31" />
<img width="1920" height="1080" alt="Screenshot at 2025-12-21 21-33-56" src="https://github.com/user-attachments/assets/90b36ec5-8c64-47ce-ae91-994c9caecdec" />
<img width="1920" height="1080" alt="Screenshot at 2025-12-21 22-15-54" src="https://github.com/user-attachments/assets/ad56e47b-daa9-43ba-a330-35627e22a8b0" />


🧪 Vulnerabilities Covered
1️⃣ SQL Injection (SQLi)

Level: Apprentice
Skills Gained: Manual SQL injection detection, logic analysis, authentication bypass

Labs Completed:

✅ SQL injection vulnerability in WHERE clause allowing retrieval of hidden data

✅ SQL injection vulnerability allowing login bypass

Real-World Outcome:

Ability to identify SQL injection points in parameters

Understanding of how improper query handling leads to:

Unauthorized data access

Authentication bypass

Ability to assess impact and recommend parameterized queries

2️⃣ Cross-Site Scripting (XSS)

Level: Apprentice
Skills Gained: Input reflection analysis, execution context identification, client-side vulnerability detection

Labs Completed:

✅ Reflected XSS into HTML context with nothing encoded

✅ Stored XSS into HTML context with nothing encoded

✅ DOM XSS in document.write sink using source location.search

✅ DOM XSS in innerHTML sink using source location.search

✅ DOM XSS in jQuery anchor href attribute sink using location.search source

Real-World Outcome:

Ability to detect:

Reflected XSS

Stored XSS

DOM-based XSS

Understanding of:

Source → Sink data flow

HTML vs DOM execution contexts

Ability to assess impact such as:

Session hijacking

Account takeover

Client-side code execution

🛠 Tools Used

Burp Suite (Community Edition)

Proxy

Repeater

Browser Developer Tools

Manual payload crafting (no blind automation)

🧠 Key Learnings & Outcomes

Learned how real vulnerabilities are discovered, not just exploited

Developed a methodology-driven approach:

Identify input points

Trace input reflection

Analyze execution context

Craft minimal, context-specific payloads

Confirm impact

Gained confidence to test real web applications under legal scope such as:

Bug bounty programs

Authorized penetration tests

Security labs

🎯 Why This Matters

These labs represent core vulnerabilities frequently found in production web applications.
Completing them has prepared me for:

>> Junior Web Pentester / VAPT Intern roles

>> Bug bounty entry-level testing

>> Real-world web application security assessments

📈 Next Focus Areas

>> Access Control & IDOR vulnerabilities

>> Authentication & session management flaws

>> Advanced SQL Injection scenarios

>> File upload vulnerabilities


Created By : Hari Ragavendiran R (Cyber Security & Tech Enthusiast) 
Date: 21-12-2025
