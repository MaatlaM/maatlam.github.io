# Personal website — instructions for the agent

## Reader
Primary reader: a recruiter for an analyst role at an international
organization (e.g. World Bank, UN, or a multinational company).
In the first five seconds they must see: my name, the work I want next,
and that I build analysis on real data, with links to the code.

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
1. Header
2. Top section (photo, one line, About)
3. Projects
4. Experience
5. Education
6. Leadership and recognition
7. Languages
8. Contact

## Content

### Header
- Name: Maatla Mothelesi
- Links: Projects (#projects), Experience (#experience), Contact (#contact)

### Top section
- One line: MBA candidate in Business Analytics and Machine Learning at Babson College
  (May 2027), looking for analyst roles at international organizations.
- Photo: photo.jpg in the repository root.
  Alt text: "Portrait of Maatla Mothelesi". If the file is not there, use no photo.

### About
I'm an MBA candidate at Babson College concentrating in Business Analytics and Machine
Learning. Before business school, I worked in operations in Gaborone, Botswana: first as a
loan officer and branch operations supervisor at a microfinance company serving
government workers, then as practice manager at a law firm. I'm looking for analyst roles
at global organizations, particularly work that affects emerging economies.

### Projects (id="projects")
For each: the title, the Question, What I built, the note where given, the link where given.

1. BabsonAI Labs — company database (SQL, DuckDB, Python)
   - Question: A startup tracks its people, projects, tasks and spending in spreadsheets
     and chat threads. Who works on what, where does the money go, and who is overloaded?
   - What I built: A relational database of five linked tables (people, projects,
     assignments, tasks, expenses) with keys and rules that reject bad rows, plus eight
     SQL questions answered from it — for example, finding a project that had spent 205%
     of its budget and three people committed to more than 40 hours a week. Each answer
     is checked a second way.
   - Note: BabsonAI Labs is a course scenario; the data is generated, not a real company's.
   - Link text: View the code
   - Link: https://github.com/MaatlaM/oim7510/tree/main/projects/db

2. The Shop's Week — weekly operations report (Python, web API)
   - Question: What does an operations manager need to know about the last seven days of
     orders: volume, revenue, where orders ship, what sells, and what hasn't shipped yet?
   - What I built: A report that pulls every order for the past seven days from a
     paginated web API, calculates revenue by country, the top five products and unshipped
     orders, and checks itself: the orders collected must match the API's total, and
     revenue by country must add up to total revenue.
   - Link text: View the code
   - Link: https://github.com/MaatlaM/oim7510/blob/main/projects/mp2/weekly-shop-report.py

3. Babson Consulting Experience — launch strategy for a nonprofit hub (Jan–May 2026)
   - Question: How should a Boston-area nonprofit launch a hub that offers business
     support and workspace to underserved entrepreneurs?
   - What I built: A competitor map across workspace providers, networking platforms and
     accelerators that identified an open market position; an eight-channel acquisition
     strategy led by partner referrals (10+ partner organizations); and a five-dimension
     KPI framework tracking entrepreneurs from referral to 12-month business survival.
     Presented to client leadership.
   - Link: none (client work). Do not name the client.

### Experience (id="experience")
- Practice Manager, Laurence Khupe Attorneys, Gaborone, Botswana (Dec 2023–Jul 2025):
  built a central database of past proposals (RFPs and EOIs) to speed up proposal
  preparation; rewrote firm policies and employment contracts.
- Loans & Branch Operations Supervisor, previously Loan Officer, Akalo FinServices,
  Gaborone, Botswana (Nov 2021–Nov 2023): built an Excel tracker that reconciled monthly
  loan repayments and flagged missed payments; set branch procedures for a 9-person team.

### Education
- MBA, Business Analytics and Machine Learning (STEM), Babson College (expected May 2027)
- BA, Business, Entrepreneurship and Organizations, Brown University (2022)

### Leadership and recognition
- Vice President, Black Graduate Club, Babson (Fall 2026–present)
- Botswana Top Achiever Scholarship, Government of Botswana

### Languages
English (fluent), Setswana (fluent), French (limited working proficiency)

### Contact (id="contact")
- LinkedIn: https://www.linkedin.com/in/mmothelesi
- Email: mmothelesi1@babson.edu
- No phone number, no address, no résumé file.

## Design
Reference: James Hoffmann and Jen Carrington sites — editorial, image beside text,
lots of white space. Clean and polished, not decorative.
Chosen version: v1 (photo left, text right). Earlier drafts v1–v3 are in the commit history.

### Layout
- Header: my name on the left; links to Projects, Experience, Contact on the right.
  On a phone, the links sit below the name.
- Top section on desktop: photo on the left (45% of the width), the one line and the full
  About paragraph on the right. On a phone: photo first, then text, stacked.
- Top section may be up to 1080px wide; everything below stays at 720px.
- Photo: rectangular, no rounded corners, no border, no shadow.
- Below the top: one column, left-aligned, max 720px text width, 64px between sections.
  Sections separated by space or a thin rule, never boxes.
- Each project: title, then Question and What I built as short labelled paragraphs,
  then the note (if any), then the link. Labels ("Question", "What I built") in small
  text, secondary colour.

### Colour
- Background: #FAF8F4 (warm off-white)
- Text: #1C1C1E (near-black)
- Secondary text (dates, labels, notes): #5C5C63 (warm grey)
- Accent, used only for links: #2B3A8C (deep indigo)
- Thin rules: 1px #E3DED5
- No other colours.

### Font
- One font: Source Serif 4, from Google Fonts, weights 400 and 600 only.
  Fallback: Georgia, serif.

### Sizes
- Name: 44px (36px on screens under 600px wide), weight 600
- Section headings: 24px, weight 600
- Project titles: 20px, weight 600
- Body text: 18px, line-height 1.6
- Small text (dates, labels, notes): 15px
- Links: accent colour, underlined; underline thicker on hover.

## Never use
- Gradients
- Emoji
- Boxes or cards, with or without shadows, around sections or notes
- A centred slogan with buttons
- Skill bars, percentages of skill, or a skills list
- Words like "passionate", "results-driven", "innovative", "community builder"
- Animations or effects that move on scroll

## Technical rules
- One file, index.html, in the repository root. Plain HTML with CSS in a <style> tag.
  No frameworks, no build step.
- Responsive: must read well on a phone (375px wide), with no sideways scrolling.
- Images: max-width 100%, height auto, so they never overflow on a phone.