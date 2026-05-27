# Tech Stack
**Next.js**: I chose Next.js because it handles both the frontend and backend in one project. Instead of building a separate Express server, I could write API routes directly in the same codebase. The App Router also made page navigation and layouts straightforward. Plus, this was something I wanted to work with, since Next.js is a pretty popular framework.

**TypeScript**: I wanted to catch bugs before they reached production. TypeScript forces you to think about what data looks like before you use it, which saved me multiple times when working with API responses from Adzuna and Claude. Plus, as mentioned before, I'm very trendy programming language (even though it's JavaScript, but better?).

**PostgreSQL + Prisma**: I needed a relational database because the data is highly connected; users have resume versions, jobs, applications, and skills all linked together. Prisma made writing database queries feel natural without raw SQL, and the schema file acts as living documentation of the data model.

**Supabase**: Used for both the hosted PostgreSQL database and file storage for resume PDFs. It was the easiest way to get a production-ready database and storage bucket without managing infrastructure.

**NextAuth v5**: Authentication is complex to get right. NextAuth handles Google OAuth, session management, and JWT tokens out of the box. Building this from scratch would have taken weeks and introduced security risks.

**Anthropic Claude API**: The core of the app. Claude is used for match scoring, skill extraction, cover letter generation, and resume suggestions. I chose Claude specifically because of its strong reasoning ability for nuanced tasks like comparing a resume against a job description, plus it was cheaper.

**Adzuna Jobs API**: One of the few job search APIs with a free tier and Canadian job listings. It powers the job discovery feature. I wish there were an API for Indeed or LinkedIn, but alas, I'm but a broke uni student.

**Tailwind CSS**: Utility-first CSS made it fast to iterate on the UI without switching between files. The design system is consistent because everything pulls from the same utility classes.

**Vitest**: Modern, fast testing framework that works natively with TypeScript and Next.js. Similar to Jest but significantly faster.

**Vercel**: Natural choice for deploying Next.js since it's made by the same team. Zero configuration deployment with automatic CI/CD on every GitHub push. I wanted to try deploying with Azure, since a lot job postings do look for that skill but Vercel was the easier choice. 

# Biggest Challenges Faced
**Deployment with Vercel**: This was probably the most frustrating one. The app worked perfectly locally but kept throwing `redirect_uri_mismatch`, `InvalidCheck: state`, and `pkceCodeVerifier` errors on Vercel. The root cause was that Vercel's serverless functions don't persist cookies between OAuth redirects the same way a traditional server does. It took multiple attempts and fixes, adding AUTH_SECRET, configuring cookie sameSite: "none" and secure: true, and disabling PKCE checks, before Google sign-in finally worked in production.

Another issue related to the deployment is the PDF rendering after deploying with Vercel. Before deployment, the PDF rendering on the local port was perfectly fine and well-formatted with the card, but after deployment, the resume PDF shifted left within the card for some reason. The fix was to wrap the PDF component in next/dynamic with ssr: false so it only renders on the client side.

**Consistent Match Scoring**:
When a user saved a suggested job, the match score would change, sometimes dropping significantly. The suggestions tab was using a batch Claude call with 1500 chars of resume context, while the saved tab triggered a separate recalculate call with the full resume. The fix was to pass the discover scores directly into the save API so the score never changes unless the user explicitly hits "Recalculate Score".

**Batch Claude Scoring**:
Originally, every job was scored individually with a separate Claude API call, so 20 jobs meant 20 API calls with 2-second delays between each. This made discovery take over a minute. The fix was to send all 20 jobs in a single prompt and get back a JSON array with all scores at once, reducing the wait time dramatically. Before deployment, I changed the 20 job calls to 35. 

**The Dark Flash on Page Navigation**:
Every time a user navigated between pages, there was a brief black screen flash. This turned out to be caused by the useSession loading state returning a blank screen before the session resolved. The fix was removing the full-page loading states and replacing them with skeleton screens that match the page background color.

**Search Query Accuracy**:
When a user typed "Dentist" in the search bar, they were still getting RN positions (for a user who is a Nurse or has healthcare experience). The issue was that the search query wasn't being passed correctly to the Adzuna API; the job title from onboarding was taking priority over the manual search. The fix was restructuring the priority order so the manual search query always wins, and adding a Canada-wide fallback if no results are found for the specific location.