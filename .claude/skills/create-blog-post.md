# Create Blog Post Skill

Create a new blog post in Agility CMS using the MCP server tools.

## Instance Configuration

- **Instance GUID**: `b25d1ca1-u`
- **Default Locale**: `en-us`
- **Container Reference Name**: `Posts`
- **Default Author**: Joel Varty (ContentID: 4)

## Post Model Fields

The Post model (modelID: 11) has the following fields:

| Field Name | Type | Required | Description |
|------------|------|----------|-------------|
| Heading | Text | Yes | The post title/heading |
| Slug | Text | Yes | URL-friendly slug (lowercase, hyphens) |
| PostDate | Date | Yes | Publication date (YYYY-MM-DD format) |
| Content | Html | Yes | Main post content (HTML) |
| Image | ImageAttachment | No | Main post image |
| Category | LinkedContentDropdown | No | Links to Categories container |
| CategoryID | Integer | No | Auto-populated from Category selection |
| CategoryName | Text | No | Auto-populated from Category selection |
| Author | LinkedContentDropdown | No | Links to Authors container |
| AuthorID | Integer | No | Auto-populated from Author selection |
| AuthorName | Text | No | Auto-populated from Author selection |
| Tags | LinkedContentSearchListBox | No | Links to Tags container |
| TagIDs | Text | No | Comma-separated tag IDs |
| TagNames | Text | No | Comma-separated tag names |

## Available Categories

| ContentID | Name |
|-----------|------|
| 7 | General Interest |
| 5 | News |
| 6 | Industry Event |
| 61 | Knowledge |

## Available Authors

| ContentID | Name |
|-----------|------|
| 110 | Michael Foster |
| 4 | Joel Varty |
| 59 | Emily Selman |
| 60 | Leo Krasner |
| 58 | Vincent Dries |

## Available Tags

| ContentID | Name |
|-----------|------|
| 8 | A.I. |
| 9 | Technology |
| 10 | Commerce |
| 11 | Trends |

## Step-by-Step Instructions

### Step 1: Gather Post Information

Ask the user for:
1. **Heading** (required): The post title
2. **Content** (required): The main content (can be plain text, will be wrapped in HTML)
3. **Post Date** (required): Date in YYYY-MM-DD format, or use today's date
4. **Slug** (required): URL-friendly version of the title (auto-generate if not provided)
5. **Category** (optional): Select from available categories above
6. **Tags** (optional): Select from available tags above
7. **Image** (optional): Path to a local image file to upload

**Note:** The author is always set to **Joel Varty** (ContentID: 4) by default.

### Step 2: Upload Image (if provided)

If the user provides an image, follow this workflow:

1. **Initialize the upload** using the `mcp__Agility-CMS__initialize_media_upload` tool:
   ```
   instanceGuid: "b25d1ca1-u"
   fileName: "the-image-filename.jpg"
   folderPath: "posts"
   ```

2. **The tool returns an `uploadUrl`** - this is a temporary signed URL

3. **Upload the file to the uploadUrl** using a POST request with the Bash tool:
   ```bash
   curl -X POST "<uploadUrl>" \
     -F "file=@/path/to/local/image.jpg"
   ```

4. **Parse the response** to get the final asset URL from the response JSON

5. **Use the asset URL** in the Image field when saving the content item

### Step 3: Prepare the Content Item

Build the content item object with these fields:

```json
{
  "contentID": -1,
  "referenceName": "Posts",
  "fields": {
    "Heading": "Your Post Title",
    "Slug": "your-post-title",
    "PostDate": "2026-01-20",
    "Content": "<p>Your HTML content here</p>",
    "Category": "Categories",
    "CategoryID": 7,
    "CategoryName": "General Interest",
    "Author": "Authors",
    "AuthorID": 4,
    "AuthorName": "Joel Varty",
    "Tags": "Tags",
    "TagIDs": "8,9",
    "TagNames": "A.I.,Technology",
    "Image": {
      "url": "https://cdn.agilitycms.com/...",
      "label": "Image description"
    }
  }
}
```

**Important Notes for Linked Content Fields:**
- The `Category`, `Author`, and `Tags` field values should be set to the container reference name (`Categories`, `Authors`, `Tags`)
- The actual selected values go in the ID and Name fields (`CategoryID`, `AuthorID`, `TagIDs`)
- For Tags (multi-select), use comma-separated values in `TagIDs` and `TagNames`

### Step 4: Save the Content Item

Use the `mcp__Agility-CMS__save_content_items` tool:

```
instanceGuid: "b25d1ca1-u"
locale: "en-us"
items: [<your content item object>]
```

### Step 5: Confirm Success

The tool will return an array of content IDs. Report the new content ID to the user and provide links to:

**1. View in Agility CMS Manager:**
```
https://app.agilitycms.com/instance/b25d1ca1-u/en-us/content/list-9/listitem-{contentID}
```

**2. Preview the post on the website:**
```
https://mach-mcp-demo-one.publishwithagility.com/blog?ContentID={contentID}&lang=en-us&agilitypreviewkey=OSq%2fhu2jBm8puht9c2ElIRMNUaKoXVJUrloS21c%2f6rikcXMI2z3Z5HzFtkvzmnH9JocWFtSruKQTdPr7m5%2bVkQ%3d%3d&agilityts={timestamp}
```

For the timestamp, use the current date/time in format `YYYYMMDDHHmmss` (e.g., `20260121023131`).

For example, if the contentID is 234, the URLs would be:
```
CMS: https://app.agilitycms.com/instance/b25d1ca1-u/en-us/content/list-9/listitem-234
Preview: https://mach-mcp-demo-one.publishwithagility.com/blog?ContentID=234&lang=en-us&agilitypreviewkey=OSq%2fhu2jBm8puht9c2ElIRMNUaKoXVJUrloS21c%2f6rikcXMI2z3Z5HzFtkvzmnH9JocWFtSruKQTdPr7m5%2bVkQ%3d%3d&agilityts=20260121023131
```

## Example Usage

**User**: Create a blog post about AI trends in 2026

**Assistant Actions**:
1. Generate a heading: "AI Trends to Watch in 2026"
2. Generate a slug: "ai-trends-to-watch-in-2026"
3. Use today's date: "2026-01-20"
4. Write content about AI trends
5. Suggest category: "Technology" or "General Interest"
6. Set author to Joel Varty (ContentID: 4)
7. Suggest tags: "A.I.", "Technology", "Trends"
8. Ask if user wants to include an image

## Image Upload Workflow Details

The image upload uses a two-step process:

1. **Initialize Upload**: Call `initialize_media_upload` with:
   - `instanceGuid`: The Agility instance GUID
   - `fileName`: Name for the uploaded file (include extension)
   - `folderPath`: Set to `"posts"` for post images

2. **Upload File**: The initialization returns an `uploadUrl`. Upload the file to this URL using curl or similar HTTP client.

3. **Use URL**: After upload, use the returned asset URL in the Image field object:
   ```json
   {
     "url": "https://cdn.agilitycms.com/b25d1ca1-u/posts/your-image.jpg",
     "label": "Alt text for the image"
   }
   ```

## Error Handling

- If a field validation fails, the save will return an error
- Ensure required fields (Heading, Slug, PostDate, Content) are always provided
- Slug should be lowercase with hyphens, no spaces or special characters
- Content should be valid HTML (at minimum wrap in `<p>` tags)
