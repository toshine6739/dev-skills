# Resend Dual-Email Pattern

**Category:** Email & Notifications

## Problem
After a user action (e.g., submitting feedback), two emails need to be sent: an acknowledgment to the user and an alert to the admin. Neither email should block or fail the API response if the email service is down.

## Solution
Define two send functions that catch their own errors internally. Fire them together in a non-awaited `Promise.all` after the main operation succeeds. The API response returns immediately regardless of email outcome.

## Implementation Pattern

**`lib/email.ts`**
```ts
import { Resend } from "resend";

const resend = new Resend(process.env.RESEND_API_KEY);
const FROM = process.env.RESEND_FROM_EMAIL ?? "noreply@yourdomain.com";
const ADMIN_EMAIL = process.env.ADMIN_EMAIL ?? "admin@yourdomain.com";

export interface FeedbackEntry {
  feedbackId: string;
  name: string;
  email: string;
  comment: string;
  timestamp: string;
}

// ACK to the user
export async function sendFeedbackAck(entry: FeedbackEntry) {
  try {
    await resend.emails.send({
      from: FROM,
      to: entry.email,
      subject: "We received your feedback",
      html: `<p>Hi ${entry.name},</p><p>Thank you for your feedback. We'll review it shortly.</p>`,
    });
  } catch (err) {
    console.error("[email] ack failed", err); // never rethrow
  }
}

// Alert to admin
export async function sendFeedbackNotification(entry: FeedbackEntry) {
  try {
    await resend.emails.send({
      from: FROM,
      to: ADMIN_EMAIL,
      subject: `New feedback from ${entry.name}`,
      html: `<p><strong>${entry.name}</strong> (${entry.email}):</p><p>${entry.comment}</p>`,
    });
  } catch (err) {
    console.error("[email] notification failed", err);
  }
}
```

**`api/feedback/route.ts`**
```ts
// Save to DB first
await db.save(entry);

// Fire emails — non-blocking, never awaited at top level
Promise.all([
  sendFeedbackAck(entry),
  sendFeedbackNotification(entry),
]).catch(() => {}); // belt-and-suspenders

return Response.json({ ok: true }); // returns immediately
```

## Key Rules
- Each email function catches its own errors — no unhandled promise rejections.
- `Promise.all([...])` without `await` at the call site — fire and forget.
- Store the entry in the database *before* firing emails. If emails fail, the data is safe.
- Use environment variables for all addresses — never hardcode.

## Required Environment Variables
```
RESEND_API_KEY=re_xxxxx
RESEND_FROM_EMAIL=noreply@yourdomain.com
ADMIN_EMAIL=you@yourdomain.com
```

## Applicable When
- Form submissions, contact forms, signups — any user action that warrants a user receipt + admin alert.
- Order confirmations, password resets, webhook notifications.

## Relay Translator Reference
- `src/lib/email.ts` — `sendFeedbackAck`, `sendFeedbackNotification`
- `src/app/api/feedback/route.ts` — non-blocking fire after DB write
