
PROJECT 2: ACCESSIBILITY CHECKLIST & AUDIT

*App Audited:* PayWise - Fintech App for Easy Payments & Saving
*Role:* UX Design Intern
*Standard Used:* WCAG 2.1 AA - Web Content Accessibility Guidelines
*Tools Used:* Figma, Google Chrome, Keyboard Test, TalkBack (Android Screen Reader), Colour Contrast Checker

 PROBLEM STATEMENT

PayWise was designed only for young, tech-savvy users with good eyesight and fast phones.

But real users are different:
- Sunita (38, Kirana Owner) cannot read small English text
- An elderly user cannot tap a 28px button
- A blind user cannot use the app at all because there is no screen reader support
- A deaf user misses payment confirmation because it was only a beep sound

*Question:* Is PayWise usable for EVERYONE, or only for SOMEONE?

If an app is not accessible, it is not just bad design - it loses 15% of users who have some disability, and it fails WCAG legal standards.

 OBJECTIVE

To create an Accessibility Checklist for PayWise and audit the app against WCAG 2.1 AA, find failures, fix them, and make PayWise usable for Visual, Motor, Hearing, and Cognitive disabilities.

 WHAT IS ACCESSIBILITY IN UX?

> *Accessibility means designing a product so that people with disabilities can use it equally - without help.*

It is based on 4 principles of WCAG - *POUR:*

*1. Perceivable:* User can see/hear the content. Example: Text contrast, Alt text, Captions.
*2. Operable:* User can operate it. Example: Keyboard navigation, Big touch targets, No time limit.
*3. Understandable:* User can understand it. Example: Simple language, Clear error messages.
*4. Robust:* Works with assistive tech. Example: Works with TalkBack, Screen Reader, Voice Control.

 RESEARCH METHOD

*Step 1: Created 24-Point Checklist*
We divided accessibility into 6 categories:
Category	Checks	What it covers
Visual	4	Contrast, Colour, Zoom, Alt Text
Motor	4	Touch target, Time limit, Swipe, Spacing
Hearing	3	Sound alerts, Captions, Voice + Text
Cognitive	5	Simple language, Errors, Flashing, Consistency, Undo
Keyboard	4	Tab navigation, Focus, Screen Reader order, Labels
Content	4	Language toggle, Headings, Links, Dark Mode
**Total**	**24**	
*Step 2: Manual Audit*
We tested PayWise on:
- Mobile with 200% font size
- Keyboard only - Tab through full payment flow
- TalkBack ON - Closed eyes and tried to pay ₹10
- Low brightness + Sunlight - Checked contrast

*Step 3: Scoring*
Each check = Pass / Fail. Score = Passed / 24 x 100.
Grade: 90%+ = A, 70%+ = B, 50%+ = C, Below 50% = F.

 KEY FINDINGS - BEFORE FIX

*Score: 9/24 Passed = 37% - Grade F*

Top 5 Failures Found:

*1. Contrast Fail - Visual*
Cashback text in light grey on white = 2.1:1 contrast. WCAG needs 4.5:1. Low vision users cannot read it.
*Fix:* Changed to dark grey #333 = 7.2:1

*2. Small Touch Target - Motor*
Pay button was only 28px. WCAG needs minimum 44x44px. Sunita (Persona 3) kept tapping Cancel by mistake.
*Fix:* Increased to 56px + 12px spacing.

*3. No Alt Text - Visual / Screen Reader*
QR Code image had alt="image123". TalkBack read "image123" - blind user had no idea what it was.
*Fix:* Changed to alt="QR Code for payment"

*4. Sound-Only Alert - Hearing*
Payment success was only a beep. Deaf user got no confirmation.
*Fix:* Added Visual Tick + Vibration + Big Text "₹500 Received"

*5. Complex Language - Cognitive*
Button said "Initiate P2P Transaction". Users did not understand.
*Fix:* Changed to "Send Money"

6. AFTER FIX

Score: 22/24 Passed = 92% - Grade A

Remaining 2 pending: Full Dark Mode contrast check + Complete Telugu captions for all videos - kept for next sprint.

7. DESIGN IMPLICATIONS

For Priya (Student): Big buttons help her when she is in a moving bus. Captions help her when she is in a noisy classroom.
For Rahul (Professional): Keyboard navigation helps him work fast on laptop. Clear error messages save his time.
For Sunita (Shop Owner): Large font, Telugu language, Voice + Text confirmation makes her confident to accept payments.

> Lesson: Accessibility is not for disabled users only. It helps EVERYONE. This is called Curb-Cut Effect.

 CONCLUSION

This project taught me that Good UX = Inclusive UX.

Before this project, I thought accessibility meant "add one feature for blind users." Now I know it means checking contrast, touch size, language, keyboard, captions - in every screen.

PayWise went from 37% to 92% not by redesigning the whole app, but by fixing small details that matter a lot.
