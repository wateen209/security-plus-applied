# Cloud IAM Security Case Study
## Securing Identity and Access in a Cloud Environment

## Overview
This case study demonstrates how IAM can be used to secure a cloud-based environment.  
It applies **Security+ concepts** to protect user identities and prevent unauthorized access in the cloud.

## Environment Description:
A small organization uses cloud-based services for email, file storage, and internal applications.  
All employees access these systems using cloud identities.

### Key Assets:
- User accounts  
- Administrative accounts  
- Cloud applications  
- Company data  

## Identified Security Risks:

| Risk | Description |
|------|-------------|
| Weak authentication | Users use simple passwords without MFA |
| Privileged misuse | Admin accounts have excessive permissions |
| Account compromise | Stolen credentials allow unauthorized access |
| No access monitoring | No alerts for suspicious sign-ins |

## Risk Assessment

| Factor | Level |
|--------|--------|
| Likelihood | High |
| Impact | High |
| Overall Risk | **High** |

## Security Controls:
### Preventive Controls:
- MFA  
- Strong password policies  
- RBAC  
- Least privilege access  

### Detective Controls:
- Sign-in monitoring  
- Suspicious login alerts  
- Log review  

### Corrective Controls:
- Account lockout  
- Password reset  
- Access review  

## Incident Scenario
A user’s cloud account is compromised through stolen credentials.  
The attacker attempts to access company files and cloud applications.

## Incident Response Steps
1. **Identification:** Suspicious login detected  
2. **Containment:** Disable affected account  
3. **Eradication:** Reset credentials and remove malicious access  
4. **Recovery:** Restore secure access  
5. **Lessons Learned:** Enforce MFA and improve monitoring  

## Cloud Security Best Practices
- Identity-first security approach  
- Zero Trust principles  
- Regular access reviews  
- Shared Responsibility awareness  

## Skills Demonstrated
- Cloud security fundamentals  
- IAM  
- Risk management  
- Incident response  
- Application of CompTIA Security+ principles  

## Author
**Wateen Al Mubarak**  
