# Selling as a Productized Service

> Don't sell "AI images"; sell conversion rate uplifts.

**Track:** AI Product Photography & E-commerce  
**Time:** ~35 minutes  
**Prerequisites:** None  

## The Problem

Most creative agencies fail to scale because they sell custom services billed by the hour. They spend days writing custom proposals for every client, dealing with scope creep, and negotiating prices.

If you pitch clients by saying *"We generate AI backgrounds for your products"*, they will view you as cheap labor and worry about copyright or quality issues. Brands don't care about the AI tools you use; they care about their business metrics.

To build a highly profitable visual agency, you must turn your skills into a **Productized Service**—packaging your work into a defined scope, with a fixed price and clear turnaround time, pitched directly around conversion rate increases.

## The Concept

The economics of a productized agency rely on **Fixed Scopes**, **Value-Based Pricing**, and **Automated Onboarding**:

```
Client Lands on Pricing ──► Fixed Fee Checkout ──► Automated Intake Form ──► Raw File Upload ──► 3-Day Delivery
```

* **Value-Based Pitching:** Instead of comparing your prices to cheap freelancers, compare your pricing to the cost of a physical studio shoot. A standard studio shoot costs $3,000 + shipping + models. Your productized service delivers 10 lifestyle photos for $499 in 3 days, saving them time and money.
* **Scope Locking:** Prevent scope creep by explicitly defining what is included in each package. Specify the exact number of revisions allowed (e.g. *"2 rounds of text edits"*) and the format of the output deliverables.
* **Frictionless Onboarding:** Avoid scheduling multiple sales calls. Once a client checks out, an automated form immediately collects their brand assets, product photos, style guidelines, and output aspect ratios.

---

## Do It

### Step 1: Standardize Your Service Tiers
Open [`templates/productized-service-offer.md`](templates/productized-service-offer.md). Customize the pricing packages to fit your agency goals:
* *Example:* Pack A ($499 one-time for listing launch visuals) and Pack B ($999/month subscription for infinite studio asset testing).

### Step 2: Set Up Your Client Intake Portal
Build an onboarding form (using Typeform or Google Forms) that links to a shared drive folder (Google Drive or Dropbox). Configure the form to collect:
* High-resolution, transparent PNG product photos.
* Brand colors, aesthetic vibe preferences (minimalist, tropical, dark), and logo files.
* Bounding box guidelines (e.g. Amazon 85% fill rule).

### Step 3: Create Your Lead Magnet Pitch
Instead of cold emailing a generic portfolio, use the **Free Sample Loop**:
* Find a local Shopify brand with weak product listing photos.
* Download one of their product images.
* Remove the background, composite it onto a premium travertine slab using the Module 1 workflow, and add a soft shadow.
* Email the brand owner the "Before" vs. "After" side-by-side comparison.

### Step 4: Automate the Delivery Board
Create a client delivery board (in Asana or Trello). When a client checks out, automatically generate a task cards outline detailing each stage: `Intake Received` -> `Backdrop Design` -> `Composite Audit` -> `Final Delivery`.

### Step 5: Master and Package Renders
Deliver the final WebP assets to the client within the promised timeframe. Include a copy of the [`templates/conversion-audit-checklist.md`](templates/conversion-audit-checklist.md) to encourage them to split-test the assets and upgrade to a monthly retainer package.

---

## Worked Example

<p align="center">
<img src="templates/examples/product-agency-studio.jpg" alt="Commercial Studio" width="280">
<img src="templates/examples/product-agency-studio-clip.gif" alt="Product Photography Motion (I2V)" width="280">
</p>
<p align="center"><sub>Commercial Product Studio Image (Left) ──► Image-to-Video Studio Lighting Motion (Right) · Video File: <a href="templates/examples/product-agency-studio-clip.mp4">templates/examples/product-agency-studio-clip.mp4</a></sub></p>

**Scaling MRR for an E-commerce Visual Agency**



* **Agency Offer:** Packaged visual service sold as: *"E-commerce Conversion Booster Pack — 10 Lifestyle Scenes in 3 Days for $499."*
* **Acquisition Strategy:** Found 50 skincare stores on Shopify using basic product images. Sent personalized before/after renders to their founders via email.
* **Results:**
  * 8 store owners responded.
  * 3 purchased the $499 pack immediately.
  * 1 upgraded to the $999/month "Infinite Retainer" to refresh their catalog assets for seasonal promotions.
* **Operational Efficiency:** Total production time for $2,496 in billings was under 8 hours, utilizing templates to generate and composite the backdrops.

---

## Compare Tools

| Platform / Tool | Management Purpose | Retainer Capability | Best for |
|---|---|---|---|
| **Stripe / Stripe Billing** | Package checkout and subscription billing | High (Supports automated monthly recurring billing) | Standardizing pricing checkouts. |
| **Typeform / Google Forms** | Onboarding intake | Low | Collecting brand assets and image formats automatically. |
| **Trello / Asana** | Client project management | High | Tracking pipeline delivery stages for bulk client catalogs. |

Stripe Billing is the industry standard for managing monthly design subscriptions. Combine it with Trello to coordinate the design workflow. This keeps your communication clean, organized, and scalable without needing manual invoices.

---

## Launch It

**How to structure contracts:**
* **Lock client IP:** Clearly state in your service agreement that the client holds full ownership rights to all final composite photos delivered. This builds professional trust and protects brands when running commercial advertisements.
* **Charge upfront:** Never start design work without receiving payment first. Productized services function like e-commerce transactions—payment occurs before delivery.

---

### A one-poster paid pilot for a local café

Start with a product photo the owner has permission to share. Agree on one portrait menu poster, the print dimensions, one revision, and a delivery date. Ask who can approve product wording and prices. Leave space for price text during generation, then typeset the approved price manually. Compare the product, package and logo with the reference before handing over print and editable files.

If the owner wants to try making a draft, share a single-task workspace with a small trial budget. Ask where they paused if they never created a draft. If the draft cannot be printed, record the failed acceptance check and fix that one issue before offering extra variants. Log the sample credit, revision time, and production time before setting the next quote.

Use the [one-poster trial checklist](templates/menu-poster-trial-checklist.md) during the handoff. A [Chinese illustrated workflow](https://github.com/AceDataCloud/Docs/blob/main/zh-Hans/use-cases/branded-ai-studio-poster-workflow.mdx) by the example platform shows the trial and a clearly labeled sample checkout.

## Exercises

1. **Easy:** Customize the [`templates/productized-service-offer.md`](templates/productized-service-offer.md) pricing structure to align with a niche category (e.g. luxury watches or pet supplies).
2. **Medium:** Find a weak e-commerce product photo on a live listing. Build a before/after email pitch deck showcasing how you would upgrade their listing aesthetics.
3. **Hard:** Set up a mock Stripe checkout link and connect it to a client onboarding questionnaire that automatically creates folders for product photo uploads.

---

## Templates

* [`templates/productized-service-offer.md`](templates/productized-service-offer.md) — package specifications, client intakes, brand style guides, and delivery checklists.

---

[← Before/After Conversion Case Studies](02-conversion-case-studies.md) · Next: [Batch Workflows for Catalogs →](04-batch-workflows.md)
