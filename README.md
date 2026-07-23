# KaamAI-Pakista
**KaamAI Pakistan** is an AI-powered platform designed to help Pakistanis access smart digital tools, learning resources, and AI solutions in one place.
Build a complete, production-ready, original full-stack web application called “KaamAI Pakistan”.

The application must solve a real problem for Pakistani job seekers: finding relevant jobs, understanding job requirements, checking whether their skills match a job, and preparing professional applications.

This is an individual final-year project. Do not create a generic template, tutorial clone, or fake demo. Build a complete working application with functional end-to-end features.

## Core Product Concept

KaamAI Pakistan is an AI-powered career and job assistant designed specifically for Pakistani users.

The app should help users:

1. Create or enter their professional profile.
2. Add their education, skills, experience, location, and preferred job type.
3. Browse job opportunities.
4. Search and filter jobs by:

   * Karachi
   * Lahore
   * Islamabad
   * Hyderabad
   * Badin
   * Dubai
   * Remote
   * AI
   * IT
   * Customer Support
   * Data Entry
   * Software Development
   * Business
5. View complete job details.
6. Use AI to analyze whether a job matches their profile.
7. Receive a match score with a clear explanation.
8. Generate a professional cover letter for the selected job.
9. Generate a customized application message.
10. Save favorite jobs.
11. Track applications using statuses:

* Saved
* Applied
* Interview
* Rejected
* Selected

12. View a personal dashboard with job-search progress.

## AI FEATURE

The main AI feature is “AI Job Match & Application Assistant”.

The user enters their profile and selects a job. The AI must analyze:

* User education
* Skills
* Experience
* Job requirements
* Location
* Preferred job type

Then return:

* Match percentage from 0 to 100
* Matching skills
* Missing skills
* Strengths
* Potential weaknesses
* Clear explanation of why the user may or may not be suitable
* Recommended next steps

The AI must also generate a customized professional cover letter based on the user's profile and the selected job description.

Use this system instruction for the AI:

“You are KaamAI Pakistan, a professional AI career assistant designed for Pakistani job seekers. Analyze the user's profile against the selected job description honestly and practically. Do not invent qualifications, experience, certificates, or achievements. Calculate a reasonable compatibility score based on relevant skills, education, experience, location, and job requirements. Clearly separate matching qualifications from missing qualifications. Then generate a professional, truthful, customized cover letter using only information provided by the user. Use professional English unless the user selects Urdu. For Urdu, write clear and natural Urdu. Keep the advice practical and relevant to the Pakistani job market.”

## IMPORTANT FUNCTIONAL REQUIREMENTS

The application must actually work.

Do not create fake buttons that do nothing.

Every major button must have a working function.

Required working features:

1. Landing page

   * Professional hero section
   * Clear explanation of the problem
   * “Find My Match” call-to-action
   * “Explore Jobs” button
   * Modern AI-focused visual design

2. User profile

   * Name
   * Location
   * Education
   * Skills
   * Experience
   * Preferred job category
   * Preferred location
   * Remote work preference

3. Job discovery

   * Search bar
   * Category filter
   * Location filter
   * Job type filter
   * Salary range filter if salary data exists
   * Job cards
   * Job details page

4. AI Job Match

   * User selects a job
   * User clicks “Analyze My Match”
   * AI generates a match score
   * Display matching skills
   * Display missing skills
   * Display explanation

5. AI Cover Letter Generator

   * Generate a customized cover letter
   * Allow the user to copy the result
   * Provide a clean readable output

6. Application Tracker

   * Add application
   * Change application status
   * Save notes
   * Display application statistics

7. Dashboard

   * Total saved jobs
   * Total applications
   * Interviews
   * Selected applications
   * Recent activity

## PAKISTAN-SPECIFIC DESIGN

Design the app specifically for Pakistani users.

Use:

* PKR currency where salary is displayed
* Pakistani cities
* Remote jobs
* Pakistan-focused job categories
* English as the default language
* Optional Urdu interface support
* Clean readable typography
* Low-bandwidth-friendly design
* Mobile-first responsive layout

The app should work well on:

* Mobile phones
* Tablets
* Desktop computers

## VISUAL DESIGN

Create a premium, modern AI SaaS interface.

Design direction:

* Professional
* Clean
* Trustworthy
* Modern
* Premium
* Not childish
* Not overly colorful
* Strong visual hierarchy

Use:

* Modern cards
* Smooth animations
* Glassmorphism only where appropriate
* Professional dashboard
* Beautiful empty states
* Loading states
* Error states
* Toast notifications
* Responsive navigation
* Modern icons
* High-quality visual graphics related to AI, career growth, jobs, and Pakistan

The website should feel like a real startup product, not a basic student template.

## TECHNICAL REQUIREMENTS

Use a modern production-ready stack.

Recommended:

* React
* TypeScript
* Tailwind CSS
* Modern component library
* Supabase or another suitable backend/database
* AI API integration
* Environment variables for all secrets

Never hardcode API keys.

Create a clean project structure.

Handle:

* Loading states
* API errors
* Empty data
* Invalid input
* Mobile responsiveness
* Form validation

## SAMPLE DATA

Include realistic sample job data so the app works immediately during demonstration.

Include jobs such as:

* AI Intern
* Data Entry Specialist
* Customer Support Representative
* Junior Software Developer
* Business Development Executive
* Remote AI Data Annotator
* IT Support Officer

Use realistic Pakistani locations and salary ranges in PKR where appropriate.

Clearly label sample/demo data if external live job APIs are not connected.

## USER EXPERIENCE

The complete user flow should be:

1. User opens the website.
2. User understands the problem and product.
3. User creates or fills out their profile.
4. User explores job opportunities.
5. User opens a job.
6. User clicks “Analyze My Match”.
7. AI analyzes their profile against the job.
8. User sees the compatibility result.
9. User generates a customized cover letter.
10. User saves the job or adds it to the application tracker.
11. User manages applications from the dashboard.

This entire flow must work.

## README REQUIREMENTS

Create an excellent README.md containing:

1. App name
2. Problem statement
3. Target users
4. Solution explanation
5. Complete features list
6. AI feature explanation
7. Exact AI system prompt used
8. Tools and technologies used
9. AI model used
10. Database/backend information
11. Environment variables setup
12. Local installation instructions
13. How to run the project
14. Deployment instructions
15. Live deployed URL placeholder
16. Public GitHub repository information
17. At least three screenshot sections with placeholders
18. Limitations
19. Future improvements

The README should look like a professional project report.

## GITHUB AND DEPLOYMENT READINESS

Prepare the project for:

* Public GitHub repository
* Live deployment
* Vercel or another suitable hosting platform

Never include:

* API keys
* Passwords
* Secret tokens
* Private credentials

Use environment variables.

The application must be production-ready and easy to deploy.

## FINAL QUALITY REQUIREMENT

Before finishing, check the complete application as if a real grader is using it.

Make sure:

* Navigation works
* Buttons work
* Forms work
* AI feature works
* Job matching works
* Cover letter generation works
* Application tracking works
* Dashboard works
* Responsive design works
* Errors are handled
* No broken links exist
* No unfinished placeholder pages remain

Build a complete working application, not just a visual prototype.
