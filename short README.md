1. What is phishing?
Phishing is a type of cyberattack where attackers pose as a trusted entity to trick victims into revealing sensitive information like passwords, credit card numbers, or PII (Personally Identifiable Information).

2. How to identify a phishing email?
Check for mismatched sender addresses, poor grammar, suspicious attachments, generic greetings, and "hover" over links to see the real destination.

3. What is email spoofing?
It is the creation of email messages with a forged sender address to mislead the recipient about the origin of the message.

4. Why are phishing emails dangerous?
They can lead to identity theft, financial loss, unauthorized access to corporate networks, and the installation of malware or ransomware.

5. How can you verify the sender’s authenticity?
By examining the email headers for SPF (Sender Policy Framework), DKIM (DomainKeys Identified Mail), and DMARC results.

6. What tools can analyze email headers?
Common tools include MXToolbox Header Analyzer, Google Admin Toolbox MessageHeader, and Microsoft Message Header Analyzer.

7. What actions should be taken on suspected phishing emails?
Do not click any links or download attachments. Report the email to the IT/Security department and delete it from the inbox.

8. How do attackers use social engineering in phishing?
Attackers exploit human psychology by creating a sense of urgency, curiosity, or fear to bypass logical thinking and provoke a quick, unverified response.

------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

Tools Used
Email Client: (e.g., Outlook/Gmail)

Header Analyzer: MXToolbox

Environment: Secure Sandbox/Virtual Machine

------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

Sample Phishing Email Used
From: Netflix Security support@netflix-update-billing.com

Subject: Action Required: Your membership is on hold

Body: > "Dear Customer,

We're having some trouble with your current billing information. We'll try again, but in the meantime you may want to update your payment details.

[Update Account Now]

If you don't update your membership within 24 hours, your account will be suspended.

Thanks,

Your friends at Netflix"

------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

1. Sender Address Verification

Claimed Sender: Netflix

Actual Address: support@netflix-update-billing.com

Finding: This is a look-alike domain. The official domain is netflix.com. Attackers added "update-billing" to make it look legitimate.

2. Header Analysis Discrepancies

Tool used: MXToolbox Header Analyzer

SPF Record: Fail (The IP address sending the email is not authorized by Netflix).

X-PHP-Originating-Script: Found in headers, indicating the email was sent via a compromised web server script rather than a professional mail server.

3. Suspicious Links (URL Mismatch)

Displayed Text: [Update Account Now]

Hidden Link (Hover check): http://login-netflix-secure-check.xyz/login

Finding: The link does not lead to netflix.com. It leads to a .xyz domain, which is a common TLD (Top Level Domain) used by attackers for cheap, temporary sites.

4. Language & Tone

Urgency: The email uses a 24-hour deadline to create panic and force the user to act without thinking.

Generic Greeting: Uses "Dear Customer" instead of the user's actual name.

5. Spelling & Grammar

Error: "...in the meantime you may want to update..." (Minor punctuation and awkward phrasing common in non-native phishing templates).

📝 Final Summary of Phishing Traits
Social Engineering: Uses "Account Suspension" to create fear.

Domain Spoofing: Uses a domain that looks official but is not owned by the company.

Redirect Link: The call-to-action button leads to a credential harvesting page on a different domain.

Header Failure: SPF/DKIM validation failed, proving the sender's identity is not verified.
