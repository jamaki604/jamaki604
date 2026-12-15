# Jacob King

**Software engineer · Full-stack and mobile** &nbsp; / &nbsp; [Portfolio](https://jacobmking.dev/) · [Résumé (PDF)](https://jacobmking.dev/Software%20Engineer%20Resume.pdf) · [LinkedIn](https://www.linkedin.com/in/jacobmking/)

I build and run [GUNDEX](https://gundex.io/) for trading card collectors. At Clean Stream, I’m connecting a mobile app to laundromat equipment.

I’m a U.S. Navy veteran with a B.S. in Computer Science from Ball State University. I’m looking for a long-term engineering role as an individual contributor. I especially enjoy reproducing bugs with users, writing regression tests, and learning from teammates in code review.

## Selected engineering projects

<a href="https://jacobmking.dev/case-studies/gundex/"><img src="images/gundex.jpg" width="49%" alt="GUNDEX case study — mobile and web collection management"></a>
<a href="https://jacobmking.dev/case-studies/clean-stream/"><img src="images/clean-stream.jpg" width="49%" alt="Clean Stream case study — customer app, staff portal and connected washers"></a>

### GUNDEX · In production

GUNDEX reached **4,500+ registered accounts across 75 countries and regions** in its first year. I built the iOS and Android apps in **Flutter** and the web app in **Next.js and TypeScript**.

- **Scanning a stack.** I built an OCR scanner that reads card numbers. When two prints share a number and the artwork is unclear, the app sets that scan aside for review so the collector can finish the stack.
- **Editing across devices.** I used optimistic concurrency control to keep a stale browser tab from overwriting a trade recorded on a phone. My integration tests cover conflicting edits and lost responses.
- **Completing a deck.** My deck comparison tool sends only the cards a player is missing to TCGplayer. Impact attributed **$51,900+ in merchant sales** to GUNDEX referrals over 229 reported days through December 6, 2026.

[Try the scanner and conflicting edit examples →](https://jacobmking.dev/case-studies/gundex/)

### Clean Stream Laundry Solutions · In development

I led a five-person team for nine months as we built a **Flutter** customer app and a **React and TypeScript** portal for staff. I negotiated the integration scope with Nayax and connected Stripe checkout to a Supabase loyalty wallet. I’m now finishing development independently.

**What if the customer pays but the washer never starts?** I track payment and machine status separately. The app checks washer availability before checkout and waits for a start confirmation after payment. Customers can request a refund against a specific charge. I’m currently testing how the app handles a failed start.

[Walk through the payment and machine states →](https://jacobmking.dev/case-studies/clean-stream/)

### [Jacob King Photography & Cinema](https://jacobmking.com/) · In production

I built a gallery for 169 of my photographs. To preserve the framing and sequence on smaller screens, I used **dynamic programming in JavaScript** to choose row breaks for each series. The algorithm weighs how each break affects the remaining rows.

Visitors can start a booking inquiry from any photo. A **Cloudflare Worker** checks the photo ID against the catalog and includes a link to that exact shot in the email.

[Compare wide and phone layouts →](https://jacobmking.dev/#photography) · [Browse the live gallery →](https://jacobmking.com/places/)

## Code you can explore

| Project | Where to start |
| --- | --- |
| [Engineering portfolio](https://github.com/jamaki604/jamaki604.github.io) | [Interactive case studies](https://github.com/jamaki604/jamaki604.github.io/tree/main/case-studies) built with HTML, CSS and JavaScript |
| [UI Web Builder](https://github.com/jamaki604/landing-page) | [How the Next.js viewer renders saved layouts](https://github.com/jamaki604/landing-page/blob/master/app/%5BpageTitle%5D/page.tsx) with reusable React components |
| [ACM Ethics](https://github.com/jamaki604/acm-ethics-app) | [Navigation between chapters and sections](https://github.com/jamaki604/acm-ethics-app/blob/main/app/src/main/java/com/example/acmethicsapp/AppNavigation.kt) in Kotlin and Jetpack Compose |
| [Spotify search](https://github.com/jamaki604/media_recommender) | [Filtering seven types of search results](https://github.com/jamaki604/media_recommender/blob/master/lib/Pages/home_page.dart) in a team-built Flutter app |
