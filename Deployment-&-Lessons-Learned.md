# Deployed Vercel

## How I deployed
Deployment was straightforward in theory; connect your GitHub repo to Vercel, add your environment variables, and click deploy. Vercel automatically detects Next.js and configures everything. Every push to the main branch triggers a new deployment automatically, which makes iterating fast.

The one extra step required was adding prisma generate to the build script in package.json. Vercel caches node_modules between deployments, which causes Prisma Client to go stale. Running prisma generate before every build ensures the client is always up to date.

### Issues I ran into
The OAuth flow was by far the most painful part of the entire project. Everything worked perfectly locally, but the moment it hit Vercel, I got a cascade of errors:

* First: `redirect_uri_mismatch`: the Google OAuth callback URL wasn't registered in Google Cloud Console
* Then: `InvalidCheck: state value could not be parsed`: Vercel's serverless functions don't persist cookies between the OAuth redirect the same way a traditional server does
* Then: `InvalidCheck: pkceCodeVerifier could not be parsed`: same root cause, different check
* Finally: `error=Configuration`:  NextAuth v5 was looking for `AUTH_SECRET` instead of `NEXTAUTH_SECRET`

Each fix revealed the next error. It took about an hour of reading logs, trying fixes, pushing, and waiting for Vercel to redeploy before Google sign-in finally worked. The final fixes were configuring cookie sameSite: "none" and secure: true, explicitly passing the secret, and disabling PKCE checks for Google.

## What I learned?
A few things stood out:

_Local and production are not the same environment_. Things that work perfectly on your machine can fail in completely unexpected ways in a serverless environment. Testing on a real deployment early would have saved time.

_Read the logs carefully_. Every error had a specific message that pointed to the fix. The instinct is to Google the error immediately, but reading the full log first usually gives you enough context to understand what's actually wrong. Plus, debug statements are your friends; I need to try using that more often than relying on AI to point out the mistake. 

_Shipping is a skill_. Writing code is one thing; getting it running in production with real users, real environment variables, and real OAuth flows is a completely different challenge. I have a lot more respect for DevOps after this project.

**_AI is a tool, not a replacement for understanding_**. I used Claude throughout this project to help write code faster, but the moments where I got stuck the longest were when I didn't understand what the code was doing. The OAuth debugging required me to actually understand how cookies, JWT tokens, and OAuth flows work; Claude couldn't just fix it for me without me understanding the problem first.