# 1. Tell me about yourself

> Hi, I’m Ramya. I’m a Senior Frontend Engineer with over 10 years of experience building scalable, secure, high-performing web applications using React, TypeScript, modern JavaScript and other frontend frameworks.

> Throughout my career, I've worked for IBM, Siemens, Oracle, and currently at Ameriprise and my focus has been on transforming complex business challenges into fast, secure, and accessible user experiences.

> Currently, I work for Ameriprise DX team  as a consultant, where I work on revamping [Ameriprise.com](http://ameriprise.com/) and microsites using React, TypeScript, and Bloomreach CMS. A big part of my role has been improving application performance, security, and accessibility. I’ve worked on reducing our bundle size by 37%, improving Lighthouse scores from 35 to 75, and ensuring we meet security standards like CSP, Veracode compliance, and accessibility guidelines.

> Before Ameriprise, I worked at Oracle as a Senior Member Technical Staff, where I worked on the Oracle JET. Oracle JET is a modular toolkit ( hybrid framework & library collection ) using technologies like Preact and javascript. My work involved building multiple reusable components used by various teams across Oracle. I  also acted as the SPOC for the team, focusing on areas like XSS prevention, CSP implementation, and running Fortify security scans & fixing the issues every release. I also worked on PWA( progressive web app) features to support offline capabilities.

> Before Oracle, I worked at Siemens, where I worked in IPORT which is a employee asset allocation, organzation tool, focused on modernizing the legacy applications using JavaScript and Angular. At IBM, I worked for Watson chat help Desk where I built a real-time Node.js dashboard to track Watson API health and worked on internationalization.

> I’ve always enjoyed solving challenging frontend problems, especially around performance, scalability, security, and user experience. That’s one of the reasons I’m excited about this opportunity.

## AMP perf improvement
> 1. vendor.js size improved from 889KB to 525KB ( 279KB -> 165KB after compression ) - 40% size reduction
> 1. page-shell.css improved from 645KB to 337KB ( 106KB -> 46KB after compression ) - 56% size reduction
> 1. page-shell.js improved  ( 32KB -> 21KB after compression ) - 33% size reduction

> ### Even if we reduce 1KB to the bundle size, considering the 2 million new visitors per month, 
> ### 1KB * 2,000,000 visitors = 1.91GB ( 2GB )
> ### the total bandwidth usage reduction for 2 million visitors for 1 single file would be around 2GB

## Performance story
> * We noticed our vendor.js bundle had grown significantly. since this file was loaded by virtually every page, even small increases affected all users. I worked to analyze the bundle composition using webpack bundle analyzer and identified several optimization opportunities.
> * The first improveemnt was optimizing imports, we found some libraries were importing entire packages when only small portion was needed. That reduced the vendor.js by roughly 5%
> * Next, moved the audio and video functionality to separate chunk using code splitting since not everyone needed that, that reduced the bundle size even further.
> * Also removed legacy jQuery dependency that was no longer required after modernizing several components. That alone reduced vendor.js by over 12%
> * Another major optimization was replacing broad core-js imports with targeted polyfills so we only shipped browser support that we actually needed. That provided another 13% reduction. 
> * Across several releases we reduced vendor.js from approximately 889KB to 525KB uncompressed which was 41% reduction overall. 
> * Because the application receives millions of visitors, even a few KB saved per request translates into substantial bandwidth savings and improved load times for customers.
## Why CISCO

> 1. There are three reasons.

> 1. First, Cisco builds products that operate at massive enterprise scale, and I enjoy solving engineering challenges in that environment.

> 1. Second, Cisco has a strong engineering culture focused on quality, security, and innovation, which aligns closely with the kind of work I've been doing around performance, accessibility, and frontend architecture.

> 1. Finally, I see this as an opportunity to work on products that have a global impact while continuing to grow technically and collaborate with highly experienced engineers.

## Why are you leaving Ameriprise?

> 1. I've learned a great deal at Ameriprise and have had opportunities to work on performance optimization, accessibility, frontend security, and large React applications.

> 1. At this point I'm looking for new technical challenges where I can contribute to products at even larger scale and continue growing as a frontend engineering leader.

## What are you looking for?
> 1. I'm looking for a role where I can work on complex frontend engineering problems, contribute to architecture decisions, collaborate with strong engineering teams, and continue growing as a technical leader while building products that have meaningful impact.

## Tell me about a difficult challenge.

### HAL API, RESOURCE API

> 1. HAL API - only provides document props
> 1. Resource API provides both but is primarily intended for React SDK - requires significant transformation a nd conventions on our side, we've already standardized on freemarker, introducing it now would introduce redundant API calss, JSON parsing, and duplicating what we already have - increasing the complexity. In future if we plan to move to bloomreach SPA resourceAPI would e the right fit

### Use the STAR framework.

> ### Situation

> 1. One of our applications had very poor performance.

> ### Task

> 1. Improve user experience without changing business functionality.

> ### Action

> 1. Profiled the application, identified bottlenecks, introduced lazy loading, optimized rendering, reduced bundle size, removed unnecessary JavaScript, and collaborated with backend engineers to optimize API usage.

> ### Result

> 1. Improved Lighthouse performance from approximately 30 to 75 while also improving user experience.
# 2. Are you authorized to work in the US?
> Yes, I'm currently authorized to work in the U.S. on an H-1B visa. I'm in my third year

 ## If they ask "When does your current H-1B expire?"
> My employer has already filed my extension, so it's currently being processed.

# 3. Do you require sponsorship now or in the future?
> Yes. I'll require continued H-1B sponsorship for future employment.

# 4. What's your current location?
> I'm currently based in Minneapolis, Minnesota.

# 5. Are you open to relocation?
> Yes. I noticed this role is based in San Jose, and I'm open to relocating if I'm selected for the position.

# 6. Salary expectations
> I'm looking for a competitive offer that's aligned with the role, my experience, location and Cisco's compensation structure, I'd expect something toward the upper half of the posted range, but I'm open to discussing it further.

# 7. Notice period
> After the H-1B transfer is approved, I'll need about two weeks to complete my notice period

# 8. Interview availability
> I'm fairly flexible this week and next.

# 9. Remote or hybrid
> I'm flexible and happy to work according to the team's expectations. In my current role, I work from the office three days a week, so I'm comfortable with a hybrid setup.

# 10. Questions You Should Ask the Recruiter
> 1. What does the interview process look like after this conversation?
> 1. What technologies are most commonly used beyond React and TypeScript?


# 11. Tell me about your current role
> Currently I'm a Lead Front-End Engineer at Ameriprise Financial. I primarily work on large React applications powering the company's public-facing website.

> My day-to-day work includes designing and building reusable React components, implementing new business features, collaborating with designers, product managers, backend engineers and QA, and ensuring high code quality through unit testing and code reviews.

> I've also been heavily involved in improving application performance, accessibility, and frontend security. Recently I led an initiative to improve Core Web Vitals, where we increased one application's Lighthouse score from around 30 to 75. I also work on enforcing Content Security Policy and fixing security findings identified through Veracode scans.

# 12. Tell me about improving Core Web Vitals.

> Core Web Vitals are three specific metrics—Largest Contentful Paint (LCP), Interaction to Next Paint (INP), and Cumulative Layout Shift (CLS)
> —that Google uses to measure real-world user experience regarding page loading speed, responsiveness, and visual stability.

### The Three Metrics
> 1. Largest Contentful Paint (LCP): Measures loading performance; should occur within 2.5 seconds of the page starting to load.
> 1. Interaction to Next Paint (INP): Measures page responsiveness and click/tap latency; should be under 200 milliseconds.
> 1. Cumulative Layout Shift (CLS): Measures visual stability and unexpected content shifting; should score less than 0.[1]

### Why They Matter

> 1. Search Rankings: Google factors these scores into its search algorithms to reward user-friendly pages.
> 1. User Retention: Fast, stable, and responsive pages reduce bounce rates and increase customer satisfaction

> A Lead Engineer answer should focus on:

> 1. finding bottlenecks
> 1. prioritization
> 1. implementation
> 1. impact

> Example

> One of our applications had poor Lighthouse scores—around 30—which was impacting user experience.

> I started by analyzing Lighthouse reports and Chrome DevTools to identify the biggest contributors to poor performance.

> Some of the improvements included:

> 1. reducing unnecessary JavaScript
> 1. lazy loading components
> 1. code splitting
> 1. optimizing images
> 1. reducing render blocking resources
> 1. removing unused dependencies
> 1. memoizing expensive React components
> 1. improving API loading strategies
> 1. optimizing fonts and caching

> After several iterations we increased the performance score to around 75, while also improving Largest Contentful Paint and reducing bundle size.

> Beyond the metrics, pages became noticeably faster for users.

# 13. Tell me about frontend security.
> Frontend security has been a major part of my recent work.

> We use Veracode for static security scanning, and whenever vulnerabilities are reported I investigate the root cause and work with the team to remediate them.

> I've also worked on enforcing strict Content Security Policy, preventing unsafe inline scripts, securing third-party integrations, and ensuring secure coding practices across our React applications.

# 14. What issues did you fix using Veracode?
> 1. Cross-Site Scripting (XSS)
> 1. Unsafe DOM manipulation
> 1. Dependency vulnerabilities
> 1. Outdated npm packages
> 1. Missing security headers
> 1. Content Security Policy violations
> 1. Sensitive information exposure

> For every finding we analyzed whether it was a true vulnerability or false positive, fixed the issue, validated the solution, and reran the scan until it passed.

# 15. Explain Content Security Policy
> * Content Security Policy is a browser security mechanism that helps prevent attacks such as Cross-Site Scripting by controlling which sources are allowed to load scripts, styles, images, fonts, and other resources.

> * In our applications we enforced strict CSP rules, removed inline scripts where possible, added nonces when necessary, and worked closely with developers to ensure new features complied with our security policies.

# 16. What kind of React architecture do you work on?
> 1. Most of the applications I've worked on follow a component-based architecture with reusable design system components.

> 1. We organize the application into feature modules, shared UI libraries, hooks, services, utilities, and API layers.

> 1. We use TypeScript for type safety, React Hooks for state management within components, and follow separation of concerns so UI components remain reusable while business logic is isolated.

# 17. Can you tell me about th architecture you've worked on in Ameriprise?
> 1. At Ameriprise, I work on a large enterprise React application that's integrated with Bloomreach CMS. Since multiple teams contribute features, one of my key responsibilities has been making the frontend scalable and maintainable rather than allowing it to grow into a monolith.

> 1. One architectural decision I led was building a dynamic component registry. Instead of hardcoding CMS components throughout the application, we created a registry that maps CMS component names to React components dynamically.

> 1. That gave us several benefits:

> 1. New components can be added without modifying the rendering engine.
> 1. Teams can develop features independently.
> 1. Components are lazy-loaded, so users only download code for components on the current page.
> 1. It reduced bundle size and improved maintainability.

> 1. We also standardized reusable UI patterns, centralized shared hooks and utilities, and organized the application around feature modules instead of one large component hierarchy.

> 1. Overall, the goal was to make the application easier to scale as more teams contributed.

# 18. What architectural decisions have you made as a Lead?
> 1. You can mention 5-6 decisions.

> 1. 1. Dynamic Component Registry

> 1. Since content comes from Bloomreach CMS, we introduced a registry that dynamically maps CMS components to React components. This decoupled the CMS from implementation details and made onboarding new components much easier.

> 1. 2. Lazy Loading Strategy

> 1. Rather than shipping every component in the initial bundle, we lazy-loaded page sections and heavier widgets. That significantly reduced JavaScript downloaded during initial page load and improved LCP.

> 1. 3. Shared Component Library

> 1. We created reusable UI components and custom hooks so different teams weren't implementing the same patterns repeatedly. That improved consistency and reduced maintenance.

> 1. 4. Feature-based Folder Structure

> 1. Instead of:

> 1. components/
> 1. pages/
> 1. hooks/
> 1. utils/

> 1. We organized by feature:

> 1. Dashboard/
> 1. Portfolio/
> 1. Accounts/
> 1. Settings/

> 1. That reduced coupling and made ownership much clearer.

> 1. 5. Security Architecture

> 1. Since the application handles financial information, I worked on strengthening the frontend security architecture by enforcing strict Content Security Policy, fixing Veracode findings, preventing XSS vulnerabilities, and ensuring third-party scripts complied with our CSP.

> 1. 6. Performance Architecture

> 1. We focused on Core Web Vitals by implementing lazy loading, virtualization, bundle optimization, caching, and reducing unnecessary re-renders.

# 19. Tell me about a recent challenge.

> 1. One recent challenge involved performance. Our pages contained many CMS-driven components, and the application was downloading JavaScript for components users never interacted with.

> 1. I proposed building a lazy-loaded component registry combined with dynamic imports.

> 1. Instead of loading every component upfront, each component was loaded only when needed.

> 1. That reduced vendor bundle size from roughly 279 KB to 175 KB, improved Lighthouse scores from 35 to 75, and noticeably improved Core Web Vitals.

> 1. Beyond performance, it also made the architecture cleaner because adding new components no longer required changing the rendering engine.

# 20. How do you design React architecture?
I usually think about architecture in five areas:

> 1. Scalability – Can multiple teams build independently?
> 1. Performance – Lazy loading, code splitting, virtualization, caching, and minimizing re-renders.
> 1. Maintainability – Feature-based organization, reusable components, and clear ownership.
> 1. Security – CSP, XSS prevention, secure handling of third-party integrations, and addressing static analysis findings like Veracode.
> 1. Developer Experience – Consistent patterns, reusable hooks, shared libraries, linting, testing, and good documentation.

# 21. What architecture are you most proud of?
> The architecture I'm most proud of is the dynamic CMS-driven React architecture we built at Ameriprise. Instead of tightly coupling the UI to CMS content, we introduced a registry-based approach with lazy loading. It allowed teams to add new components independently, improved scalability, reduced the initial bundle size, and significantly improved Lighthouse and Core Web Vitals. It also made the codebase much easier to maintain as the application continued to grow.

# 22. Have you led projects?
1. > As a Lead Engineer, I regularly own frontend initiatives from design through production.

1. > That includes discussing requirements with product managers, reviewing architecture, coordinating with backend teams, mentoring junior engineers, performing code reviews, resolving production issues, and ensuring projects are delivered on time.

# 23. ACCESSIBILITY
> 1. Perceivable: Users must be able to see or hear the content, such as providing text alternatives for images.
> 1. Operable: Users must be able to navigate and use controls, like making all features work with a keyboard.
> 1. Understandable: Information and text must be clear, readable, and predictable.
> 1. Robust: Content must work well with current and future assistive tools, like screen readers.

> 1. Visual, auditory, motor, cognitive

> 1. Voiceover
> 2. AXE devtools
> 3. Color contrast
> 4. accesibility tree

> Accessibility is something I've worked on extensively.

> I ensure components comply with WCAG standards by using semantic HTML, keyboard navigation, screen reader compatibility, proper ARIA attributes, sufficient color contrast, and focus management.

> We also use automated tools together with manual testing to validate accessibility.
# 24. What's your role in architecture discussions?
> 1. "As a Lead Frontend Engineer, I'm actively involved in architecture discussions from the early design phase through implementation. I work with architects, backend engineers, product managers, and security teams to evaluate different approaches and make decisions that balance scalability, performance, maintainability, and developer productivity.

> 1. For example, at Ameriprise, we discussed how to build a frontend architecture that could support a large number of CMS-driven pages without increasing bundle size. I proposed using a dynamic component registry with lazy loading instead of importing every component upfront. That reduced the vendor bundle by about 37% and significantly improved Lighthouse scores and Core Web Vitals.

> 1. I'm also involved in decisions around state management, API integration patterns, caching strategies, folder structure, reusable component libraries, authentication, security requirements like CSP, and how we can build features that are easy for multiple teams to maintain. My role isn't just writing code—it's helping the team choose the right technical direction based on both current needs and future scalability."

> "I enjoy architecture discussions because that's where many of the long-term engineering decisions are made. I like evaluating trade-offs rather than just choosing technologies. For example, when deciding whether to introduce lazy loading, a new state management approach, or a reusable component framework, I consider performance, developer experience, maintainability, and how the application will evolve over the next few years. As a lead, I also make sure the team understands the reasoning behind those decisions so we maintain consistency across the codebase."

# 25. How do you ensure code quality?
> * "I believe code quality starts before the code is even written. We discuss the design, identify reusable patterns, and agree on the implementation approach before development begins.

> * During development, I follow coding standards using TypeScript, ESLint, and Prettier, and I write modular, reusable React components instead of duplicating logic.

> * Every change goes through peer code reviews where we focus not just on correctness, but also readability, maintainability, performance, accessibility, and security.

> * I also write unit tests for business logic and components, verify edge cases, and ensure there are no regressions. Before deployment, our CI/CD pipeline runs linting, automated tests, and build validations.

> * At Ameriprise, we also integrated Veracode into our pipeline, so every release was checked for security vulnerabilities. I worked on fixing CSP issues and other findings to ensure the application met security standards.

> * As a lead, I also mentor engineers during code reviews so we maintain a consistent, high-quality codebase across the team."

> * Keywords to mention

> * TypeScript
> * ESLint
> * Prettier
> * Code Reviews
> * Unit Testing
> * CI/CD
> * Accessibility
> * Performance
> * Veracode
> * Security

# 26.What testing strategy do you follow?
> "I like following the testing pyramid. I write more unit tests because they're fast, reliable, and catch most issues early.

> For React components, I use Jest and React Testing Library to test behavior from the user's perspective rather than implementation details. I focus on rendering, user interactions, state changes, and business logic.

> For critical user flows, we rely on end-to-end tests to ensure the application works correctly across the browser.

> I also manually verify responsive layouts, accessibility, and browser compatibility before release.

> My goal is to automate as much as possible while keeping the tests maintainable."

> If asked what you've tested:

> You can say:

> React components
> Custom hooks
> Utility functions
> Redux logic
> API mocking
> Form validation
> Error handling
> Loading states
> User interactions

> 1. Walk me through your resume.
> 1. What's the most impactful project you've worked on?
> 1. What's your role in architecture discussions?
> 1. How do you handle disagreements with teammates?
> 1. Tell me about a production issue you resolved.
> 1. How do you ensure code quality?
> 1. What testing strategy do you follow?
> 1. How do you stay current with React and frontend technologies?
> 1. Have you worked with CI/CD pipelines?
> 1. Have you worked with Agile or Scrum?
> 1. What's your experience with cloud platforms?
> 1. What's your preferred way of collaborating with designers and product managers?
> 1. What are your salary expectations?
> 1. Are you authorized to work in the U.S.? Will you require sponsorship now or in the future?
> 1. When would you be available to start?
> 1. Do you have any interviews with other companies?