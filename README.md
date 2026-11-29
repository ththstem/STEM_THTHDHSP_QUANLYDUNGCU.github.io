<div align="center">

<img src="./STEM_THTHDHSP_LOGO.png" alt="STEM Club Logo" width="140">

# STEM Club · Equipment Inventory Management System

**Real-time equipment borrowing & return website for the STEM Club – Experimental High School HCMUE**

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Firebase](https://img.shields.io/badge/Firebase-Realtime_Database-FFCA28?style=flat-square&logo=firebase&logoColor=black)
![GitHub Pages](https://img.shields.io/badge/Deploy-GitHub_Pages-181717?style=flat-square&logo=github&logoColor=white)
![Built with Claude](https://img.shields.io/badge/AI--assisted-Claude-D97757?style=flat-square)

</div>

---

## Overview

This website helps the STEM Club manage all tools and equipment transparently. Members can browse inventory, submit borrowing requests, and track borrow/return history directly in the browser without logging in or installing extra software. Data is synced in **real time**, so every change appears immediately across all devices.

## Development Team

| Role | Member |
|---|---|
| **Website Founder** | Lai Lý Thủy Tiên |
| **Website Co-Founder** | Nguyễn Hà Phương |

## Features

- **Equipment Inventory:** displays items as cards with images, available stock count, and currently borrowed quantity.
- **Search and Filters:** search by name, and filter by *Available to borrow*, *Out of stock*, *Fixed / Non-circulating*, and *Under repair*.
- **Borrowing Form:** enter full name, class, quantity, purpose, borrow date, and expected return date. The system automatically checks remaining stock and date validity.
- **Borrow & Return Log:** full tracking table with *Borrowed / Returned* status, return notes and proof photos upon return, and automatic **Overdue** labels when past the due date.
- **Quick Stats:** total equipment types, currently borrowed quantity, and total original item count.
- **Vietnamese / English Bilingual Support:** switch languages with a single click.
- **Light / Dark Mode:** remembers the user's theme preference.
- **Responsive Design:** adapts cleanly to mobile phones, tablets, and desktops.
- **Brand Identity:** four-color bar and STEM logo glowing with club colors, aligned with the official website.

## Development Process

The website was built through an iterative **design → test → refine → verify** loop, with AI assistance during coding.

```mermaid
flowchart LR
    A[Wireframe & Design] --> B[Prompt]
    B --> C[Refine]
    C --> D[Prompt]
    D --> E[Test and fix bugs]
    E --> F[Finalize]
    E -. issues found .-> D
