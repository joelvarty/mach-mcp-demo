# Design to Agility Page Skill

This skill analyzes a page design (screenshot, mockup, or description) and creates a fully functional Agility CMS page using the appropriate components.

## How to Use This Skill

1. **Provide a design** - Share a screenshot, mockup image, or text description of the page you want to create
2. **AI analyzes the design** - The AI will identify sections and match them to available components
3. **Page is created** - The AI uses Agility MCP tools to create the page with appropriate components
4. **Links are provided** - You receive links to view/edit the page in Agility CMS and preview it

## Component Screenshot References

Full-page screenshots of each page showing the components in use are stored in `.claude/skills/component-screenshots/`:

### Main Page Screenshots

| Screenshot | Page | Components Shown |
|------------|------|------------------|
| [homepage-full.png](component-screenshots/homepage-full.png) | Homepage | PersonalizedBackgroundHero, BackgroundHero, LogoStrip, PersonalizedLogoStrip, BentoSection, Testimonials |
| [about-us-full.png](component-screenshots/about-us-full.png) | About Us | Header, Hero, CompanyStats, Carousel, TeamListing |
| [pricing-full.png](component-screenshots/pricing-full.png) | Pricing | PricingCards, PricingTable, Testimonial (single), FrequentlyAskedQuestions |
| [blog-full.png](component-screenshots/blog-full.png) | Blog | Header, PostListing |
| [contact-us-full.png](component-screenshots/contact-us-full.png) | Contact Us | ContactUs form |
| [features-full.png](component-screenshots/features-full.png) | Features | Header, ABTestHero |
| [post-details-full.png](component-screenshots/post-details-full.png) | Blog Post | PostDetails (includes RichText content rendering) |

### Personalization Screenshots (showing audience-based content)

| Screenshot | URL | Shows |
|------------|-----|-------|
| [homepage-personalized-enterprise.png](component-screenshots/homepage-personalized-enterprise.png) | `/?audience=Enterprise` | PersonalizedBackgroundHero & PersonalizedLogoStrip for Enterprise audience |
| [homepage-personalized-smb.png](component-screenshots/homepage-personalized-smb.png) | `/?audience=SMB` | PersonalizedBackgroundHero & PersonalizedLogoStrip for SMB audience |

### Component Coverage Summary

**All 20 components are documented:**
- ✅ ABTestHero (features-full.png)
- ✅ BackgroundHero (homepage-full.png)
- ✅ BentoSection (homepage-full.png)
- ✅ Carousel (about-us-full.png)
- ✅ CompanyStats (about-us-full.png)
- ✅ ContactUs (contact-us-full.png)
- ✅ FrequentlyAskedQuestions (pricing-full.png)
- ✅ Header (blog-full.png, about-us-full.png, features-full.png)
- ✅ Hero (about-us-full.png)
- ✅ LogoStrip (homepage-full.png)
- ✅ PersonalizedBackgroundHero (homepage-personalized-*.png)
- ✅ PersonalizedLogoStrip (homepage-personalized-*.png)
- ✅ PostDetails (post-details-full.png)
- ✅ PostListing (blog-full.png)
- ✅ PricingCards (pricing-full.png)
- ✅ PricingTable (pricing-full.png)
- ✅ RichTextArea (demonstrated in post-details-full.png)
- ✅ TeamListing (about-us-full.png)
- ✅ Testimonial - single (pricing-full.png)
- ✅ Testimonials - grid (homepage-full.png)

**Live Demo Site**: http://localhost:3000/ (or https://mach-mcp-demo-one.publishwithagility.com/)

## Instance Configuration

- **Instance GUID**: `b25d1ca1-u`
- **Default Locale**: `en-us`
- **Sitemap ID**: `1` (Website)
- **Page Model**: `Main Template`
- **Zone Name**: `main-content-zone`
- **Site Domain**: `mach-mcp-demo-one.publishwithagility.com`
- **Preview Key**: `OSq%2fhu2jBm8puht9c2ElIRMNUaKoXVJUrloS21c%2f6rikcXMI2z3Z5HzFtkvzmnH9JocWFtSruKQTdPr7m5%2bVkQ%3d%3d`

---

## Component Visual Index

Use this index to match design elements to the appropriate Agility components:

### Hero Components

#### 1. Background Hero (ID: 14, Reference: `BackgroundHero`)
**Visual**: Full-width hero section with either a colorful gradient background OR a background image. Large prominent heading, description text, and up to 2 CTA buttons.

**Best for**:
- Landing page hero sections
- Page headers with bold visual impact
- When you need a gradient or background image behind text

**Fields**:
| Field | Type | Description |
|-------|------|-------------|
| Heading | Text (required) | Large main headline |
| Description | LongText (required) | Supporting description text |
| CTA 1 | Link | Primary call-to-action button |
| CTA 2 | Link | Secondary call-to-action button |
| Background Type | Dropdown | `yellow-pink`, `green-blue-yellow`, `grays`, `3-reds`, `background-image` |
| Background Image | Image | Only used when backgroundType is `background-image` |

**Visual Example**: Large text on colorful gradient, 2 buttons side by side

---

#### 2. Hero (ID: 34, Reference: `Hero`)
**Visual**: Split layout with text content on one side and an image on the other. Clean, modern look with heading, description, and single CTA.

**Best for**:
- Product introductions
- Feature highlights
- Content that needs a prominent image alongside text

**Fields**:
| Field | Type | Description |
|-------|------|-------------|
| Heading | Text (required) | Main headline |
| Description | LongText (required) | Supporting text |
| Call To Action | Link | Single CTA button |
| Image | Image (required) | Large feature image |
| Image Position | Dropdown | `right` (default) or `left` |

**Visual Example**: 50/50 split - text on left, rounded image on right (or vice versa)

---

#### 3. A/B Test Hero (ID: 40, Reference: `ABTestHero`)
**Visual**: Same as Hero, but supports A/B testing with multiple variants.

**Best for**:
- Testing different hero messages
- Conversion optimization experiments

**Fields**:
| Field | Type | Description |
|-------|------|-------------|
| Experiment Key | Text (required) | Unique identifier for the experiment |
| Heading | Text (required) | Control variant heading |
| Description | LongText (required) | Control variant description |
| Call To Action | Link | Control CTA |
| Image | Image (required) | Control image |
| Image Position | Dropdown | `right` or `left` |
| Variants | Nested Grid | List of variant items (ABTestHeroItem model) |

---

#### 4. Personalized Background Hero (ID: 61, Reference: `PersonalizedBackgroundHero`)
**Visual**: Same as Background Hero, but with audience-based personalization.

**Best for**:
- Personalized landing pages
- Audience-targeted messaging
- Regional content variations

**Fields**:
| Field | Type | Description |
|-------|------|-------------|
| Heading | Text | Default heading |
| Description | LongText | Default description |
| CTA 1 | Link | Primary CTA |
| CTA 2 | Link | Secondary CTA |
| Background Type | Dropdown | Gradient type or `background-image` |
| Background Image | Image | For background-image type |
| Personalized Hero Items | Nested Grid | Audience-specific content (PersonalizedHeroItem model) |

---

### Content Display Components

#### 5. Header (ID: 25, Reference: `Header`)
**Visual**: Section header with optional subheading above the main heading, and optional description below.

**Best for**:
- Section introductions
- Page section headers
- Simple text headers

**Fields**:
| Field | Type | Description |
|-------|------|-------------|
| Subheading | Text | Small text above heading (eyebrow text) |
| Heading | Text | Main section headline |
| Description | LongText | Supporting paragraph text |

**Visual Example**: Small colored text, large bold heading below, paragraph text below that

---

#### 6. Bento Section (ID: 16, Reference: `BentoSection`)
**Visual**: Modern "bento box" grid layout showcasing multiple cards with images. Cards have varying sizes in an asymmetric grid. Each card has an eyebrow, title, description, and large graphic.

**Best for**:
- Feature showcases
- Product highlights
- Visual portfolios
- Service overviews

**Fields**:
| Field | Type | Description |
|-------|------|-------------|
| Subheading | Text (required) | Small text above heading |
| Heading | Text (required) | Section headline |
| Bento Cards | Nested Grid | Cards using BentoCard model |

**Nested BentoCard Fields**:
| Field | Type | Description |
|-------|------|-------------|
| Eyebrow | Text | Small label text |
| Title | Text | Card title |
| Description | LongText | Card description |
| Graphic | Image | Large background image |

**Visual Example**: 6 cards in asymmetric grid - 2 large cards on top row, 3-4 smaller cards below

---

#### 7. Carousel (ID: 50, Reference: `carousel`)
**Visual**: Horizontal sliding carousel with navigation. Shows slides one at a time with prev/next controls.

**Best for**:
- Image galleries
- Testimonial sliders
- Feature showcases

**Fields**:
| Field | Type | Description |
|-------|------|-------------|
| Subheading | Text | Small text above heading |
| Heading | Text | Section headline |
| Slides | Nested Grid | Slides using carouselSlide model |

**Nested carouselSlide Fields**:
| Field | Type | Description |
|-------|------|-------------|
| Heading | Text | Slide title |
| Description | LongText | Slide content |
| Image | Image | Slide image |

---

#### 8. Rich Text Area (Reference: `RichTextArea`)
**Visual**: Free-form HTML content area with typography styling.

**Best for**:
- Long-form content
- Articles
- Documentation
- Any formatted text content

**Note**: This component uses a basic HTML/RichText field for content.

---

### Social Proof Components

#### 9. Testimonials (ID: 33, Reference: `Testimonials`)
**Visual**: Grid or carousel of customer testimonials with photos, quotes, names, and job titles. Includes section heading and CTA.

**Best for**:
- Customer testimonials sections
- Social proof displays
- Review showcases

**Fields**:
| Field | Type | Description |
|-------|------|-------------|
| Subheading | Text (required) | Small text above heading |
| Heading | Text (required) | Section headline |
| CTA Text | Text (required) | Button text |
| CTA Link | Link (required) | Button destination |
| Testimonials | Search List Box | Select from Testimonials container |

---

#### 10. Testimonial (ID: 28, Reference: `Testimonial`)
**Visual**: Single testimonial display with quote, photo, name, and title.

**Best for**:
- Featuring a single prominent testimonial
- Quote highlights

**Fields**:
| Field | Type | Description |
|-------|------|-------------|
| Testimonial | Dropdown | Select single testimonial from Testimonials container |

---

#### 11. Logo Strip (ID: 19, Reference: `LogoStrip`)
**Visual**: Horizontal row of company logos with optional CTA text and button.

**Best for**:
- Client logos
- Partner logos
- Trust indicators

**Fields**:
| Field | Type | Description |
|-------|------|-------------|
| CTA Description | Text | Text before the CTA link |
| CTA | Link | Optional action button |
| Logos | Nested Grid | Logo items using LogoItem model |

**Nested LogoItem Fields**:
| Field | Type | Description |
|-------|------|-------------|
| Title | Text | Logo alt text/company name |
| Logo | Image | Logo image |

---

#### 12. Personalized Logo Strip (ID: 57, Reference: `PersonalizedLogoStrip`)
**Visual**: Same as Logo Strip but pulls from shared Customers list with personalization.

**Best for**:
- Audience-specific client logos
- Regional partner displays

---

### Data Display Components

#### 13. Company Stats (ID: 37, Reference: `CompanyStats`)
**Visual**: Section with animated statistics counters, background image, and descriptive text.

**Best for**:
- Key metrics display
- Achievement highlights
- Impact statistics

**Fields**:
| Field | Type | Description |
|-------|------|-------------|
| Section Title | Text (required) | Small label text |
| Heading | Text (required) | Main headline |
| Description | LongText (required) | Supporting text |
| Background Image | Image | Background decoration |
| Stats | Nested Grid | Stat items using Stat model |

**Nested Stat Fields**:
| Field | Type | Description |
|-------|------|-------------|
| Name | Text | Stat label (e.g., "Happy Customers") |
| Value | Text | Stat value (e.g., "10,000+") |

**Visual Example**: Left side has text, right side shows 3-4 large animated numbers

---

#### 14. Pricing Cards (ID: 30, Reference: `PricingCards`)
**Visual**: Side-by-side pricing tier cards with features, prices, and CTAs.

**Best for**:
- Pricing pages
- Plan comparisons
- Subscription options

**Fields**:
| Field | Type | Description |
|-------|------|-------------|
| Title | Text | Section title |
| Subtitle | LongText | Section description |
| Pricing Tiers | Nested Grid | Tier cards using PricingTier model |

**Note**: Supports region-based personalization for different pricing.

---

#### 15. Pricing Table (ID: 31, Reference: `PricingTable`)
**Visual**: Feature comparison table with checkmarks and pricing.

**Best for**:
- Detailed feature comparisons
- Plan feature matrices

**Fields**:
| Field | Type | Description |
|-------|------|-------------|
| Title | Text | Table title |
| Subtitle | Text | Table description |
| Features JSON | LongText (required) | JSON structure for the table |

---

### Team & People Components

#### 16. Team Listing (ID: 36, Reference: `TeamListing`)
**Visual**: Grid of team member cards with photos, names, and titles.

**Best for**:
- Team pages
- About us sections
- Leadership displays

**Fields**:
| Field | Type | Description |
|-------|------|-------------|
| Heading | Text (required) | Section title |
| Team | Dropdown | Select from Authors list |

---

### Blog Components

#### 17. Post Listing (ID: 24, Reference: `PostListing`)
**Visual**: Grid of blog post cards with images, titles, excerpts, and pagination.

**Best for**:
- Blog index pages
- News sections
- Article listings

**Fields**: None (automatically pulls from Posts container)

---

#### 18. Post Details (ID: 23, Reference: `PostDetails`)
**Visual**: Full blog post layout with featured image, title, author, date, and content.

**Best for**:
- Individual blog post pages

**Fields**: None (uses dynamic page data)

---

### Interactive Components

#### 19. Contact Us (ID: 51, Reference: `ContactUs`)
**Visual**: Contact form with heading, description, input fields, and office information.

**Best for**:
- Contact pages
- Lead capture forms
- Support forms

**Fields**:
| Field | Type | Description |
|-------|------|-------------|
| Heading | Text | Form title |
| Description | Text | Form description |
| Submit URL | Text | Form submission endpoint |
| Success Message | Text | Message after successful submission |
| Error Message | Text | Message on error |
| Loading Message | Text | Message while submitting |
| Office Address | Text | Contact address |
| Phone Number | Text | Contact phone |
| Email Address | Text | Contact email |

---

#### 20. Frequently Asked Questions (ID: 27, Reference: `FrequentlyAskedQuestions`)
**Visual**: Expandable accordion-style FAQ section.

**Best for**:
- FAQ pages
- Help sections
- Common questions

**Fields**:
| Field | Type | Description |
|-------|------|-------------|
| Subheading | Text | Small text above heading |
| Heading | Text | Section headline |
| FAQs | Nested Grid | FAQ items using FAQItem model |

**Nested FAQItem Fields**:
| Field | Type | Description |
|-------|------|-------------|
| Question | Text | The question |
| Answer | HTML | The answer content |

---

## Step-by-Step Workflow

### Step 1: Analyze the Design

When given a design (screenshot, mockup, or description):

1. **Identify sections from top to bottom** - Break the design into distinct sections
2. **Match each section to a component** - Use the Component Visual Index above
3. **Note content requirements** - Identify what text, images, and data are needed
4. **Plan nested content** - Identify cards, items, or lists within components

### Step 2: Get Page Structure Information

```
1. Call mcp__Agility-CMS__get_sitemaps to list available sitemaps
2. Call mcp__Agility-CMS__get_sitemap to find existing pages and get parentPageID
3. Call mcp__Agility-CMS__get_page_models to confirm page template availability
4. Call mcp__Agility-CMS__get_component_models to get component model IDs
```

### Step 3: Prepare Component Content

For each component you need to add, prepare the content:

1. **Get the component model ID** from the component models list
2. **Prepare field values** based on the design
3. **For nested content** (BentoCards, FAQs, Stats, etc.), prepare arrays of items

### Step 4: Create the Page with Components

Use `mcp__Agility-CMS__save_page` to create the page with all components:

```json
{
  "instanceGuid": "b25d1ca1-u",
  "locale": "en-us",
  "page": {
    "pageType": "static",
    "pageID": null,
    "name": "page-slug",
    "title": "Page Title",
    "menuText": "Menu Text",
    "modelName": "Main Template",
    "parentPageID": -1,
    "zones": {
      "main-content-zone": [
        {
          "component": "ComponentReferenceName",
          "item": {
            "fields": {
              "heading": "Content from design",
              "description": "More content"
            },
            "properties": {
              "componentModelID": 14
            }
          }
        }
      ]
    }
  }
}
```

### Step 5: Handle Nested Content

For components with nested grids (BentoSection, FAQs, Stats, etc.), you need to:

1. The nested items will be created automatically when you save the page
2. The nested content reference name is auto-generated
3. After page creation, you can add items to the nested lists

**Example for BentoSection with cards**:
```json
{
  "component": "BentoSection",
  "item": {
    "fields": {
      "subheading": "Our Features",
      "heading": "Everything you need to succeed"
    },
    "properties": {
      "componentModelID": 16
    }
  }
}
```

After saving the page, use `mcp__Agility-CMS__save_content_items` to add bento cards to the auto-created nested list.

### Step 6: Generate Links

After creating the page, provide these links:

**Agility CMS Manager Link**:
```
https://app.agilitycms.com/instance/b25d1ca1-u/en-us/pages/page-{pageID}
```

**Preview Link** (for unpublished content):
```
https://mach-mcp-demo-one.publishwithagility.com/{page-path}?AgilityChannelID=1&lang=en-us&agilitypreviewkey=OSq%2fhu2jBm8puht9c2ElIRMNUaKoXVJUrloS21c%2f6rikcXMI2z3Z5HzFtkvzmnH9JocWFtSruKQTdPr7m5%2bVkQ%3d%3d&agilityts={timestamp}
```

**Public Link** (after publishing):
```
https://mach-mcp-demo-one.publishwithagility.com/{page-path}
```

Generate timestamp as `YYYYMMDDHHmmss` (e.g., `20260121043000`).

---

## Common Page Patterns

### Landing Page Pattern
1. **Background Hero** - Bold headline with gradient, 2 CTAs
2. **Logo Strip** - Trusted by logos
3. **Bento Section** - Feature highlights
4. **Testimonials** - Social proof
5. **Company Stats** - Key metrics
6. **Contact Us** or CTA section

### About Us Page Pattern
1. **Background Hero** - Company mission
2. **Team Listing** - Leadership/team
3. **Company Stats** - Achievements
4. **Testimonials** - Client feedback

### Product Page Pattern
1. **Hero** - Product intro with image
2. **Bento Section** - Features
3. **Pricing Cards** - Pricing options
4. **FAQ** - Common questions
5. **Testimonials** - Reviews

### Blog/Content Page Pattern
1. **Header** - Section title
2. **Post Listing** - Article grid

### Contact Page Pattern
1. **Header** - Contact us heading
2. **Contact Us** - Form and details
3. **FAQ** - Common questions

---

## Example: Creating a Landing Page

**Design Description**: Landing page with hero, features, testimonials, and contact form.

**Step 1: Map components**:
- Hero section with gradient → `BackgroundHero`
- 4 feature cards → `BentoSection`
- 3 testimonials → `Testimonials`
- Contact form → `ContactUs`

**Step 2: Get component IDs**:
- BackgroundHero: 14
- BentoSection: 16
- Testimonials: 33
- ContactUs: 51

**Step 3: Create page**:
```json
{
  "instanceGuid": "b25d1ca1-u",
  "locale": "en-us",
  "page": {
    "pageType": "static",
    "pageID": null,
    "name": "landing",
    "title": "Welcome to Our Product",
    "menuText": "Home",
    "modelName": "Main Template",
    "parentPageID": -1,
    "zones": {
      "main-content-zone": [
        {
          "component": "BackgroundHero",
          "item": {
            "fields": {
              "heading": "Transform Your Business",
              "description": "The all-in-one platform for modern teams",
              "backgroundType": "yellow-pink"
            },
            "properties": { "componentModelID": 14 }
          }
        },
        {
          "component": "BentoSection",
          "item": {
            "fields": {
              "subheading": "Features",
              "heading": "Everything you need"
            },
            "properties": { "componentModelID": 16 }
          }
        },
        {
          "component": "ContactUs",
          "item": {
            "fields": {
              "heading": "Get in Touch",
              "description": "We'd love to hear from you"
            },
            "properties": { "componentModelID": 51 }
          }
        }
      ]
    }
  }
}
```

**Step 4: Return links**:
- CMS: `https://app.agilitycms.com/instance/b25d1ca1-u/en-us/pages/page-{newPageID}`
- Preview: `https://mach-mcp-demo-one.publishwithagility.com/landing?AgilityChannelID=1&lang=en-us&agilitypreviewkey=...&agilityts=...`

---

## Component Model ID Quick Reference

| Component | Model ID | Reference Name |
|-----------|----------|----------------|
| Background Hero | 14 | BackgroundHero |
| Bento Section | 16 | BentoSection |
| Carousel | 50 | carousel |
| Company Stats | 37 | CompanyStats |
| Contact Us | 51 | ContactUs |
| FAQ | 27 | FrequentlyAskedQuestions |
| Header | 25 | Header |
| Hero | 34 | Hero |
| Logo Strip | 19 | LogoStrip |
| Personalized Background Hero | 61 | PersonalizedBackgroundHero |
| Personalized Logo Strip | 57 | PersonalizedLogoStrip |
| Post Details | 23 | PostDetails |
| Post Listing | 24 | PostListing |
| Pricing Cards | 30 | PricingCards |
| Pricing Table | 31 | PricingTable |
| A/B Test Hero | 40 | ABTestHero |
| Team Listing | 36 | TeamListing |
| Testimonial | 28 | Testimonial |
| Testimonials | 33 | Testimonials |

---

## Tips for Design Analysis

1. **Look for visual hierarchy** - Large text at top = Hero component
2. **Count items** - Multiple cards = Bento or grid component
3. **Check for interactivity** - Expandable items = FAQ
4. **Identify patterns** - Logos in a row = Logo Strip
5. **Note layout** - 50/50 split = Hero component
6. **Check for forms** - Input fields = Contact Us
7. **Look for numbers** - Statistics = Company Stats
8. **Find quotes** - Testimonial text with photos = Testimonials

---

## Troubleshooting

**Component not rendering**: Ensure the component reference name matches exactly (case-insensitive but must match)

**Nested content empty**: Nested grid content needs to be added separately after page creation using `save_content_items`

**Page not showing**: Check that:
1. Page is added to correct sitemap
2. Parent page ID is correct
3. Page model name matches exactly ("Main Template")

**Preview not working**: Ensure preview key and timestamp are correctly formatted
