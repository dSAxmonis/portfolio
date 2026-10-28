---
title: BoliBazaar — Real-Time Online Auction Platform
description: High-concurrency auction bidding engine with Socket.io, Google OAuth, and atomic database updates.
date: 2026-07-01
---

## BoliBazaar — Real-Time Online Auction Platform

A high-concurrency real-time bidding platform designed for reliable auction lifecycles, automated winner determination, and fraud-resistant transactions.

- **Live Demo**: [boli-bazaar-pearl.vercel.app](https://boli-bazaar-pearl.vercel.app/)
- **Source Code**: [github.com/dSAxmonis/BoliBazaar](https://github.com/dSAxmonis/BoliBazaar)
- **Tech Stack**: Socket.io, Node.js, Express.js, MongoDB, Redis, Google OAuth, Cron Workers

### Key Highlights & Engineering

- **Real-Time Bidding Engine**: Powered by Socket.io and background cron workers to coordinate 100+ concurrent live auction expiries, automated winner determination, and instant notification dispatches.
- **Secure REST APIs & Rate Limiting**: Built buyer/seller permission constraints, Google OAuth, and OTP verification protected by a 5-bid-per-10-second rate limit with 100% local cache fallback.
- **Race Condition Elimination**: Implemented atomic database updates to completely prevent concurrent bid collision during simultaneous high-velocity bid submissions.
