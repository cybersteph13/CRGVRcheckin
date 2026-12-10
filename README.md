# CRGVR+ — BHI 503 Final Project

Stephanie Rivera, SUNY Oswego, BHI 503 (eHealth Systems). Professor Xiaoliang Wang, December 2026.

## Links

- WordPress site: https://crgvrplus.wordpress.com/
- Mood check-in (GitHub Pages): https://cybersteph13.github.io/CRGVRcheckin/
- GitHub repo: https://github.com/cybersteph13/CRGVRcheckin

## What it is

CRGVR+ is a website for families facing one of the hardest decisions in caregiving: moving a loved one with dementia into a nursing home. It brings stage-based information, peer support, and a quick mood check-in together in one place. Everything here is educational only. It is not medical advice.

The name is the word caregiver with the vowels taken out — CRGVR — plus a plus sign, because no caregiver should have to do this alone.

I have worked in long-term care as a therapeutic recreation specialist for almost 10 years. I have watched families arrive at admission feeling guilty, exhausted, and alone. They need information about their loved one's care, and they need emotional support for themselves. I built this site for both.

## The WordPress site

I built the main site on WordPress.com, free plan, using the Assembler theme. It has five pages — Home, About, Blog, Community, Resources — and two blog posts. I built the pages with WordPress blocks: headings, paragraphs, images, buttons, and navigation. The site also uses Jetpack for subscriptions and comments. Blog posts use text and Pexels photos with credit. The Resources page links to Medicare Care Compare, the National Institute on Aging, and the Alzheimer's Association.
- **Theme:** Assembler (WordPress.com block theme), customized in the Site Editor
- **Blocks:** Heading, Paragraph, Image, Buttons, Navigation, and (in the theme's header and footer) Group, Columns, Spacer, and Site Title
- **Plugins:** None on the live site. The WordPress.com free plan does not allow plugins. I tested the WP Accessibility plugin in WordPress Playground (Lab 6) and planned to use it for a text-size and high-contrast toolbar; instead, I added A+ / A− text-size buttons to the check-in page with JavaScript.
- **Built-in features:** Jetpack (subscriptions and comments), included with WordPress.com
- **Development tools:** GitHub and GitHub Pages (hosting the check-in page), the GitHub web editor, Figma (sitemap and wireframes), WordPress Playground (plugin testing), and Claude, an AI tool (help writing parts of the check-in code and the breathing exercise)
- **Languages:** HTML, CSS, and JavaScript

## The mood check-in

The check-in is one file, `index.html`, made with HTML, CSS, and JavaScript and published through GitHub Pages. It asks how you feel today — Steady, Tired, Overwhelmed, Sad, Guilty, or Anxious — and lets you add anything else that is true, like a rough night or money worries. Then it gives you a kind message, one small thing to try, and a one-minute breathing pause. If the day is heavy, it also shows support lines, including the Alzheimer's Association 24/7 Helpline and 988. You can download or copy your check-in, or start over. Nothing is saved or sent anywhere. Everything runs in your browser.

I also added A+ and A- buttons so you can change the text size right on the page. The page works with a keyboard, labels things for screen readers, and turns the breathing animation off if you prefer reduced motion.

## How the two parts connect

The WordPress header has a "Mood Check-in" button, so it shows up on every page, and there is a second one on the homepage. Both go to the check-in page. The check-in page has a "Back to CRGVR+" button and a footer link to get back to the WordPress site.

## How to view it

There is nothing to install. To see the live site, go to the links above. To look at the file itself, open `index.html` in any browser. It works offline except for the Google Fonts, which fall back to system fonts.

I published it through GitHub Pages: public repo `CRGVRcheckin`, `index.html` at the root of the main branch, Pages set to deploy from main. It is live at the GitHub Pages link above.

## What is in this submission

- `index.html` — the mood check-in page
- `README.md` — this file
- WordPress content export 
- The demo video, Final Project Report, and Slides are submitted separately in Brightspace.
