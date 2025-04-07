

⸻

🛡️ Cybersecurity Essentials Cheat Sheet

⸻

📡 1. Broadcast Address in a /24 Network
	•	Given: 172.16.24.0/24
	•	Broadcast address: 172.16.24.255
	•	Reason: /24 = subnet mask 255.255.255.0 → last address in the range is the broadcast.

⸻

🌐 2. IPv6 Address Shortening
	•	Shorten by:
	•	Removing leading zeros: 0042 → 42
	•	Replacing one set of consecutive 0000 groups with ::
	•	Example: 2001:0db8:0000:0000:0000:ff00:0042:8329 → 2001:db8::ff00:42:8329

⸻

🍪 3. Cookies and Sessions
	•	Cookies can be used to control user sessions (e.g., session ID stored in a cookie).
	•	Used in web apps to maintain user state across requests.

⸻

📶 4. Packets That Detect if a System is Alive
	•	ICMP Echo Request (ping)
	•	TCP SYN scan
	•	ARP requests (in local networks)
	•	Used in tools like Nmap or ping.

⸻

🧭 5. Nmap Timing Options (-T)
	•	Control scan speed and stealth:
	•	-T0 (paranoid)
	•	-T1 (sneaky)
	•	-T2 (polite)
	•	-T3 (normal)
	•	-T4 (aggressive)
	•	-T5 (insane)
	•	Lower -T values help avoid detection by IDS/IPS.

⸻

📊 6. Strobe of Data
	•	A “strobe” refers to sending packets to specific ports rather than a full scan.
	•	Faster and stealthier than full port scans.

⸻

🔓 7. IDOR (Insecure Direct Object Reference)
	•	Broken access control issue.
	•	Example: Accessing /user/1234 instead of your own ID.
	•	Allows attackers to view/modify others’ data by changing URLs or IDs.

⸻

💉 8. SQL Injection
	•	Attacker inserts malicious SQL commands into an input field.
	•	Example: ' OR '1'='1
	•	Used to read/modify/delete database contents.

⸻

🛡️ 9. Defending Against SQL Injection
	•	Use Prepared Statements (Parameterized Queries)
	•	Input validation
	•	ORM (Object Relational Mapper)
	•	Least privilege DB access
	•	WAF (Web Application Firewall)

⸻

📜 10. CSP (Content Security Policy)
	•	HTTP header to control what resources a webpage can load.
	•	Defends against XSS attacks.
	•	Example:

Content-Security-Policy: default-src 'self'; script-src 'self' https://trusted.cdn.com



⸻

📶 11. Wi-Fi Security Protocols (Least → Most Secure)
	1.	WEP (Weak)
	2.	WPA
	3.	WPA2
	4.	WPA3 (Strongest)

⸻

🧠 12. SIEM (Security Information and Event Management)
	•	Collects, analyzes, and alerts on logs.
	•	Detects suspicious activity across the network.
	•	Examples: Splunk, IBM QRadar, Microsoft Sentinel

⸻

🔁 13. PICERL: Incident Response Lifecycle
	1.	Preparation – Create plans and tools
	2.	Identification – Detect the incident
	3.	Containment – Block attackers, stop spread
	4.	Eradication – Remove root cause (e.g., malware)
	5.	Recovery – Restore systems to normal
	6.	Lessons Learned – Review and improve

⸻

🚫 14. Blocking Attackers Happens In:
	•	Containment phase of PICERL
Used to isolate and stop an attack before it spreads further.

⸻