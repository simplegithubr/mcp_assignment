# LinkedIn Content & Design Automation

AI-powered system for creating professional LinkedIn posts with matching Canva designs using Claude Code and MCP integration.

## Overview

This project contains three specialized Claude Code skills that automate LinkedIn content creation:

1. **LinkedIn Post Generation** - Creates engaging posts with proven hook formulas and structure
2. **Design Optimization** - Generates Canva design instructions following brand guidelines
3. **LinkedIn Content & Design Generator** - Orchestrates both skills into a unified workflow

## Features

- ✅ **Systematic Content Creation** - Eliminates blank page paralysis
- ✅ **Professional Design Guidelines** - Brand-compliant color schemes and typography
- ✅ **Canva MCP Integration** - Programmatic design creation via API
- ✅ **Proven Frameworks** - Hook formulas, 5-part structure, engagement optimization
- ✅ **Time Savings** - 2-3 hours → 15 minutes per post
- ✅ **Consistent Quality** - Every post follows best practices

## Project Structure

```
.claude/skills/
├── linkedin-post-generation.md (6.2KB)
│   └── Hook formulas, structure templates, engagement strategies
├── design-optimization.md (15KB)
│   └── Brand guidelines, color systems, 5 design templates, Canva instructions
└── linkedin-content-and-design-generator.md (9.4KB)
    └── Workflow orchestration, quality checks, MCP integration guide

assets/
└── linkedin-ai-skills-design.png
    └── Example Canva design created using the system
```

## Skills Breakdown

### 1. LinkedIn Post Generation Skill

**Purpose:** Generate high-engagement LinkedIn posts

**Key Components:**
- **7 Hook Formulas**: Contrarian, Surprising Stat, Personal Failure, Bold Prediction, Pattern Interrupt, Relatable Pain Point, Promise of Clarity
- **5-Part Structure**: Hook → Context → Insight → Takeaway → CTA
- **Tone Guidelines**: Professional, Educational, Actionable, Authentic
- **Length**: 150-300 words target
- **Hashtag Strategy**: 3-5 tags (mix of broad and niche)

**Example Output:**
```
I just used AI to build AI tools that create LinkedIn content.

Meta? Absolutely. Powerful? You have no idea.

[... rest of post with structure, insights, and CTA]

#AI #ContentCreation #Productivity
```

### 2. Design Optimization Skill

**Purpose:** Generate optimized Canva design instructions

**Key Components:**
- **Brand Guidelines**: Professional, Modern, Clean
- **Color System**: 
  - Primary: LinkedIn Blue (#0A66C2)
  - Neutrals: White (#FFFFFF), Dark Gray (#2D2D2D)
- **Typography System**: Montserrat Bold, Inter (SemiBold/Regular)
- **5 Design Templates**:
  1. Quote/Insight Post
  2. Educational/List Post
  3. Story/Narrative Post
  4. Statistic/Data Post
  5. Before/After Comparison Post

**Design Specifications:**
- Dimensions: 1080x1080px (LinkedIn optimized)
- High contrast ratio: 4.5:1 minimum
- Mobile-optimized and readable at thumbnail size
- Step-by-step Canva instructions with exact measurements

### 3. LinkedIn Content & Design Generator Skill

**Purpose:** Orchestrate both skills into unified workflow

**Workflow:**
```
Topic Input
    ↓
Generate LinkedIn Post (using Skill #1)
    ↓
Extract Key Message & Visual Focus
    ↓
Generate Design Concept (using Skill #2)
    ↓
Create Canva Instructions
    ↓
Verify Content-Design Alignment
    ↓
Deliver Complete Package
```

**Output Format:**
- LinkedIn Post (ready to copy)
- Canva Design Brief
- Step-by-step Design Instructions
- Hashtag Recommendations
- Quality Verification Checklist

## Setup Instructions

### Prerequisites

- Claude Code CLI or Desktop App
- Canva account (free or paid)
- Git (for version control)

### Installation

1. **Clone this repository:**
   ```bash
   git clone https://github.com/yourusername/linkedin-content-automation.git
   cd linkedin-content-automation
   ```

2. **Skills are automatically available** in Claude Code when in this directory:
   ```
   .claude/skills/
   ```

3. **Connect Canva MCP Server (Optional but Recommended):**
   
   Start authentication:
   ```bash
   # In Claude Code, the MCP server will prompt for authentication
   # Follow the OAuth flow in your browser
   ```
   
   Complete the authorization when prompted.

## Usage

### Method 1: Direct Skill Usage (Reference Guides)

Read the skill files as reference documentation and manually apply the frameworks:

```bash
# View the skills
cat .claude/skills/linkedin-post-generation.md
cat .claude/skills/design-optimization.md
cat .claude/skills/linkedin-content-and-design-generator.md
```

### Method 2: Use Skills as Prompts in Claude Code

Ask Claude Code to apply the skills:

**Example 1: Generate Post Only**
```
Use the LinkedIn Post Generation Skill to create a post about:
"Learning to delegate as a new engineering manager"
```

**Example 2: Generate Design Only**
```
Use the Design Optimization Skill to create Canva instructions for a post about productivity tips.
```

**Example 3: Complete Workflow**
```
Use the linkedin-content-and-design-generator workflow.

Topic: "How I automated my content creation process"

Generate:
1. LinkedIn Post
2. Canva Design Brief
3. Design Recommendations
4. Hashtags
```

### Method 3: Canva MCP Integration (Automated Design Creation)

If Canva MCP is connected:

```
Create a Canva design using the Design Optimization Skill guidelines.

Topic: [Your topic]
Template: Educational/List Post
```

Claude Code will:
1. Generate design concept
2. Create design via Canva API
3. Return editable design link
4. Provide export options

## Example Output

### Generated LinkedIn Post

```markdown
I just used Claude Code to build AI tools that create LinkedIn content.

Then I used those tools to design this post. Meta? Absolutely.

Here's what I built this afternoon:

I wanted to eliminate the blank-page problem and ensure every LinkedIn post 
had strong hooks, clear structure, and professional designs that matched 
the message.

So I created three specialized Claude Code skills:

1. LinkedIn Post Generation - Hook formulas, 5-part structure, engagement optimization
2. Design Optimization - Canva templates, brand guidelines, typography systems
3. Content & Design Generator - Orchestrates both into one workflow

Then I connected the Canva MCP server through OAuth authentication. 
This gave Claude direct API access to create designs programmatically.

The result?

What used to take 2-3 hours now takes 15 minutes. And quality is more 
consistent because it follows proven frameworks every time.

The lesson: The best use of AI isn't replacing creativity—it's encoding 
your expertise into reusable systems.

What's one content workflow you'd love to automate with AI? 👇

#AI #ContentCreation #Productivity #Automation #LinkedInTips
```

### Generated Canva Design

![LinkedIn AI Skills Design](assets/linkedin-ai-skills-design.png)

**Design Features:**
- Three-stage workflow visualization
- Professional LinkedIn blue color scheme
- Clean, corporate aesthetic
- Brand-compliant typography
- Mobile-optimized

**Canva Edit Link:** [View/Edit in Canva](https://www.canva.com/d/9GoaEyadcDaW8DB)

## Canva MCP Integration

### Authentication Process

1. **Initiate OAuth Flow:**
   - Claude Code will provide authorization URL
   - Open URL in browser
   - Log in to Canva
   - Click "Authorize"

2. **Handle Redirect:**
   - Browser redirects to `localhost:3118/callback?code=...`
   - May show "ERR_CONNECTION_REFUSED" (this is normal on Windows)
   - Copy the callback URL from address bar

3. **Complete Authentication:**
   - Paste callback URL in Claude Code
   - Authentication finalizes automatically

4. **Verify Connection:**
   - Canva MCP tools become available
   - Test with `mcp__canva__search-designs`

### Available MCP Tools

Once authenticated, you can:
- `generate-design` - Create AI-generated designs
- `create-design-from-candidate` - Convert to editable design
- `start-editing-transaction` - Edit existing designs
- `export-design` - Export in various formats (PNG, PDF, JPG)
- `search-designs` - Find your Canva designs
- `list-brand-kits` - Access brand assets

## Best Practices

### Content Creation

1. **Start with a strong hook** - Use one of the 7 proven formulas
2. **Be specific** - Real numbers, concrete examples
3. **Show vulnerability** - Share failures and lessons learned
4. **End with a question** - Encourage genuine discussion
5. **Test at thumbnail size** - Ensure mobile readability

### Design Creation

1. **Maintain high contrast** - 4.5:1 minimum for text
2. **Limit colors** - Max 3 colors per design
3. **Use brand palette** - Blue/White/Gray system
4. **Keep it simple** - Every element should serve a purpose
5. **Test on mobile** - Most viewers are on mobile devices

### Content-Design Alignment

1. **Extract key phrase** - 5-8 words from post
2. **Make it focal point** - Largest, boldest element
3. **Support with visual metaphor** - Icons, shapes, images
4. **Eliminate competing elements** - Single clear message
5. **Test glance value** - Understandable in 2 seconds

## Quality Checklist

### Post Quality
- ✅ Hook stops the scroll
- ✅ Story is specific with real details
- ✅ Insight is actionable and clear
- ✅ Question encourages genuine discussion
- ✅ 150-300 word count
- ✅ 3-5 relevant hashtags

### Design Quality
- ✅ Readable in feed thumbnail
- ✅ High contrast (4.5:1+)
- ✅ Max 3 colors, 2 fonts
- ✅ Professional appearance
- ✅ Key message clear in 2 seconds
- ✅ Mobile-optimized

### Alignment Quality
- ✅ Design reinforces post message
- ✅ Tone consistency (visual + written)
- ✅ No competing elements
- ✅ Works independently but better together

## Troubleshooting

### Canva MCP Authentication Issues

**Problem:** "ERR_CONNECTION_REFUSED" on redirect

**Solution:** This is normal on Windows. Copy the callback URL from browser address bar and paste in Claude Code.

---

**Problem:** Authentication not completing

**Solution:** Restart the flow with a fresh authorization URL. Make sure to copy the FULL callback URL including all parameters.

---

**Problem:** "Needs authentication" after successful login

**Solution:** The OAuth flow may not have completed. Retry authentication and ensure callback URL is captured.

### Design Generation Issues

**Problem:** Generated design doesn't match expectations

**Solution:** Provide more specific instructions in the prompt. Reference exact template types and design elements from the Design Optimization Skill.

---

**Problem:** Design text is not readable

**Solution:** Follow the typography guidelines strictly. Use Montserrat Bold for headlines (min 48pt) and ensure 4.5:1 contrast ratio.

## Contributing

This is a personal project demonstrating AI-powered content automation. Feel free to:

- Fork and adapt the skills for your own use
- Modify the brand guidelines to match your brand
- Add new design templates
- Improve the hook formulas
- Share your results and improvements

## License

MIT License - feel free to use and modify for your own projects.

## Author

Created as a proof-of-concept for systematic content creation using Claude Code and Canva MCP integration.

## Acknowledgments

- Claude Code by Anthropic - AI-powered development environment
- Canva MCP Server - Programmatic design creation API
- LinkedIn - Platform that inspired the content framework

---

**Built with:** Claude Code, Canva MCP, AI Skills, OAuth, Markdown

**Time to create this system:** One afternoon

**Time savings per post:** 2-3 hours → 15 minutes

**The best part:** The system documented itself. This README was generated using the skills it describes. 🤖
