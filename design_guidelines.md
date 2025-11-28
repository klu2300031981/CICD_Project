# Freelancer Marketplace Design Guidelines

## Design Approach

**Selected Approach**: Design System Foundation with Marketplace Reference Patterns

**Primary System**: Material Design principles adapted for professional marketplace context
**Reference Inspiration**: Upwork's dashboard clarity + Fiverr's browsing experience + Linear's typography hierarchy

**Core Principles**:
- Information density with breathing room
- Trust-building through professional polish
- Task completion efficiency over visual spectacle
- Clear data hierarchy in complex interfaces

---

## Typography System

**Font Families**:
- **Primary (UI/Body)**: Inter (400, 500, 600, 700) - exceptional readability for data-heavy interfaces
- **Headings**: Inter (600, 700) - maintain consistency
- **Monospace (rates/prices)**: JetBrains Mono (500) - for numerical clarity

**Hierarchy**:
- **Page Titles**: text-4xl font-bold (Dashboard, Browse Jobs)
- **Section Headers**: text-2xl font-semibold (Active Proposals, Your Projects)
- **Card Titles**: text-lg font-semibold (Job titles, Project names)
- **Body Text**: text-base (Descriptions, messages)
- **Metadata/Labels**: text-sm font-medium (Posted 2 days ago, Budget, Skills)
- **Helper Text**: text-xs (Form hints, character counts)

---

## Layout System

**Spacing Primitives**: Use Tailwind units of **2, 4, 6, 8, 12, 16** for consistent rhythm
- Component padding: p-4, p-6
- Section spacing: space-y-6, space-y-8
- Card gaps: gap-4, gap-6
- Page margins: px-4 md:px-8 lg:px-12

**Grid System**:
- **Dashboard Layouts**: 2-column on desktop (sidebar + main), single column mobile
- **Job/Freelancer Cards**: grid-cols-1 md:grid-cols-2 lg:grid-cols-3 with gap-6
- **Data Tables**: Full-width responsive tables with horizontal scroll on mobile
- **Forms**: Single column max-w-2xl for optimal completion

**Container Strategy**:
- Full app wrapper: max-w-screen-2xl mx-auto
- Content sections: max-w-7xl
- Form containers: max-w-2xl
- Chat interface: max-w-4xl

---

## Component Library

### Navigation & Structure

**Top Navigation Bar**:
- Fixed header with shadow-sm
- Logo left, search center, user menu/notifications right
- Height: h-16
- Include notification bell icon with badge for new messages/proposals

**Dashboard Sidebar** (Desktop):
- Fixed left sidebar w-64
- Navigation items with icons (Font Awesome or Heroicons)
- Active state with subtle background treatment
- Collapse to icon-only on tablet

**Breadcrumbs**: For deep navigation (Jobs > Web Development > View Details)

### Core UI Elements

**Cards**:
- Job Cards: border rounded-lg with p-6, include job title, budget badge, skills tags, posted time, brief description
- Freelancer Cards: Include avatar, name, rating stars, hourly rate, top skills, brief bio
- Project Cards: Status badge, deadline, milestone progress bar
- Proposal Cards: Bid amount prominent, cover letter preview, freelancer info

**Badges & Tags**:
- Status badges: rounded-full px-3 py-1 text-xs font-medium (Pending/Accepted/Rejected with distinct treatments)
- Skill tags: rounded-md px-2.5 py-1 text-sm with subtle background
- Category pills for filtering

**Buttons**:
- Primary: solid treatment for main actions (Post Job, Submit Proposal, Accept)
- Secondary: outlined for alternative actions
- Ghost: for tertiary actions in cards
- Icon buttons: for actions like bookmark, share, delete
- Sizes: py-2 px-4 (default), py-3 px-6 (large CTAs)

### Forms & Inputs

**Input Fields**:
- Consistent border, rounded-md, p-3
- Labels above with text-sm font-medium
- Error states with border treatment and text-sm helper text
- Character counters for limited fields (bio, cover letters)

**Rich Text Editor**: For job descriptions and proposals (use React Quill or similar)

**File Upload**: Drag-and-drop zones for portfolios, attachments with preview thumbnails

**Multi-Select**: For skills selection with tag display

### Data Display

**Tables**:
- Clean alternating row backgrounds
- Sortable column headers with icons
- Action column on right with dropdown menus
- Sticky header on scroll
- Empty states with helpful icons and CTAs

**Stats Dashboard**:
- KPI cards in grid-cols-2 md:grid-cols-4
- Large numbers with text-3xl font-bold
- Subtle icons, trend indicators (up/down arrows)
- Include: Total Earnings, Active Projects, Proposals Sent, Success Rate

**Progress Indicators**:
- Milestone progress: horizontal bars with percentage
- Profile completion: circular progress with percentage center

### Messaging & Chat

**Chat Interface**:
- Two-column: conversation list left (w-80), active chat right
- Messages with timestamp, read receipts
- File attachments with download icons
- Online/offline dot indicator on avatars
- Sticky input at bottom with attachment button

### Reviews & Ratings

**Star Ratings**: Interactive for input, static for display with count (4.8 ★ (127 reviews))

**Review Cards**: Avatar, name, rating, date, review text, project reference

### Search & Filtering

**Search Bar**: 
- Prominent in header or page top
- Icon left, clear button right when active
- Autocomplete suggestions dropdown

**Filter Panel**:
- Collapsible sidebar on desktop, modal on mobile
- Grouped filters (Category, Budget Range, Skills, Rating, Location)
- Checkbox groups, range sliders, radio buttons
- "Apply Filters" and "Clear All" actions
- Active filter chips displayed above results

---

## Page-Specific Layouts

**Landing Page** (if needed):
- Hero: h-screen with background gradient, centered headline "Find the Perfect Freelancer for Your Project", dual CTAs (Post a Job / Find Work), search bar below
- Features: 3-column grid showcasing platform benefits
- Popular Categories: 6-8 cards in grid
- How It Works: 3-step process with icons
- Testimonials: carousel or grid
- Footer: comprehensive with links, social icons, newsletter signup

**Authentication Pages**: 
- Centered card max-w-md
- Role selection with visual cards (Client/Freelancer)
- Social login options, divider, email/password form

**Browse Jobs/Freelancers**:
- Sidebar filters left (w-72)
- Results grid/list right with sort dropdown
- Pagination at bottom

**Job/Project Detail**:
- Two-column: details left (2/3), actions sidebar right (1/3)
- Tabbed interface for proposals/milestones/discussions

**Profile Pages**:
- Cover area with avatar, name, title, rating
- Tabs: Overview, Portfolio, Reviews, Stats
- "Hire Me" or "Contact" CTA sticky on scroll

**Admin Panel**:
- Full dashboard layout with metric cards
- Data tables for users/jobs/disputes
- Charts for analytics (use Chart.js or Recharts)

---

## Animations

**Use Sparingly**:
- Page transitions: subtle fade-in
- Card hover: gentle lift with shadow increase
- Button interactions: built-in states only
- Loading states: skeleton screens for content, spinners for actions
- Toast notifications: slide-in from top-right

**No**: Scroll animations, parallax, elaborate micro-interactions

---

## Images

**Required Images**:
- **Landing Hero**: Full-width background image showing diverse professionals collaborating (60% opacity overlay for text readability), buttons with backdrop-blur-sm
- **User Avatars**: Throughout platform (circular, various sizes: w-8 to w-20)
- **Portfolio Images**: Freelancer profiles, grid/masonry layout
- **Category Icons**: Visual representations for job categories
- **Empty States**: Friendly illustrations when no data (no jobs found, no messages)

**Image Guidelines**: Use high-quality stock photos suggesting professionalism, diversity, and collaboration. Placeholder service: Unsplash API for demo purposes.