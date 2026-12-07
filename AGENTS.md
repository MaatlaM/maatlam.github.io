# Personal website — instructions for the agent

## Reader
Primary reader: a recruiter for an analyst role at an international
organization (e.g. World Bank, UN, or a multinational company).
In the first five seconds they must see: my name, the work I want next,
how to contact me, and that I build analysis on real data, with links to the code.

## Rules for content
- Use the text in the Content section word for word. Do not shorten it, and do not add to it.
- Every Content section below must appear on the page, in the order given in Page order.
- Do not add any event, organization, project, number, skill, or description of me
  (e.g. "community organizer", "passionate") that is not in this file.
- If something seems missing, leave it out and tell me. Do not fill the gap.
- After every change, reply with:
  (1) each Content section and whether it is on the page;
  (2) any sentence on the page that does not come from this file;
  (3) any colour, font, or size in the code that differs from this file.

## Page order
1. Header (sticky)
2. Top section (plum band: photo, name, one line, About, contact links)
3. Projects
4. Background (Experience, Education, Leadership and recognition, Languages)
5. Contact (plum band)

## Content

### Header
- Name: Maatla Mothelesi (plain text in the header, not a heading)
- Links: Projects (#projects), Background (#background), Contact (#contact)

### Top section
- Name: Maatla Mothelesi (this is the page's only h1)
- One line: MBA candidate in Business Analytics and Machine Learning at Babson College
  (May 2027), looking for analyst roles at international organizations.
- About: Before business school, I worked in operations in Gaborone, Botswana: first as a
  loan officer and branch operations supervisor at a microfinance company serving
  government workers, then as practice manager at a law firm. I'm looking for analyst
  roles at global organizations, particularly work that affects emerging economies.
- Contact links, in one row below the About text: LinkedIn · Email
  (same addresses as the Contact section)
- Photo: photo.jpg in the repository root.
  Alt text: "Portrait of Maatla Mothelesi". If the file is not there, use no photo.

### Projects (id="projects")
For each: label (number and title), the Question as the headline, tools line,
What I built (bullets), the note where given, the link where given.

01. BabsonAI Labs — company database
   - Tools: SQL · DuckDB · Python
   - Question: A startup tracks its people, projects, tasks and spending in spreadsheets
     and chat threads. Who works on what, where does the money go, and who is overloaded?
   - What I built:
     • A relational database of five linked tables (people, projects, assignments, tasks,
       expenses), with keys and rules that reject bad rows
     • Eight SQL questions answered from it — for example, a project that had spent 205%
       of its budget and three people committed to more than 40 hours a week
     • A second, independent check on each answer
   - Note: BabsonAI Labs is a course scenario; the data is generated, not a real company's.
   - Link text: View the code
   - Link: https://github.com/MaatlaM/oim7510/tree/main/projects/db

02. The Shop's Week — weekly operations report
   - Tools: Python · web API
   - Question: What does an operations manager need to know about the last seven days of
     orders: volume, revenue, where orders ship, what sells, and what hasn't shipped yet?
   - What I built:
     • A report that pulls every order for the past seven days from a paginated web API
     • Revenue by country, the top five products and a list of unshipped orders
     • Built-in checks: orders collected must match the API's total, and revenue by
       country must add up to total revenue
   - Link text: View the code
   - Link: https://github.com/MaatlaM/oim7510/blob/main/projects/mp2/weekly-shop-report.py

03. Babson Consulting Experience — launch strategy for a nonprofit hub
   - Tools: Market research · Go-to-market strategy · KPI design
   - Dates: Jan–May 2026
   - Question: How should a Boston-area nonprofit launch a hub that offers business
     support and workspace to underserved entrepreneurs?
   - What I built:
     • A competitor map across workspace providers, networking platforms and
       accelerators that identified an open market position
     • An eight-channel acquisition strategy led by partner referrals, organising 10+
       partner organizations by strategic role
     • A five-dimension KPI framework tracking entrepreneurs from referral to 12-month
       business survival, presented to client leadership
   - Link: none (client work). Do not name the client.

### Background (id="background")
Four sub-headings (h3) inside this one section, in this order:

Experience
Each role is a separate entry: role, organisation line, then bullets.

- Role: Practice Manager
  Organisation line: Laurence Khupe Attorneys · Gaborone, Botswana · Dec 2023–Jul 2025
  • Built a central database of past Requests for Proposals and Expressions of Interest
    to speed up proposal preparation
  • Updated firm policies last revised in 2019 and drafted new Code of Conduct and
    Business Continuity Management policies
  • Standardised HR onboarding and staff performance-tracking procedures

- Role: Loans & Branch Operations Supervisor
  Organisation line: Akalo FinServices · Gaborone, Botswana · Mar 2023–Nov 2023
  • Built an Excel tracker that reconciled monthly loan repayments and flagged partial
    or missed payments for follow-up
  • Introduced standardised loan-processing templates to reduce onboarding
    documentation errors
  • Set branch procedures for loan approvals, document verification, dispute resolution
    and reporting for a 9-person team

- Role: Loan Officer
  Organisation line: Akalo FinServices · Gaborone, Botswana · Nov 2021–Feb 2023
  • Processed and managed loan portfolios in line with KYC requirements
  • Grew the client base through targeted community outreach
  • Designed the company logo and marketing materials

Education
- MBA, Business Analytics and Machine Learning (STEM) — Babson College · expected May 2027
- BA, Business, Entrepreneurship and Organizations — Brown University · 2022

Leadership and recognition
- Vice President, Black Graduate Club, Babson · Fall 2026–present
- Botswana Top Achiever Scholarship, Government of Botswana

Languages
- English (fluent), Setswana (fluent), French (limited working proficiency)

### Contact (id="contact")
- LinkedIn: https://www.linkedin.com/in/mmothelesi
- Email: mmothelesi1@babson.edu
- No phone number, no address, no résumé file.

## Design
Concept: a white page framed by two deep plum bands (top section and Contact).
White text on the bands, near-black text on white, one violet accent family.
Projects lead with their question. Modern, confident, no decoration beyond this.

### Layout
- Header: sticky at the top while scrolling, background #FFFFFF, 1px rule #E7E5EE along
  its bottom edge, 64px tall. Name on the left (18px, weight 600, #16141C); links on the
  right (16px, #5A3FC0). On a phone, the links sit below the name if they don't fit.
- Clicking a header link scrolls smoothly to the section, and the section heading is not
  hidden under the sticky header (use scroll-margin-top). If the visitor's device asks
  for reduced motion, jump without smooth scrolling.
- Top section: a full-width band, background #261B3A, 80px of space above and below the
  content (40px above and below on a phone). Content up to 1080px wide.
  On desktop: photo on the left (45% of the width); on the right, vertically centred:
  name, one line, About, contact links. 56px gap between photo and text.
  On a phone: photo first (full width, at most 320px tall, object-fit: cover, positioned
  at the top so the face stays in view), then the text, stacked.
- Photo: rectangular, no rounded corners, no border, no shadow.
- Projects: text no wider than 720px, centred within 1080px. 96px of space above the
  section. 64px between projects, separated by a 1px rule #E7E5EE.
  Each project in this order:
  1. Label: "01 — BabsonAI Labs — company database" in small text, weight 600, #5A3FC0
  2. The Question as the headline (h3)
  3. Tools line (and dates, if given) in small secondary text
  4. "What I built" label in small secondary text, then the bullets
  5. The note (if any) in small secondary text
  6. The link
- Background: content up to 960px wide, 96px of space above the section.
  On desktop, a two-column grid: the sub-headings (Experience, Education, Leadership
  and recognition, Languages) in a left column 200px wide; their content in the right
  column. 48px between each sub-heading row, separated by a 1px rule #E7E5EE.
  On a phone: one column, sub-heading above its content.
- Each Experience entry: role in weight 600; organisation line below it in small
  secondary text; then the bullets. 32px between entries.
- Bullets: small square markers in #5A3FC0, 8px between bullets.
- Section headings (h2) for Projects and Background: a short bar above each one, 32px
  wide and 3px tall, colour #5A3FC0, 12px of space between the bar and the heading.
- Contact: a full-width band, background #261B3A, 80px of space above and below the
  content, 96px of space above the band. A short lilac bar (#C4B5F4, 32px × 3px) above
  the heading "Contact" (h2, white), then LinkedIn and Email as large links (24px),
  one per line, white with an underline.

### Colour
On white:
- Page background: #FFFFFF
- Text: #16141C (near-black)
- Secondary text (labels, dates, tools, organisation lines, notes): #5E5B6A (cool grey)
- Accent: #5A3FC0 (violet) — used only for links, project labels, bullet markers,
  and the bar above section headings
- Rules: 1px #E7E5EE

On the plum bands:
- Band background: #261B3A (deep plum)
- Name, one line and headings: #FFFFFF
- About text: #D9D2E9 (soft lavender-grey)
- Links: #FFFFFF, underlined; underline colour #C4B5F4 (lilac)
- Accent bar on the Contact band: #C4B5F4

- No other colours.

### Font
- One font: Schibsted Grotesk, from Google Fonts, weights 400, 600 and 700 only.
  Fallback: system-ui, sans-serif.

### Sizes
- Name in the top band (h1): 52px (38px under 600px wide), weight 700,
  line-height 1.05, letter-spacing -0.02em
- One line in the top band: 22px (19px under 600px wide), weight 400, line-height 1.4
- About text: 18px, line-height 1.6
- Section headings (h2): 36px (30px under 600px wide), weight 700
- Project questions (h3): 24px (21px under 600px wide), weight 600, line-height 1.3
- Background sub-headings (h3) and role names: 18px, weight 600
- Body text and bullets: 18px, line-height 1.6
- Small text (labels, dates, tools, organisation lines, notes): 15px
- Header name: 18px, weight 600; header links: 16px
- Contact links: 24px
- Links: underlined; underline thicker on hover.

## Never use
- Gradients
- Emoji
- Boxes or cards, with or without shadows, around sections, projects or notes
- A centred slogan with buttons; buttons of any kind
- Skill bars, percentages of skill, or a skills list
- Words like "passionate", "results-driven", "innovative", "community builder"
- Animations or fade-in effects triggered by scrolling (smooth scrolling after a click is allowed)
- Rounded corners

## Technical rules
- One file, index.html, in the repository root. Plain HTML with CSS in a <style> tag.
  No frameworks, no build step, no JavaScript.
- Responsive: must read well on a phone (375px wide), with no sideways scrolling.
- Images: max-width 100%, height auto, so they never overflow on a phone.
- Headings: one h1 (my name in the top band), h2 for each section, h3 inside sections.