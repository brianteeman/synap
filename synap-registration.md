# Synap API – Register a Candidate Directly for an Exam

This document describes the registration approach agreed with Synap.

**Decision:** Joomla should register each candidate directly for the specific examination they have purchased. It should not assign the candidate to a student user group as a way of allocating the examination.

There is one Synap examination for each supported language. Joomla selects the appropriate examination using the language chosen by the candidate and creates a direct exam enrolment for that candidate.

The endpoint to use is:

```http
POST https://api.synap.ac/v3/exam-enrolments
```

The resource name and endpoint are identified from Synap's v3 API. The exact JSON:API request body and response fields must be confirmed with a successful test against our portal before implementation details are treated as verified. Do not infer the relationship names or payload structure from the old group-based registration request.

## 1. Registration trigger and exam selection

A Synap registration is created only after Joomla has received confirmed payment or successfully redeemed a valid organisation voucher.

Joomla must:

1. Identify the candidate using their stable Joomla Identity account identifier.
2. Read the examination language selected during registration.
3. Map that language to the corresponding Synap examination ID.
4. Create the candidate's direct exam enrolment using `POST /v3/exam-enrolments`.
5. Store the relevant Synap user, exam-enrolment and attempt identifiers returned by the API, once the response structure has been confirmed.

A retake follows the same process. It creates a new direct enrolment/attempt for the same language examination; it must not reopen a previous completed attempt.

## 2. Direct exam enrolment

**Endpoint**

```http
POST https://api.synap.ac/v3/exam-enrolments
```

**Headers**

```http
Authorization: Bearer YOUR_SYNAP_API_TOKEN
Accept: application/vnd.api+json
Content-Type: application/vnd.api+json
```

### Request body and response

The endpoint is the intended direct-registration mechanism. The exact JSON:API resource type, required attributes, relationships and response representation have not yet been captured in a successful test for this project.

Before implementing the call, confirm the following against Synap's current API documentation or by testing with a dummy candidate and exam:

| Detail | Status |
|---|---|
| JSON:API resource type for the POST body | To confirm |
| How the existing/new candidate user is referenced | To confirm |
| How the target exam is referenced | To confirm |
| Whether candidate creation is included or a user must already exist | To confirm |
| Whether the enrolment creates an attempt immediately | To confirm |
| Whether the response includes an attempt ID or only an enrolment ID | To confirm |
| Whether any separate attempt lookup is required | To confirm |
| Duplicate-enrolment behaviour and error response | To confirm |

Do not use a guessed request body in production. In particular, do not reuse the old `UserRegistration` payload with a `userGroups` relationship: that is the previous approach and is no longer the agreed method.

## 3. Candidate creation and account details

The previous tested flow used `POST /v3/user-registrations` to create a candidate, supplying their name, email address, password, locale, external ID and `welcomeEmailDisabled: true`.

The move to direct exam enrolment changes the exam-allocation mechanism. It does not, by itself, establish whether candidate creation remains a separate call or is included in the new enrolment request. This must be confirmed with Synap.

The integration must continue to associate the Synap candidate with the stable Joomla Identity account identifier. Email addresses and profile attributes can change, so the external identity reference should remain the key used to link the candidate's registrations, attempts and results.

### Password and welcome email

**Agreed decision:** Joomla will generate the candidate's Synap password and send it to the candidate together with their unique, personalised exam link. We are not relying on a password-setup link or passwordless access for the initial implementation.

The password must comply with the password policy enforced by Synap. In the previous API test, Synap rejected a password that did not contain the required character classes. The observed policy required at least eight characters, including at least one uppercase letter, one lowercase letter and one digit. Treat this as the policy observed during testing, not a guarantee that the production policy cannot differ. Confirm the current policy for the production Synap portal and make the password generator enforce all of its requirements.

Generate a strong, unpredictable password for each candidate. Do not use a fixed password, reuse passwords between candidates, or log the generated password. Avoid retaining the plaintext password in Joomla registration records after it has been sent. The password should be included in the Joomla email alongside the candidate's unique exam link and any necessary access instructions.

The previous registration test used `welcomeEmailDisabled: true` to keep candidate communication under Joomla's control. Whether this property is relevant to the direct-enrolment flow depends on how the candidate account is created. Synap's own welcome email should not duplicate the Joomla email; confirm the applicable setting when the account-creation request is tested.

## 4. Obtain the exam attempt details and construct the exam link

Synap has advised that a separate GET request should not be necessary to retrieve the generated exam attempt. Their guidance is that the information Joomla needs should be included in the response to the candidate registration POST.

**This has not yet been verified by us.** The response must be inspected during the next API test to confirm exactly which fields are returned, whether the attempt ID is included, and whether the response also provides any other information needed to construct the candidate's unique exam link.

The previous group-based test did use a follow-up request to locate the attempt:

```http
GET https://api.synap.ac/v3/attempts?filter={"owner":"SYNAP_USER_ID"}
```

That was the observed behaviour of the earlier test flow. It does not prove that the GET request is required for the revised direct-registration approach. Do not build the new workflow around this GET unless testing shows that the registration POST response does not contain the required attempt details.

During verification, record the complete relevant response structure (redacting personal data and credentials) and confirm:

- Whether the response includes the generated attempt ID.
- Whether the response includes the exam or enrolment identifiers Joomla needs to associate the attempt with the selected language and registration.
- Whether the unique exam link can be constructed from the response data.
- Whether a follow-up GET is genuinely required for any missing information.

Once the attempt ID is available, the personalised exam URL can be constructed using the portal's configured exam-hall URL pattern. The previously tested pattern was:

```text
https://joomla.synap.ac/exam-hall/ATTEMPT_ID
```

The portal hostname and attempt ID must be taken from the live configuration and API response; do not hard-code test values.

## 5. Email the candidate

Joomla remains responsible for candidate communications.

Once the candidate account and direct enrolment have been created and the attempt ID is available, Joomla emails the candidate:

- Their unique, personalised exam link.
- Their Synap username (email address), if required for sign-in.
- The password generated by Joomla for their Synap account.
- Any relevant instructions for taking the examination.

The generated password must meet Synap's current password policy. The password policy observed during testing required at least eight characters, including uppercase, lowercase and a digit; confirm the production requirements and enforce them in the generator. Generate a different strong password for every candidate, and do not write plaintext passwords to logs or retain them unnecessarily.

## 6. Overall registration workflow

The intended workflow is:

```text
Joomla receives confirmed registration/payment
                  |
                  v
Identify candidate and selected exam language
                  |
                  v
Map language to the Synap exam ID
                  |
                  v
Create/find candidate account in Synap
                  |
                  v
POST /v3/exam-enrolments
                  |
                  | Directly enrol candidate
                  | against the selected exam
                  v
Receive registration/enrolment POST response
                  |
                  v
Extract attempt details from response
                  |
                  | Synap says a separate GET should
                  | not be needed; this is unverified
                  |
                  v
Use follow-up GET only if testing proves
the POST response is insufficient
                  |
                  v
Construct personalised exam URL
                  |
                  v
Joomla emails candidate exam access details
```

Synap has advised that the candidate registration POST response should contain the attempt information Joomla needs, without a separate GET request. This has not yet been verified. The account-creation flow, response fields and whether any follow-up GET is required must be confirmed by testing.

## 7. Current registration implementation decision

The agreed approach is now:

1. Joomla receives a confirmed payment or validates and redeems an organisation voucher.
2. Joomla determines the Synap examination from the language selected by the candidate.
3. Joomla creates or identifies the candidate's Synap account, using the account-creation method confirmed by Synap.
4. Joomla registers the candidate directly for the selected exam using `POST /v3/exam-enrolments`.
5. Joomla reads the attempt details from the candidate registration POST response, as advised by Synap. This is not yet verified; use a follow-up GET only if testing demonstrates that required information is missing.
6. Joomla constructs the candidate-specific exam URL.
7. Joomla sends the candidate the exam access instructions.

**The previous method of assigning the candidate to a student user group is no longer the agreed approach.** Do not use a `userGroups` relationship to allocate the exam.

The following points remain to be verified before implementation: exact request schema, candidate creation requirements, whether the registration POST response contains all required attempt details (as advised by Synap), duplicate-enrolment handling, the production Synap password policy and the account-creation setting that suppresses Synap's own welcome email.

## 8. Monitor exam results using webhooks

Joomla monitors the candidate's exam progress using two separate Synap webhook subscriptions. Both subscriptions point to the same Joomla webhook endpoint, but they listen for different events.

The two events are:

| Synap event | Purpose |
|---|---|
| `Exam Attempt Submitted` (`exam.submitted`) | Notifies Joomla that the candidate has submitted the exam |
| `Exam Attempt Released` (`exam.released`) | Notifies Joomla that the results have been released and can be processed as final |

### Configure the two webhook subscriptions

In Synap, create two webhook subscriptions using the same Joomla endpoint URL:

1. Subscribe to **Exam Attempt Submitted**.
2. Subscribe to **Exam Attempt Released**.

Both subscriptions use HTTP Basic Authentication. Joomla's endpoint must validate the Basic Authentication credentials before accepting and processing a webhook.

The endpoint receives both event types. It uses `meta.eventName` in the payload to determine which event Synap has sent.

### Webhook 1: Exam Attempt Submitted

The submitted event has:

```json
{
  "meta": {
    "eventName": "exam.submitted"
  },
  "id": "ATTEMPT_ID"
}
```

The attempt ID is at the top level of this payload, in `id`.

This event means that the candidate has submitted their exam. It does **not** mean that the result is final or ready to be communicated as a pass or fail.

In testing, a submitted attempt could have values such as:

- `isCompleted: true`
- `examStatus: "submitted"`
- `resultsStatus: "pending"`
- `resultsMarkingStatus: "readyToFinalise"`
- `proctorRequiresReview: true`
- `proctorStatus: "readyForReview"`

A provisional score or grade may also be present. Joomla must not treat that as the final result.

When Joomla receives this event, it should record that the candidate has submitted the exam and retrieve the attempt from the Synap API if it needs the latest attempt details.

If the attempt requires proctor review, Joomla should notify the administrators and track the review. The candidate should receive an acknowledgement explaining that their result will be available within 24 hours. Joomla must wait for the released event before sending a pass or fail email.

### Webhook 2: Exam Attempt Released

The released event has a different payload structure:

```json
{
  "meta": {
    "eventName": "exam.released"
  },
  "attempt": {
    "id": "ATTEMPT_ID"
  }
}
```

The attempt ID is nested inside `attempt.id`, not at the top level.

This event indicates that Synap has released the result. Joomla can now retrieve the attempt details and process the final outcome.

### Always verify the result using the Synap API

The webhook is the notification that something has happened. Joomla should retrieve the attempt details from Synap and check the current result status before taking action.

The key check is:

```text
resultsStatus === "released"
```

Only when the API confirms that `resultsStatus` is `released` should Joomla treat the result as final and proceed with the pass/fail workflow.

Testing confirmed that an attempt can move through several states before release. For example, after submission it may be pending or awaiting proctor review. Following approval, it may be finalised but still not released. The result is ready for Joomla to process only when its status is `released`.

### Important differences between the two webhook payloads

The attempt ID is in a different place depending on the event:

| Event | Event name | Attempt ID location |
|---|---|---|
| Submitted | `exam.submitted` | `id` |
| Released | `exam.released` | `attempt.id` |

Joomla's webhook handler must account for this difference when extracting the attempt ID.

### Joomla result-processing workflow

```text
Candidate submits exam
          |
          v
Synap sends exam.submitted webhook
          |
          v
Joomla authenticates webhook
          |
          v
Extract attempt ID from payload.id
          |
          v
Retrieve attempt details from Synap API
          |
          v
Is proctor review required?
          |
      +---+---+
      |       |
     Yes      No
      |       |
      v       |
Notify admins |
Acknowledge   |
submission    |
to candidate  |
      |       |
Wait for      |
review        |
      |       |
      +---+---+
          |
          v
Synap releases result
          |
          v
Synap sends exam.released webhook
          |
          v
Joomla authenticates webhook
          |
          v
Extract attempt ID from payload.attempt.id
          |
          v
Retrieve attempt details from Synap API
          |
          v
Check resultsStatus === "released"
          |
          v
Process final pass/fail result
          |
          v
Send candidate result email
          |
          +--> If passed: issue Holopin badge
          |
          +--> If passed: publish to certified-user
               directory if candidate has opted in
```

### Result-processing rules

- Do not process a submitted event as a final result.
- Do not use a provisional score or grade to determine pass or fail.
- Do not assume that a finalised result has been released.
- Retrieve the attempt from Synap and verify `resultsStatus === "released"` before processing the result.
- Handle the two event payloads separately because the attempt ID is in a different location.
- Make result processing idempotent so that receiving the same notification more than once cannot send duplicate emails, issue duplicate badges or create duplicate directory entries.

### Testing observations

The two webhook subscriptions were tested against the same temporary PHP receiver.

Both event types were received successfully:

- `exam.submitted`
- `exam.released`

The submitted payload contained the attempt ID at the top level. The released payload contained it under `attempt.id`.

Testing also confirmed that a submitted attempt can be awaiting proctor review, and that an attempt can be finalised without yet being released. The released status is therefore the important condition for final result processing.

The webhook receiver used for these tests was temporary and is not the production Joomla handler.

### Items still to confirm

The following webhook behaviours have not yet been fully established:

- Synap's webhook retry policy when the receiving endpoint is unavailable or returns an error.
- Whether Synap provides a unique event identifier that Joomla can use for webhook-level deduplication.
- How Synap handles delivery order if events are delayed or arrive out of order.

Joomla should still make its own result-processing logic idempotent and verify the current attempt status through the API rather than relying solely on webhook delivery order.
