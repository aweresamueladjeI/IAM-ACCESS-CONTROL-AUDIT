# IAM Access Control Audit

## Project Overview
This project is a simulated Identity and Access Management (IAM) audit for a small company. The objective is to review user access, identify security risks, and recommend improvements based on the principle of least privilege.

## Scenario 
A Fictional company has several employees with access to cloud applications, internal systems, and administrative tools. The company wants to ensure users only have access necessary to perform  their job responsibilities. 

## Objective 
- Review user roles and permissions
- Identify excessive privileges
- Check for missing multi-factor authentication (MFA)
- Recommend least privilege access changes
- Create an access review process


## Sample Users 

 
 | User        | Department | Currrent Access                | Risk Level | 
 |-------------|------------|--------------------------------|------------|
 | John Benson | HR         | Payroll, Employee Records      | Medium     |
 | Alice jerk  | Finance    | Payroll, Admin Portal, Billing | High       |
 | Aliyah joe  | IT         | Admin Portal, Cloud Console    | High       |
 | Sam Kobb    | Marketing  | Billing, Social Media tools    | Medium     | 

 ## Findings 

 ## Findings 1: Excessive Admin Access
 Alice jerk has access to the Admin Portal even though her role is in finance. 

 **Risk:** High
 **Impact:** Unauthorized changes could be made to company systems. 
 **Recommendation:** Remove Admin Portal access and limit access to Finance-related tools only. 

 ## Findings 2: Missing MFA 
 Some users do not have multi-factor authentication enabled. 

 **Risk:** High
 **Impact:** Accounts are easier to compromise if passwords are stolen. 
 **Recommendation:** Require MFA for all users, especially accounts with access to sensitive information and systems. 

 ## Findings 3: Unclear Access Review Process 
 The company does not have a formal process to review user access regularly. 

 **Risk:** Medium 
 **Impact:** Former employees or users with changed roles may keep unnecessary access. 
 **Recommendation:** Conduct access review every 90 days. 

 ## Recommended IAM Controls 
 - Enforce MFA for all users
 - Apply least privilege access
 - Use Role-Based Acces Contol
 - Remove unused accounts
 - Revie user permissions every 90 days
 - Monitor admin account activity
 - Document access approval steps

 ## Access Review Checklist 
 - [ ] Confirm each user still needs current access
 - [ ] Remove unnecessary admin privileges
 - [ ] Verify MFA is enabled
 - [ ] Disable inactive accounts
 - [ ] Document manager approval
 - [ ] Schedule next review date


## Tools and  Concepts Used 
- Identity and Access Management
- Least Privilege
- Role-Based Access Control
- Multi-Factor Authentication
- Access Reviews
- Security Documentation

## What I Learned 
Through this project I practiced reviewing user access, identifying IAM riks, and writing security recommendations. This helped me understand how organizations manage identity, permissions, and access control.
- 
