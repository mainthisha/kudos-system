# Kudos System Specification

## Overview
A simple internal web app that allows employees to give appreciation ("kudos") to colleagues.

---

## Functional Requirements

### User Stories
1. As a user, I can select another employee from a list
2. As a user, I can write a kudos message (max 500 characters)
3. As a user, I can submit kudos
4. As a user, I can view a public feed of recent kudos

### NEW (Your addition - IMPORTANT)
5. As an administrator, I can hide or delete inappropriate kudos messages

---

## Edge Cases
- Prevent spam submissions
- Block inappropriate content
- Avoid duplicate submissions

---

## Database Design

### Kudos Table
- id (primary key)
- sender_id
- receiver_id
- message
- created_at
- is_visible (BOOLEAN, default TRUE)  ✔ NEW FIELD
- moderated_by (nullable)
- moderated_at (nullable)
- moderation_reason (nullable)

---

## Security
- Authentication required for all users
- Only admins can moderate content
- Input sanitization for messages

---

## API Endpoints
- POST /kudos → create kudos
- GET /kudos → fetch feed
- DELETE /kudos/:id → admin delete
- PATCH /kudos/:id → hide/show kudos