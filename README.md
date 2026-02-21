# 🏺 Majesté: Luxury RTL E-Commerce Campaign
### High-Fidelity Arabic Architecture for Premium Brands

| Desktop Preview | Mobile Preview |
| :--- | :--- |
| ![Desktop View](preview.png) | ![Mobile View](preview-mobile.png) |

## 📖 Project Overview
Developing for the Middle Eastern luxury market presents a unique technical challenge: **Right-to-Left (RTL) directional stability.** Most email rendering engines, particularly legacy versions of Microsoft Outlook, often break or flip layouts when forced into RTL mode.

This repository features the **Majesté Campaign**, a production-ready editorial template engineered for premium brands. It solves the complexity of RTL alignment while maintaining a high-end, asymmetrical aesthetic. It demonstrates a mastery of hybrid-fluid architecture, ensuring that sophisticated multi-column layouts remain pixel-perfect from Apple Mail to the most restrictive desktop clients.

## 🛠️ Technical Implementation
To achieve enterprise-grade reliability in a Right-to-Left environment, I implemented the following engineering standards:

* **RTL Stabilization & Directional Overrides:** Implemented a multi-layered directional strategy using global `dir="rtl"` attributes paired with local MSO (Microsoft Office) overrides. This prevents "layout mirroring" bugs common in Outlook and ensures that Arabic typography and navigation menus maintain their intended flow.
* **VML Background Injection:** Utilized **Vector Markup Language (VML)** to render live, searchable Arabic text over high-resolution background images. This allows for a "text-over-image" editorial feel that remains fully accessible and crisp in Outlook Desktop, where standard CSS background properties often fail.
* **2x2 Quadrant Grid Engineering:** Designed a symmetrical 2-column product grid using mathematically precise ghost tables. Each product block is engineered to sit side-by-side on desktop while utilizing a specialized `.col-2-stack` class to trigger a seamless vertical collapse on mobile devices.
* **Dual-Script Typographic Harmony:** Integrated a high-contrast font stack utilizing **Cinzel** for Latin branding and **Noto Kufi Arabic** for core content. I implemented strict fallback stacks (`Tahoma, Arial, sans-serif`) to prevent "system-font jarring" in clients that do not support web-font injection.

## 🚀 Platform Integration
The architecture is optimized for high-volume delivery and is compatible with major enterprise ESPs and CRM systems, including:
* **Klaviyo** (Fully Liquid-ready for dynamic product loops)
* **Mailchimp**
* **HubSpot**
* **ActiveCampaign**

## 📂 Repository Structure
* `index.html`: The core production-ready RTL HTML code.
* `preview.png`: Visual representation of the desktop editorial layout.
* `preview-mobile.png`: Visual representation of the mobile-stacked layout.

## 🤝 Contact
**Salah Attar** *Email & Web Engineer* Focused on high-performance web architecture and cross-client rendering solutions.

[LinkedIn](https://www.linkedin.com/in/salahattar) | [Portfolio](salahattar.dev)
