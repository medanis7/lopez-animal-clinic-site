PROJECT_NAME: lopez-animal-clinic
REPO_NAME: lopez-animal-clinic-site
CLIENT_NAME: Lopez Animal Clinic
LEAD_VET: Dr. Lazaro Lopez, DVM
TAGLINE: Pawsitively Great Care
SECONDARY_QUOTE: Love is a four-legged Word
CLIENT_TYPE: Veterinary Clinic & Pet Hospital
CLIENT_CITY: Hialeah, FL (Miami-Dade County)
CLIENT_ADDRESS: 5374 W 16th Ave, Hialeah, FL 33012
CLIENT_URL: None (broken link on Google Maps; active on Yelp and Facebook)
CLIENT_EMAIL: lopvetserv@yahoo.com
CLIENT_PHONE_PRIMARY: (305) 456-0972
CLIENT_PHONE_SECONDARY: (305) 456-0459
WHATSAPP_NUMBER: 13054560972
LANGUAGE: English

BRAND_AND_DESIGN_DIRECTION:
- Use authentic brand colors inspired by their clinic storefront: Deep Navy Blue (#1B365D) and Fresh Lime/Leaf Green (#78BE20) on clean white/soft-gray backgrounds.
- Real clinic logo is already saved locally at `public/images/client/logo.png` (or `logo.jpg`/`logo.webp` — check the exact filename in `public/images/client/` and use it in the navbar and footer).
- Stock/placeholder photos used for clinic/pet sections must be clearly marked as `[GENERIC_STOCK]` in `CLIENT_RESEARCH.md` so the outreach email honestly states that only their logo is real and pet/clinic photos are temporary placeholders.

BUSINESS_DETAILS:
- Reputation: 4.7 stars across 233 Google reviews; praised for Dr. Lazaro Lopez's compassionate care, comfort-first handling, and budget-mindful treatment plans.
- Hours:
  - Monday – Friday: 9:00 AM – 6:00 PM
  - Saturday: 9:00 AM – 4:00 PM
  - Sunday: Closed
- Appointment Policy & After-Hours Emergencies:
  - Appointments are required/recommended ahead of time (make online appointment request the #1 prominent CTA across the site).
  - For after-hours emergencies, clearly display emergency referral guidance: Doral Centre Animal Hospital at (305) 598-1234, plus a reminder to refill medications and prescription diets before holidays.
- Core Services:
  1. Routine Wellness & Physical Exams
  2. Vaccinations & Preventive Care
  3. Spay & Neuter
  4. General Surgeries
  5. Laser Therapy (including IVDD)
  6. In-House Laboratory & X-Rays
  7. Parasite Prevention & Prescription Diets
- Accessibility & Amenities: Wheelchair-accessible entrance and parking lot, on-site restroom.

INTERACTIVE_BOOKING_FLOW:
- Build a clean, step-by-step / structured Appointment Request Form where pet owners choose:
  - Pet Type (Dog, Cat, Other) & Pet Name
  - Service Needed (Wellness Exam, Vaccination, Spay/Neuter, Surgery Consult, Laser Therapy / IVDD, Lab / X-Rays, Prescription Refill)
  - Preferred Day & Time Window (Mon–Fri 9am–6pm or Sat 9am–4pm)
  - Owner Name & Phone Number
- Submitting the form opens a pre-filled WhatsApp booking request to `https://wa.me/13054560972` AND provides one-click call buttons for `(305) 456-0972` and `(305) 456-0459`.
- Do NOT create `public/admin.html`.

OUTREACH_AND_DEPLOYMENT:
- Deploy `public` strictly to Cloudflare Pages (`https://lopez-animal-clinic.pages.dev` — NEVER `*.workers.dev`).
- Create Gmail draft to `lopvetserv@yahoo.com` following the `High-Reply Human Outreach Draft Rules` in `ship-notify-log/SKILL.md` (honestly noting their broken Google Maps link, that appointments are required so an online booking flow helps them capture more pet owners, that their real logo was used alongside temporary stock photos, NO pricing/admin mentions, and Anis / Anixis signature).
