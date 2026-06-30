# User Story Patterns and Examples

Detailed examples across common domains. Use these as reference templates when generating stories.

## E-commerce Stories

### Product Search

**Story:** As a shopper, I want to search for products by keyword so that I can quickly find items I'm looking for.

**Acceptance Criteria:**
- Given I am on any page with the search bar visible
  When I enter a keyword and press Enter
  Then I see relevant product results within 2 seconds
- Given search results are displayed
  When I view the results
  Then each result shows product image, name, price, and rating
- Given I search for a term with no matching products
  When results load
  Then I see a "No results found" message with suggested alternatives
- Given I search for a misspelled keyword
  When results load
  Then the system suggests a corrected spelling ("Did you mean...?")

**Story Points:** 5
**Priority:** High
**Dependencies:** Product catalog API, search index

---

### Add to Cart

**Story:** As a shopper, I want to add products to my shopping cart so that I can purchase multiple items together.

**Acceptance Criteria:**
- Given I am viewing a product detail page
  When I click "Add to Cart"
  Then the product is added to my cart and I see a confirmation message
- Given I have added a product to my cart
  When I view the cart icon in the header
  Then the item count reflects the updated total
- Given the product is out of stock
  When I try to add it to my cart
  Then the "Add to Cart" button is disabled and shows "Out of Stock"
- Given I add the same product twice
  When I view my cart
  Then the quantity increments rather than creating a duplicate entry

**Story Points:** 3
**Priority:** High

---

## SaaS Application Stories

### User Registration

**Story:** As a new user, I want to create an account with email and password so that I can access the platform.

**Acceptance Criteria:**
- Given I am on the registration page
  When I enter a valid email and a password meeting requirements
  Then my account is created and I receive a verification email
- Given I submit a password shorter than 8 characters
  When I click "Register"
  Then I see an inline error: "Password must be at least 8 characters"
- Given I submit an email already registered
  When I click "Register"
  Then I see an error: "An account with this email already exists"
- Given I complete registration
  When I verify my email
  Then I am redirected to the onboarding flow

**Story Points:** 5
**Priority:** Critical

---

## API / Technical Stories

### API Performance Optimization

**Story:** As a developer, I want the user search API to respond within 200ms (p95) so that the application provides a responsive user experience.

**Acceptance Criteria:**
- Given the user search API is called with a valid query
  When the response is measured under load (1000 concurrent users)
  Then p95 response time is under 200ms
- Given frequently searched terms
  When the same query is repeated within 5 minutes
  Then the response is served from cache and completes under 50ms
- Given the optimization is deployed
  When search result accuracy is tested against the baseline
  Then there is no regression in result relevance

**Story Points:** 8
**Priority:** Medium
**Dependencies:** Redis cache infrastructure

---

## Bug Fix Stories

### Checkout Payment Error

**Story:** As a customer, I want the payment to process reliably so that I can complete my purchase without errors.

**Current Behavior:**
- Payment fails intermittently (~10% of transactions)
- Error: "Payment gateway timeout" during peak hours

**Acceptance Criteria:**
- Given a customer submits a valid payment
  When the gateway processes the transaction
  Then the success rate is above 99%
- Given the gateway does not respond within 10 seconds
  When a timeout occurs
  Then the system retries up to 3 times with exponential backoff
- Given all retries are exhausted
  When the payment ultimately fails
  Then the user sees a clear message with a "Try Again" button and their cart is preserved
- Given a payment is processing
  When the user is waiting
  Then a progress indicator shows the current status

**Story Points:** 5
**Priority:** Critical

---

## Non-Functional Requirement Stories

### Page Load Performance

**Story:** As a user, I want pages to load quickly so that I have a smooth browsing experience.

**Acceptance Criteria:**
- Given the homepage is loaded on a 4G mobile connection
  When performance is measured
  Then Largest Contentful Paint (LCP) is under 2.5 seconds
- Given any page is loaded
  When the user first interacts
  Then First Input Delay (FID) is under 100ms
- Given any page is loaded
  When layout is rendered
  Then Cumulative Layout Shift (CLS) is under 0.1
- Given optimizations are deployed
  When measured with Lighthouse
  Then the performance score is 90 or above on both mobile and desktop

**Story Points:** 8
**Priority:** High

---

## Job Story Format (Alternative)

Use when the context/situation matters more than the user role:

```
When [situation],
I want to [motivation],
so I can [expected outcome].
```

### Example

**When** I'm reviewing my monthly expenses,
**I want to** filter transactions by category,
**so I can** understand where I'm spending the most money.

**Acceptance Criteria:**
- Given I am on the expenses page
  When I open the category filter dropdown
  Then I see all expense categories with transaction counts
- Given I select a category
  When the list updates
  Then only transactions in that category are shown and the total recalculates
- Given I have applied a filter
  When I click "Clear filter"
  Then all transactions are shown again

---

## Epic Template

Use when organizing multiple stories under a theme:

```markdown
## Epic: [Epic Name]

**Goal:** [What to achieve]
**Success Metrics:** [How to measure success]
**Target:** [Quarter / release / sprint range]

### User Stories

1. **[Story Title]** — [one-line summary] (X points, priority)
2. **[Story Title]** — [one-line summary] (X points, priority)
3. **[Story Title]** — [one-line summary] (X points, priority)

### Out of Scope

- [Explicitly excluded items]

### Risks and Dependencies

- [Known risks or blockers]
```

---

## Story Slicing Example

### Before (Too Large)

**Story:** As a user, I want a comprehensive dashboard so that I can monitor all my metrics.

**Problem:** Too broad, not estimable, spans multiple sprints.

### After (Sliced)

1. **Dashboard — Key Metrics Display** (3 pts, High)
   As a user, I want to view key metrics (revenue, active users) on the dashboard so that I can see high-level performance at a glance.

2. **Dashboard — Date Range Filter** (3 pts, Medium)
   As a user, I want to filter dashboard metrics by date range so that I can analyze specific time periods.

3. **Dashboard — CSV Export** (2 pts, Low)
   As a user, I want to export dashboard data to CSV so that I can analyze it in a spreadsheet.

4. **Dashboard — Widget Customization** (5 pts, Low)
   As a user, I want to customize which metrics appear on my dashboard so that I can focus on what matters to me.
