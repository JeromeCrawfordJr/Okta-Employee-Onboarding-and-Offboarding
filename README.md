# Okta Employee Onboarding & Offboarding

**Author:** Jerome Crawford Jr.  
**Project type:** Simulated IAM training lab  
**Technologies:** Okta Integrator Free Plan | People | Groups | System Log

## Project overview

Simulated onboarding and offboarding of a fictional HR employee, Sarah Williams.

[Open the annotated evidence portfolio (PDF)](Evidence-Portfolio.pdf)

## Selected implementation evidence

### 01. Prepare the fictional HR identity

**What I did:** I populated Sarah Williams' profile and selected Activate later.

**Verification / result:** The completed form shows the fictional example.com identity, before saving.

![Prepare the fictional HR identity](screenshots/01-prepare-user.png)

*Source: submitted Lab 03 PDF, page 3.*

### 02. Confirm staged account

**What I did:** I verified Sarah Williams in the People directory.

**Verification / result:** Sarah is listed as Staged; the unrelated administrator row is excluded.

![Confirm staged account](screenshots/02-staged-user.png)

*Source: submitted Lab 03 PDF, page 4.*

### 03. Verify HR group creation

**What I did:** I created HR-Employees for departmental group administration.

**Verification / result:** HR-Employees is listed with zero people and zero apps at this point.

![Verify HR group creation](screenshots/03-hr-group.png)

*Source: submitted Lab 03 PDF, page 5.*

### 04. Verify HR group membership

**What I did:** I assigned Sarah Williams to HR-Employees.

**Verification / result:** The group People tab shows Sarah as the single staged member.

![Verify HR group membership](screenshots/04-hr-membership.png)

*Source: submitted Lab 03 PDF, page 6.*

### 05. Review deactivation confirmation

**What I did:** I initiated the Deactivate action for the fictional employee.

**Verification / result:** The confirmation dialog identifies Sarah Williams; this precedes the final status check.

![Review deactivation confirmation](screenshots/05-deactivation-confirmation.png)

*Source: submitted Lab 03 PDF, page 8.*

### 06. Verify offboarding status

**What I did:** I checked the People directory after deactivation.

**Verification / result:** Sarah appears as Deactivated; the unrelated administrator row is excluded.

![Verify offboarding status](screenshots/06-deactivated-status.png)

*Source: submitted Lab 03 PDF, page 9.*

### 07. Validate the offboarding audit trail

**What I did:** I reviewed Okta System Log after the lifecycle actions.

**Verification / result:** Create user, create group, add membership, deactivate user and clear user session events show SUCCESS. Actor details and IP addresses are masked.

![Validate the offboarding audit trail](screenshots/07-audit-trail.png)

*Source: submitted Lab 03 PDF, page 10.*

## Scope and validation boundaries

Account was staged before deactivation. No live HR application was configured. Connected-application session revocation was not independently tested.

## Evidence handling

Images are extracted from the submitted lab reports. Some screenshots are cropped or masked for privacy and clarity; no command output or application result was generated or altered. Review all files before making the repository public.
