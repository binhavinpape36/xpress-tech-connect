# Xpress Tech Connect

Responsive, dependency-free website based on the approved purple-and-white mockup. Includes eight service detail views, a two-step request flow, mobile navigation, FAQs, and a Vercel email function. Images are cropped from the approved AI-generated concept; the logo mark is from the supplied brand artwork. Replace concept photos with real job photos when available.

## Preview locally

Open `public/index.html` directly in a browser, or run `npm run dev` with Node.js installed and open `http://localhost:3000`. Local preview deliberately does not send email. `npm run build` verifies the required assets.

## GitHub and Vercel deployment

1. Extract the ZIP. In GitHub Desktop, create a local repository from the extracted folder (make sure `package.json` is at the repository root), commit the files, and publish the repository to the owner's GitHub account. Or create an empty GitHub repository and upload all files and directories from the extracted folder. Do not upload credentials.
2. In the owner's Vercel account, choose Add New → Project and import the GitHub repository. Use framework preset **Other**, root directory at the repository root, build command `npm run build`, and output directory `public`. The included `vercel.json` sets these build options. Choose a Vercel plan appropriate for commercial use.
3. Deploy and inspect the preview URL. For actual service request delivery, create a Resend account and verify a sending domain. In Vercel Project Settings → Environment Variables, set the following (never commit values to GitHub):
   - `RESEND_API_KEY` — server-side Resend API key.
   - `QUOTE_FROM_EMAIL` — verified sender, e.g. `Xpress Tech Connect <requests@yourdomain.com>`.
   - `QUOTE_TO_EMAIL` — owner's receiving inbox.
4. Redeploy after adding environment variables. Submit a test request with your own contact details; verify that the inbox receives it and Reply targets the customer email. Requests are not confirmed appointments; the owner must respond and schedule.
5. Add the owner's domain in Vercel Project Settings → Domains and follow its DNS instructions. Verify the launch checklist before connecting the production domain.

## Launch checklist

- Confirm the real service area, business phone/email, hours, service commitments and pricing. No invented contact information, reviews, ratings or locations were inserted.
- Replace AI concept images with original job photos where possible, or clearly label them as illustrative. The crops come from a 1024px-wide mockup, not full-resolution photography.
- Review all service descriptions and add an owner-approved privacy policy, retention practices and contact information before collecting personal information.
- Add rate limiting/bot protection (e.g. Turnstile) and monitoring before public launch. The function has basic input validation, origin checking and a honeypot, but these alone do not prevent all spam/abuse.
- Test real email delivery with the owner's credentials. No external email was sent during local testing.
- Payments, live availability, technician dispatch and customer accounts are not included.

## Project files

- `public/index.html` — semantic content and forms
- `public/styles.css` — responsive styling
- `public/app.js` — navigation, service dialogs, request flow
- `public/assets/` — optimized local images and logo
- `api/quote.js` — server-side email delivery through Resend
- `vercel.json` — deployment configuration
- `scripts/` — preview and build verification
