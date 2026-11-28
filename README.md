# AWS Identity and Access Management Lab

**July 14, 2026 · Network Security and Software · B.S. Cybersecurity**

I used an AWS lab account to practice identity administration. The exercise covered multi-factor authentication (MFA), region-access settings, and user provisioning in AWS Identity and Access Management (IAM). I used the console to review the resulting identity settings and wrote about how least privilege applies to everyday administration.

## What I documented

| Area | Evidence from the lab | Follow-up validation |
| --- | --- | --- |
| MFA | The IAM console capture shows an MFA device listed as active. | Verify that an authorized test sign-in triggers the expected second-factor prompt. |
| Region access | The submission documents the lab's region-access configuration step. | With a disposable test identity, verify that routine operations succeed in approved regions and are denied in the restricted regions. Document the exceptions required for global services. |
| User provisioning | The user detail capture shows the IAM user and its configured access settings. | Compare allowed and denied actions against the test role's documented responsibilities. |

## Why the controls matter

My Zero Trust coursework reinforced that being inside a network is insufficient evidence for granting access. IAM puts that principle into practice through separate identities, stronger sign-in, and permission review. In this exercise, I focused on recording each configuration step and identifying the test that would verify the intended result.

In a future AWS environment, I would start with federated access and temporary credentials for people, then choose the narrowest practical permissions for their work. For regional controls, I would test the approved and restricted paths before relying on the policy.

## References

- [AWS IAM security best practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)
- [AWS example for restricting actions by requested region](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_examples_aws_deny-requested-region.html)

