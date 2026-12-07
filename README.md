# Payload CMS starter

A minimal Payload CMS application for Cloudeefy with PostgreSQL and S3-backed media.
It uses the Next.js standalone server and listens on port 3000. The admin interface
is available at `/admin`.

The runtime must supply `DATABASE_URL`, `PAYLOAD_SECRET`, `S3_BUCKET`,
`S3_ACCESS_KEY_ID`, `S3_SECRET_ACCESS_KEY`, `S3_REGION`, `S3_ENDPOINT`, and
`PAYLOAD_PUBLIC_SERVER_URL`. Do not commit credentials. Run `npm run migrate`
against the intended database before starting the application.

For local development, install Node.js 22.23.5, run `npm ci`, configure those
environment variables, run migrations, and start with `npm run dev`.
