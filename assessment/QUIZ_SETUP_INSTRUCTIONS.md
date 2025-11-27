# COMPLETE PATTERN ASSESSMENT - SETUP INSTRUCTIONS

## WHAT YOU HAVE

A trauma-focused 60-question assessment designed for people who've survived complex trauma, narcissistic abuse, or severe relational wounds. This is NOT a casual quiz - it's an in-depth mapping tool that assumes dysfunction and identifies which specific patterns someone is running.

The quiz maps users across 6 dimensions:
1. **Mirror Archetype** (Fixer, Analyzer, Chameleon, Performer, Vanisher, Warrior)
2. **Attachment Style** (Anxious, Avoidant, Disorganized, Secure)
3. **Sabotage Pattern** (Testing, Anticipating, Preemptive, Abandoning, Recreating, Performing)
4. **Core Wounds** (Neglect, Conditional Love, Inconsistent Care, Parentification)
5. **Adult Trauma Layers** (Narcissistic Abuse, Betrayal, Abandonment, Coercive Control)
6. **Processing Style** (Fight, Flight, Freeze, Fawn)

---

## FILES INCLUDED

- `complete-pattern-assessment.html` - Main assessment page (trauma-focused, in-depth)
- `quiz-data.js` - All 60 questions and scoring logic
- `quiz-logic.js` - Quiz functionality and results calculation

**NOTE:** The main HTML file has all JavaScript embedded, so you only need to upload the single HTML file for it to work.

---

## HOW TO DEPLOY TO NETLIFY

### OPTION 1: Upload Directly

1. Go to your Netlify dashboard
2. Open your site (unscarred.online)
3. Go to "Deploys" tab
4. Drag and drop `complete-pattern-assessment.html` into the deploy area
5. Assessment will be live at: `unscarred.online/complete-pattern-assessment.html`

### OPTION 2: Add to Your Site Structure

1. Upload the file to your site root
2. Deploy to Netlify
3. Assessment will be live at: `unscarred.online/complete-pattern-assessment`

### OPTION 3: Custom URL

1. Rename to whatever you want (e.g., `assessment.html`, `deep-dive.html`)
2. Upload to Netlify
3. Link from your site

---

## HOW TO LINK TO THE ASSESSMENT

From any page on your site, add:

```html
<a href="/complete-pattern-assessment.html" class="btn">Take The Deep Dive Assessment</a>
```

Or with context about what it is:

```html
<div class="assessment-cta">
    <h3>Ready For The Complete Picture?</h3>
    <p>This isn't a casual quiz. It's an in-depth assessment that maps your trauma-hardened survival patterns across 6 dimensions. 60 questions. No healthy options. Pure pattern identification.</p>
    <a href="/complete-pattern-assessment.html" class="btn">I'm Ready</a>
</div>
```

---

## ADDING MAILERLITE INTEGRATION

Right now the quiz collects emails but doesn't send them anywhere. Here's how to connect MailerLite:

### Step 1: Get Your MailerLite API Key

1. Log into MailerLite
2. Go to: Settings → Integrations → Developer API
3. Copy your API key

### Step 2: Add the Integration Code

Open `quiz-logic.js` and find the `submitEmail()` function (line ~280).

Replace this section:
```javascript
// TODO: Connect to MailerLite API
console.log('Email:', email);
console.log('Results:', window.userResults);
```

With this:
```javascript
// Send to MailerLite
fetch('https://connect.mailerlite.com/api/subscribers', {
    method: 'POST',
    headers: {
        'Content-Type': 'application/json',
        'Authorization': 'Bearer YOUR_API_KEY_HERE'
    },
    body: JSON.stringify({
        email: email,
        fields: {
            mirror_archetype: window.userResults.mirror,
            attachment_style: window.userResults.attachment,
            sabotage_pattern: window.userResults.sabotage,
            core_wounds: window.userResults.wounds,
            adult_trauma: window.userResults.adult,
            processing_style: window.userResults.processing
        },
        groups: ['quiz-takers']
    })
})
.then(response => response.json())
.then(data => {
    alert('Your complete results have been sent to ' + email + '!');
})
.catch(error => {
    console.error('Error:', error);
    alert('Results saved! Check your email soon.');
});
```

Replace `YOUR_API_KEY_HERE` with your actual MailerLite API key.

### Step 3: Create Custom Fields in MailerLite

Before the integration will work, create these custom fields in MailerLite:

1. Go to: Subscribers → Custom Fields
2. Add these fields:
   - `mirror_archetype` (Text)
   - `attachment_style` (Text)
   - `sabotage_pattern` (Text)
   - `core_wounds` (Text)
   - `adult_trauma` (Text)
   - `processing_style` (Text)

### Step 4: Create a Group for Quiz Takers

1. Go to: Subscribers → Groups
2. Create a new group called "quiz-takers"
3. All quiz submissions will be tagged with this group

---

## CUSTOMIZATION OPTIONS

### Change Colors

Edit the CSS in `your-pattern.html`:
- Main purple: `#8b5cf6` (line 45, 58, etc.)
- Gold accent: `#d4af37` (line 38, 95, etc.)
- Background: `#1a1a2e` and `#0f0f1e` (line 9)

### Change Questions

Edit `quiz-data.js`:
- Each section has 10 questions
- Add/remove options
- Change scoring weights
- Modify result descriptions

### Change Result Descriptions

Edit the `results` object in `quiz-logic.js` (starting line 4):
- Rewrite any pattern description
- Add more detail
- Change the tone

---

## ADDING PRODUCT LINKS

Once your products are ready, add buy buttons to the results page.

In `your-pattern.html`, find the results section (around line 150) and add:

```html
<div class="email-capture" style="margin-top: 40px;">
    <h3>Start Your Healing Journey</h3>
    
    <div class="result-section">
        <h4>Recommended For You:</h4>
        <p>Based on your Mirror Archetype: <span id="recommendedProduct"></span></p>
        <button class="btn" onclick="window.location.href='YOUR_GUMROAD_LINK'">
            Get Your Workbook - $27
        </button>
    </div>
    
    <div class="result-section">
        <h4>Want Everything?</h4>
        <p>Get all 6 workbooks + bonus content</p>
        <button class="btn" onclick="window.location.href='YOUR_BUNDLE_LINK'">
            Complete Collection - $97
        </button>
    </div>
</div>
```

Then in `quiz-logic.js`, add logic to show the right product based on their archetype.

---

## TESTING THE QUIZ

1. Upload all files to Netlify
2. Go to the quiz URL
3. Answer all 60 questions
4. Check that results display correctly
5. Test email submission
6. Verify MailerLite receives the data (once connected)

---

## ANALYTICS TRACKING

To track quiz completion rates, add this to `quiz-logic.js`:

```javascript
// After showing results
gtag('event', 'quiz_complete', {
    'mirror_archetype': finalResults.mirror,
    'attachment_style': finalResults.attachment
});
```

This requires Google Analytics to be installed on your site.

---

## MOBILE OPTIMIZATION

The quiz is already mobile-responsive, but test on:
- iPhone
- Android
- Tablet
- Desktop

Make sure:
- Text is readable
- Buttons are tappable
- Progress bar works
- Results page displays correctly

---

## TROUBLESHOOTING

**Quiz won't load:**
- Check that all 3 files are in the same directory
- Make sure filenames are exact (case-sensitive)

**Results don't show:**
- Open browser console (F12)
- Check for JavaScript errors
- Verify all questions were answered

**Email doesn't work:**
- Check API key is correct
- Verify custom fields exist in MailerLite
- Check browser console for error messages

**Styling looks wrong:**
- Clear browser cache
- Check that CSS is loading
- Verify no conflicts with existing site CSS

---

## WHAT'S NEXT

1. **Deploy the quiz** to your Netlify site
2. **Test it completely** - take it yourself several times
3. **Connect MailerLite** once you're ready to collect emails
4. **Add product links** once your Gumroad listings are live
5. **Link from your homepage** - make it easy to find
6. **Share on social media** - this is your main lead magnet

---

## FUTURE ENHANCEMENTS

Ideas for later:
- Add a "Save Progress" feature for long quizzes
- Create email sequence based on results
- Add share buttons so people can share their results
- Create separate landing pages for each archetype
- Build a quiz results database for analytics
- Add personalized product bundles based on multiple patterns

---

## NEED HELP?

If something doesn't work:
1. Check browser console for errors
2. Verify all files uploaded correctly
3. Test in different browsers
4. Clear cache and try again

The quiz is fully functional and ready to deploy. Just upload the 3 files and you're live.
