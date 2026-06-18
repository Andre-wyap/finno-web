# FINNO — Lead Form Spec (for the site revamp)

> The contract your new landing-page form must follow so leads land correctly in the CRM
> unassigned pool. Field names and allowed values below are the **exact** shape the intake
> endpoint validates ([crm/app/api/intake/route.ts](crm/app/api/intake/route.ts)). Match them
> exactly — anything else is ignored or rejected.

Fill in the two placeholders before going live:

| Placeholder | What to set it to |
|---|---|
| `{{FORM_WEBHOOK_URL}}` | The URL your form POSTs to (your n8n webhook or a server-side proxy that forwards to the CRM — see **Security** below). |
| `{{REDIRECT_URL}}` | The "thank you" page to send the visitor to after a successful submit (e.g. `/thank-you`). |
| `{{SOURCE}}` | The campaign / landing-page id for **this** page (e.g. `medical-lp`). Sent as the lead's `source` so reporting can break leads down by campaign — set a distinct value per landing page (see §3). |

---

## 1. Data flow

```
Browser form  ──POST JSON──▶  {{FORM_WEBHOOK_URL}}  ──POST JSON + X-Intake-Secret──▶  CRM /api/intake
   (no secret)                 (n8n / your backend;                                   inserts lead as
                                holds the secret)                                     status = 'unassigned'
```

**Why a middle hop:** the CRM intake endpoint requires the `X-Intake-Secret` header. That secret
**must never appear in browser code**. So the browser posts to your webhook (n8n or a server route),
and *that* server attaches the secret and forwards to the CRM. The payload shape is identical at
both hops — this doc describes that shape.

> If you prefer no middle hop, the form would have to call the CRM directly **with** the secret,
> which exposes it in the page source. Don't do that on a public site.

---

## 2. The payload (what the CRM expects)

`Content-Type: application/json`. Body:

```json
{
  "full_name": "Sarah Tan",
  "mobile": "012-345 6789",
  "email": "sarah@example.com",
  "date_of_birth": "1990-05-21",
  "gender": "female",
  "smoking_status": "non_smoker",
  "product_interest": ["medical"],
  "source": "medical-lp"
}
```

### Field reference

| JSON key | Required | Type / format | Allowed values | Notes |
|---|---|---|---|---|
| `full_name` | **Yes** | string | — | Rejected (422) if empty. |
| `mobile` | **Yes** | string | — | Primary contact. Rejected (422) if empty. Any format; stored as-is. |
| `email` | No | string | — | Optional. |
| `date_of_birth` | No | string | **`YYYY-MM-DD`** | Must match this exact format or it's dropped. Use `<input type="date">`. |
| `gender` | No | string | `male` \| `female` | Anything else → stored as null. |
| `smoking_status` | No | string | `smoker` \| `non_smoker` | Anything else → stored as null. |
| `product_interest` | No | string **array** | `medical`, `critical_illness`, `life`, `personal_accident` | Multi-select. Invalid/empty → defaults to `["medical"]`. A single string also works. |
| `source` | No | string | — | Campaign / landing-page id. Defaults to `"unknown"` if omitted. **Set one per page** (see §3). |

**Not collected at intake:** `state` (the agent fills it in later) and `case_size`. Don't send them.

### Response

- **Success** — `200`: `{ "ok": true, "id": "<uuid>", "possible_duplicate": false }`
  `possible_duplicate` is `true` if the same `mobile` was seen in the last 24h; the lead is still
  created (one person may want multiple products), so treat it as success.
- **Errors** — `422` missing `full_name`/`mobile`; `400` bad JSON; `401` wrong/missing secret; `500` DB error.

---

## 3. Source & product per landing page

Set `source` (and the default `product_interest`) to match each landing page so reporting can break
leads down by campaign. Examples:

| Landing page | `source` | `product_interest` |
|---|---|---|
| Medical LP | `medical-lp` | `["medical"]` |
| Critical-illness LP | `ci-lp` | `["critical_illness"]` |
| Life LP | `life-lp` | `["life"]` |
| Personal-accident LP | `pa-lp` | `["personal_accident"]` |
| Generic / home | `home` | `["medical"]` |

These are hidden fields in the form (§4). If the page lets the visitor pick products, send the
selected array instead of the hidden default.

---

## 4. Reference form (HTML + vanilla JS)

Drop-in starting point. Styling is left to your design system — see [design.md](design.md) for
FINNO tokens (Plus Jakarta Sans, navy/teal palette, radii). The important parts are the field
`name`s, the hidden `source`/`product`, the honeypot, and the submit handler.

```html
<form id="finno-lead-form" novalidate>
  <!-- Required -->
  <label>Full Name
    <input name="full_name" type="text" required autocomplete="name" />
  </label>

  <label>Mobile Number
    <input name="mobile" type="tel" required autocomplete="tel" placeholder="e.g. 012-345 6789" />
  </label>

  <!-- Optional -->
  <label>Email
    <input name="email" type="email" autocomplete="email" />
  </label>

  <label>Date of Birth
    <!-- type=date guarantees the YYYY-MM-DD format the CRM requires -->
    <input name="date_of_birth" type="date" />
  </label>

  <label>Gender
    <select name="gender">
      <option value="">Select</option>
      <option value="male">Male</option>
      <option value="female">Female</option>
    </select>
  </label>

  <label>Smoking Status
    <select name="smoking_status">
      <option value="">Select</option>
      <option value="non_smoker">Non-smoker</option>
      <option value="smoker">Smoker</option>
    </select>
  </label>

  <!-- Per-page campaign tags (change these per landing page, see §3) -->
  <input type="hidden" name="source" value="{{SOURCE}}" />
  <input type="hidden" name="product" value="medical" />

  <!-- Honeypot: real users leave this empty; bots fill it. Keep it visually hidden. -->
  <input type="text" name="company_website" tabindex="-1" autocomplete="off"
         style="position:absolute;left:-9999px" aria-hidden="true" />

  <button type="submit">Get a Free Quote</button>
  <p class="form-msg" hidden></p>
</form>

<script>
  const form = document.getElementById('finno-lead-form');
  const msg  = form.querySelector('.form-msg');

  form.addEventListener('submit', async (e) => {
    e.preventDefault();
    msg.hidden = true;

    const f = new FormData(form);

    // Honeypot — silently stop bots.
    if (f.get('company_website')) return;

    // Client-side guard for the two required fields.
    const full_name = (f.get('full_name') || '').trim();
    const mobile    = (f.get('mobile') || '').trim();
    if (!full_name || !mobile) {
      showError('Please enter your name and mobile number.');
      return;
    }

    // Build the exact payload the CRM expects.
    const payload = {
      full_name,
      mobile,
      email:          (f.get('email') || '').trim() || undefined,
      date_of_birth:  f.get('date_of_birth') || undefined,   // <input type=date> => YYYY-MM-DD
      gender:         f.get('gender') || undefined,
      smoking_status: f.get('smoking_status') || undefined,
      product_interest: [f.get('product') || 'medical'],     // array; or collect a multi-select
      source:         f.get('source') || 'unknown',
    };

    const btn = form.querySelector('button[type=submit]');
    btn.disabled = true;

    try {
      const res = await fetch('{{FORM_WEBHOOK_URL}}', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(payload),
      });
      if (!res.ok) throw new Error('Request failed: ' + res.status);

      // Success — send the visitor to the thank-you page.
      window.location.href = '{{REDIRECT_URL}}';
    } catch (err) {
      console.error(err);
      showError('Something went wrong. Please try again or call us directly.');
      btn.disabled = false;
    }
  });

  function showError(text) {
    msg.textContent = text;
    msg.hidden = false;
  }
</script>
```

---

## 5. Security checklist

- **Never** put `X-Intake-Secret` (or `DATABASE_URL_INTAKE`) in browser/client code. It lives only
  on the server hop (`{{FORM_WEBHOOK_URL}}` / n8n / your backend route).
- Your webhook must add the header when forwarding to the CRM:
  `X-Intake-Secret: <the shared secret from the CRM env>`.
- Serve the form over **HTTPS** only.
- Keep the honeypot field. Consider rate-limiting at the webhook if spam appears.

---

## 6. Test it

Once `{{FORM_WEBHOOK_URL}}` is set, simulate a browser submit (no secret — the webhook adds it):

```bash
curl -X POST "{{FORM_WEBHOOK_URL}}" \
  -H "Content-Type: application/json" \
  -d '{
    "full_name": "Test Lead",
    "mobile": "012-000 0000",
    "email": "test@example.com",
    "date_of_birth": "1992-03-14",
    "gender": "male",
    "smoking_status": "non_smoker",
    "product_interest": ["medical"],
    "source": "test"
  }'
```

To test the CRM endpoint directly (bypassing the webhook), add the secret header and point at the
CRM intake URL instead:

```bash
curl -X POST "https://<your-crm-app>/api/intake" \
  -H "Content-Type: application/json" \
  -H "X-Intake-Secret: <the shared secret>" \
  -d '{ "full_name": "Test Lead", "mobile": "012-000 0000", "source": "test" }'
```

A successful call returns `{ "ok": true, "id": "…", "possible_duplicate": false }`, and the lead
appears under **Unassigned** in the CRM.

