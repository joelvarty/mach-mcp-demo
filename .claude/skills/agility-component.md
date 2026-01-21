# Agility Component Creation Skill

This skill guides you through creating a complete Agility CMS component, including:
1. Creating the Component Model in Agility CMS
2. Creating any required Content Models for nested data
3. Creating Containers for content lists
4. Generating the React/TypeScript component code
5. Registering the component in the index
6. Adding the component to a page
7. Generating preview links

## Prerequisites

Before starting, ensure you have access to the Agility MCP tools and know the instance GUID. For this project:
- **Instance GUID**: `b25d1ca1-u` (MACH MCP Show and Tell)
- **Default Locale**: `en-us`
- **Sitemap ID**: `1` (Website)
- **Page Model**: `Main Template`

## Step 1: Gather Instance Information

First, verify the Agility instance and get current models:

```
1. Call mcp__Agility-CMS__get_available_instances to verify access
2. Call mcp__Agility-CMS__get_locales with instanceGuid to get locales
3. Call mcp__Agility-CMS__get_component_models with instanceGuid to see existing components
4. Call mcp__Agility-CMS__get_content_models with instanceGuid to see existing content models
5. Call mcp__Agility-CMS__get_containers with instanceGuid to see existing containers
```

## Step 2: Design the Component Model

Based on the user's requirements, design the component model fields. Available field types:

### Basic Field Types
- **Text**: Short text field (up to specified length)
- **LongText**: Multi-line text area
- **Html**: Rich text editor
- **Integer**: Whole numbers
- **Decimal**: Numbers with decimals
- **Boolean**: True/false checkbox
- **Date**: Date picker (with optional time)
- **DropdownList**: Selection from predefined choices
- **ImageAttachment**: Image upload field
- **FileAttachment**: File upload field
- **Link**: URL with text and target

### Linked Content Field Types (for nested data)
- **LinkedContentDropdown**: Select single item from content list
- **LinkedContentCheckboxes**: Select multiple items as checkboxes
- **LinkedContentSearchListBox**: Searchable multi-select
- **LinkedContentSharedGrid**: Grid view of shared content list
- **LinkedContentNestedGrid**: Grid of nested/child items (creates child list per parent)
- **LinkedContentSharedLink**: Link to shared content
- **LinkedContentNestedLink**: Link to nested/child content

### UI Organization Fields
- **Tab**: Creates a new tab section in the UI
- **CustomSection**: Display informational text/HTML

## Step 3: Create Content Models (if needed)

If your component uses nested content (like cards in a grid), create the content model FIRST:

```typescript
// Example: Creating a content model for nested items
mcp__Agility-CMS__save_content_model({
  instanceGuid: "b25d1ca1-u",
  model: {
    id: -1,  // -1 for new model
    displayName: "Feature Card",
    referenceName: "FeatureCard",
    description: "Used in the Features Section component",
    fields: [
      { type: "Text", name: "Title", label: "Title", required: true },
      { type: "LongText", name: "Description", label: "Description" },
      { type: "ImageAttachment", name: "Icon", label: "Icon" },
      { type: "Link", name: "Link", label: "Link" }
    ]
  }
})
```

## Step 4: Create Containers (if needed)

For content lists that need to be shared or dynamic, create containers:

```typescript
// Example: Creating a container for a content list
mcp__Agility-CMS__save_container({
  instanceGuid: "b25d1ca1-u",
  container: {
    ID: null,  // null for new container
    displayName: "Feature Cards",
    referenceName: "FeatureCards",
    modelID: <modelID>,  // ID from the content model you created
    modelTypeID: 1,  // 1 = List, 0 = Single Item
    isShared: true,  // true to show in content listing
    isDynamicPageList: false,
    defaultGridColumns: [
      { sortOrder: 0, fieldName: "Title", label: "Title", isDefaultSort: true, sortDirection: "asc", typeName: "Text" },
      { sortOrder: 1, fieldName: "createddate", label: "Modified", isDefaultSort: false, sortDirection: "desc", typeName: "DateTime" }
    ]
  }
})
```

## Step 5: Create the Component Model

Create the component model in Agility CMS:

```typescript
// Example: Creating a component model with nested content
mcp__Agility-CMS__save_component_model({
  instanceGuid: "b25d1ca1-u",
  model: {
    id: -1,  // -1 for new model
    displayName: "Features Section",
    referenceName: "FeaturesSection",
    description: "A section displaying feature cards in a grid layout",
    fields: [
      { type: "Tab", name: "tab_Content", label: "Content" },
      { type: "Text", name: "Heading", label: "Heading", required: true },
      { type: "LongText", name: "Subheading", label: "Subheading" },
      {
        type: "LinkedContentNestedGrid",
        name: "FeatureCards",
        label: "Feature Cards",
        contentModel: "FeatureCard",  // Reference to content model
        renderAs: "grid",
        isNested: true,
        linkedContentNestedTypeID: 1,  // 1 = List
        columns: "Title,createddate"
      }
    ]
  }
})
```

## Step 6: Generate the React Component

Create the React component following project conventions:

### File Location
`src/components/agility-components/FeaturesSection.tsx`

### TypeScript Interfaces
```typescript
import { getContentItem } from "@/lib/cms/getContentItem"
import { getContentList } from "@/lib/cms/getContentList"
import type { ContentItem, ImageField, UnloadedModuleProps, URLField } from "@agility/nextjs"

// Interface for the component fields
interface IFeaturesSection {
  heading: string
  subheading: string
  featureCards: { referencename: string }  // Nested content returns referencename
}

// Interface for nested content items
interface IFeatureCard {
  title: string
  description: string
  icon: ImageField
  link: URLField
}
```

### Component Structure
```typescript
export const FeaturesSection = async ({ module, languageCode }: UnloadedModuleProps) => {
  // Fetch main component content
  const {
    fields: { heading, subheading, featureCards: { referencename } },
    contentID,
  } = await getContentItem<IFeaturesSection>({
    contentID: module.contentid,
    languageCode,
  })

  // Fetch nested content using referencename
  const cards = await getContentList<IFeatureCard>({
    referenceName: referencename,
    languageCode,
    take: 50,
  })

  return (
    <section data-agility-component={contentID} className="py-16">
      <div className="container mx-auto px-4">
        <h2 data-agility-field="heading" className="text-3xl font-bold">{heading}</h2>
        {subheading && (
          <p data-agility-field="subheading" className="mt-4 text-gray-600">{subheading}</p>
        )}
        <div className="mt-10 grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
          {cards.items.map((item) => {
            const { fields: { title, description, icon, link }, contentID: cardID } = item as ContentItem<IFeatureCard>
            return (
              <div key={cardID} data-agility-component={cardID} className="p-6 border rounded-lg">
                {icon && <img src={icon.url} alt={icon.label || title} className="w-12 h-12" />}
                <h3 data-agility-field="title" className="mt-4 text-xl font-semibold">{title}</h3>
                <p data-agility-field="description" className="mt-2 text-gray-600">{description}</p>
                {link && <a href={link.href} className="mt-4 inline-block text-blue-600">{link.text}</a>}
              </div>
            )
          })}
        </div>
      </div>
    </section>
  )
}
```

### Key Patterns to Follow
1. **Use async components** - All CMS components should be async for data fetching
2. **Add data-agility-component** - Add to container element with contentID
3. **Add data-agility-field** - Add to field containers for inline editing
4. **Use getContentItem** - For fetching the main component content
5. **Use getContentList** - For fetching nested content using referencename
6. **Use AgilityPic** - For rendering Agility images (import from @agility/nextjs)
7. **Use renderHTML** - For rendering rich text (import from @agility/nextjs)

## Step 7: Register the Component

Add the component to `src/components/agility-components/index.ts`:

```typescript
// Add import at the top
import { FeaturesSection } from "./FeaturesSection"

// Add to allModules array
const allModules = [
  // ... existing modules
  { name: "FeaturesSection", module: FeaturesSection },
]
```

## Step 8: Add Component to a Page

Use the save_page tool to add the component to a page:

```typescript
// First, get the sitemap to find the target page
mcp__Agility-CMS__get_sitemap({ instanceGuid: "b25d1ca1-u", locale: "en-us" })

// Get the existing page details
mcp__Agility-CMS__get_page({ instanceGuid: "b25d1ca1-u", locale: "en-us", pageID: <pageID> })

// Create or update the page with the new component
mcp__Agility-CMS__save_page({
  instanceGuid: "b25d1ca1-u",
  locale: "en-us",
  page: {
    pageType: "static",
    pageID: <pageID>,  // null for new page, ID for existing
    name: "features",
    title: "Features",
    menuText: "Features",
    modelName: "Main Template",
    parentPageID: -1,  // -1 for root level
    zones: {
      "main-content-zone": [
        {
          component: "FeaturesSection",
          item: {
            fields: {
              heading: "Our Features",
              subheading: "Discover what we offer"
            },
            properties: {
              componentModelID: <componentModelID>  // Get from get_component_models
            }
          }
        }
      ]
    }
  }
})
```

## Step 9: Generate Preview and Page Links

### Preview Link Format
The preview link follows this pattern:
```
https://<site-domain>/<page-path>?AgilityChannelID=<channelID>&lang=<locale>&agilitypreviewkey=<previewKey>&agilityts=<timestamp>
```

For this project:
- **Site Domain**: `mach-mcp-demo-one.publishwithagility.com`
- **Channel ID**: `1` (Website sitemap ID)
- **Locale**: `en-us`
- **Preview Key**: URL-encoded security key (from API)
- **Timestamp**: Current timestamp in format YYYYMMDDHHMMSS

### Example Preview Link
```
https://mach-mcp-demo-one.publishwithagility.com/about-us?AgilityChannelID=1&lang=en-us&agilitypreviewkey=OSq%2fhu2jBm8puht9c2ElIRMNUaKoXVJUrloS21c%2f6rikcXMI2z3Z5HzFtkvzmnH9JocWFtSruKQTdPr7m5%2bVkQ%3d%3d&agilityts=20260121023539
```

### Page Link (Public)
The public page link is simply:
```
https://<site-domain>/<page-path>
```

Example: `https://mach-mcp-demo-one.publishwithagility.com/features`

### Component Link (with anchor)
To link directly to a component on a page:
```
https://<site-domain>/<page-path>#<contentID>
```

Example: `https://mach-mcp-demo-one.publishwithagility.com/features#123`

### Generating Links Programmatically

```typescript
// Generate preview link
function generatePreviewLink(pagePath: string, locale: string = 'en-us'): string {
  const domain = 'mach-mcp-demo-one.publishwithagility.com'
  const channelID = 1
  const previewKey = 'OSq%2fhu2jBm8puht9c2ElIRMNUaKoXVJUrloS21c%2f6rikcXMI2z3Z5HzFtkvzmnH9JocWFtSruKQTdPr7m5%2bVkQ%3d%3d'
  const timestamp = new Date().toISOString().replace(/[-:T.Z]/g, '').slice(0, 14)

  return `https://${domain}/${pagePath}?AgilityChannelID=${channelID}&lang=${locale}&agilitypreviewkey=${previewKey}&agilityts=${timestamp}`
}

// Generate public page link
function generatePageLink(pagePath: string): string {
  const domain = 'mach-mcp-demo-one.publishwithagility.com'
  return `https://${domain}/${pagePath}`
}

// Generate component anchor link
function generateComponentLink(pagePath: string, contentID: number): string {
  return `${generatePageLink(pagePath)}#${contentID}`
}
```

## Complete Workflow Example

Here's a complete workflow for creating a "Testimonials Grid" component:

### 1. Create Content Model for Testimonial Item
```typescript
mcp__Agility-CMS__save_content_model({
  instanceGuid: "b25d1ca1-u",
  model: {
    id: -1,
    displayName: "Testimonial Card",
    referenceName: "TestimonialCard",
    description: "A testimonial card for the testimonials grid",
    fields: [
      { type: "Text", name: "Name", label: "Customer Name", required: true },
      { type: "Text", name: "Title", label: "Job Title" },
      { type: "Text", name: "Company", label: "Company" },
      { type: "LongText", name: "Quote", label: "Quote", required: true },
      { type: "ImageAttachment", name: "Avatar", label: "Avatar Photo" },
      { type: "Integer", name: "Rating", label: "Rating (1-5)" }
    ]
  }
})
```

### 2. Create Component Model
```typescript
mcp__Agility-CMS__save_component_model({
  instanceGuid: "b25d1ca1-u",
  model: {
    id: -1,
    displayName: "Testimonials Grid",
    referenceName: "TestimonialsGrid",
    description: "A grid of customer testimonials",
    fields: [
      { type: "Tab", name: "tab_Content", label: "Content" },
      { type: "Text", name: "Heading", label: "Heading", required: true },
      { type: "LongText", name: "Subheading", label: "Subheading" },
      {
        type: "LinkedContentNestedGrid",
        name: "Testimonials",
        label: "Testimonials",
        contentModel: "TestimonialCard",
        renderAs: "grid",
        isNested: true,
        linkedContentNestedTypeID: 1,
        columns: "Name,Company,createddate"
      },
      { type: "Tab", name: "tab_Settings", label: "Settings" },
      {
        type: "DropdownList",
        name: "Columns",
        label: "Grid Columns",
        choices: [
          { label: "2 Columns", value: "2" },
          { label: "3 Columns", value: "3" },
          { label: "4 Columns", value: "4" }
        ],
        defaultValue: "3"
      }
    ]
  }
})
```

### 3. Create React Component
Create file: `src/components/agility-components/TestimonialsGrid.tsx`

### 4. Register in Index
Update: `src/components/agility-components/index.ts`

### 5. Add to Page
Use `mcp__Agility-CMS__save_page` to add to a page

### 6. Generate Links
- Preview: `https://mach-mcp-demo-one.publishwithagility.com/about-us?AgilityChannelID=1&lang=en-us&agilitypreviewkey=...&agilityts=...`
- Public: `https://mach-mcp-demo-one.publishwithagility.com/about-us`

## Field Type Reference

### Text Field
```typescript
{
  type: "Text",
  name: "FieldName",
  label: "Display Label",
  required: true,
  length: 100,  // Max characters
  defaultValue: "Default text",
  regexValidationPattern: "^[A-Z]",
  regexValidationMessage: "Must start with uppercase"
}
```

### Image Attachment Field
```typescript
{
  type: "ImageAttachment",
  name: "Image",
  label: "Image",
  required: false,
  altTextRequired: true,
  imageWidth: 800,
  imageHeight: 600,
  imageWidthCheck: true,
  imageHeightCheck: true,
  validFileTypes: "*.jpg,*.png,*.webp"
}
```

### Linked Content Dropdown
```typescript
{
  type: "LinkedContentDropdown",
  name: "Category",
  label: "Category",
  contentModel: "Category",
  contentView: "Categories",  // Container reference name
  renderAs: "dropdown",
  displayColumn: "Title",
  saveValueToField: "CategoryID",  // Hidden field for ID
  saveTextToField: "CategoryName"  // Hidden field for text
}
// Also add hidden fields:
{ type: "Integer", name: "CategoryID", label: "Category ID", hidden: true }
{ type: "Text", name: "CategoryName", label: "Category Name", hidden: true }
```

### Linked Content Nested Grid
```typescript
{
  type: "LinkedContentNestedGrid",
  name: "Items",
  label: "Items",
  contentModel: "ItemModel",
  renderAs: "grid",
  isNested: true,
  linkedContentNestedTypeID: 1,  // 1 = List, 0 = Single
  columns: "Title,createddate,username"
}
```

## Error Handling

Common issues and solutions:

1. **Component not rendering**: Ensure it's registered in `index.ts` with exact name match
2. **Nested content empty**: Use `referencename` property, not `contentid`
3. **Field name case**: Field names are case-insensitive in Agility but TypeScript interfaces should use lowercase
4. **Missing images**: Always use `AgilityPic` component for Agility images
5. **Rich text not rendering**: Use `renderHTML()` from `@agility/nextjs`

## Summary

1. **Plan** the component structure and nested content needs
2. **Create content models** for any nested data
3. **Create the component model** in Agility CMS
4. **Generate React component** following project patterns
5. **Register** in the component index
6. **Add to page** using save_page tool
7. **Generate links** for preview and public access

Remember: Always use async components, add data-agility attributes for editing, and fetch nested content using the `referencename` field.
