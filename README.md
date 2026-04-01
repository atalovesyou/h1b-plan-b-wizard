# H-1B Plan B Wizard 🎰

**Didn't get selected in the H-1B lottery? Find your best alternative visa path in 2 minutes.**

## What It Does

An interactive 7-question quiz that analyzes your profile and recommends the best alternative visa pathways:

- **O-1A Visa** - Extraordinary ability (15-day processing, no cap)
- **EB-1A Green Card** - Skip H-1B, go direct to green card
- **L-1A Visa** - Intracompany transfer for managers/executives
- **E-2 Treaty Investor** - Start your own US business ($100K+)
- **EB-2 NIW** - National Interest Waiver for STEM professionals

## Why Now?

- **March 31, 2026**: H-1B lottery results announced
- **April 1, 2026**: Filing window opens with new wage-weighted system
- **$100K non-refundable fees** make rejection devastating
- Peak search volume for "H-1B alternatives" right now

## Features

- ✅ 7 smart questions that score visa eligibility
- ✅ Personalized results ranked by match strength
- ✅ Email capture for lead generation
- ✅ Mobile-responsive design
- ✅ No dependencies, pure HTML/CSS/JS

## Lead Magnet Flow

1. User answers 7 questions
2. Results show ranked visa alternatives
3. CTA: "Get Your Personalized Visa Roadmap" → email capture
4. Backend sends PDF guide (integrate with OpenSphere)

## Run Locally

Just open `index.html` in your browser.

## Integration

To connect email capture to your CRM:

```javascript
// In submitEmail(), add:
fetch('https://api.opensphere.ai/leads', {
    method: 'POST',
    body: JSON.stringify({ email, scores, answers })
});
```

## Built For

**OpenSphere.ai** - AI-powered visa guidance for extraordinary individuals

## License

MIT
