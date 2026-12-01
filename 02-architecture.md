# Architecture Decision Record: Lost & Found System (`02-architecture.md`)

## 1. Shape-of-System Decision and Rationale
* **Decision:** **Modular Monolith** (a single deployable backend application organized into distinct domain modules: *User/Auth*, *Item Reporting & Listings*, *Search & Matching*, *Claims & Verification*, and *Notifications*).
* **Reason:**
  * **Simplicity & Development Speed:** A single codebase and deployment pipeline let the team move quickly without managing distributed network calls, service discovery, or complex cross-service transactions.
  * **Tightly Coupled Domain Workflows:** Lost-and-found workflows—such as posting a found item, running a match check against lost reports, and updating claim status—require strong consistency that is much easier to guarantee inside one application boundary.
  * **Future Scalability:** Clear module boundaries make it straightforward to extract heavy workloads (such as background image/text matching or notifications) into independent workers/services later if usage grows.

## 2. Database Decision and Hosting Plan
* **Database Decision:** **PostgreSQL** as the primary relational database (with **PostgreSQL Full-Text Search** and optional `pgvector` for similarity matching on item descriptions).
  * **Why PostgreSQL:**
    * **Relational Integrity:** Cleanly models relationships between users, lost/found item reports, categories, locations, images, and claim/handover records with full ACID compliance.
    * **Built-In Search & Geospatial Capabilities:** Supports full-text search for keywords (e.g., `"black leather wallet"`, `"iPhone 14"`), structured filtering (date, category, campus/building/area), and geographic queries without introducing a separate search engine early on.
* **Hosting Plan:**
  * **Managed Cloud PostgreSQL** (e.g., **Supabase**, **Neon**, or **AWS RDS**) paired with **Managed Object Storage** (e.g., **AWS S3** or **Cloudinary**) for item photos (storing only image URLs/keys in PostgreSQL).
  * **Operational Setup:**
    * Automated daily backups and point-in-time recovery (PITR).
    * Connection pooling (e.g., PgBouncer / managed pooler) to handle concurrent user traffic.
    * Private network access and TLS encryption in transit so the database is never exposed directly to the public internet.

## 3. Buy vs. Build Decisions
* **Build (Core Product Value & Domain Logic):**
  * **Lost & Found Reporting Workflows:** Custom forms and data models for posting lost vs. found items (category, location, date/time, distinguishing features, status lifecycle: *Open → Matched → Claimed → Returned*).
  * **Matching & Discovery Logic:** Filtering and ranking potential matches by category, location proximity, date window, and keyword/attribute overlap.
  * **Claim & Ownership Verification Flow:** Workflow allowing claimants to submit proof of ownership (e.g., answering security questions or providing serial numbers/identifying details) for finder/admin approval before handover.
* **Buy / Use Managed Services (Commodity Infrastructure & Tooling):**
  * **Authentication & User Accounts:** Use a managed auth provider (e.g., **Auth0**, **Clerk**, **Firebase Auth**, or **Supabase Auth**) for sign-up, login, password resets, and institutional/email verification.
  * **Image Storage & Optimization:** Use **AWS S3**, **Cloudinary**, or **UploadThing** rather than storing binary images on the app server or in the database.
  * **Notifications (Email / SMS / Push):** Use **Resend**, **SendGrid**, or **Twilio** to alert users when a potential match is posted or a claim is updated.
  * **Maps & Location Autocomplete:** Use **Google Places API** or **Mapbox** for standardized location pinning and address/campus lookup.