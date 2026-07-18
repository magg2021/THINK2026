# HR Use Case: Multi-Agent MCP Layer Architecture
## Professional Diagram Specifications for PowerPoint/Draw.io

---

## Overview
This diagram illustrates an HR employee offboarding use case showing how multiple specialized agents interact through a Remote MCP Layer to access enterprise systems in a governed way.

---

## Canvas Setup
- **Size**: 16:9 aspect ratio (1920 x 1080 px or slide size)
- **Background**: White or light gray (#F8F8F8)
- **Grid**: Enable snap-to-grid for alignment

---

## Color Palette (IBM Design Language)
- **Primary Blue**: #0f62fe (IBM Blue)
- **Dark Gray**: #161616 (Text)
- **Medium Gray**: #525252 (Secondary text)
- **Light Gray**: #e0e0e0 (Borders)
- **Success Green**: #24a148 (Positive actions)
- **Alert Orange**: #ff832b (Notifications)
- **Background**: #f4f4f4 (Boxes)

---

## Layer 1: USER INTERFACE (Top)
### Position: Top of canvas

**Box Specifications:**
- **Shape**: Rounded rectangle (corner radius: 8px)
- **Size**: 300px wide × 80px tall
- **Fill**: White (#FFFFFF)
- **Border**: 2px solid #0f62fe
- **Shadow**: Subtle drop shadow (2px offset, 10% opacity)

**Content:**
- **Icon**: 👤 User icon (left side, 32px)
- **Title**: "EMPLOYEE / HR MANAGER"
- **Font**: IBM Plex Sans, Bold, 16pt, #161616
- **Subtitle**: "Initiates offboarding request"
- **Font**: IBM Plex Sans, Regular, 12pt, #525252

**Arrow Down:**
- **Style**: Solid line, 3px thick, #525252
- **Arrow head**: Filled triangle
- **Label**: "Resignation submitted" (12pt, italic)

---

## Layer 2: CHAT INTERFACE
### Position: Below User Interface

**Box Specifications:**
- **Shape**: Rounded rectangle
- **Size**: 350px wide × 90px tall
- **Fill**: #f4f4f4
- **Border**: 2px solid #e0e0e0

**Content:**
- **Icon**: 💬 Chat bubble (left side, 32px)
- **Title**: "UNIFIED CHAT INTERFACE"
- **Font**: IBM Plex Sans, Bold, 14pt, #161616
- **Subtitle**: "Teams / Slack / Web Portal"
- **Font**: IBM Plex Sans, Regular, 11pt, #525252

**Arrow Down:**
- **Style**: Solid line, 3px thick, #525252
- **Arrow head**: Filled triangle

---

## Layer 3: ORCHESTRATOR AGENT
### Position: Center-top area

**Box Specifications:**
- **Shape**: Rounded rectangle with slight gradient
- **Size**: 400px wide × 120px tall
- **Fill**: Gradient from #0f62fe to #0353e9
- **Border**: None
- **Shadow**: Medium drop shadow (3px offset, 15% opacity)

**Content:**
- **Icon**: 🎯 Target/brain icon (left side, 40px, white)
- **Title**: "ORCHESTRATOR AGENT"
- **Font**: IBM Plex Sans, Bold, 18pt, White
- **Bullets** (white text, 12pt):
  - "• Analyzes offboarding request"
  - "• Routes to specialized agents"
  - "• Coordinates workflow"

**Arrow Down:**
- **Style**: Solid line, 4px thick, #0f62fe
- **Arrow head**: Filled triangle
- **Splits into 3 arrows going to specialized agents**

---

## Layer 4: SPECIALIZED AGENTS (3 boxes side-by-side)
### Position: Middle area, horizontally distributed

### Agent 1: HR AGENT (Left)
**Box Specifications:**
- **Shape**: Rounded rectangle
- **Size**: 280px wide × 140px tall
- **Fill**: White
- **Border**: 3px solid #24a148 (green)
- **Shadow**: Light drop shadow

**Content:**
- **Icon**: 📋 Clipboard icon (top, 32px)
- **Title**: "HR AGENT"
- **Font**: IBM Plex Sans, Bold, 14pt, #161616
- **Responsibilities** (11pt, #525252):
  - "• Create offboarding checklist"
  - "• Schedule exit interview"
  - "• Process final paperwork"
  - "• Update employee status"

### Agent 2: IT AGENT (Center)
**Box Specifications:**
- **Shape**: Rounded rectangle
- **Size**: 280px wide × 140px tall
- **Fill**: White
- **Border**: 3px solid #0f62fe (blue)
- **Shadow**: Light drop shadow

**Content:**
- **Icon**: 🔧 Wrench/tools icon (top, 32px)
- **Title**: "IT AGENT"
- **Font**: IBM Plex Sans, Bold, 14pt, #161616
- **Responsibilities** (11pt, #525252):
  - "• Revoke system access"
  - "• Disable accounts"
  - "• Retrieve equipment"
  - "• Archive user data"

### Agent 3: KNOWLEDGE TRANSFER AGENT (Right)
**Box Specifications:**
- **Shape**: Rounded rectangle
- **Size**: 280px wide × 140px tall
- **Fill**: White
- **Border**: 3px solid #ff832b (orange)
- **Shadow**: Light drop shadow

**Content:**
- **Icon**: 📚 Books icon (top, 32px)
- **Title**: "KNOWLEDGE AGENT"
- **Font**: IBM Plex Sans, Bold, 14pt, #161616
- **Responsibilities** (11pt, #525252):
  - "• Identify critical knowledge"
  - "• Assign documentation tasks"
  - "• Schedule handoff meetings"
  - "• Track completion"

**Arrows Down from all 3 agents:**
- **Style**: Solid lines, 3px thick, matching border colors
- **Converge into single arrow pointing to MCP Layer**

---

## Layer 5: REMOTE MCP LAYER (Critical Governance Layer)
### Position: Center, below agents

**Box Specifications:**
- **Shape**: Rounded rectangle with dashed border
- **Size**: 900px wide × 100px tall
- **Fill**: #fff1e6 (light orange tint - indicates security layer)
- **Border**: 3px dashed #ff832b
- **Shadow**: Strong drop shadow (emphasize importance)

**Content:**
- **Icon**: 🔒 Lock/shield icon (left side, 40px)
- **Title**: "REMOTE MCP LAYER"
- **Font**: IBM Plex Sans, Bold, 16pt, #161616
- **Subtitle**: "Controlled Access to Tools"
- **Font**: IBM Plex Sans, Bold Italic, 13pt, #ff832b

**Security Features** (displayed as badges/pills):
- Badge 1: "🔐 Authentication" (white bg, gray border)
- Badge 2: "✓ Authorization" (white bg, gray border)
- Badge 3: "📊 Audit Trails" (white bg, gray border)
- Badge 4: "⚖️ Governance" (white bg, gray border)

**Arrows Down:**
- **Style**: Solid lines, 4px thick, #ff832b
- **Split into 4 arrows going to enterprise systems**

---

## Layer 6: ENTERPRISE SYSTEMS (4 boxes at bottom)
### Position: Bottom area, horizontally distributed

### System 1: WATSONX.DATA (Left)
**Box Specifications:**
- **Shape**: Rectangle with rounded top
- **Size**: 200px wide × 160px tall
- **Fill**: Gradient #0f62fe to #0353e9
- **Border**: None
- **Icon**: Database icon (top, white, 40px)

**Content:**
- **Title**: "watsonx.data"
- **Font**: IBM Plex Sans, Bold, 14pt, White
- **Data Types** (white, 11pt):
  - "• Employee records"
  - "• Access permissions"
  - "• Project assignments"
  - "• Equipment inventory"

### System 2: WORKDAY (Center-left)
**Box Specifications:**
- **Shape**: Rectangle with rounded top
- **Size**: 200px wide × 160px tall
- **Fill**: #525252 (dark gray)
- **Border**: None
- **Icon**: HR system icon (top, white, 40px)

**Content:**
- **Title**: "Workday"
- **Font**: IBM Plex Sans, Bold, 14pt, White
- **Actions** (white, 11pt):
  - "• Update HR status"
  - "• Process final pay"
  - "• Benefits termination"
  - "• Exit interview scheduling"

### System 3: SERVICENOW (Center-right)
**Box Specifications:**
- **Shape**: Rectangle with rounded top
- **Size**: 200px wide × 160px tall
- **Fill**: #24a148 (green)
- **Border**: None
- **Icon**: Ticket/workflow icon (top, white, 40px)

**Content:**
- **Title**: "ServiceNow"
- **Font**: IBM Plex Sans, Bold, 14pt, White
- **Actions** (white, 11pt):
  - "• Create IT tickets"
  - "• Access revocation"
  - "• Equipment return"
  - "• Task tracking"

### System 4: SHAREPOINT (Right)
**Box Specifications:**
- **Shape**: Rectangle with rounded top
- **Size**: 200px wide × 160px tall
- **Fill**: #ff832b (orange)
- **Border**: None
- **Icon**: Document/folder icon (top, white, 40px)

**Content:**
- **Title**: "SharePoint"
- **Font**: IBM Plex Sans, Bold, 14pt, White
- **Actions** (white, 11pt):
  - "• Document handoff"
  - "• Knowledge base update"
  - "• Archive files"
  - "• Transfer ownership"

---

## Layer 7: DATA & ACTIONS (Bottom)
### Position: Very bottom

**Box Specifications:**
- **Shape**: Wide rounded rectangle
- **Size**: 900px wide × 60px tall
- **Fill**: #e0e0e0
- **Border**: 1px solid #525252

**Content:**
- **Icon**: ⚡ Lightning bolt (left, 24px)
- **Title**: "ENTERPRISE DATA & ACTIONS"
- **Font**: IBM Plex Sans, Bold, 12pt, #161616
- **Subtitle**: "Real-time execution with full audit trail"
- **Font**: IBM Plex Sans, Italic, 10pt, #525252

---

## Additional Visual Elements

### Data Flow Indicators
Add small animated dots or dashed lines along arrows to show data flow direction (optional for PowerPoint animation)

### Callout Boxes (Optional)
Add 2-3 callout boxes highlighting key features:

**Callout 1** (near MCP Layer):
- "All agent actions are authenticated, authorized, and audited"
- Style: Small rounded rectangle, white bg, blue border

**Callout 2** (near Specialized Agents):
- "Agents work in parallel for faster processing"
- Style: Small rounded rectangle, white bg, green border

**Callout 3** (near Enterprise Systems):
- "Single governance layer controls access to all systems"
- Style: Small rounded rectangle, white bg, orange border

---

## Typography Guidelines
- **Primary Font**: IBM Plex Sans (or Helvetica/Arial if unavailable)
- **Titles**: Bold, 14-18pt
- **Body Text**: Regular, 11-12pt
- **Labels**: Regular or Italic, 10-11pt
- **Line Height**: 1.4-1.5 for readability

---

## Spacing & Alignment
- **Vertical spacing between layers**: 40-60px
- **Horizontal spacing between boxes**: 30-40px
- **Padding inside boxes**: 15-20px
- **All elements center-aligned vertically**
- **Use guides to ensure perfect alignment**

---

## Export Settings
- **PowerPoint**: Save as .pptx, use high-quality image export (PNG, 300 DPI)
- **Draw.io**: Export as SVG for scalability, or PNG at 2x resolution
- **File naming**: HR_UseCase_MultiAgent_MCP_Professional.png

---

## Animation Suggestions (PowerPoint)
1. **Fade in layers sequentially** (top to bottom)
2. **Arrows appear with motion path** (showing data flow)
3. **Highlight MCP Layer** with pulse effect (emphasize governance)
4. **Enterprise systems light up** when accessed
5. **Final state**: All elements visible with subtle glow on active connections

---

## Notes
- Keep the design clean and uncluttered
- Use consistent spacing and alignment
- Emphasize the MCP Layer as the critical governance checkpoint
- Show clear data flow from user to systems
- Highlight security and governance features
- Use IBM Design Language colors for brand consistency