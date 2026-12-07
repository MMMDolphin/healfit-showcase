# Heal Fit (therapeutic exercise platform: website, iPhone and Android app, bookings)

Сайт, приложение и система за записване за студио по лечебна гимнастика.

Heal Fit is a therapeutic exercise studio in Sofia that trains people in the studio and by video at home. Workouts used to go out as unlisted YouTube links and studio bookings were handled by phone. We built one place for everything: the healfit.bg website, an iPhone and Android app, and a management system the instructor runs from her own phone.

**Live:** https://healfit.bg · **Case study:** https://saitami.bg/en/heal-fit-therapeutic-fitness-app · **App Store:** https://apps.apple.com/bg/app/heal-fit/id6775526464

![Heal Fit home page](screenshots/home.webp)

## What it does for the client

- **A paid video library.** 195 video workouts in four series: an introduction for beginners, "A Dose of Health" 30-minute workouts, 60-minute advanced workouts, and a series for the cervical spine. Each person sees their progress in every series. Video plays at a quality suited to the connection and opens only through a short-lived link.
- **Studio sessions in a calendar.** The weekly schedule sits on top and each day shows its sessions and free spots. People book with their profile; a full group takes no more bookings. Recurring sessions are created automatically.
- **Simple pricing and card payment.** A slider picks the number of online workouts or studio visits; the total shows in euro and Bulgarian lev with the price per workout. Payment goes through Stripe and the workouts unlock at once.
- **No developer needed day to day.** The instructor adds and cancels sessions, books people by name and phone, changes prices and uploads new videos herself; the system prepares each video for phone, tablet and computer.
- **Ready for the accountant.** The admin panel gives a monthly Excel report and a Stripe statement with fees and transfers to the bank.
- **Found on Google.** Separate pages for every program, service and city, 320 URLs in the sitemap.

## Key features

- 195 video workouts in four series, with progress per series
- Adaptive video quality, played through a short-lived link, downloadable in the app for offline workouts
- Weekly schedule and calendar with available spots
- Booking from the website or the app, with capacity per session
- Package slider with prices in euro and Bulgarian lev
- Card payments through Stripe, workouts unlocked immediately
- Session, booking and price management from a phone
- Video upload from the website with automatic preparation for every device
- Monthly Excel report and Stripe statement for the accountant
- Passwordless sign-in with an email code, Google or Apple

## Architecture

```mermaid
flowchart LR
  web["Website healfit.bg"] --> api["Next.js backend"]
  mobile["iPhone and Android app"] --> api
  admin["Instructor admin on phone"] --> api
  api --> db[("PostgreSQL")]
  api --> stripe["Stripe card payments"]
  admin --> upload["Video upload"]
  upload --> storage["Cloudflare R2 storage"]
  storage --> hls["HLS adaptive video"]
  hls --> web
  hls --> mobile
  api --> reports["Excel report and Stripe statement"]
```

## Stack

- **Web and backend:** Next.js, PostgreSQL, Drizzle ORM
- **Mobile:** React Native, Expo (iPhone and Android)
- **Payments:** Stripe
- **Video:** Cloudflare R2 storage, HLS adaptive streaming

## Screenshots

![Live session schedule and calendar](screenshots/live-schedule-calendar.webp)
The weekly schedule and calendar for live sessions, with the sessions on the selected day.

![Online library series](screenshots/video-library-series.webp)
The online library: the four series and progress in each one.

![Package slider and price](screenshots/package-slider-pricing.webp)
An online workout package picked with a slider: price in euro and Bulgarian lev, plus the price per workout.

![Free first workout](screenshots/free-first-workout.webp)
The first workout is free, with an account and no card required.

<img src="screenshots/mobile-calendar.webp" alt="Session calendar on mobile" width="300">

The session calendar and the day's session on a phone.

## About

Built and run by [Saitami.bg](https://saitami.bg), custom software from Sofia, Bulgaria. The source code is the client's property and lives in a private repository; this page shows the product.

More of our work: [saitami.bg/en/portfolio](https://saitami.bg/en/portfolio)
