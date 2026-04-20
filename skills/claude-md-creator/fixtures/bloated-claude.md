# Bloated Example

This is a sample CLAUDE.md that violates several best practices. Used by claude-md-creator's Scenario 3 validation.

## Project Overview
This project is a web application. We write clean code. We use types everywhere. We follow SOLID principles. We practice DRY. We practice YAGNI. We practice KISS. We do code reviews on every PR. We strive for high quality. We care about performance.

## Tech Stack
Node.js, TypeScript, Express, PostgreSQL, Redis, Docker, Kubernetes, GitHub Actions, Jest, ESLint, Prettier, Husky, Lint-staged, Commitlint, Conventional Commits, Semantic Release.

## Directory Structure
- src/index.ts - entry point
- src/routes/users.ts - user routes
- src/routes/posts.ts - post routes
- src/routes/comments.ts - comment routes
- src/routes/likes.ts - like routes
- src/routes/follows.ts - follow routes
- src/models/user.ts - user model
- src/models/post.ts - post model
- src/models/comment.ts - comment model
- src/models/like.ts - like model
- src/models/follow.ts - follow model
- src/controllers/users.ts - user controller
- src/controllers/posts.ts - post controller
- src/controllers/comments.ts - comment controller
- src/controllers/likes.ts - like controller
- src/controllers/follows.ts - follow controller
- src/services/auth.ts - auth service
- src/services/mail.ts - mail service
- src/services/notifications.ts - notifications service
- src/utils/helpers.ts - helpers
- src/utils/validators.ts - validators
- src/utils/formatters.ts - formatters

## Lint rules
- Use 2 spaces for indentation
- Use single quotes
- Use semicolons
- Max line length 100
- No unused variables
- No console.log
- No any type
- Use const over let when possible
- Use arrow functions
- Use template literals
- Use destructuring
- Use spread operator
- Use optional chaining
- Use nullish coalescing
- Prefer async/await over promises
- Handle all promise rejections
- No floating promises
- No implicit any
- Strict null checks
- Use interfaces over type aliases when possible

## Stripe API Reference

### POST /v1/charges
Creates a charge. Parameters:
- amount (integer, required): Amount in smallest currency unit
- currency (string, required): Three-letter ISO currency code
- source (string, required): Payment source ID
- description (string, optional): Arbitrary description
- metadata (object, optional): Key-value metadata
- capture (boolean, optional): Whether to immediately capture
- statement_descriptor (string, optional): Statement descriptor
- receipt_email (string, optional): Email to send receipt to
- shipping (object, optional): Shipping information
- customer (string, optional): Customer ID
- application_fee_amount (integer, optional): Application fee
- transfer_data (object, optional): Transfer data
- transfer_group (string, optional): Transfer group
- on_behalf_of (string, optional): Account ID
- return_url (string, optional): Return URL for 3DS
- setup_future_usage (string, optional): off_session or on_session
- application_fee (integer, optional): Application fee amount
- destination (string, optional): Destination account ID
- expand (array, optional): Fields to expand in response
- idempotency_key (string, optional): Idempotency key
- radar_options (object, optional): Radar options
- three_d_secure (object, optional): 3D Secure options
- network_token (string, optional): Network token
- source_type (string, optional): Source type
- balance_transaction (string, optional): Balance transaction
- billing_details (object, optional): Billing details
- brand (string, optional): Card brand
- checks (object, optional): Card checks
- country (string, optional): Card country
- exp_month (integer, optional): Expiration month
- exp_year (integer, optional): Expiration year
- fingerprint (string, optional): Card fingerprint
- funding (string, optional): Card funding type
- generated_from (object, optional): Generated from
- last4 (string, optional): Last 4 digits
- networks (object, optional): Networks
- three_d_secure_usage (object, optional): 3DS usage
- wallet (object, optional): Digital wallet
- connected_account (string, optional): Connected account

### POST /v1/customers
Creates a customer. Parameters:
- email (string, optional): Customer email
- name (string, optional): Customer name
- phone (string, optional): Customer phone
- description (string, optional): Customer description
- metadata (object, optional): Key-value metadata
- address (object, optional): Customer address
- shipping (object, optional): Shipping info
- payment_method (string, optional): Payment method ID
- invoice_prefix (string, optional): Invoice prefix
- preferred_locales (array, optional): Preferred locales
- tax_exempt (string, optional): Tax exempt status
- balance (integer, optional): Starting balance

### POST /v1/subscriptions
Creates a subscription. Parameters:
- customer (string, required): Customer ID
- items (array, required): Subscription items
- application_fee_percent (number, optional): Application fee percent
- backdate_start_date (integer, optional): Backdate start
- billing_cycle_anchor (integer, optional): Billing anchor
- billing_thresholds (object, optional): Billing thresholds
- cancel_at (integer, optional): Cancel at timestamp
- cancel_at_period_end (boolean, optional): Cancel at period end
- collection_method (string, optional): charge_automatically or send_invoice
- coupon (string, optional): Coupon ID
- days_until_due (integer, optional): Days until due
- default_payment_method (string, optional): Default PM
- default_source (string, optional): Default source
- default_tax_rates (array, optional): Tax rates
- description (string, optional): Description
- metadata (object, optional): Key-value metadata
- off_session (boolean, optional): Off-session indicator
- payment_behavior (string, optional): Payment behavior
- payment_settings (object, optional): Payment settings
- pending_invoice_item_interval (object, optional): Pending invoice interval
- promotion_code (string, optional): Promotion code
- proration_behavior (string, optional): Proration behavior
- transfer_data (object, optional): Transfer data
- trial_end (integer, optional): Trial end timestamp
- trial_from_plan (boolean, optional): Use plan trial
- trial_period_days (integer, optional): Trial period days

### GET /v1/charges/:id
Retrieves a charge by ID. Returns full charge object.

### POST /v1/refunds
Creates a refund. Parameters:
- charge (string, required): Charge to refund
- amount (integer, optional): Amount to refund
- metadata (object, optional): Metadata
- reason (string, optional): duplicate, fraudulent, or requested_by_customer
- refund_application_fee (boolean, optional): Refund application fee
- reverse_transfer (boolean, optional): Reverse transfer

### GET /v1/customers/:id
Retrieves a customer by ID. Returns full customer object with subscriptions and payment methods.

### POST /v1/payment_intents
Creates a payment intent. Parameters:
- amount (integer, required): Amount in smallest currency unit
- currency (string, required): Three-letter ISO currency code
- confirmation_method (string, optional): automatic or manual
- customer (string, optional): Customer ID
- description (string, optional): Description
- metadata (object, optional): Key-value metadata
- payment_method (string, optional): Payment method ID
- payment_method_types (array, optional): Payment method types
- statement_descriptor (string, optional): Statement descriptor

### GET /v1/payment_intents/:id
Retrieves a payment intent by ID. Returns full payment intent object with status and next actions.

### POST /v1/payment_methods
Creates a payment method. Parameters:
- type (string, required): Payment method type (card, bank_account, etc.)
- card (object, optional): Card details
- billing_details (object, optional): Billing details
- metadata (object, optional): Key-value metadata

### GET /v1/payment_methods/:id
Retrieves a payment method by ID. Returns full payment method object.

### POST /v1/setup_intents
Creates a setup intent for card setup. Parameters:
- customer (string, optional): Customer ID
- payment_method_types (array, optional): Payment method types
- description (string, optional): Description
- metadata (object, optional): Key-value metadata

### GET /v1/setup_intents/:id
Retrieves a setup intent by ID. Returns full setup intent object with status.

### POST /v1/invoices
Creates an invoice. Parameters:
- customer (string, required): Customer ID
- collection_method (string, optional): charge_automatically or send_invoice
- days_until_due (integer, optional): Days until due
- description (string, optional): Description
- metadata (object, optional): Key-value metadata
- payment_terms (object, optional): Payment terms

### GET /v1/invoices/:id
Retrieves an invoice by ID. Returns full invoice object with line items.

### POST /v1/webhook_endpoints
Creates a webhook endpoint. Parameters:
- url (string, required): Webhook URL
- enabled_events (array, required): Events to receive
- description (string, optional): Description
- api_version (string, optional): API version

### GET /v1/webhook_endpoints/:id
Retrieves a webhook endpoint by ID. Returns full endpoint configuration.

### DELETE /v1/webhook_endpoints/:id
Deletes a webhook endpoint. Parameters: none (ID in URL).

### POST /v1/events
Retrieves events for webhooks. Parameters:
- type (string, optional): Event type filter
- created (object, optional): Date range filter
- limit (integer, optional): Results limit

### GET /v1/events/:id
Retrieves an event by ID. Returns full event object with data.

### Error handling
All API endpoints may return errors. Standard error codes:
- 400: Bad request (invalid parameters)
- 401: Unauthorized (invalid API key)
- 403: Forbidden (insufficient permissions)
- 404: Not found (resource doesn't exist)
- 429: Rate limited (too many requests)
- 500: Server error (try again later)
- 503: Service unavailable (maintenance)

### Authentication
All requests require the Authorization header: `Authorization: Bearer <API_KEY>`.

### Rate limiting
Standard rate limits apply:
- 100 requests per second for most endpoints
- 10 requests per second for webhook endpoints
- 429 responses include Retry-After header

### Pagination
List endpoints support pagination with parameters:
- limit (integer, 1-100): Results per page
- starting_after (string): Cursor for next page
- ending_before (string): Cursor for previous page

### Webhook events
Webhook events include:
- charge.created
- charge.updated
- charge.succeeded
- charge.failed
- charge.refunded
- customer.created
- customer.updated
- customer.deleted
- invoice.created
- invoice.updated
- invoice.paid
- invoice.payment_failed
- subscription.created
- subscription.updated
- subscription.deleted
- payment_intent.created
- payment_intent.succeeded
- payment_intent.payment_failed
- setup_intent.created
- setup_intent.setup_failed

## Commands
We have a lot of commands. Run npm install first. Then you can run npm run dev to start the dev server. npm run test runs the tests. npm run build builds the project. npm run lint runs the linter. npm run format runs prettier. npm run typecheck runs the typechecker. npm run migrate runs database migrations. npm run seed seeds the database. npm run reset resets the database. npm run docker:up starts docker. npm run docker:down stops docker. npm run deploy deploys to production.

## Git conventions
Use git. Commit often. Write good commit messages. Don't force push to main. Rebase before merging. Use feature branches. Keep PRs small. Get code review before merging. Update your branch regularly. Don't commit secrets. Don't commit large binaries. Don't commit generated files.

## Miscellaneous
The app was built in 2024. Current version is 1.2.3. Ticket for current sprint: PROJ-4521. Last release: 2024-06-15. Release manager this week: Alice. Oncall this week: Bob. Next retro: Friday.

## Testing
Run tests with jest. Write unit tests. Write integration tests. Write e2e tests. Use mocks when needed. Use fixtures. Test edge cases. Test error paths. Test success paths. Aim for 80% coverage. Don't skip tests. Don't commit failing tests.

## Deployment
Deploy with GitHub Actions. It's all automated. Check the deploy logs in GitHub. Look at the Datadog dashboard for metrics. Rollback by reverting the PR.

## Notes
- Remember to update version in package.json before release
- The /health endpoint returns 200 when healthy
- Rate limiting is 1000 req/min per IP
- We use structured logs (JSON format)
- Log level is set via LOG_LEVEL env var
- We use pino for logging
- We cache user data in Redis for 5 minutes
- Sessions are stored in Redis
- We use JWT for auth
- Passwords are bcrypt-hashed with 10 rounds
