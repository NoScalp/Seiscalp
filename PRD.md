# 📄 Product Requirements Document (PRD)

**Project Name:** OnChain Ticket (working title)
**Prepared for:** RevenueCat Shipathon 2025
**Version:** MVP v1.0

---

## 1. Overview

### 1.1 Background

The event ticketing industry is plagued by **scalpers, bots, and fraudulent reselling**, which distort the market and harm genuine attendees. Traditional centralized systems struggle to enforce **fair access**.

By leveraging **Sei Network (blockchain notarization)**, **RevenueCat (payments)**, and **device/IP-based proofing**, this app provides **tamper-resistant, non-transferable, on-chain tickets**.

### 1.2 Goals

* Prevent ticket scalping and bot abuse.
* Provide transparent proof of ticket authenticity.
* Ensure fair distribution of tickets for events.
* Create a seamless experience for both **users** and **organizers**.

### 1.3 Target Users

* **Attendees (Users):** Buy and use tickets fairly.
* **Organizers:** Create events, sell tickets, and scan QR codes for entry.
* **Blockchain Network (Sei):** Serves as a notarization and settlement layer.

---

## 2. Scope

### 2.1 In-Scope (MVP)

* Mobile application (React Native, Expo).
* User onboarding (login, device binding).
* Ticket purchasing flow via RevenueCat.
* On-chain notarization of ticket proof.
* QR code generation and scanning.
* IP validation (basic proxy/VPN detection).
* Organizer portal (event creation + scanning).

### 2.2 Out-of-Scope (Future)

* eKYC verification.
* Multi-chain support.
* Secondary ticket marketplace.
* Advanced fraud detection (ML).
* Seat selection, VIP tiers.

---

## 3. Business Model

* **Sei Account (Gas Sponsorship):** 0.05% per ticket.
* **App Revenue (Platform Fee):** 19.95% per ticket.
* **Organizer Revenue:** 80% per ticket.

---

## 4. Functional Requirements

### 4.1 User Role

* **Signup/Login**

  * Email or Google login.
  * Device ID bound at registration.

* **Browse Events**

  * View list of events with title, date, venue, price.

* **Event Detail**

  * Show event info (time, venue, availability).
  * Purchase ticket button (RevenueCat checkout).

* **Ticket Purchase Flow**

  * On payment success → backend validates device ID + IP.
  * Backend notarizes proof → Sei chain.
  * AWS SES sends email with QR code.

* **My Tickets**

  * List of purchased tickets.

* **Ticket Detail**

  * View QR code (bound to device).
  * View event details.

---

### 4.2 Organizer Role

* **Host Event**

  * Form: event name, date, time, venue, price, max tickets.
  * Backend → create event → Sei contract.

* **Scanner Page**

  * Scan QR code (ZXing/ML Kit).
  * Backend verifies proof on Sei chain.
  * Displays **Valid / Invalid** message.

---

## 5. Non-Functional Requirements

* **Security**

  * Tickets are **soulbound** (non-transferable).
  * Device + IP notarization prevents fraud.
  * QR codes encoded with cryptographic proof.

* **Performance**

  * Ticket verification in <2 seconds.
  * Sei proxy ensures fast on-chain calls.

* **Scalability**

  * Supabase + AWS SES handle 1,000+ concurrent purchases.

* **Reliability**

  * Proxy server retries failed Sei calls.
  * Tickets recoverable via email.

---

## 6. Tech Stack

* **Mobile:** React Native (Expo)
* **Payments:** RevenueCat (IAP)
* **Backend:** TypeScript (Node.js/Express)
* **Database:** Supabase (Postgres + Auth + Storage)
* **Notary Service:** Rust (SHA256 proof + Sei contract calls)
* **Smart Contract:** Solidity (Soulbound ERC721 on Sei EVM)
* **Email:** AWS SES
* **QR Code:** ZXing
* **Blockchain Infra:** Python (Sei Proxy + Pimlico Gas Sponsor)
* **IP Validation:** IPinfo

---

## 7. Data Model

### Users

```
userId (UUID)
email
deviceIdHash
revenueCatAppUserId
role (user/organizer)
createdAt
```

### Events

```
eventId (UUID)
name
dateTime
venue
price
organizerId
maxTickets
createdAt
```

### Tickets

```
ticketId (UUID)
eventId
userId
proofHash
deviceIdHash
status (active/used/expired)
createdAt
```

### Purchases

```
transactionId
userId
ticketId
ipAddress
ipValidationResult
createdAt
```

---

## 8. User Flows

### Purchase Flow (User)

1. Login → Browse Events → Select Event
2. Pay via RevenueCat → Webhook → Backend
3. Backend validates device ID + IP → Rust Notary → Sei
4. Proof stored on-chain → QR code generated → Email sent
5. Ticket appears in My Tickets

### Verification Flow (Organizer)

1. Scan QR code → Backend checks Sei proof
2. If valid → mark ticket as used (burn)
3. Display confirmation

---

## 9. Risks & Mitigation

* **VPN / Fake IP bypass** → Start with IPinfo, future upgrade to MaxMind.
* **Device spoofing** → Hash + salt device ID.
* **Gas costs** → Sponsor via Pimlico.
* **Email delays** → Ticket also retrievable in app.

---

## 10. Roadmap

* **MVP (Shipathon)** → Core ticketing + anti-scalping proof.
* **Phase 2** → eKYC, secondary marketplace, better IP intelligence.
* **Phase 3** → Seat management, multi-chain support, enterprise events.

---
