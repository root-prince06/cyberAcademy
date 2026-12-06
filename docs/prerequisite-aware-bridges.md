# Prerequisite-aware bug bounty bridges — implementation contract

This document defines the next Cyber Academy application upgrade. It is not a claim that the features are implemented.

## Preserve the existing academy
- Retain the current UI, lesson content and browser-stored progress.
- Back up any learner data before migrations. Do not reset progress.
- Computer/Linux and Networking are historically completed, but practical mastery remains unverified.

## Prerequisite gating
- Each concept has a stable ID, prerequisites and evidence of competency.
- A security exercise can be attempted only when its prerequisite concepts are taught and demonstrated.
- A new concept may be introduced in the current lesson, but an untaught concept must never be silently required.
- Future applications of an earlier lesson unlock when later prerequisites are met; do not force the earlier lecture to be repeated.
- Show why an exercise is deferred and which concept unlocks it.

## Application coverage
Map each concept to all *relevant baseline* web and API security applications. Coverage categories: HTTP and networking, authentication, authorization, input validation and injection, browser security, filesystem/server behavior, API security, business logic, advanced web behavior, reconnaissance, test design, and reporting. Do not manufacture irrelevant links.

Each bridge contains: prerequisites, concept-to-application explanation, normal and negative cases, boundary cases when relevant, secure/vulnerable contrast, guided exercise, independent exercise, evidence requirements, assessment and follow-up revision.

## Example: Python functions
- Introduce parameters, return values, assertions and tests before requiring them.
- Show how x*2 and x+2 both satisfy the single test input 2, but differ at 3.
- Teach multiple representative cases and why passing tests do not establish correctness.
- Connect to API request parameters and server-side authorization only after HTTP and authorization prerequisites are taught.

## Competency rules
Track separately: lecture completed, concept demonstrated, bridge guided, bridge independent, retention verified.
Do not grant mastery for opening a page, checking a box, or passing one predictable case.
Do not label future exercises completed or tested.

## Safety
Only practice against local isolated training applications or explicitly authorized targets. Do not expose intentionally vulnerable labs through FRP or GitHub Pages.

## Acceptance tests for the upgrade
1. Completed earlier lessons remain recorded after upgrade.
2. Untaught prerequisite prevents a dependent lab from opening.
3. Teaching a prerequisite unlocks the lab without erasing progress.
4. A previously learned topic gains newly eligible bridges.
5. One passing test case does not mark broad test competence.
6. Independent completion requires evidence beyond a checkbox.
