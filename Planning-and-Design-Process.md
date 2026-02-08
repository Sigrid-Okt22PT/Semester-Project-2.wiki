This page describes the **planning, brainstorming, and design process** for **Biddy**, developed as part of **Semester Project 2**.

---

## Initial Brainstorming

The project goal was to build a **browser-based auction website** based on the provided brief and user stories.

Early brainstorming focused on:
- A simple and intuitive auction flow
- Clear separation between guest and registered user features
- Usability over visual complexity
- Mobile-first and responsive layouts

Core user flow:
1. Browse listings  
2. View listing details  
3. Place bids (registered users)  
4. Manage own listings  

---

## Planning & Gantt Chart

A **Gantt chart** was created to plan the project timeline. 

<img width="1600" height="400" alt="ganttchart-semester-project-2" src="https://github.com/user-attachments/assets/ce638442-dbf9-4e0b-ae9f-ea3e498932c3" />

[Here is a link to the Github Project Board](https://github.com/users/Sigrid-Okt22PT/projects/3)
---

## Design Process

Initial designs were created in **Figma**, focusing on:
- Clear layout and visual hierarchy
- Reusable components (cards, buttons, forms)
- Readable typography and consistent spacing

The design aimed to be clean, modern, and easy to understand.

[Here is the link to the Figma Design file](https://www.figma.com/design/MwTi5bF6LF49Rs6P2bIw6S/Semester-Project-2?m=auto&t=XKpuztOU2gQp4gJM-1)

---

## Design Changes During Development

Several design changes were made during development due to:

### Tailwind CSS
- Utility-first styling encouraged simpler layouts
- Some design ideas were adapted to better match Tailwind’s grid and flex utilities
- Spacing and alignment were refined iteratively

### Improved User Experience
- Clearer buttons and actions
- Better mobile layouts
- Owner-only actions clearly separated
- Improved form feedback and error messages

Design decisions were continuously evaluated based on usability and clarity.

---

## Responsiveness & Accessibility

The design considers:
- Mobile-first layouts
- Keyboard-accessible actions
- Clear labels and readable text sizes
- Visual feedback for disabled or restricted actions

---

## Design & Testing

Design and testing were developed together:
- UI elements include stable `data-*` attributes for testing
- Layouts were adjusted to work reliably with Playwright tests
- Clear UI states for logged-in vs logged-out users

---

## Reflection

The final design is the result of:
- Initial planning and prototypes
- Iterative design improvements
- Technical constraints from Tailwind CSS
- Continuous focus on usability and accessibility

Adapting the design during development led to a more user-friendly and maintainable solution.
