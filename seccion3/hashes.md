Hashcat Analysis: Low vs. Medium Entropy
Feature	Low Entropy Password	Medium Entropy Password
Input String	12345678	Ciber2026!
Hash Algorithm	MD5	MD5
Target Hash	25d55ad283aa400af464c76d713c07ad	be94a82f8e17ae2823e89d2003067907
Attack Mode	Dictionary (using rockyou.txt)	Brute Force / Mask (?a?a?a?a?a?a?a?a)
Cracking Time	2 seconds (Almost instant)	~4 years, 306 days (Estimated)
Status	Cracked	Exhausted / Aborted
Conclusion	Vulnerable to simple dictionary attacks.	High resistance due to increased search space.
