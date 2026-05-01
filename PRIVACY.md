# Privacy Policy — Zehn Doctor Co-pilot

**Last updated:** 2026-05-01
**Effective date:** 2026-05-01

This Privacy Policy describes how **Kamoliddin S.**, an independent software developer (the "Developer," "we," "us," or "our"), collects, uses, and shares information when a licensed clinician uses the **Zehn Doctor Co-pilot** browser extension (the "Extension") and the central cloud service at `https://med-api.zehnmind.ai`, with an admin dashboard at `https://med.zehnmind.ai` (together, the "Service").

The Extension is intended for use **only by licensed medical professionals** at hospitals that have licensed the Service. Patients do not install or interact with the Extension directly.

Real-time consultation audio is processed on equipment located inside the hospital and is not transmitted to us in real time. Only the finished consultation record — described below — is uploaded to our cloud service so that hospital administrators can review and analyze it.

---

## 1. Who we are

| | |
|---|---|
| **Software developer & cloud-service operator** | Kamoliddin S., independent software developer (Uzbekistan) |
| **Roles under data-protection law** | The hospital that employs the clinician is the **data controller** for the consultations recorded by its clinicians. The Developer is a **data processor**, acting on the hospital's documented instructions. |
| **Contact for privacy questions (Developer)** | kamolsf8@gmail.com |
| **Where to direct patient or clinician requests** | First, to the hospital that treated the patient or employs the clinician (the data controller). The Developer will assist the hospital on request. |
| **Data Protection Officer (Developer)** | Not appointed; the Developer operates as a sole independent contributor. The hospital may have appointed its own DPO. |
| **Jurisdiction of cloud-side processing** | Uzbekistan. |

## 2. What we collect in our cloud service

The cloud service receives and stores the following data uploaded from the Extension or from the hospital's on-premise equipment:

### 2.1 Account and authentication data
- **Phone number** — collected when the clinician registers and during each SMS one-time-password (OTP) sign-in.
- **OTP codes** — short-lived; deleted after use or expiry (≤10 minutes).
- **Authenticated session tokens (JWT)** — issued by the cloud service to the Extension. Stored locally in the browser's `chrome.storage.local`. Tokens are signed with a private key controlled by the Developer; not transmitted to any third party.
- **Doctor profile** — name, room number, and a voice embedding used to identify the doctor's speaker turns within a recording.

### 2.2 Finalized consultation records
When a clinician finalizes a consultation, the following is uploaded to the cloud service so that hospital administrators can review it on the dashboard at `https://med.zehnmind.ai`:

- The **transcript** of the consultation.
- The **SOAP note** and other structured clinical output (ICD-10 suggestions, assessment data, etc.).
- **Patient identifiers** (name and identifier) entered by the clinician.
- The **audio recording** of the consultation, attached to the consultation as an artifact in encrypted object storage.
- **Visit metadata** (timestamps, duration, mode, processing-time telemetry).

### 2.3 Settings and preferences
- Server URL, audio quality, language, and similar preferences entered in the Extension's Settings panel. Stored in `chrome.storage.local`.

### 2.4 What we do **not** collect
- We do not collect browsing history.
- The Extension does not inject content scripts onto general third-party websites. The single, narrowly scoped exception is the hospital information system at `https://mis.dmed.uz`, described in §2.5.
- We do not use advertising identifiers or marketing trackers.
- We do not collect financial information.
- We do not collect location data beyond what the hospital's network address may imply.
- We do **not** send consultation content to any external large-language-model provider, analytics service, or marketing service.

### 2.5 Integration with the hospital information system (MIS)

The Extension provides an opt-in, gesture-driven integration with one specific website — `https://mis.dmed.uz` (the "MIS"), the medical information system used by the contracting hospital. No other website is read from or written to by the Extension.

The integration consists of two actions, each triggered **only** by an explicit click on a button inside the Extension's side panel:

- **"Import from MIS"** — When the clinician highlights text on the open MIS page and then clicks this button, the Extension reads the current text selection (`window.getSelection()`) from the active MIS tab and copies it into the side panel's chief-complaint field. Nothing is read from the MIS page until that click happens, and only the text the clinician has already highlighted is read.
- **"Insert into MIS"** — After a consultation is finalized, the clinician may click this button while focused on a text field on the MIS page. The Extension then writes the finalized SOAP note into that focused field (`document.activeElement`) and dispatches a standard `input`/`change` event so the MIS form recognizes the new value. Nothing is written to the MIS page until that click happens.

Both actions are **manual, one-shot, and limited to `https://mis.dmed.uz`**. The Extension does not run any background script on MIS pages, does not observe MIS navigation, does not read fields the clinician has not selected, and does not write to fields the clinician has not focused. Data read from MIS into the Extension is treated identically to data the clinician typed by hand (see §2.2 and §3). Data written from the Extension into MIS becomes part of the hospital's MIS record and is governed by the hospital's own systems and policies from that moment on.

## 3. How we use the data

We use the data only to provide the Service:

- Authenticate the clinician.
- Store finalized consultations in the cloud ledger so the hospital's administrators can review and analyze them through the admin dashboard at `https://med.zehnmind.ai`.
- Investigate technical errors and improve service reliability using non-clinical telemetry (processing-time, error counts).

We **do not** sell, rent, or trade personal data. Consultation content is **not** used to train any machine-learning model, by us or by anyone else.

## 4. Sub-processors

The cloud service uses the following sub-processors. The list will be updated when it changes.

| Sub-processor | Purpose | Data shared |
|---|---|---|
| **Cloud infrastructure provider** | Hosts the cloud service at `med-api.zehnmind.ai` and `med.zehnmind.ai`, including the consultation ledger, the encrypted object-storage bucket for audio artifacts, and the admin dashboard. | All data uploaded to the cloud service, encrypted in transit and at rest. The current provider name is disclosed to contracted hospitals on written request. |
| **Eskiz LLC** (Uzbekistan, `notify.eskiz.uz`) | Delivers SMS one-time-password codes to the clinician's phone for sign-in. | The clinician's phone number and the short-lived OTP code only. **No clinical data of any kind** is sent to Eskiz. |

**No external large-language-model provider is used.** All language-model inference runs on equipment located inside the hospital.

## 5. Data retention

- **Finalized consultations** (transcript, SOAP, audio, patient identifiers): retained per the contract with the contracting hospital. In the absence of a specific contractual term: until the hospital deletes the consultation, or 7 years, whichever is sooner, in line with common medical-record retention practice.
- **OTP codes**: deleted immediately after use or after expiry (≤10 minutes).
- **JWTs**: live only as long as the issued expiry; clearable by the user at any time via the Extension's sign-out flow or by clearing browser storage.
- **Logs**: rolling 30-day retention for technical/error logs.

## 6. Data sharing and disclosure

We share data only:

1. With the hospital that employs the clinician (the data controller for that consultation), via the admin dashboard.
2. With the sub-processors listed in §4, under contractual confidentiality and data-protection obligations.
3. With the Developer's own personnel only to the extent necessary to operate, maintain, and support the Service, under confidentiality obligations and the principle of least privilege.
4. When required by law, court order, or to protect against fraud or imminent harm.

We do not share consultation data with any other party.

## 7. Security

- All transport between the Extension and the cloud service is encrypted with TLS 1.2 or higher.
- The cloud ledger and object storage are encrypted at rest.
- Authentication is based on RS256-signed JWTs issued by the cloud service.
- Access to production systems is limited to the Developer and operates under the principle of least privilege, with audit logging.

If we discover a security incident affecting personal data, we will notify all affected hospitals without undue delay so they can comply with their own breach-notification obligations under applicable law.

## 8. Your rights

Depending on the jurisdiction in which the consultation occurred, the clinician and the patient may have rights to:

- Access the data held about them.
- Request correction of inaccurate data.
- Request deletion (subject to medical-records retention obligations).
- Restrict or object to certain processing.
- Receive a portable copy.
- Lodge a complaint with a supervisory authority.

Patient-side requests should be directed first to the hospital that treated the patient (the data controller). Clinicians may contact the email in §1 directly. The Developer will action requests on the hospital's instruction or, where the request concerns the clinician's own account data, directly.

## 9. Children

The Extension is not directed to children. Patients who are minors are recorded only when the clinician determines it is medically appropriate and the hospital has obtained the necessary consents.

## 10. International transfers

The cloud service is operated in Uzbekistan. Where consultation data is recorded by a clinician outside Uzbekistan, the upload to the cloud service constitutes an international transfer for that hospital. We rely on the contractual data-processing terms agreed with the contracting hospital, together with Standard Contractual Clauses (or the equivalent transfer-protection mechanism in the hospital's jurisdiction), as the legal basis for that transfer. Hospitals that prefer to keep all data within their own country can request an in-country deployment of the cloud service; contact the Developer.

## 11. Changes to this policy

We may update this Privacy Policy. The "Last updated" date at the top will reflect any changes. Material changes will be communicated to contracted hospitals.

## 12. Contact

For privacy questions about the Service, or to report a suspected vulnerability:

- Email: kamolsf8@gmail.com
- Postal address: available on written request to the email above (the Developer works as an individual and does not maintain a published office address).

For privacy questions about a specific consultation, your medical record, or any patient-side request: please contact the hospital that treated you.
