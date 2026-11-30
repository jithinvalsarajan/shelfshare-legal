# ShelfShare Privacy Policy

**Effective date:** 2026-12-02
**Last updated:** 2026-12-02
**Version:** 1.0 (MVP1)

## Who we are

ShelfShare is operated by **Jithin Valsarajan**, an individual developer
based in India ("we", "us", "the developer"). You can reach us at
**jithinvalsarajan@gmail.com** for any privacy-related question or
request.

This policy describes what personal data the ShelfShare Android app
collects, why, and your rights over it. It is written for the MVP1
release — a solo home-library tracker — and will be updated when
future versions add social features (friends, lending, notifications).

## What the app does

ShelfShare lets you photograph books you own and keep a private
digital shelf. For each book you add we extract the title, author,
edition, and (when available) a cover image and genre via the Google
Books API; you set the condition and reading status yourself.

Nothing on your shelf is visible to other users in this version.

## Data we collect

We collect only what the app needs to work.

### Account data

- **Email address** — captured when you sign in with Google. We use
  it to identify your account and as a backup contact channel. We
  do NOT send marketing email.
- **Display name** — what you type during profile setup. Shown to
  you in the app; stored as part of your account.
- **Housing-society name and flat number** — what you type during
  profile setup. In MVP1 this data is stored but not displayed
  anywhere other than Settings. A future version (MVP2) uses it to
  match you with neighbours who also use the app.

### Library data

- **Book metadata** — title, author, edition, ISBN (if you provide
  it), condition, reading status (TBR / Reading / Read / DNF), and
  any note you add. Most of this is either typed by you or filled
  in from Google Books after you add a book.
- **Book photos** — the front and back cover photos you take during
  the add-book flow.

### Technical data

- **Device information** — Android OS version and app version,
  captured by crash and performance reporting. Used only to diagnose
  app problems.
- **Logs** — server logs of the API calls your app makes,
  including request time, outcome, and your account id (but not
  the content of requests). Retained for 30 days for debugging and
  then deleted.

### Data we do NOT collect

- No contact list, phone number, SMS, call log, or address book.
- No precise or coarse device location.
- No microphone, biometric, or health data.
- No tracking identifiers for advertising. ShelfShare does not show
  ads.

## How we use your data

- To operate your shelf — authenticating your sign-in, storing your
  books, serving your photos back to you.
- To look up book metadata — we send the ISBN or title/author you
  provide to the Google Books API so we can auto-fill the entry.
  Google Books does not receive your email address or any other
  account identifier.
- To fix bugs and improve reliability — using the technical data
  above.

We do NOT use your data to:

- Advertise to you.
- Sell to third parties.
- Build a profile of you beyond what's needed to serve your shelf.

## Where your data is stored

Your account data, book metadata, and photos are stored on servers
we operate, with a cloud object-storage provider handling the image
files. The specific provider is being finalised before public
release and this policy will name it once chosen. All storage is
in India unless otherwise noted at that time.

## Third parties that process your data

We rely on a small number of service providers to run the app:

- **Google** — Sign-In (for authentication) and the Google Books API
  (for book metadata lookup). Google's privacy policy applies to the
  data Google receives at sign-in.
- **A cloud object-storage provider** (to be named) — stores your
  book photos. That provider does not read the files and does not
  receive your identity other than an opaque storage key.
- **Google Play Services** — for app distribution, crash reports,
  and Play Protect signals. Governed by Google's privacy terms.

We do NOT share your data with advertisers, data brokers, or any
party for marketing.

## How long we keep your data

As long as your account exists, we keep your account data, books,
and photos. If you delete your account (see below), we delete all
of it from active storage within 30 days. Backups may retain
copies for up to 90 additional days before they roll off naturally.

Server logs are retained for 30 days.

## Your rights

Under India's Digital Personal Data Protection Act, 2023 and Google
Play policy, you have the right to:

- **Access** the data we hold about you — email us and we will
  send you a copy within 30 days.
- **Correct** inaccurate data — most of your data is editable from
  inside the app; for anything that isn't, email us.
- **Delete** your account and all associated data — see below.
- **Withdraw consent** by deleting your account; this terminates
  our processing of your data.

### Deleting your account

There are two ways to delete your account:

1. **In-app (preferred)** — open Settings → "Delete account" →
   confirm. Your shelf, your photos, and your account are removed
   within 30 days of this tap.
2. **By email** — write to jithinvalsarajan@gmail.com from the
   Google account you signed in with. We will confirm, delete,
   and reply within 30 days.

Deleting your account is irreversible.

## Children

ShelfShare is not intended for anyone under 13. We do not knowingly
collect data from children under 13. If you become aware that a
child has provided us with personal data without parental consent,
please contact us and we will delete it.

## Changes to this policy

When we update this policy — for example when MVP2 adds friends and
lending — we update the "Last updated" date at the top and, for
material changes, show an in-app notice the next time you open the
app.

## Contact

Privacy questions, data requests, and complaints:
**jithinvalsarajan@gmail.com**

If you are not satisfied with our response, you may contact the
Data Protection Board of India under the DPDP Act 2023.
