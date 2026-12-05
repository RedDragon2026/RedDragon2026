# AWS WAF Defense-in-Depth Lab

**Status:** In progress

I worked on an AWS lab to put a web application firewall in front of a test application and use logs to evaluate how the rules affect traffic. The work documented here covers the Application Load Balancer (ALB) setup and troubleshooting the EC2 backend.

## Planned architecture

| Layer | Design |
| --- | --- |
| Application | A Docker-hosted test application on Amazon EC2 |
| Traffic routing | An Application Load Balancer listener forwarding HTTP traffic to an EC2 target group |
| Request inspection | An AWS WAF web ACL associated with the ALB. Start the managed rule groups in Count mode and review matches before enabling blocking. |
| Logging | Use WAF logs to review request actions, rule matches, and trends over time. |

## Troubleshooting an unhealthy target

I created the ALB listener and confirmed its default action forwarded to the lab target group. The target health check reported `Target.Timeout` on port 80. I checked the instance's attached security groups, adjusted the association, and tested connectivity again. The endpoint still failed to respond.

I then inspected the EC2 user-data attribute. The original instance showed no readable bootstrap script, so I launched a replacement with explicit user data for Docker and the test application. I queried the replacement's user-data attribute and confirmed it contained the expected script.

| Checkpoint | Observed result |
| --- | --- |
| ALB listener | HTTP listener created with a forward action to the target group |
| Original EC2 target | Health check reported `Target.Timeout` |
| Replacement EC2 instance | Launch returned an instance and the expected user-data script was present |

The last verified checkpoint was the replacement instance's user-data configuration. Application startup, healthy ALB target registration, WAF enforcement, and log delivery remain pending validation.

## Validation plan

1. Check the replacement instance's bootstrap logs and verify the application responds.
2. Confirm the replacement target becomes healthy and the application responds through the ALB.
3. Associate the web ACL and review managed rule matches in Count mode against ordinary application traffic.
4. Verify log delivery and document rule actions and any false positives.
