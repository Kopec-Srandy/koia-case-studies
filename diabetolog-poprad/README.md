# **Diabetológ Poprad**

## **Giving a Long-term Client Full Control of Their Clinic Website**

### **Overview**

Some client relationships last for years. This one is the longest.

MUDr. Viktor Hundža has trusted us with his diabetes clinic website in Poprad for a long time. When the previous application reached the end of its life, we rebuilt it from the ground up as a modern Next.js platform designed around how the clinic actually operates day to day.

The goal was not only a nicer public website. It was to remove the recurring friction of website maintenance: vacation notices, temporary banners, content updates, price changes, and the small operational tasks that used to require developer involvement every time something changed.

---

## **The Challenge**

Running a medical practice website involves more than publishing static pages.

Throughout the year, the clinic needs to:

* Announce vacation and extraordinary opening hours  
* Display temporary site-wide banners for patients  
* Keep services, prices, and team information up to date  
* Maintain booking and prescription links without breaking patient flows  
* Handle patient contact messages reliably

On the old setup, many of those changes were repetitive and dependent on someone technical. That slowed the clinic down and created unnecessary back-and-forth for simple operational updates.

The rebuild needed to preserve trust with patients, modernize the public experience, and hand day-to-day control back to the clinic team.

---

## **The Solution**

We delivered a complete public website and a custom administration system tailored to the clinic's workflow.

![Public homepage with vacation banner and booking CTAs](./case-study-assets/01-homepage-banner.png)

The public website includes:

* Clinic introduction and doctor profile  
* Services  
* Price list  
* Team  
* Organizational instructions and documents  
* Contact form with branded confirmation emails  
* Direct links to eČasenka booking and prescription requests  
* Optional Google reviews on the homepage

Behind the scenes, authorized staff can manage the content that changes most often without waiting on a developer.

![Admin settings for site banner and vacation mode](./case-study-assets/02-admin-banner.png)

The administration platform is built around clinic operations:

* Site-wide banners for vacation and special announcements, with live preview  
* Vacation / extraordinary mode notices next to opening hours  
* Editable opening hours  
* CMS modules for team, services, prices, instructions, patient links, and insurers  
* Role-based access for admins and editors  
* Branded transactional emails for patient contact submissions

When the clinic goes on vacation, staff can enable a banner, publish the notice, and keep the website accurate in minutes instead of opening a ticket.

![Services page managed through the clinic CMS](./case-study-assets/03-services-cms.png)

---

## **Engineering Approach**

This project was a deliberate remake of a long-running client application, not a greenfield experiment.

We carried forward the operational knowledge built over years of supporting the clinic and rebuilt the platform on a modern foundation:

* Clear separation between public content and administration  
* Supabase-backed CMS with role-based permissions  
* Live banner preview so staff can verify announcements before publishing  
* Resend-powered contact emails for patients and the clinic  
* Cloudflare Turnstile protection on login and contact flows  
* Optional Google Places integration for homepage reviews

The result is software that matches the clinic's real calendar: quiet periods, vacation weeks, sudden announcements, and routine content updates.

---

## **Technology Stack**

* Next.js  
* TypeScript  
* Supabase  
* PostgreSQL  
* Resend  
* Cloudflare Turnstile  
* Google Places API  
* Role-Based Access Control

---

## **Results**

The clinic now has a modern patient-facing website and an administration system that absorbs the boring, repetitive work of keeping that website accurate.

Vacation banners, extraordinary notices, services, prices, and team updates can be handled directly by staff. Patient inquiries still arrive through a branded contact flow, while booking and prescription requests remain one click away via eČasenka.

For a long-term client relationship, that kind of independence matters as much as the redesign itself.

---

## **Why This Project Matters**

This project is a reminder that the best client work is often invisible when it works well.

Patients see a calm, trustworthy clinic website. The doctor and staff see fewer interruptions, fewer manual website tasks, and a system that adapts when the practice schedule changes.

**Good software does not just look modern. It gives long-term clients back their time.**
