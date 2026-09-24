Welcome to the email-threat-detection- wiki!
Our project is an Email Threat Detection and Forensic Intelligence system.
The main objective of our project is to analyze suspicious emails and provide investigators with useful security information instead of simply saying whether an email is spam or not.
The system takes raw email headers and the email body as input.
First, we parse the email headers and extract important fields such as the sender, subject, Reply-To address and Received headers.
Next, we analyze the Received headers to reconstruct the path taken by the email. These are called email hops.
For every public IP address found in the email path, our system can perform geolocation and identify information such as country, city, coordinates and ASN. The system supports MaxMind GeoIP, while the current demo can also operate using a controlled demonstration dataset.
The next stage is IOC extraction.
IOC means Indicator of Compromise. Our system extracts IP addresses, domains, URLs, email addresses and file hashes from the email.
After that, we analyze the content for phishing indicators such as urgent language, account verification requests, password or OTP requests, suspicious links and risky attachment types.
These observations are then mapped to MITRE ATT&CK techniques.
For example, a suspicious phishing link can be mapped to T1566.002, while a mismatch between the From and Reply-To domains can indicate masquerading.
The system then calculates a risk level based on the detected techniques and threat indicators. The current implementation classifies the result as low, medium or high risk.
We also generate a SHA-256 hash of the email body to provide a fingerprint of the analyzed content.
Finally, all the analysis results are stored in a SQLite database using SQLAlchemy.
Our backend is implemented using Python and FastAPI. FastAPI also provides Swagger documentation, which allows us to test the APIs directly from the browser.
The main API is the /api/analyze/raw endpoint. It accepts the email headers and body and returns the complete analysis containing the risk, email hops, IOCs and MITRE ATT&CK mappings.
The overall workflow is:
Raw Email → Header Parsing → Hop Analysis → GeoIP → IOC Extraction → Threat Detection → MITRE Mapping → Risk Calculation → Database Storage.
The future goal is to integrate this backend with an Outlook add-in and a security dashboard, so an investigator can analyze an email directly from the mailbox and immediately see its risk, origin, IOCs and ATT&CK techniques.
Thank you.
