# Features
**AI Match Scoring**
* Compares your resume against a job posting and returns a percentage match score, along with which skills you have and which ones you're missing.

**Job Discovery**
* Searches for relevant job postings based on your industry, location, and job type preferences. You can also search for a specific role using the search bar.

**Job Preferences**
* Update your industry, location, and job type preferences at any time directly from the jobs page without going through onboarding again.

**Save & Track Jobs**
* Save job postings you're interested in and track them through different stages: Applied, Interview, Offer, Rejected, and Ghosted.

**Cover Letter Generator**
* Generates a tailored cover letter for any saved job using your resume. You can edit it in the built-in editor and download it as a Word document.

**Resume Versions**
* Upload multiple versions of your resume and switch between them. Useful for targeting different industries or roles.

**Resume Suggestions**
* Analyzes your resume against your saved jobs and suggests improvements. Generates an improved resume you can download as a PDF or LaTeX file.

**Application Tracking**
* Tracks all your job applications in one place with status filters, resume version assignment, and links to the original job posting.

**Google OAuth + Email Auth**
* Sign in with your Google account or create an account with an email and a password.

# Under the hood
**AI Match Scoring**
* When a user clicks "Find Jobs", the app sends all 35 job postings to Claude in a single batch API call along with the user's resume text and skills. Claude returns a JSON array with a score, reason, matched skills, missing skills, and requirements for each job. Batching all jobs into one call instead of 35 separate calls reduced the wait time from over a minute to about 15-20 seconds.

**Job Discovery**
* Uses the Adzuna Jobs API to fetch job postings based on the user's preferred location and job title. If the user types a specific role in the search bar it takes priority over everything else. If no results are found for the specific city, it falls back to a Canada-wide search automatically.

**Job Preferences**
* Preferences are stored in the user's database record. When the user saves updated preferences, the app calls the same onboarding API route used during signup, overwriting the existing values.

**Save & Track Jobs**
* When a job is saved, the match score, matched skills, and missing skills from the discovery call are passed directly into the database — no rescoring happens. This ensures the score stays consistent between the suggested and saved tabs. The user can still trigger a manual recalculate if they want a fresh score.

**Cover Letter Generator**
* Sends the job description and the user's full resume text to Claude with a prompt asking for a professional cover letter in HTML format. The response is loaded into a Tiptap rich text editor, where the user can edit it before saving or downloading as a .docx file using the docx library.

**Resume Versions**
* PDFs are uploaded to Supabase Storage, and the URL is stored in the database alongside extracted resume text and detected skills. When a version is set as current, the user's active resume text and skills are updated to match that version, which affects all future AI scoring and suggestions.

**Resume Suggestions**
* Sends the user's resume text and their saved job postings to Claude, which returns a list of prioritized suggestions. Claude then generates an improved resume in LaTeX format based on those suggestions. The LaTeX is compiled to PDF using a serverless LaTeX compiler and stored in Supabase Storage for download.

**Application Tracking**
* Applications are stored as job postings with an applicationStatus field in the database. Status updates are a simple PATCH request. Resume version assignment links a resume version ID to the job posting so the dashboard can calculate which resume version led to the most interviews.

**Google OAuth + Email Auth**
* Uses NextAuth v5 with the Prisma adapter to handle both Google OAuth and email/password authentication. Passwords are hashed with bcrypt before storage. Sessions use JWT tokens. New users are redirected to onboarding after signup, and returning users go straight to the dashboard.
