NEXORA 3D — version 2 prototype

OPEN:
- Unzip the archive.
- Run a local server in the folder (recommended), e.g. VS Code Live Server.
- Open index.html in a modern browser with internet access (Three.js loads from jsDelivr CDN).

ADDED:
- Three.js viewer: local .GLB/.GLTF and .FBX preview; drag to orbit, scroll to zoom, reset and wireframe.
- Demo registration/sign-in UI (display name + email only; no password field).
- Demo profile dashboard with sample purchase history and payment activity area.
- Profile data exists only in page memory and disappears when the page is refreshed or closed.

NOT REAL / NOT CONNECTED:
- Registration is not secure authentication; no account is created on a server.
- Purchase history and totals are sample entries, not actual purchases.
- No payment method is stored and no payment is processed.
- Cart is a demo interaction only.
- Contact form does not send messages.
- .BLEND files must be exported to .GLB or .FBX in Blender before previewing.

SAFETY & NEXT STEPS:
Before real accounts, purchases, payments, customer data, or public launch, involve a parent/guardian.
A production system needs a secure backend, authentication, database, protected file storage,
privacy/security review, and a payment provider account set up by an eligible adult.
Never collect or store passwords or card details in this static prototype.
