Suvyatra is a secure, full-stack transport management ecosystem built to handle the complexities of public transportation in Nepal. It integrates local payment solutions and industry-standard security protocols to ensure a reliable "Good Journey" for both passengers and operators.

1. Core Tech Stack (MERN)
MongoDB: Document-based storage for flexible seat mapping and trip scheduling.

Express.js & Node.js: Scalable backend architecture for high-concurrency booking requests.

React / Flutter: Cross-platform frontends for passenger booking and driver management.

2. Integrated Services & Security
Khalti Payment Gateway: Integrated the Khalti API to facilitate secure, local digital payments, supporting both e-banking and wallet transactions.

JWT (JSON Web Tokens): Implemented stateless authentication using JWT for secure login sessions and role-based access control (RBAC) between Users, Drivers, and Admins.

SMTP (Nodemailer): Configured Simple Mail Transfer Protocol for automated transactional emails, including booking confirmations, e-tickets, and password resets.

Bcrypt.js: Utilized for secure password hashing to protect user credentials.

Cloudinary: Cloud-based image management for bus galleries and user verification documents.

3. Key Implementation Details
Manifest Automation: Created a "Driver View" that uses deep-populated MongoDB queries to generate live passenger manifests.

Revenue Engine: Built a calculation module that tracks "Paid" vs "Pending" revenue, providing drivers with transparent daily and lifetime earning reports.

Payload Optimization: Implemented strategic data exclusion (select: '-seats') to minimize latency, ensuring the app remains lightweight even with hundreds of active trips.

Dynamic Pagination: Integrated server-side pagination to handle large-scale booking histories without compromising server memory.
