# Makhanikhi December 2026 Market-Test Release Plan

## Objective

Prepare a low-cost, human-assisted marketplace pilot for launch by 15 December 2026. The release is for controlled market testing, not a claim that the marketplace, payments, escrow, or mechanic verification are fully automated.

## Pilot promise

Makhanikhi helps car owners describe a fault, find a potentially suitable mechanic, agree on the visit and travel arrangements, document diagnostic and repair approvals, and keep a record of work and payment evidence.

Registration is free during the pilot. No payment is collected by Makhanikhi in the first release. Customer and mechanic arrange payment directly using a method they agree to. An uploaded proof of payment is evidence submitted by a party, not independent settlement confirmation.

## First release workflow

1. Owner submits vehicle make/model/year, symptoms, broad service area/location preference, and contact details through the app or an assisted WhatsApp flow.
2. Makhanikhi manually reviews the request and matches a mechanic by location, expertise, vehicle make familiarity and availability.
3. Only after the customer agrees should the selected mechanic receive the exact address and contact details needed for the job.
4. Mechanic and customer mutually agree on visit location, travel arrangement, appointment window and any call-out amount. A courtesy visit is optional and does not include diagnostics unless explicitly agreed.
5. Both parties approve a scoped diagnostic job card. The job card states the diagnostic task, price or pricing method, exclusions and next step.
6. Mechanic records findings and provides a repair quote. Customer separately approves or declines the repair and any parts/labour changes.
7. Customer pays mechanic directly. Payment status is tracked as reported by the parties; do not imply that an uploaded receipt independently verifies settlement.
8. Record completion, handover, feedback and any unresolved issue.

## Manual for pilot

- Review mechanic profiles, references and claimed experience.
- Match requests and check availability.
- Coordinate appointment, travel and meeting point.
- Review exceptional pricing and scope changes.
- Reconcile payment reports with participants.
- Handle complaints and decide whether a request is suitable for the pilot.
- Gather market prices from comparable providers.

## In-app capabilities to prioritise

- Free owner/mechanic registration and clear pilot disclosures.
- Minimal owner vehicle and symptom request; no VIN or identity document required for the initial market test.
- Mechanic profile with service area, specialities, primary vehicle makes and additional makes serviced.
- Request/job-card status and versioned scope approvals.
- Travel-arrangement preference without promising a free visit.
- Separate diagnostic approval and repair approval.
- Restricted receipt uploads, payment status, completion acknowledgement and feedback.
- Clear contact, privacy, cancellation and dispute information.

## Release blockers

- Verify deployed Vercel build and required environment variables; never expose secrets in client code or commit secrets.
- Review and test Firestore rules with emulator tests or a documented access matrix. In particular, restrict vehicle and service-request access to the owner, assigned mechanic and authorised administrators; separate public mechanic profiles from private contact/address data.
- Ensure role assignment cannot be self-escalated and client updates cannot change protected roles, payment state, assigned mechanic or approved scope.
- Disable or clearly label demo escrow and fake transaction states. Do not claim funds are locked, released or refunded unless a real approved provider/on-chain integration confirms that state.
- Remove claims of verified pricing, guaranteed trust, formal qualifications or legal enforceability unless substantiated.
- Validate request and agreement flows on mobile and desktop, including failed submissions, repeat clicks, missing fields and unauthenticated access.
- Publish a concise privacy notice and explain data sharing, retention, receipt access and deletion/correction requests.
- Test an end-to-end pilot scenario before public promotion.

## Not in the first release

- Makhanikhi holding customer funds or acting as escrow.
- Automated payouts or split payments.
- Real ZARU settlement, token custody or SOL as operating float.
- On-chain storage of customer, vehicle, address, fault or payment-document data.
- Automated market-price promises.
- Guaranteed free first visits or guaranteed repair outcomes.

ZARU integration remains a discovery track: confirm issuer/partner access, wallet usability, fees, settlement, refunds, and applicable business requirements before implementing real payments.

## Suggested schedule

- 1–4 December: confirm scope, audit access rules and deployed configuration, remove misleading demo/ownership requirements.
- 5–8 December: implement request, travel-preference and job-state UX; review privacy and terms.
- 9–11 December: mobile, access-control and end-to-end tests; test with internal/demo accounts.
- 12–14 December: supervised pilot with a small number of consenting owners and mechanics; fix blocking issues.
- By 15 December: decide whether to publish a controlled pilot, based on security and workflow checks rather than date alone.

## Pilot metrics

Track registrations by role, genuine requests, match rate, time to match, first visits completed, diagnostic approvals, repair approvals, confirmed completions, payment status, platform revenue (expected to be zero initially), cancellations, complaints, repeat use, and the manual minutes spent per job.

## Readiness / TRL note

Do not claim TRL 7–9 solely because a web app is deployed or code is complete. TRL is technology- and domain-dependent. For this software marketplace, report evidence-based product readiness: working flows tested, access-control tests passed, live user jobs completed, reliability observed, and user feedback collected. Any TRL mapping should state its framework and evidence. A controlled field pilot can be reached quickly, but a high TRL claim requires demonstrated operation in a relevant/operational environment and supporting evidence.

## Definition of done for pilot release

- No simulated payment/escrow state can be mistaken for real money movement.
- No unnecessary VIN, ID document or ownership-document collection in the initial request.
- Owner can submit a request and receive a clear acknowledgement.
- Travel terms and diagnostics are not presumed free or pre-authorised.
- Mechanic and customer can agree on scope, cost and changes.
- Records are access-controlled and the actual status is distinguishable from user-submitted evidence.
- The owner/operator can manually match, coordinate and close a job.
- Known limitations are disclosed to pilot participants.
