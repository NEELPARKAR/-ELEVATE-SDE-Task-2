# ELEVATE-SDE-Task-2 — CredVault

Frontend prototype for a certificate issuing and verification platform (React + Vite + React Router). Uses dummy data only; ready for backend connection in Task 3.

## Run
```bash
npm install
npm run dev
```

## Routes
| Route | Page |
|---|---|
| `/` | Home |
| `/request` | Request Certificate |
| `/track` | Track Application |
| `/verify` | Verify Certificate |
| `/admin/login` | Admin Login (`admin` / `admin`) |
| `/admin/applications` | Applications (Issue / Reject) |
| `/admin/certificates` | Certificates (Revoke) |

## Try it
- Track: `#APP-0001` to `#APP-0008`
- Verify: `CERT-1001` (Valid), `CERT-1004` (Revoked)
- Issuing an application in admin creates a new certificate.

## Screenshots
![Home](screenshots/home.png)
![Request](screenshots/request.png)
![Track](screenshots/track.png)
![Verify](screenshots/verify.png)
![Admin Login](screenshots/admin-login.png)
![Applications](screenshots/applications.png)
![Certificates](screenshots/certificates.png)
