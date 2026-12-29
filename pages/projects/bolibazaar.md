---
title: BoliBazaar — Real-Time Online Auction Platform
description: Real-time auction bidding engine with cron workers, Google OAuth, and atomic database updates.
date: 2026-07-01
---

## BoliBazaar — Real-Time Online Auction Platform

A high-concurrency real-time bidding platform designed for reliable auction lifecycles, automated winner determination, and fraud-resistant transactions.

- **Live Demo**: [boli-bazaar-pearl.vercel.app](https://boli-bazaar-pearl.vercel.app/)
- **Source Code**: [github.com/dSAxmonis/BoliBazaar](https://github.com/dSAxmonis/BoliBazaar)
- **Tech Stack**: Node.js, Express.js, Socket.io, MySQL, Redis, Google OAuth, Cron Workers

### Key Highlights & Engineering

- **Real-Time Bidding Engine**: Uses cron workers to automate 100+ live auction expiries, winner determination, and instant notification dispatches.
- **Secure REST APIs & Rate Limiting**: Built buyer/seller permission constraints, Google OAuth, and OTP verification protected by a 5-bid-per-10-second rate limit with 100% local cache fallback.
- **Race Condition Elimination**: Implemented atomic database updates to completely prevent concurrent bid collision during simultaneous high-velocity bid submissions.
