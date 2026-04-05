# Product Requirements Document (PRD)
## Multi-Restaurant Single Order Feature
**Version:** 1.0  
**Date:** April 2026  
**Document Owner:** Product Management  
**Status:** Draft

---

## 1. Executive Summary

This PRD outlines the development of a transformative feature that allows customers to order from multiple restaurants in a single transaction. Currently, Zomato requires separate orders for each restaurant, creating friction in the customer experience. This feature aims to enable customers to build a unified cart across multiple restaurants, simplifying the ordering process and improving basket size while maintaining operational efficiency.

**Key Value Propositions:**
- Enhanced customer convenience and reduced ordering friction
- Larger average order value (AOV) through cross-restaurant bundling
- Improved customer retention and engagement
- New monetization opportunities (convenience fees, promotional bundling)
- Competitive differentiation in the market

---

## 2. Problem Statement

### Current State Pain Points

1. **Fragmented Ordering Experience**: Customers must place separate orders for each restaurant, requiring multiple checkouts and payment transactions
2. **Reduced Order Optimization**: Customers cannot take advantage of bulk discounts across restaurants
3. **Delivery Inefficiency**: Multiple deliveries for restaurants in proximity increase delivery costs and customer wait time
4. **Lower AOV**: Separate orders discourage customers from ordering from multiple restaurants
5. **Competitive Disadvantage**: Competitors (e.g., DoorDash, Grab) offer multi-restaurant ordering capabilities

### Customer Research Insights

- **72% of users** expressed interest in ordering from multiple restaurants in one transaction (internal research)
- **Avg. cart abandonment rate** is 15% when multiple restaurants are needed
- **Customers prefer** consolidated delivery to offset delivery fees on smaller orders

---

## 3. Goals & Success Metrics

### Primary Goals

1. Enable seamless multi-restaurant ordering within a single transaction
2. Increase average order value (AOV) and basket size
3. Improve customer satisfaction and reduce friction in ordering process
4. Optimize logistics and delivery operations

### Success Metrics (OKRs)

| Metric | Target | Baseline |
|--------|--------|----------|
| Multi-Restaurant Order Adoption | 25% of all orders within 6 months | 0% |
| Increase in AOV for Multi-Restaurant Orders | +40% vs. single-restaurant orders | N/A |
| Customer Satisfaction Score (CSAT) | >4.5/5.0 for MRO | 4.2 (current avg) |
| Checkout Completion Rate | >92% for multi-restaurant carts | 88% (current) |
| Average Restaurants per Order | 1.8-2.2 restaurants | 1.0 |
| Delivery Time (Multi-Restaurant) | <45 minutes | N/A (new metric) |
| Order Processing Time | <15 minutes | N/A (new metric) |
| Customer Retention (30-day) | +8% for MRO users | 65% (current) |

---

## 4. User Stories & Use Cases

### Primary User Stories

**US-1: Browse and Add Items from Multiple Restaurants**
- As a customer, I want to search for different restaurants and add items from each to a single cart so that I can order multiple items in one transaction without switching between carts.
- Acceptance Criteria:
  - User can search for restaurants by cuisine, rating, or distance
  - User can add items from different restaurants to a unified cart
  - Cart display shows items grouped by restaurant
  - Real-time price updates as items are added

**US-2: Manage Multi-Restaurant Cart**
- As a customer, I want to modify quantities, remove items, or change restaurant selections while maintaining a unified order so that I have flexibility in my selections.
- Acceptance Criteria:
  - User can increase/decrease item quantities
  - User can remove individual items or entire restaurant sections
  - Cart displays subtotals per restaurant and total order value
  - Cart shows real-time availability of restaurants and items

**US-3: Unified Checkout Process**
- As a customer, I want to proceed through a single checkout flow with consolidated delivery options so that I don't need to complete multiple payment transactions.
- Acceptance Criteria:
  - Single delivery address for all restaurants
  - Unified payment method selection
  - Consolidated delivery fee estimation
  - Single confirmation with all order details

**US-4: Consolidated Delivery Experience**
- As a customer, I want to receive all items from multiple restaurants in one or minimal deliveries so that I don't have to wait for multiple deliveries.
- Acceptance Criteria:
  - System intelligently batches restaurants based on location proximity
  - Estimated delivery time based on farthest restaurant
  - Real-time tracking of consolidated delivery
  - Split delivery option if restaurants are too far apart

**US-5: Special Offers & Promotions**
- As a customer, I want to see applicable promotions and discounts across multiple restaurants in a single order so that I can maximize savings.
- Acceptance Criteria:
  - Multi-restaurant bundled discounts are displayed
  - Cross-restaurant combo deals are available
  - Promo codes applicable across multiple restaurants are highlighted
  - Final discount amount is clearly shown before payment

**US-6: Order Confirmation & Tracking**
- As a customer, I want to view consolidated order details and tracking so that I can understand the status of my multi-restaurant order.
- Acceptance Criteria:
  - Single order ID for entire multi-restaurant order
  - Real-time tracking of all restaurants' preparation and delivery
  - Status updates for each restaurant section
  - Unified receipt with itemized details

### Secondary User Stories

**US-7: Reorder from Multiple Favorite Restaurants**
- As a customer, I want to quickly reorder from my favorite restaurants from previous multi-restaurant orders so that I can place repeat orders efficiently.

**US-8: Group Ordering with Multi-Restaurant Support**
- As a group organizer, I want to enable group members to add items from multiple restaurants to a shared cart so that we can place one consolidated order.

---

## 5. Detailed Feature Requirements

### 5.1 Functional Requirements

#### A. Cart Management

**FR-1.1: Multi-Restaurant Cart Data Structure**
- Cart must support items from multiple restaurants (max 5-10 restaurants per order, configurable)
- Cart maintains separate line items with restaurant association
- Cart includes metadata: added timestamp, last modified, restaurant status

**FR-1.2: Cart Persistence**
- Active carts persist for 30 minutes of inactivity (configurable)
- Users can save carts for later retrieval (1 saved cart per user initially)
- Expired carts show "abandoned cart" recovery prompts via email within 4 hours

**FR-1.3: Real-Time Availability Sync**
- System checks restaurant availability before checkout
- Items marked as unavailable if restaurant closes or item sells out
- Cart automatically removes unavailable items with user notification
- Real-time menu updates reflected in cart within 2 seconds

**FR-1.4: Conflict Resolution**
- If a restaurant is removed from platform during ordering, user is notified and items are removed
- If delivery zones change, system validates delivery address against all restaurants
- If pricing changes, user is notified before checkout confirmation

#### B. Search & Discovery

**FR-2.1: Multi-Restaurant Search**
- Enhanced search results showing restaurants sorted by distance/rating
- Visual indicators for restaurants with offerings matching cart criteria
- "Add from another restaurant" suggestions based on cart items
- Filtered search by cuisine/distance with cross-restaurant comparisons

**FR-2.2: Recommendations Engine**
- ML-based suggestions for complementary restaurants
- "Complete Your Order" module suggesting restaurants based on cart contents
- Time-aware recommendations (dessert after meal, beverages with main course, etc.)

#### C. Delivery & Logistics

**FR-3.1: Intelligent Delivery Batching**
- System analyzes restaurant locations and groups them by geographical proximity
- Geographic zones defined (e.g., 2km radius = same delivery batch)
- Delivery time calculated as max delivery time among batched restaurants
- User can opt for "split delivery" if preferred

**FR-3.2: Delivery Fee Calculation**
- Single consolidated delivery fee or reduced fees for multi-restaurant orders
- Pricing model: Base + Distance (max restaurant distance)
- Discounted multi-restaurant delivery fees: e.g., 50% off delivery fee for 2+ restaurants
- Free delivery thresholds applied to total multi-restaurant order

**FR-3.3: Delivery Partner Assignment**
- Single delivery partner assigned to consolidated order
- Delivery partner app shows multi-restaurant pickup sequence optimized by route
- Sequential pickup from batched restaurants in optimal order

**FR-3.4: Real-Time Tracking**
- Unified customer tracking showing:
  - Preparation status per restaurant (Confirmed, Preparing, Ready)
  - Delivery partner's location
  - Estimated delivery time (updated dynamically)
  - Pickup location transitions

#### D. Checkout & Payment

**FR-4.1: Unified Checkout Flow**
- Single delivery address for entire order
- Address must be within delivery zones of ALL restaurants
- One-step address verification (geocoding + zone validation)
- Saved addresses with "check multi-restaurant availability" feature

**FR-4.2: Payment Processing**
- Single payment transaction for entire multi-restaurant order
- Support all existing payment methods (cards, wallets, UPI, etc.)
- Order ID generated post-payment confirmation
- Failed payment translates to entire order cancellation with retry option

**FR-4.3: Order Confirmation**
- Consolidated order confirmation with single order ID
- Email confirmation includes all restaurant details, items, and tracking link
- SMS confirmation with order tracking link
- In-app order summary expandable by restaurant

#### E. Pricing & Promotions

**FR-5.1: Multi-Restaurant Discount Engine**
- Support for restaurant-specific discounts applied to multi-restaurant orders
- Bundled discounts (e.g., "Order from 2+ cuisines, get 20% off")
- Coupon codes applicable across multiple restaurants
- Promotion engine calculates optimal discount combination

**FR-5.2: Pricing Display**
- Itemized pricing per restaurant
- Subtotal per restaurant visible
- Grand total with breakdown: Subtotal + Fees + Taxes + Discounts
- Real-time price recalculation on item add/remove

**FR-5.3: Special Offers**
- "Multi-Restaurant Wednesday" promotional campaigns
- First-time multi-restaurant order incentives
- Cross-restaurant loyalty bonuses
- Seasonal bundled deals (e.g., "Lunch combo across 3 restaurants")

#### F. Post-Order & Support

**FR-6.1: Order Modifications**
- Ability to cancel entire order within 5 minutes of confirmation
- Ability to cancel items from individual restaurants within 5 minutes
- Cancellation refund processing: 2-4 hours
- Partial refund if some restaurants have started preparation

**FR-6.2: Order Issues & Support**
- Unified support ticket for multi-restaurant orders
- Issue categorization by restaurant
- Escalation path for multi-restaurant delivery issues
- Refund or credit issuance for MRO-specific issues

**FR-6.3: Order History & Reordering**
- Multi-restaurant orders tagged and easily reorderable
- Quick reorder preserves restaurant groupings
- Favorite restaurant combinations auto-suggested
- Order history filters by "Multi-Restaurant Orders"

### 5.2 Non-Functional Requirements

**NFR-1: Performance**
- Cart loading time: <500ms
- Checkout flow: <2s per step
- Real-time updates: <1s latency
- Search results: <800ms for multi-restaurant queries

**NFR-2: Scalability**
- System handles 10x current peak concurrent users
- Cart service: 100K concurrent carts
- Delivery batching algorithm: process 50K+ orders/day

**NFR-3: Availability & Reliability**
- 99.95% uptime SLA for multi-restaurant ordering
- Graceful degradation in case of payment gateway issues
- Automatic retry mechanisms for failed delivery assignments

**NFR-4: Data & Security**
- PCI-DSS compliance for payment processing
- Encryption for sensitive user data
- GDPR compliance for EU customers
- Regular security audits (quarterly)

**NFR-5: Accessibility**
- WCAG 2.1 AA compliance for all UI elements
- Screen reader support for cart items and checkout
- Keyboard navigation throughout multi-restaurant flow
- Mobile-first responsive design

---

## 6. User Experience & UI/UX Considerations

### 6.1 Core Experience Changes

1. **Modified Homepage**
   - "Order from multiple restaurants" prominent CTA
   - Multi-restaurant cart icon with visual indicators
   - Quick access to recent multi-restaurant combinations

2. **Updated Search Results**
   - "Add to Cart" button instead of "Order Now"
   - Restaurant availability badges (open/busy/closed)
   - Quick add options for frequently added items

3. **Cart Interface**
   - Restaurant-based grouping with visual separation
   - Per-restaurant subtotals and per-item pricing
   - "Add more restaurants" CTA within cart

4. **Checkout Flow**
   - Single address verification step
   - Consolidated order preview by restaurant
   - Delivery time estimate based on max delivery time
   - Option to split delivery if preferred

5. **Tracking Page**
   - Timeline view showing preparation status per restaurant
   - Map display with delivery partner location
   - Consolidated ETA with per-restaurant updates

### 6.2 Device Considerations

- **Mobile Web/App**: Swipe-able restaurant sections in cart
- **Desktop Web**: Side-by-side restaurant management in cart
- **Tablet**: Optimized layout for larger screen real estate

---

## 7. Technical Architecture & System Design

### 7.1 System Components

```
┌─────────────────────────────────────────┐
│         Client (Web/App)                │
└────────────────────┬────────────────────┘
                     │
         ┌───────────┴──────────┐
         │                      │
    ┌────▼────┐           ┌──────▼────┐
    │  API    │           │  Real-time │
    │ Gateway │           │   Service  │
    └────┬────┘           └──────┬────┘
         │                      │
    ┌────▼──────────────────────▼────────┐
    │     Microservices Layer            │
    │  ┌──────────┐  ┌──────────┐        │
    │  │ Cart SVC │  │ Order SVC│        │
    │  └────┬─────┘  └────┬─────┘        │
    │  ┌────▼─────┐  ┌────▼──────┐      │
    │  │Checkout  │  │ Delivery  │      │
    │  │SVC       │  │ Batching  │      │
    │  └──────────┘  └───────────┘      │
    └────┬──────────────────────────────┤
         │                              │
    ┌────▼──────────────────────────┐   │
    │    Data Layer                 │   │
    │  ┌─────────┐  ┌──────────┐    │   │
    │  │Cart DB  │  │Order DB  │    │   │
    │  └─────────┘  └──────────┘    │   │
    │  ┌──────────────────────────┐  │   │
    │  │ Cache Layer (Redis)      │  │   │
    │  └──────────────────────────┘  │   │
    └────┬──────────────────────────┘   │
         │                              │
    ┌────▼──────────────────────────┐   │
    │ External Integrations          │   │
    │ ├─ Restaurant Menu Service     │   │
    │ ├─ Payment Gateways            │   │
    │ ├─ Delivery Partner API        │   │
    │ └─ Logistics Platform          │   │
    └───────────────────────────────┘   │
```

### 7.2 Key Technical Decisions

**Decision 1: Monolithic vs. Microservices**
- **Chosen**: Microservices
- **Rationale**: Enables independent scaling of cart, checkout, and delivery services; allows parallel development

**Decision 2: Cart Persistence Strategy**
- **Chosen**: Redis (hot) + PostgreSQL (cold)
- **Rationale**: Fast reads/writes for active carts; durable storage for historical data

**Decision 3: Real-Time Updates**
- **Chosen**: WebSocket + Event-driven architecture
- **Rationale**: Enables real-time cart availability and delivery status updates; decoupled services

**Decision 4: Delivery Batching Algorithm**
- **Chosen**: K-means clustering with geographical haversine distance
- **Rationale**: Optimal batching for nearby restaurants; scalable to thousands of orders

### 7.3 Data Model Changes

**Key Entities:**

```
Order (Enhanced)
├─ order_id (PK)
├─ user_id (FK)
├─ is_multi_restaurant (Boolean)
├─ order_items (Array of OrderItem)
├─ delivery_address
├─ consolidated_delivery_fee
├─ created_at
└─ status (new: MULTI_RESTAURANT_CONFIRMED, RESTAURANTS_PREPARING, PICKED_UP, etc.)

Cart (New Structure)
├─ cart_id (PK)
├─ user_id (FK)
├─ restaurant_ids (Array of restaurant_ids)
├─ items (Array of CartItem)
├─ delivery_address (Optional)
├─ created_at
└─ expires_at (TTL: 30 minutes)

OrderItem (Updated)
├─ order_item_id (PK)
├─ order_id (FK)
├─ restaurant_id (FK) [NEW]
├─ menu_item_id (FK)
├─ quantity
└─ price

DeliveryBatch (New)
├─ batch_id (PK)
├─ order_id (FK)
├─ restaurant_ids (Array) [batched restaurants]
├─ delivery_partner_id (FK)
├─ scheduled_pickups (Array of timestamps)
└─ delivery_route (optimized sequence)
```

### 7.4 API Changes

**New Endpoints:**

```
POST /v1/carts/multi
├─ Body: { items: [{restaurant_id, menu_item_id, qty}...] }
├─ Response: { cart_id, restaurants, items, total }

PUT /v1/carts/{cart_id}/add-restaurant
├─ Body: { restaurant_id }
├─ Response: Updated cart

POST /v1/carts/{cart_id}/validate-delivery
├─ Body: { delivery_address }
├─ Response: { valid, can_deliver: [restaurant_ids], cannot_deliver: [restaurant_ids] }

POST /v1/checkout/multi-restaurant
├─ Body: { cart_id, payment_method, delivery_address }
├─ Response: { order_id, confirmation_details }

GET /v1/orders/{order_id}/multi-restaurant-status
├─ Response: { restaurant_statuses: [{restaurant_id, status, eta}...] }
```

---

## 8. Implementation Timeline & Roadmap

### Phase 1: MVP (Months 1-2)
**Scope**: Basic multi-restaurant ordering (2-3 restaurants)
- [x] Multi-restaurant cart backend
- [x] Updated checkout flow
- [x] Consolidated delivery fee logic
- [x] Basic real-time tracking
- **Deliverable**: MVP feature available to 10% of users

### Phase 2: Enhancement (Months 3-4)
**Scope**: Advanced features & optimization
- [ ] Intelligent delivery batching algorithm
- [ ] Multi-restaurant promotions engine
- [ ] Enhanced recommendations
- [ ] Performance optimization (cart <500ms, checkout <2s)
- **Deliverable**: Rollout to 50% of users

### Phase 3: Scale (Months 5-6)
**Scope**: Full-scale launch & monetization
- [ ] AI-driven bundling recommendations
- [ ] Support for 5-10 restaurants per order
- [ ] Group ordering multi-restaurant support
- [ ] Support for food court/mall scenarios
- [ ] Analytics dashboard for merchants
- **Deliverable**: 100% user rollout

### Phase 4: Optimization (Months 7+)
**Scope**: Continuous improvement
- [ ] Machine learning model refinement
- [ ] Merchant dashboard enhancements
- [ ] International expansion considerations
- [ ] Sustainability features (consolidated delivery impact)

---

## 9. Business Impact & Monetization

### 9.1 Revenue Opportunities

1. **Convenience Fee**: 2-3% on all multi-restaurant orders
2. **Increased Delivery Fees**: Premiumization for guaranteed consolidated delivery
3. **Merchant Partnerships**: Featured placement for merchants offering multi-restaurant bundles
4. **Advertising**: Sponsored bundle recommendations
5. **Subscription**: "Zomato Pro Multi-Restaurant" premium tier with free delivery on MRO

### 9.2 Expected Business Outcomes

| Metric | Impact | Timeline |
|--------|--------|----------|
| AOV Increase | +35-40% for multi-restaurant orders | 6 months |
| Daily Orders | +8-12% overall order volume | 6 months |
| Revenue Growth | +15-20% incremental revenue | 12 months |
| User Retention | +5-8% 30-day retention | 6 months |
| Customer LTV | +20% for active MRO users | 12 months |

---

## 10. Risks & Mitigation Strategies

| Risk | Impact | Probability | Mitigation |
|------|--------|-------------|-----------|
| **Delivery Partner Adoption** - Fear of complex pickups | High | Medium | Early partner engagement, surge incentives, simplified pickup UI |
| **System Complexity** - Increased technical debt | High | Medium | Phased rollout, robust testing, experienced team |
| **Merchant Concerns** - Cannibalization of individual orders | Medium | Medium | Clear communication of AOV benefits, attractive commission rates |
| **User Confusion** - Complex checkout flow | Medium | Low | Extensive UX testing, contextual help, simplified flows |
| **Logistics Complexity** - Failed deliveries increase | Medium | Medium | Intelligent batching, SLA improvements, contingency plans |
| **Payment Failures** - Complex refund scenarios | Medium | Low | Robust payment integration, clear refund policies |
| **Restaurant Availability** - Items becoming unavailable during checkout | Medium | High | Real-time sync, grace periods, automatic adjustments |
| **Scalability** - System overload during peak hours | High | Medium | Load testing, auto-scaling, feature flags for throttling |
| **Competitive Response** - Immediate feature parity | Medium | High | Speed of execution, continuous innovation |

---

## 11. Dependencies & Stakeholder Coordination

### 11.1 External Dependencies

- **Restaurant Partners**: Menu integration, pricing accuracy, preparedness for multi-restaurant logistics
- **Delivery Partners**: Pickup sequencing capability, app updates for multi-restaurant support
- **Payment Gateways**: Handling single transaction with multi-merchant disbursement
- **Customer Support**: Training for multi-restaurant order issues

### 11.2 Internal Dependencies

| Dependency | Owner | Status | Impact |
|------------|-------|--------|--------|
| Logistics Platform Enhancements | Logistics Team | In Progress | Phase 1 blocker |
| Payment System Integration | Payment Team | Planned | Phase 1 blocker |
| Analytics Infrastructure | Data Team | Completed | Informational |
| ML Recommendations Engine | Data Science | Planned | Phase 2 blocker |
| Mobile App Updates | Engineering | Planned | Phase 1 |
| Customer Support Training | Support Team | Planned | Phase 1 |

### 11.3 Stakeholder Engagement Plan

- **Merchant Council**: Quarterly reviews, feedback incorporation
- **Delivery Partners**: Dedicated support team, financial incentives for adoption
- **Customer Support**: Regular training sessions, issue escalation protocols
- **Executive Steering**: Monthly business reviews with KPI updates
- **Product Team**: Weekly sync with development leads

---

## 12. Success Criteria & Go/No-Go Decision

### Phase 1 Go/No-Go Criteria (MVP)

| Criteria | Target | Definition |
|----------|--------|-----------|
| System Uptime | ≥99.5% | No single incident >15 min downtime |
| Checkout Success Rate | ≥92% | Transactions reaching payment gateway |
| Delivery SLA Achievement | ≥95% | On-time deliveries within SLA |
| Customer Satisfaction | ≥4.3/5 | CSAT survey of MRO users |
| Bug Regression | <5 critical bugs | After 1-week UAT period |
| Delivery Partner NPS | ≥7/10 | Feedback from test delivery partners |
| Merchant Feedback | Positive consensus | No major objections from top merchants |

**Decision Point**: Day 14 of Phase 1 pilot with internal team and select merchants.

---

## 13. Competitive Analysis

### Market Context

| Competitor | Multi-Restaurant Support | Notes |
|------------|-------------------------|-------|
| DoorDash | Yes (USD 0.99 convenience fee) | Leading implementation; strong conversion |
| Grab/GrabFood | Yes | Popular in Southeast Asia; competitive advantage |
| Uber Eats | No (as of Q1 2026) | Under development |
| Local Players (India) | Limited | Opportunity for market leadership |

### Zomato's Differentiation

1. **Logistics Excellence**: World-class delivery infrastructure
2. **Merchant Network**: Largest restaurant database
3. **Payment Integration**: Established payment partnerships
4. **User Base**: Highly engaged food delivery audience
5. **Brand Trust**: Strong brand equity in India and international markets

---

## 14. Glossary & Definitions

| Term | Definition |
|------|-----------|
| **Multi-Restaurant Order (MRO)** | Single transaction containing items from 2+ restaurants |
| **Consolidated Delivery** | Single delivery batch for items from multiple restaurants |
| **Delivery Batching** | Algorithmic grouping of nearby restaurants for consolidated delivery route |
| **Cart Persistence** | Ability to save and resume multi-restaurant cart across sessions |
| **Order Confirmation** | Post-payment acceptance of order by system and restaurants |
| **Multi-Restaurant Promotion** | Discount or offer spanning items from multiple participating restaurants |
| **Delivery Zone** | Geographic area serviced by specific delivery partner |

---

## 15. Appendices

### Appendix A: Customer Personas Impacted

1. **Social Orderer** (30% of users)
   - Orders with friends/family frequently
   - Wants diverse menu options
   - Price-sensitive
   - Pain: Multiple carts/payments

2. **Convenience Seeker** (25% of users)
   - Values time savings
   - Willing to pay for convenience
   - Orders during lunch/dinner hours
   - Pain: Fragmented experience

3. **Budget Optimizer** (25% of users)
   - Actively searches for deals
   - Combines coupons across restaurants
   - Wants consolidated delivery savings
   - Pain: Missed multi-restaurant discount opportunities

4. **Experiential Customer** (20% of users)
   - Tries new cuisines frequently
   - Values discovery and variety
   - High engagement with app
   - Pain: Cumbersome switching between restaurants

### Appendix B: KPI Dashboard Mockup

```
Multi-Restaurant Order Dashboard

┌─────────────────────────────────────────┐
│ Key Metrics (Last 7 Days)               │
├─────────────────────────────────────────┤
│ MRO Volume:           12,450 orders     │
│ Penetration:          18.5% of total    │
│ AOV (MRO):            ₹680 (+38% vs SR) │
│ Customer Satisfaction: 4.42/5.0         │
│ Delivery On-Time Rate: 94.2%            │
│ Avg Restaurants/Order: 1.87             │
├─────────────────────────────────────────┤
│ Restaurant Distribution (MRO Orders)    │
│ Pizza/Fast Food:      32%               │
│ Indian/Biryani:       28%               │
│ Cafe/Desserts:        18%               │
│ Chinese:              12%               │
│ Other:                10%               │
├─────────────────────────────────────────┤
│ Top Merchant Combinations               │
│ 1. Pizza Place + Cafe                   │
│ 2. Biryani + Dessert Shop               │
│ 3. Fast Food + Beverages                │
└─────────────────────────────────────────┘
```

### Appendix C: Rollout Strategy by Geography

**Phase 1 Markets (Tier 1 cities**: Bangalore, Delhi, Mumbai, Hyderabad
- Limited to 10% of eligible users
- Hand-selected delivery partner network
- Daily standups with local ops teams

**Phase 2 Markets (Tier 2 cities)**: Pune, Ahmedabad, Jaipur, Lucknow
- Rollout after Phase 1 success metrics validated
- 25% user penetration target

**Phase 3 Markets (Tier 3+ cities / International)**
- Full platform rollout
- Localized features based on regional preferences

---

## 16. Approvals & Sign-Off

| Role | Name | Date | Signature |
|------|------|------|-----------|
| Product Manager | TBD | — | — |
| Engineering Lead | TBD | — | — |
| Logistics Lead | TBD | — | — |
| Finance Lead | TBD | — | — |
| CMO/Growth Lead | TBD | — | — |

---

**Document Version Control:**
- v1.0 - Initial Draft (April 2026)
- [Future Updates TBD]

**Contact**: Product Management Team  
**Last Updated**: April 5, 2026
