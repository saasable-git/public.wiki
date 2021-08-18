## Overview

Keeping our customers' data protected at all times is our highest priority.
This security overview provides a high-level overview of the security practices put in place to achieve that objective.
Have questions or feedback? Feel free to reach out to us at [security@saasable.io](mailto:security@saasable.io)

## Infrastructure

### Cloud infrastructure

All of our services run in the cloud.
We don’t host or run our own routers, load balancers, DNS servers, or physical servers.
Our service is built on [Amazon Web Services].
They provide strong security measures to protect our infrastructure and are compliant with most certifications.
You can read more about their practices here:
- [AWS](https://aws.amazon.com/security/)

## Network level security monitoring and protection

Our network security architecture consists of multiple security zones.
We monitor and protect our network, to make sure no unauthorized access is performed using:
- A virtual private cloud (VPC) with network access control lists (ACL’s) and no public IP addresses
- A firewall that monitors and controls incoming and outgoing network traffic.
- IP address filtering

## Data encryption

Encryption in transit: All data sent to or from our infrastructure is encrypted in transit via industry best-practices using Transport Layer Security (TLS).
You can see our SSLLabs report [here](https://www.ssllabs.com/ssltest/analyze.html?d=saasable.io)

Encryption at rest: All our user data is encrypted at rest using industry-standard encryption algorithms. User passwords are hashed using the current industry best-practices.

## Data retention and removal

If you delete your account, We retain your usage data for a period of at most 60 days after your account deletion.
All data is then completely removed from the dashboard and server.
Every user can request the removal of usage data by contacting support.
Read more about our privacy settings at [https://www.getsaasable.com/privacy-policy](https://www.getsaasable.com/privacy-policy).

## Business continuity and disaster recovery

We back up all our critical assets and regularly attempt to restore the backup to guarantee a fast recovery in case of disaster.
All our backups are encrypted.


## Application security monitoring

- We use technologies to monitor exceptions, logs and detect anomalies in our applications.
- We collect and store logs to provide an audit trail of our applications activity.

## Application security protection

- We use a runtime protection system that identifies and blocks OWASP Top 10 and business logic attacks in real-time.

## Secure development

We develop following security best practices and frameworks (OWASP Top 10, SANS Top 25). We use the following best practices to ensure the highest level of security in our software:
- Developers participate in regular security training to learn about common vulnerabilities and threats
- We review our code for security vulnerabilities
- We regularly update our dependencies and make sure none of them has known vulnerabilities
- We use Static Application Security Testing (SAST) to detect basic security vulnerabilities in our codebase
- We rely on yearly third-party security experts to perform penetration tests of our applications.

## Responsible disclosure

Please see our [Vulnerability Disclosure Policy](https://www.getsaasable.com/vulnerability-disclosure-policy).

## Payment information

- All payment instrument processing is safely outsourced to [Stripe](https://www.stripe.com/) which is certified as a PCI Level 1 Service Provider. We don’t collect any payment information and are therefore not subject to PCI obligations.
