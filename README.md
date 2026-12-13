# Escaner-MELI-Showcase
Offline-first React Native &amp; Google ML Kit logistics scanner for high-volume last-mile package sorting, synced via Cloud Firestore.
# Escáner MELI — Offline-First Logistics & Route Sorting Scanner

An Android mobile application built with **TypeScript**, **React Native**, and **Google ML Kit** to automate high-volume last-mile package classification by neighborhood (*colonia*) and assigned delivery driver, backed by **Firebase Cloud Firestore** for offline persistence and multi-device synchronization.

> **Note:** Source code is kept private as this software is actively deployed in production and structured for multi-agency commercial licensing. This repository documents the system architecture, engineering trade-offs, and product demo.

---

## 1. The Problem
Last-mile delivery agencies processing ~300+ daily packages face severe sorting bottlenecks during morning dispatch windows:
* **Manual bottleneck:** Reading printed shipping labels and cross-referencing neighborhoods against driver routes manually is slow and error-prone under time pressure.
* **Unreliable warehouse connectivity:** Cloud-dependent scanners stall whenever warehouse Wi-Fi or cellular reception drops.
* **Rigid routing:** Neighborhood-to-driver assignments change frequently and vary across different local agencies.

## 2. System Architecture

```text
[Camera Frame Stream]
        │
        ▼
┌───────────────────────────────┐
│   On-Device ML Pipeline       │
│  (Google ML Kit Vision)       │
│  ├─ Barcode / QR Extraction   │
│  └─ Label OCR (Address/Zone)  │
└───────────────┬───────────────┘
                │ (Deduplication & Fuzzy Zone Match)
                ▼
┌───────────────────────────────┐
│   Configurable Rules Engine   │
│  (Colonia ──► Driver Route)   │
└───────────────┬───────────────┘
                │
                ▼
┌───────────────────────────────┐
│   Cloud Firestore Sync Layer  │
│  ├─ Local Offline Cache       │
│  └─ Real-Time Multi-Device DB │
└───────────────────────────────┘
