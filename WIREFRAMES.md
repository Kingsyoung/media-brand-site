# WIREFRAMES.md

Low-fidelity layouts for the essential pages (workflow step 3). They fix structure and hierarchy only: type, color and spacing come from DESIGN_NOTES.md. Drawn at 360px (mobile, the primary canvas) and 1280px (desktop). Phase 3 screenshots are compared against these.

Legend: `[ IMG 3:2 ]` cover image, `====` brand-500 rule, `----` brand-100 hairline, `(Button)` button, `[____]` input, `#` brand-50 tinted area, `...` repeats.

## 1. Home

### 360px
```
+----------------------------------+
| Wordmark            (Q) (Menu)   |  sticky header, 56px
|==================================|
|                                  |
| Evidence on health in Nigeria,   |  tagline (lede, muted)
| explained with data.             |
|                                  |
| [ IMG 3:2 ..................... ]|  FEATURED (dominant)
| MATERNAL HEALTH                  |  overline
| Why Nigeria's maternal deaths    |  display headline
| are falling in some states and   |
| not others                       |
| Two-line excerpt in lede size    |
| that sets up the story.          |
| A. Bello . 8 min read            |  meta
|                                  |
| LATEST                           |
| -------------------------------- |
| Title of a recent post   [thumb] |  medium PostCard rows
| over two lines           [ 96  ] |
| Pillar . 5 min                   |
| -------------------------------- |
| ...                              |
| (See all stories ->)             |
|                                  |
|##################################|
|# EXPLORE BY TOPIC               #|  pillar strip, tinted
|# ============================== #|
|# Disease and Prevention       ->#|
|# One sentence on the pillar.    #|
|# ============================== #|
|# ... 3 to 5 pillars            #|
|##################################|
|                                  |
| The weekly briefing              |  NEWSLETTER CTA
| One sentence of value.           |
| [ your@email.com ______________ ]|
| (       Subscribe free         ) |
| We email weekly. Unsubscribe any |  consent line
| time. Privacy policy.            |
|                                  |
| SERIES                           |
| 1  Malaria, explained   4 parts  |  big numerals
| 2  Reading health data  6 parts  |
|                                  |
|==================================|
| FOOTER (brand-900)               |
| Wordmark, links, legal, social   |
+----------------------------------+
```

### 1280px
```
+------------------------------------------------------------------------------------------+
| Wordmark     Topic  Topic  Topic  Topic          (Q)  (Subscribe)                         |
|==========================================================================================|
| Evidence on health in Nigeria, explained with data.                                      |
|                                                                                          |
| [ IMG 3:2 ......................................... ]   MATERNAL HEALTH                  |
| [                                                   ]   Why Nigeria's maternal deaths    |
| [                                                   ]   are falling in some states and   |
| [                                                   ]   not others                       |
| [ ................................................. ]   Excerpt in lede size.            |
|                                                         A. Bello . 8 min read            |
|                                                                                          |
| LATEST ----------------------------------------------------------------------------------|
| [ IMG 3:2 (large) ...................... ]   [ IMG 3:2 small ]  Title, two lines         |
| PILLAR                                       Pillar . 5 min                               |
| Larger title over two lines                  ------------------------------------------- |
| Excerpt line                                 [ IMG 3:2 small ]  Title, two lines         |
| Meta                                         Pillar . 5 min                               |
| ---------------------------------------------------------------------------------------- |
| [ IMG ] Title          [ IMG ] Title          [ IMG ] Title        later rows: three-up   |
|                                                                   (See all stories ->)   |
|##########################################################################################|
|# EXPLORE BY TOPIC                                                                       #|
|# ==========          ==========          ==========          ==========                 #|
|# Pillar name         Pillar name         Pillar name         Pillar name                #|
|# Sentence.  ->       Sentence.  ->       Sentence.  ->       Sentence.  ->              #|
|##########################################################################################|
| The weekly briefing                      [ your@email.com _________ ] (Subscribe free)   |
| One sentence of value.                   Consent line, privacy link                       |
|                                                                                          |
| SERIES    1  Malaria, explained . 4 parts      2  Reading health data . 6 parts           |
|==========================================================================================|
| FOOTER: wordmark + about | link columns | legal | social                                  |
+------------------------------------------------------------------------------------------+
```

## 2. Article view

### 360px
```
+----------------------------------+
| Wordmark            (Q) (Menu)   |
|==================================|  reading progress bar (2px)
| Home / Maternal Health           |  breadcrumb
|                                  |
| MATERNAL HEALTH                  |
| Why Nigeria's maternal deaths    |  h1
| are falling in some states and   |
| not others                       |
| Excerpt as lede, muted.          |
|                                  |
| (o) Dr. A. Bello, MBBS, MPH      |  byline + credential
|     8 min read . Updated 3 Nov   |
|     Reviewed by Dr. C. Eze       |  optional
|                                  |
| [ IMG 3:2 ..................... ]|
| Caption . Credit                 |
|                                  |
|#| IN BRIEF                      #|  3-bullet summary
|#| - Point one                   #|
|#| - Point two                   #|
|#| - Point three                 #|
|                                  |
| [ On this page: 6 sections  v ]  |  collapsible TOC
|                                  |
| Body paragraph text at 17px with |
| comfortable line height ...      |
|                                  |
| Section heading (h2)             |
| ...                              |
|#| Get the weekly briefing       #|  inline subscribe, ~40%
|#| [ email _______ ] (Subscribe) #|
| ...                              |
| | "Pull quote in serif"          |
| [ table: scrolls inside itself ] |
| ...                              |
|#| KEY TAKEAWAYS                 #|
| (copy)(WhatsApp)(X)(LinkedIn)    |  share bar, 44px targets
|                                  |
| SUBSCRIBE CTA block              |
| Add us as a preferred source on  |  Preferred Sources
| Google ->                        |
| [ Correction, 4 Nov: ... ]       |  if any
| REFERENCES                       |
| 1. Title, publisher, year        |
| RELATED                          |
| card / card / card               |
| [ Next in series: Part 3 ->    ] |
| FOOTER                           |
+----------------------------------+
```

### 1280px
```
+------------------------------------------------------------------------------------------+
| header ================================================================================== |
|                Home / Maternal Health                                                    |
|                MATERNAL HEALTH                                                (share)    |
|                Why Nigeria's maternal deaths are falling in                   (icons)    |
|                some states and not others                                                |
|                Excerpt as lede.                                                          |
|                (o) Dr. A. Bello, MBBS, MPH . 8 min read . Updated 3 Nov 2026             |
|                [ IMG 3:2 ........................................... ]                     |
|                                                                                          |
| ON THIS PAGE        | IN BRIEF                                    |                        |
| | Section one       | - Point one ...                             |   (empty rail:         |
|   Section two       |                                             |    white space and     |
|   Section three     | Body text, about 65 characters per line,    |    room for pull       |
|   ...               | 18px, line height 1.65 ...                  |    quotes and          |
| (sticky, cols 1-3)  |                                             |    figures)            |
|                     | Section heading (h2)                        |                        |
|                     | ...                                         |                        |
|                     | | "Pull quote breaks wider into the rail"   ->                       |
|                     | KEY TAKEAWAYS / SUBSCRIBE / PREFERRED SOURCES / CORRECTIONS        |
|                     | REFERENCES                                  |                        |
| RELATED:   card                card                card                                  |
| NEXT IN SERIES ->                                                                         |
+------------------------------------------------------------------------------------------+
```

## 3. Category archive (pillar hub), also the tag archive

### 360px
```
+----------------------------------+
| header                           |
| Home / Topics                    |
| TOPIC                            |
| Maternal and Child Health        |  h1
| Editorial intro, 2 to 3 short    |  rich text from the CMS
| paragraphs.                      |
|                                  |
| START HERE                       |
| 01  Title of essential post      |  numbered, editor-ordered
|     5 min                        |
| 02  Title                        |
| 03  Title                        |
| -------------------------------- |
| ALL STORIES (24)                 |
| Title             [thumb]        |
| ...                              |
| ( 1 2 3 ... Next -> )            |  pagination, 44px targets
+----------------------------------+
```
The tag archive (`/tag/[slug]`) uses the same layout without the intro and "Start here" blocks: "Tagged: Malaria", count, list, pagination.

### 1280px
```
+------------------------------------------------------------------------------------------+
| TOPIC                                                                                    |
| Maternal and Child Health                      | START HERE                               |
| Editorial intro, 65ch wide.                    | 01 Title . 02 Title . 03 Title           |
| ---------------------------------------------------------------------------------------- |
| [IMG] Title   [IMG] Title   [IMG] Title    three-up grid                                 |
| ...                                                       ( 1 2 3 ... Next -> )          |
+------------------------------------------------------------------------------------------+
```

## 4. About (360px; desktop is the same single 65ch column)
```
+----------------------------------+
| ABOUT                            |
| Who we are, in one sentence      |  h1
| Body from the `pages` collection |
| Editorial standards ->           |
| THE TEAM                         |
| (o) Name, credential             |  links to author pages
| (o) Name, credential             |
| How we are funded (if any)       |
| Contact us ->                    |
+----------------------------------+
```

## 5. Contact (360px; desktop puts the form beside the text)
```
+----------------------------------+
| CONTACT                          |
| Get in touch                     |  h1
| Corrections, tips and press.     |
| For corrections, include the     |
| article link.                    |
|                                  |
| Name   [______________________]  |
| Email  [______________________]  |
| Topic  [ General      v ]        |  General / Correction / Tip / Press
| Message                          |
| [                              ] |
| [                              ] |
| (hidden honeypot field)          |
| (         Send message         ) |
| We reply within 3 working days.  |
+----------------------------------+
```

## 6. Search and error states
```
Search (360px)                        No results
+----------------------------------+  +----------------------------------+
| [ malaria in children ______ (Q)]|  | No results for "maleria chldren" |
| 12 results                       |  | Did you mean: malaria children   |
| Title with match highlighted     |  | Try a topic:                     |
| Pillar . date                    |  | (Disease) (Maternal) (Data)      |
| ...                              |  | Or browse all stories ->         |
+----------------------------------+  +----------------------------------+
```
404: "This page has moved or never existed." plus a search box and the 3 latest posts.
