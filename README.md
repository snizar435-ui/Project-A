# Orange-Inspired Cameroon Loan test — Node.js API Version

## test codes
- Simulated OTP: `123456`
- Test-only PIN: `1234`
- test admin code: `2468` by default, or the value of the Render `test_ADMIN_CODE` environment variable

## Deploy on Render
1. Push `server.js`, `package.json`, `render.yaml`, `README.md`, and `public/index.html` to the root of a GitHub repository.
2. In Render, choose **New + → Web Service** and connect the repository.
3. Build command: `npm install`
4. Start command: `npm start`
5. If prompted for `test_ADMIN_CODE` by the Blueprint, set a test value. Do not treat this as production authentication.
6. Deploy, then open your Render URL. The UI and `/api/*` routes share the same origin, so the frontend uses relative `fetch('/api/...')` calls.

## API routes
- `GET /api/health`
- `POST /api/otp/request` JSON `{ "phone": "+237 6XX XXX XXX" }` — simulated only; no SMS sent
- `POST /api/otp/verify` JSON `{ "sessionId": "...", "otp": "123456" }`
- `POST /api/applications` JSON `{ "sessionId": "...", "testPin": "1234", "name": "test Applicant", "email": "test@example.test", "amount": 50000, "period": 30 }`
- `GET /api/applications` — public dashboard summary
- `POST /api/admin/login` JSON `{ "code": "2468" }`
- `GET /api/admin/applications` — header `x-test-admin: unlocked-test-session`
- `PATCH /api/admin/applications/test-00001` — same header, JSON `{ "status": "Approved" }`
- `DELETE /api/admin/applications` — same header

## Limitations / safety
This is a testnstration, not an official Orange/Orange Money service. OTP is simulated, the PIN is test-only, no SMS is sent, and no money is issued. The API keeps data in memory, which resets on restart/redeploy. The test admin token is intentionally simplistic and is not production-grade security. Do not use real customer data or credentials. A production system needs persistent storage, robust authentication, rate limits, security logging, privacy controls, and appropriate legal/compliance review.
