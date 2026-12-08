# Mistakes log: what went wrong, and how it was caught

Built with Claude Code on 8 December 2026.

## 1. Most scholarship websites disagree with each other
- **What happened:** Searching for deadlines returned mostly blogs. Some gave dates that had already passed, some described the 2026 round as if it were 2027, and two sources gave different Chevening dates.
- **Fix:** Every item now shows how sure we are: Announced, Reported (verify), Expected (based on past years) or Not open yet, with a link to where the date came from and a separate link to the official page. Uncertain dates are labelled, never shown as fact.

## 2. Some official sites block robots
- **What happened:** Chevening, USEFP (Fulbright), Nestlé and China's scholarship site refused or timed out when checked automatically.
- **Decision:** I did not disguise the robot to get past them. Those items are marked "This site blocks robots, open the official link yourself" instead of pretending they were checked.

## 3. Wrong age rule for Türkiye Bursları
- **What happened:** A 21 year old undergraduate was shown as eligible. The rule for bachelor's applicants is under 21.
- **How it was caught:** Testing the page with a sample undergraduate profile.
- **Fix:** Age limits now depend on the degree you would apply for next (bachelor's under 21, master's under 30, PhD under 35).

## 4. Urgent deadlines were sorted below undated items
- **What happened:** Türkiye Bursları (74 days left) appeared below internships with no deadline, because "check one thing" items were sorted after "can apply" items.
- **Fix:** Everything you can apply for is now sorted together by deadline.

## 5. The robot claimed "no change since last week" on its very first run
- **What happened:** After the first weekly check, every card said "No change since last week", but there was no last week to compare with.
- **How it was caught:** Reading the live site right after the first run.
- **Fix:** Cards now just say when the robot opened the page, and only warn when it actually detects a change.

## Known limits
- The list is hand-checked, not scraped. New opportunities are added by updating opportunities.json.
- The robot detects that an official page changed, not what changed. A human still reads the new deadline.
- Eligibility checks cover the main rules (level, field, CGPA, age, work experience). Each programme has more conditions on its official page.
