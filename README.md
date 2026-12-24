# Umoja Community — Week 3: Sign-In and Permissions

This Week 3 implementation extends the Week 2 NestJS + MongoDB + Mongoose backend.

## 1. Install packages

Run the commands in `package-install.txt`. Copy `.env.example` to `.env`, then replace both JWT secrets with long, different random values. Never commit `.env`.

## 2. Merge the files

Copy the `src/` files into the existing Week 2 project, preserving the existing community and membership schemas, Mongo exception filter, and ParseObjectIdPipe. The User schema is updated here. Do not replace the existing `community.schema.ts` or `membership.schema.ts`; their Week 2 definitions remain required.

## 3. Authentication endpoints

- `POST /api/auth/register` — public registration.
- `POST /api/auth/login` — public login; returns an access token and sets the refresh token cookie.
- `POST /api/auth/refresh` — public route that validates and rotates the refresh cookie.
- `POST /api/auth/logout` — protected logout; revokes the stored refresh token and clears the cookie.
- `GET /api/users/:id` — protected.

Send the access token on protected requests:
`Authorization: Bearer ACCESS_TOKEN`

The refresh token is an httpOnly cookie and is not returned in JSON. Browser clients must send cookies with credentials enabled. For cross-site frontends, configure a specific CORS origin and credentials, and review the SameSite policy; do not use wildcard origins with credentials.

## 4. Permissions

- `POST /api/communities` uses the signed-in user's ID as `createdBy`. Do not send `userId` or `createdBy` in the request body.
- The creator is inserted into Membership with role `admin`.
- `POST /api/communities/:id/members` adds the signed-in user as a member; it accepts no userId body field.\n- `PATCH /api/communities/:id` requires a Membership record for the signed-in user with role `admin`.
- A normal member or unrelated signed-in user receives HTTP 403.

## 5. Test with Postman

1. Register: `POST http://localhost:3000/api/auth/register`
```json
{
  "name": "Abdi Noor Abdullahi",
  "email": "abdi@example.com",
  "password": "StrongPass123!",
  "bio": "Software engineering student",
  "location": "Dagahaley",
  "skills": ["TypeScript", "NestJS", "MongoDB"]
}
```
Expected: `201 Created`; response must not contain `passwordHash` or `refreshTokenHash`.

2. Login: `POST /api/auth/login`
```json
{ "email": "abdi@example.com", "password": "StrongPass123!" }
```
Expected: `200 OK`, JSON contains `accessToken`; response sets `refresh_token` as HttpOnly cookie.

3. Create community: `POST /api/communities`, with `Authorization: Bearer ACCESS_TOKEN`
```json
{ "name": "Umoja Community", "description": "A community for software developers" }
```
Expected: `201 Created`. No `userId` is sent. The authenticated creator is stored as `createdBy` and receives an admin Membership.

4. Update as admin: `PATCH /api/communities/COMMUNITY_ID`
```json
{ "description": "An inclusive community for developers and learners" }
```
Expected: `200 OK`.

5. Update as non-admin: sign in as a different user and repeat the PATCH request.
Expected: `403 Forbidden`.

6. Access without a token: call `GET /api/users/USER_ID`.
Expected: `401 Unauthorized`.

10. Refresh: send `POST /api/auth/refresh` with the login cookie. Expected: `200 OK`, a new access token and a newly set refresh cookie. The old refresh token must no longer work.

11. Logout: send `POST /api/auth/logout` with the access token. Expected: success response and cleared cookie. A previously issued refresh cookie must no longer refresh.

## 6. Security and implementation notes

- Passwords are hashed with bcrypt (12 rounds); only password hashes are stored.
- `passwordHash` and `refreshTokenHash` use Mongoose `select: false`.
- Refresh tokens are signed for 7 days, stored only as bcrypt hashes, and rotated after successful refresh.
- Access tokens expire after 15 minutes.
- The refresh cookie is HttpOnly, SameSite Strict, scoped to `/api/auth`, and Secure in production.
- Use HTTPS in production and protect cookie-based refresh endpoints against CSRF. If the frontend is on a different site, configure CORS, SameSite and CSRF protection deliberately.
- The sample rotation uses a single stored refresh-token hash per user. A new login invalidates the previous refresh session for that user. For multi-device sessions, create a separate refresh-session collection.
- For high-concurrency production systems, make refresh-token verification and replacement atomic to prevent two simultaneous refresh requests from both succeeding.
- The community creation and admin-membership writes should be wrapped in a MongoDB transaction in production.

## 7. Final checklist

- [ ] User schema contains hidden `passwordHash` and `refreshTokenHash`.
- [ ] Registration, login, refresh and logout routes work.
- [ ] Access token expires in 15 minutes.
- [ ] Refresh token expires in 7 days and rotates.
- [ ] Refresh token is set as an HttpOnly cookie.
- [ ] JwtStrategy validates access tokens.
- [ ] Global JwtAuthGuard protects routes by default.
- [ ] `@Public()` marks only registration, login and refresh as public.
- [ ] `@CurrentUser()` supplies the signed-in identity.
- [ ] Community creation does not accept userId/createdBy from the client.
- [ ] Community creator becomes admin.
- [ ] PATCH community is admin-only.
- [ ] Postman tests show 401 for unauthenticated and 403 for non-admin.
- [ ] `.env` is not committed to GitHub.

## 8. Important compatibility note

This is a Week 3 implementation guide and code set based on the Week 2 Umoja Community project structure. Merge it into the complete Week 2 source project. It is not a replacement for the Week 2 `community.schema.ts`, `membership.schema.ts`, `ParseObjectIdPipe`, or `MongoExceptionFilter`. Run TypeScript build and the Postman tests in your actual project before submission.
