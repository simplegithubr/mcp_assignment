# LinkedIn Content and Design Generator

Complete end-to-end workflow for creating professional LinkedIn posts with optimized Canva designs.

## Purpose

Generate a complete LinkedIn content package:
- High-engagement post copy
- Professional Canva design instructions
- Aligned visual and written messaging
- Ready-to-publish content

## Workflow Overview

This skill orchestrates two specialized skills:
1. **LinkedIn Post Generation** - Creates compelling post copy
2. **Design Optimization** - Generates matching visual design

The workflow ensures content-design alignment for maximum impact.

## Input Required

**Topic**: A subject, idea, lesson, or story for the LinkedIn post

Examples:
- "Learning to delegate as a new manager"
- "My biggest career mistake"
- "Why code reviews matter"
- "The importance of saying no"
- "Leadership lessons from failure"

## Execution Steps

### Step 1: Understand the Topic
- Clarify the main message or insight
- Identify the target audience
- Determine the post tone (educational, personal, inspirational, etc.)
- Extract key themes and takeaways

### Step 2: Generate LinkedIn Post
Using the `linkedin-post-generation` skill guidelines:
- Create a powerful hook (scroll-stopping first line)
- Build narrative with context/problem
- Share specific insight or solution
- Provide memorable takeaway
- End with engaging question
- Include 3-5 relevant hashtags
- Target 150-300 words
- Maintain professional, authentic tone

### Step 3: Extract Design Requirements
From the generated post, identify:
- Key phrase for visual focus (5-8 words)
- Tone and emotion (professional, inspiring, data-driven, etc.)
- Main message or statistic to highlight
- Overall content type (story, education, insight, data)

### Step 4: Generate Design Concept
Using the `design-optimization` skill guidelines:
- Select appropriate template type
- Define visual hierarchy
- Choose typography that matches tone
- Select color palette from brand guidelines
- Create layout that reinforces message
- Ensure design-content alignment

### Step 5: Create Detailed Canva Instructions
Provide step-by-step Canva instructions:
- Exact dimensions (1080x1080px)
- Specific fonts, sizes, and colors (with hex codes)
- Element positioning and spacing
- Layer organization
- Export specifications

### Step 6: Verify Alignment
Confirm:
- Design reinforces post's key message
- Visual tone matches written tone
- Design is scannable in 2-3 seconds
- Mobile-friendly and readable
- Professional appearance maintained

### Step 7: Check Canva MCP Integration
- If Canva MCP server is authenticated, note potential for direct design creation
- If not authenticated, provide manual Canva instructions
- Include authentication steps if needed

## Output Format

Present results in this exact structure:

```markdown
# LinkedIn Post

[Full post content with:
- Hook
- Context/Problem
- Insight/Solution
- Key Takeaway
- Call to Action Question
- Hashtags]

---

# Canva Design Brief

## Design Concept
[Brief description of design approach and rationale]

## Template Type
[Which template from design-optimization skill]

## Visual Focus
[The key phrase or element that dominates the design]

## Design-Content Alignment
[How the design reinforces the post message]

---

# Design Elements

## Layout
- Dimensions: 1080x1080px
- Structure: [Describe spatial organization]
- Template: [Template name]

## Typography
- Headline: [Font] [Weight] [Size]pt - [Color with hex]
- Body: [Font] [Weight] [Size]pt - [Color with hex]
- Alignment: [Left/Center/Right]

## Color Palette
- Background: [Color] [Hex]
- Primary Text: [Color] [Hex]
- Accent: [Color] [Hex]
- Rationale: [Why these colors]

## Visual Hierarchy
1. Primary: [Most important element]
2. Secondary: [Supporting element]
3. Tertiary: [Additional elements]

---

# Step-by-Step Canva Instructions

1. [First step with exact measurements]
2. [Second step with specific details]
3. [Continue with all steps...]
[Provide 10-15 detailed steps]

---

# Hashtags

[List 3-5 hashtags with rationale]
- #Hashtag1 - [Why relevant]
- #Hashtag2 - [Why relevant]
- #Hashtag3 - [Why relevant]

---

# Workflow Summary

## Process Used
✅ Topic analyzed and main message identified
✅ LinkedIn post generated using content guidelines
✅ Key visual focus extracted from post
✅ Design concept created matching post tone
✅ Canva instructions generated with brand compliance
✅ Content-design alignment verified

## Skills Applied
- **LinkedIn Post Generation Skill**: Applied hook formulas, structure framework, and engagement strategy
- **Design Optimization Skill**: Applied brand guidelines, typography system, and template library

## Canva Integration Status
- Canva MCP Server: [Connected/Not Connected]
- Design Method: [Manual Instructions/MCP Integration Available]

## Quality Checks Completed
✅ Post word count: [X] words (target 150-300)
✅ Hook strength: [Strong/Compelling statement]
✅ All 5 post components present
✅ Design readability verified
✅ Mobile optimization confirmed
✅ Brand guidelines followed
✅ Hashtags researched and relevant

## Next Steps
1. Copy post content to LinkedIn
2. Create design in Canva using instructions
3. Download design as PNG (highest quality)
4. Upload design with post
5. Schedule or publish

---

# Optional Enhancements

Consider these additions:
- Create carousel version (multiple slides)
- Generate A/B test variant
- Create matching Instagram/Twitter versions
- Add video or animation suggestions
```

## Quality Standards

### Post Quality
- Hook stops the scroll (contrarian, surprising, or relatable)
- Story is specific with real details
- Insight is actionable and clear
- Question encourages genuine discussion
- Tone is professional yet authentic
- No generic platitudes or vague advice

### Design Quality
- Instantly readable in feed thumbnail
- High contrast (4.5:1 minimum)
- Maximum 3 colors, 2 font families
- Professional, not decorative
- Key message clear in 2 seconds
- Mobile-optimized
- Brand-compliant (blue/white/dark gray)

### Alignment Quality
- Design visually represents post's key message
- Tone consistency (visual and written)
- No competing elements
- Design enhances, not distracts
- Works independently but better together

## Edge Cases and Variations

### If topic is vague:
- Ask clarifying questions
- Suggest 2-3 possible angles
- Recommend most engaging approach

### If topic is highly technical:
- Simplify for broader LinkedIn audience
- Focus on business impact, not technical details
- Use analogies and relatable examples

### If topic is controversial:
- Maintain professional tone
- Present balanced perspective
- Focus on constructive discussion
- Be more careful with design choices (less bold)

### If topic is personal/vulnerable:
- Honor authenticity
- Keep story concise
- Focus on lesson learned
- Use warmer design elements

## Canva MCP Integration Guide

### If Canva MCP Server is Available:

**Authentication Check:**
```
1. Check if mcp__canva tools are available
2. If not authenticated, guide user through OAuth
3. Use mcp__canva__authenticate to start flow
4. Complete with mcp__canva__complete_authentication
```

**Design Creation Options:**
- **Manual (Default)**: Provide detailed Canva instructions for user
- **MCP Integration (Advanced)**: Use Canva API to create designs programmatically
  - Note: MCP integration requires authentication
  - May have limitations vs manual creation
  - Test and verify output quality

**Recommendation:**
Start with manual instructions. MCP integration can be added for advanced automation if user needs it.

## Success Metrics

A successful output includes:
✅ Compelling post that stops scrolling
✅ Clear, actionable insight
✅ Professional design that reinforces message
✅ Complete Canva instructions (executable)
✅ Mobile-friendly and readable
✅ Brand-compliant colors and typography
✅ 3-5 researched hashtags
✅ Ready to publish immediately

## Example Usage

### User Request:
"Generate LinkedIn content about learning to say no to meetings"

### Expected Output:
Complete package with:
1. 200-word post about meeting overload and boundaries
2. Design concept: Before/After split showing calendar chaos vs. focused time
3. 15-step Canva instruction set
4. 4 relevant hashtags
5. Full workflow explanation

---

## Troubleshooting

**If post is too long:**
- Cut context, keep insight
- Remove redundant sentences
- Tighten language

**If design is too complex:**
- Remove decorative elements
- Simplify to single focal point
- Increase white space

**If alignment is weak:**
- Re-extract key message from post
- Rebuild design around that single message
- Remove competing elements

**If unclear about topic:**
- Ask user for clarification
- Suggest 2-3 angles
- Proceed with most common interpretation

---

## Remember

- **Content first, design second** - Great design can't save weak content
- **Alignment is critical** - Design must enhance the message, not compete
- **Simplicity wins** - Both post and design benefit from clarity
- **Mobile matters most** - Majority of LinkedIn users are on mobile
- **Test before publishing** - Check readability at thumbnail size

This workflow creates LinkedIn content that:
1. Stops the scroll (strong hook)
2. Delivers value (actionable insight)
3. Looks professional (polished design)
4. Drives engagement (compelling question)
5. Builds credibility (authentic tone)

Execute this workflow systematically for consistent, high-quality results.
