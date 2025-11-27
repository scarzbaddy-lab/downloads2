# Healing Programs - Site Structure

## Quick Reference

```
files (2)/
├── index.html              # Main homepage
├── README.md               # This file
│
├── assessment/             # LIVE QUIZ (WORKING HTML)
│   ├── index.html          # Quiz landing page
│   ├── complete-assessment.html  # 60-question full assessment
│   └── QUIZ_SETUP_INSTRUCTIONS.md
│
├── pages/                  # Landing pages (HTML)
│   ├── break-the-bond.html
│   ├── anxious-healing.html
│   ├── avoidant-healing.html
│   ├── fearful-avoidant.html
│   ├── centered-man.html
│   ├── centered-woman.html
│   ├── complete-transformation.html
│   └── complete-transformation-women.html
│
├── content/                # Course materials (Markdown)
│   ├── INDEX.md            # Quick links to all content
│   ├── break-the-bond/     → curriculum, scripts, workbook
│   ├── anxious-healing/    → curriculum, scripts, workbook
│   ├── avoidant-healing/   → curriculum, scripts, workbook
│   ├── fearful-avoidant/   → curriculum, scripts, workbook
│   ├── centered-woman/     → curriculum, scripts, workbook
│   ├── complete-men/       → curriculum, scripts, workbook, toolkits
│   └── complete-women/     → curriculum, scripts, workbook, toolkits
│
├── quiz/                   # Quiz content (Markdown - for reference/building)
│   ├── INDEX.md            # Quick links
│   ├── quiz-1 through 6    # Individual quiz content
│   ├── quiz-product-matrix.md   # Results → Product mapping
│   └── combination-narratives.md # Top 20 pattern combos
│
├── resources/              # Support materials
│   ├── crisis-emergency-toolkit.md
│   └── PROGRAMS-SUMMARY.md
│
└── css/
    └── styles.css          # Shared stylesheet
```

---

## For Netlify Deployment

1. Upload this entire folder to your Git repository
2. Connect to Netlify
3. Set publish directory to the root folder
4. Deploy

The `index.html` will be your homepage. All paths are relative.

---

## The Assessment System

### Live Assessment (Working HTML)
- `assessment/index.html` - Landing page with options
- `assessment/complete-assessment.html` - **60-question working quiz**
  - Maps all 6 dimensions in one sitting
  - Mirror Archetype, Attachment, Sabotage, Wounds, Adult Trauma, Processing Style
  - Ready for MailerLite integration (see QUIZ_SETUP_INSTRUCTIONS.md)

### Quiz Content (Markdown Reference)
The `quiz/` folder contains:
- Individual quiz content for building shorter quizzes later
- `quiz-product-matrix.md` - Maps every result combination to products
- `combination-narratives.md` - Top 20 pattern combination descriptions

---

## Finding Content for Lessons

### By Program:

| Program | Video Scripts | Student Scripts | Worksheets |
|---------|--------------|-----------------|------------|
| Break The Trauma Bond | `content/break-the-bond/curriculum.md` | `content/break-the-bond/scripts.md` | `content/break-the-bond/workbook.md` |
| Anxious Healing | `content/anxious-healing/curriculum.md` | `content/anxious-healing/scripts.md` | `content/anxious-healing/workbook.md` |
| Avoidant Healing | `content/avoidant-healing/curriculum.md` | `content/avoidant-healing/scripts.md` | `content/avoidant-healing/workbook.md` |
| Fearful-Avoidant | `content/fearful-avoidant/curriculum.md` | `content/fearful-avoidant/scripts.md` | `content/fearful-avoidant/workbook.md` |
| Centered Woman | `content/centered-woman/curriculum.md` | `content/centered-woman/scripts.md` | `content/centered-woman/workbook.md` |
| Complete Men | `content/complete-men/curriculum.md` | `content/complete-men/scripts.md` | `content/complete-men/workbook.md` |
| Complete Women | `content/complete-women/curriculum.md` | `content/complete-women/scripts.md` | `content/complete-women/workbook.md` |

### What Each File Contains:

**curriculum.md**
- Full lesson scripts for video recording
- Week-by-week breakdown
- Teaching content + practical applications
- Opening hooks, core teaching, exercises, closing

**scripts.md**
- Ready-to-use scripts for students
- Self-talk scripts
- Communication scripts
- Emergency scripts
- Quick reference cards

**workbook.md**
- All exercises and worksheets
- Weekly tracking sheets
- Self-assessments
- Reflection pages
- Fillable templates

**toolkits.md** (Complete programs only)
- Quick reference guides
- Cheat sheets
- Summary cards
- Emergency protocols

---

## Program Pricing

| Program | Price | Duration |
|---------|-------|----------|
| Break The Trauma Bond | $47 | 5 days |
| Anxious Healing | $147 | 4 weeks |
| Avoidant Healing | $197 | 6 weeks |
| Fearful-Avoidant Track | $247 | 8 weeks |
| Centered Man/Woman | $147 | 6 weeks |
| **Complete Transformation** | **$497** | **12 weeks** |

---

## MailerLite Integration

To connect the assessment to MailerLite:
1. See `assessment/QUIZ_SETUP_INSTRUCTIONS.md` for full details
2. Get your API key from MailerLite
3. Create custom fields for each dimension
4. Add the integration code to the assessment

---

## Crisis Resources (Always Include)

- 988 Suicide & Crisis Lifeline: Call or text 988
- National DV Hotline: 1-800-799-7233
- Crisis Text Line: Text HOME to 741741
- Full toolkit: `resources/crisis-emergency-toolkit.md`
