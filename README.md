# Grab-case-study
Software Quality Management Case Study 
## Project Overview

This repository serves as the centralized Software Quality Management (SQM) framework for Grab Holdings Inc., Southeast Asia's leading superapp providing transportation, food delivery, digital payments, and financial services across eight countries. This quality management system implements structured processes for defect tracking, risk management, quality metrics, and continuous process improvement aligned with CMMI Level 3 objectives.

1. Functional Defect: Fare calculation error during promo stacking
Defect Description: Users can apply multiple promo codes but system only applies one discount, causing incorrect final fare.
Severity: Critical
Justification: This defect directly impacts financial transactions and user trust. Incorrect charges lead to customer complaints, refund requests, and potential regulatory issues regarding transparent pricing.
Priority: High
Justification: Financial inaccuracies require immediate resolution as they directly impact Grab's revenue integrity and customer satisfaction. Promotional campaigns are core customer acquisition strategies.
Root Cause: Requirements
Justification: The defect stems from incomplete or ambiguous requirements regarding promo code stacking logic. The system was designed to handle single promo code applications without clear specifications for multi-promo scenarios (Pressman, 2020).
2. Performance Issue: App freezes during payment processing
Defect Description: Passenger app becomes unresponsive for 10-15 seconds after tapping "Pay Now".
Severity: Major
Justification: Payment processing is a critical transaction path. While the freeze does not cause transaction failure, the 10-15 second unresponsiveness creates significant user frustration and anxiety about payment completion.
Priority: High
Justification: Payment flow performance directly impacts conversion rates and user retention. Industry benchmarks indicate that even 1-second delays in payment processing can reduce conversion significantly.
Root Cause: Tools/Technology
Justification: The freeze is caused by synchronous API calls to payment gateway services running on the main UI thread. This represents inadequate use of asynchronous programming patterns and insufficient performance testing (Martin, 2019).
3. Usability Problem: "Cancel Ride" button too small
Defect Description: Drivers frequently tap wrong button due to tiny touch target (30x30 pixels).
Severity: Major
Justification: This defect directly impacts driver operations and safety. Incorrect button taps cause drivers to accidentally cancel rides, resulting in lost income and negative impact on passenger experience.
Priority: Medium
Justification: While this defect significantly impacts driver experience, it does not cause system failure or data loss. The issue can be temporarily mitigated through driver training.
Root Cause: People/Design
Justification: The defect originates from inadequate UI/UX design standards that failed to comply with mobile accessibility guidelines. Apple's Human Interface Guidelines recommend minimum touch targets of 44x44 points, while Android's Material Design recommends 48x48dp. The design specification did not consider driver context-of-use during vehicle operation (Apple, 2022; Google, 2022).
4. Security Risk: Session tokens not invalidated on logout
Defect Description: Previous session remains active for 5 minutes after user logs out.
Severity: Critical
Justification: This security vulnerability creates a significant window of opportunity for unauthorized access. If a user logs out on a shared device, subsequent users could potentially access the previous user's account, including payment methods and personal information.
Priority: High
Justification: Security vulnerabilities involving authentication mechanisms require immediate remediation. The 5-minute session persistence window represents an unnecessary security exposure.
Root Cause: Process
Justification: The defect stems from inadequate security requirements in the development process and insufficient security testing procedures. No clear acceptance criteria were defined for session invalidation timing (OWASP, 2021).
5. Documentation/Process Defect: No standard template for bug reports
Defect Description: Developers receive incomplete bug descriptions via Slack/email without reproduction steps or environment details.
Severity: Major
Justification: This process defect severely impacts defect resolution efficiency. Incomplete bug reports require multiple follow-up communications, delaying diagnosis and extending mean time to resolution (MTTR).
Priority: Medium
Justification: While this defect does not directly impact end users, it significantly reduces development team productivity and quality response capability.
Root Cause: Process
Justification: The absence of standardized bug reporting procedures represents a fundamental process maturity gap. No defined workflow exists for defect submission, characteristic of organizations where processes are ad-hoc and inconsistent (CMMI Institute, 2021).
