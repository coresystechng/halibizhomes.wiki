
## Project Overview
**Project Name**: HALIBIZ Flexible & Smart Homes Corporate Website  
**Developer**: CORE-TECH (Collins Okoroafor)  
**Client**: HALIBIZ Flexible & Smart Homes  
**Last Updated**: January 28, 2026

---

## Directory Structure

```
halibiz-website/
│
├── index.html                          # Home page
├── about.html                          # About HALIBIZ
├── what-we-build.html                  # Development categories
├── projects.html                       # Projects portfolio
├── project-detail.html                 # Individual project page template
├── investment.html                     # Investment opportunities
├── payment-structure.html              # Payment & financing options
├── management.html                     # Management & corporate structure
├── blog.html                           # Blog listing
├── blog-post.html                      # Individual blog post template
├── contact.html                        # Contact form
├── privacy-policy.html                 # Privacy policy
├── terms-of-use.html                   # Terms of use
│
├── assets/
│   ├── css/
│   │   ├── bootstrap.min.css          # Bootstrap 5 framework
│   │   ├── style.css                   # Main stylesheet
│   │   ├── responsive.css              # Mobile responsiveness
│   │   └── animations.css              # Custom animations
│   │
│   ├── js/
│   │   ├── jquery.min.js               # jQuery library
│   │   ├── bootstrap.bundle.min.js     # Bootstrap JS
│   │   ├── aos.js                      # Animate On Scroll library
│   │   ├── main.js                     # Main JavaScript file
│   │   └── form-validation.js          # Form handling
│   │
│   ├── images/
│   │   ├── logo/
│   │   │   ├── halibiz-logo.png        # Main logo
│   │   │   ├── halibiz-logo-white.png  # White version for dark backgrounds
│   │   │   └── favicon.ico             # Browser tab icon
│   │   │
│   │   ├── hero/
│   │   │   ├── home-hero.jpg           # Home page hero image (1920x1080)
│   │   │   ├── about-hero.jpg          # About page hero
│   │   │   └── [other hero images]
│   │   │
│   │   ├── projects/
│   │   │   ├── project-1/
│   │   │   │   ├── main.jpg
│   │   │   │   ├── gallery-1.jpg
│   │   │   │   └── [more images]
│   │   │   └── [other projects]
│   │   │
│   │   ├── team/
│   │   │   ├── ceo.jpg
│   │   │   ├── cfo.jpg
│   │   │   └── [other team photos]
│   │   │
│   │   ├── icons/
│   │   │   └── [custom icons if needed]
│   │   │
│   │   └── blog/
│   │       └── [blog post images]
│   │
│   ├── fonts/
│   │   └── [custom fonts if not using Google Fonts]
│   │
│   └── documents/
│       ├── company-brochure.pdf
│       ├── investment-guide.pdf
│       └── [other downloadable documents]
│
├── admin/
│   ├── index.php                       # Admin dashboard
│   ├── login.php                       # Admin login
│   ├── projects-manage.php             # Manage projects
│   ├── blog-manage.php                 # Manage blog posts
│   ├── messages.php                    # View contact form submissions
│   ├── media-library.php               # Upload and manage images
│   └── settings.php                    # Site settings
│
├── includes/
│   ├── header.php                      # Reusable header
│   ├── footer.php                      # Reusable footer
│   ├── navigation.php                  # Navigation menu
│   ├── db-connect.php                  # Database connection
│   └── functions.php                   # Helper functions
│
├── api/
│   ├── contact-form.php                # Contact form processor
│   ├── newsletter-signup.php           # Newsletter subscription
│   └── inquiry-form.php                # Investment inquiry processor
│
├── database/
│   └── halibiz_db.sql                  # Database schema
│
├── documentation/
│   ├── user-guide.pdf                  # Website user manual
│   ├── admin-guide.pdf                 # Admin panel guide
│   └── technical-docs.md               # Technical documentation
│
└── README.md                           # Project readme

```

---

## Page Breakdown & Content Requirements

### 1. Home Page (index.html)
**Sections**:
- Navigation header (sticky)
- Hero section with background image/video
- Value propositions (3 columns)
- Featured projects (3 cards)
- Stats section (4 metrics)
- Investment CTA
- Blog preview (3 latest posts)
- Newsletter signup
- Footer

**Required Content from Client**:
- Hero headline and tagline
- Company value propositions (3)
- Featured project details (3)
- Statistics (units developed, investors, projects, sq ft)
- Blog posts (at least 3)

### 2. About HALIBIZ (about.html)
**Sections**:
- Page hero
- Company story
- Vision, Mission, Values
- Timeline/milestones
- Leadership preview
- "Why Choose Us" section
- CTA to projects or contact

**Required Content from Client**:
- Complete company history
- Mission and vision statements
- Core values (3-5)
- Key milestones with dates
- Team/leadership information

### 3. What We Build (what-we-build.html)
**Sections**:
- Page hero
- Development categories (4 types):
  * Modern Workspaces/Offices
  * Smart Residential Apartments
  * Commercial Spaces
  * Mixed-Use Developments
- Specifications for each type
- Feature highlights
- CTA to projects

**Required Content from Client**:
- Description for each development type
- Key features and specifications
- Sample images or renderings
- Technical details (sizes, amenities, etc.)

### 4. Projects (projects.html)
**Sections**:
- Page hero
- Filter bar (Status, Type, Location)
- Project grid (3 columns)
- Pagination
- CTA to investment

**Required Content from Client**:
- Complete list of projects with:
  * Project name
  * Location
  * Status (Completed/Ongoing/Upcoming)
  * Type (Residential/Commercial/Mixed-use)
  * Brief description
  * High-quality images (min 3 per project)
  * Completion date
  * Size/specifications

### 5. Project Detail Page (project-detail.html)
**Template for individual projects**:
- Image gallery/slider
- Project info sidebar
- Full description
- Features/amenities grid
- Location map
- Progress updates (for ongoing)
- Related projects
- Inquiry form

### 6. Investment Opportunities (investment.html)
**Sections**:
- Page hero
- Investment overview
- ROI potential/benefits
- Investment tiers
- Process flowchart
- Success stories/testimonials
- FAQ section
- Inquiry form
- Document downloads

**Required Content from Client**:
- Investment opportunities details
- ROI information (if approved)
- Investment process steps
- Testimonials from investors
- Legal disclaimers
- Contact for investment team

### 7. Payment Structure (payment-structure.html)
**Sections**:
- Page hero
- Payment plans overview
- Flexible payment options
- Financing partners (if any)
- Payment calculator (optional)
- FAQ
- Contact for payment queries

**Required Content from Client**:
- Payment plan details
- Terms and conditions
- Financing options
- Contact information

### 8. Management & Corporate Structure (management.html)
**Sections**:
- Page hero
- Leadership profiles (with photos)
- Organizational chart
- Department overviews:
  * Executive Management
  * Development & Projects
  * Finance & Investment
  * Operations & Administration
  * Sales, Marketing & Partnerships
- Corporate governance statement

**Required Content from Client**:
- Leadership bios and photos
- Organizational structure
- Department descriptions
- Approval on which names/faces to show

### 9. Blog (blog.html)
**Sections**:
- Page hero
- Blog grid (3 columns)
- Categories sidebar
- Search functionality
- Pagination

**Individual Blog Post (blog-post.html)**:
- Featured image
- Post content
- Author info
- Related posts
- Share buttons
- Comments (optional)

**Required Content from Client**:
- Initial blog posts (minimum 5)
- Author information
- Blog categories

### 10. Contact (contact.html)
**Sections**:
- Page hero
- Contact form:
  * Name
  * Email
  * Phone
  * Subject/Interest area
  * Message
- Contact information sidebar
- Google Maps embed
- Office hours
- Social media links

**Required Content from Client**:
- Complete contact details
- Office address
- Phone numbers
- Email addresses
- Social media handles
- Office hours

### 11. Privacy Policy (privacy-policy.html)
**Sections**:
- Introduction
- Information collection
- Data usage
- Security measures
- Cookie policy
- Contact for privacy concerns

**Required Content from Client**:
- Legal review and approval
- Company-specific policies

### 12. Terms of Use (terms-of-use.html)
**Sections**:
- Website usage terms
- Intellectual property
- Disclaimers
- Liability limitations
- Governing law

**Required Content from Client**:
- Legal review and approval
- Company-specific terms

---

## Database Schema

### Tables Required

**1. projects**
```sql
CREATE TABLE projects (
    id INT AUTO_INCREMENT PRIMARY KEY,
    title VARCHAR(255) NOT NULL,
    slug VARCHAR(255) UNIQUE NOT NULL,
    description TEXT,
    location VARCHAR(255),
    status ENUM('completed', 'ongoing', 'upcoming'),
    type ENUM('residential', 'commercial', 'mixed-use', 'office'),
    completion_date DATE,
    size VARCHAR(100),
    featured_image VARCHAR(255),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);
```

**2. project_images**
```sql
CREATE TABLE project_images (
    id INT AUTO_INCREMENT PRIMARY KEY,
    project_id INT NOT NULL,
    image_path VARCHAR(255),
    caption VARCHAR(255),
    display_order INT,
    FOREIGN KEY (project_id) REFERENCES projects(id) ON DELETE CASCADE
);
```

**3. blog_posts**
```sql
CREATE TABLE blog_posts (
    id INT AUTO_INCREMENT PRIMARY KEY,
    title VARCHAR(255) NOT NULL,
    slug VARCHAR(255) UNIQUE NOT NULL,
    excerpt TEXT,
    content LONGTEXT,
    featured_image VARCHAR(255),
    author VARCHAR(100),
    category VARCHAR(100),
    published_date DATE,
    status ENUM('draft', 'published'),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);
```

**4. contact_messages**
```sql
CREATE TABLE contact_messages (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    email VARCHAR(255) NOT NULL,
    phone VARCHAR(50),
    subject VARCHAR(255),
    message TEXT,
    status ENUM('new', 'read', 'responded') DEFAULT 'new',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

**5. investment_inquiries**
```sql
CREATE TABLE investment_inquiries (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    email VARCHAR(255) NOT NULL,
    phone VARCHAR(50),
    investment_amount VARCHAR(100),
    message TEXT,
    status ENUM('new', 'contacted', 'in_progress', 'closed') DEFAULT 'new',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

**6. newsletter_subscribers**
```sql
CREATE TABLE newsletter_subscribers (
    id INT AUTO_INCREMENT PRIMARY KEY,
    email VARCHAR(255) UNIQUE NOT NULL,
    subscribed_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    status ENUM('active', 'unsubscribed') DEFAULT 'active'
);
```

**7. site_settings**
```sql
CREATE TABLE site_settings (
    id INT AUTO_INCREMENT PRIMARY KEY,
    setting_key VARCHAR(100) UNIQUE NOT NULL,
    setting_value TEXT,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);
```

**8. team_members**
```sql
CREATE TABLE team_members (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    position VARCHAR(255),
    department VARCHAR(100),
    bio TEXT,
    photo VARCHAR(255),
    display_order INT,
    visible BOOLEAN DEFAULT TRUE
);
```

---

## Technical Specifications

### Frontend Technologies
- **HTML5**: Semantic markup
- **CSS3**: Modern styling with flexbox and grid
- **Bootstrap 5**: Responsive framework
- **JavaScript (ES6+)**: Interactive elements
- **jQuery 3.6**: DOM manipulation
- **AOS.js**: Scroll animations
- **Google Fonts**: Typography

### Backend Technologies
- **PHP 7.4+**: Server-side logic
- **MySQL 5.7+**: Database
- **PDO**: Database abstraction layer

### Performance Optimization
- Image compression (WebP with fallbacks)
- Lazy loading for images
- Minified CSS and JavaScript
- Browser caching
- CDN for libraries
- Gzip compression

### Security Measures
- SSL Certificate (HTTPS)
- Input validation and sanitization
- CSRF tokens on forms
- SQL injection prevention (prepared statements)
- XSS protection
- Password hashing for admin (bcrypt)
- Regular backups

### SEO Implementation
- Semantic HTML structure
- Meta tags (title, description) on all pages
- Open Graph tags for social sharing
- Schema.org structured data
- XML sitemap
- Robots.txt
- Clean, readable URLs
- Alt text on all images
- Fast page load times

### Accessibility (WCAG 2.1 Level AA)
- Semantic HTML
- ARIA labels where appropriate
- Keyboard navigation support
- Sufficient color contrast
- Focus indicators
- Alt text for images
- Form labels properly associated
- Skip to main content link

---

## Responsive Breakpoints

```css
/* Mobile First Approach */

/* Extra Small Devices (phones, less than 576px) */
/* Default styles */

/* Small Devices (landscape phones, 576px and up) */
@media (min-width: 576px) { }

/* Medium Devices (tablets, 768px and up) */
@media (min-width: 768px) { }

/* Large Devices (desktops, 992px and up) */
@media (min-width: 992px) { }

/* Extra Large Devices (large desktops, 1200px and up) */
@media (min-width: 1200px) { }

/* XXL Devices (larger desktops, 1400px and up) */
@media (min-width: 1400px) { }
```

---

## Color Variables (CSS)

```css
:root {
    /* Primary Colors */
    --forest-green: #2C5F2D;
    --terracotta: #B85042;
    --navy: #1E2761;
    
    /* Secondary Colors */
    --sage-green: #97BC62;
    --sand-beige: #E7E8D1;
    --ice-blue: #CADCFC;
    
    /* Accent Colors */
    --charcoal: #36454F;
    --off-white: #F5F5F5;
    --coral: #F96167;
    --white: #FFFFFF;
    
    /* Typography */
    --font-display: 'Cambria', serif;
    --font-body: 'Calibri', sans-serif;
    
    /* Spacing Scale */
    --space-xs: 8px;
    --space-sm: 16px;
    --space-md: 24px;
    --space-lg: 32px;
    --space-xl: 48px;
    --space-2xl: 64px;
    --space-3xl: 96px;
    --space-4xl: 128px;
    
    /* Shadows */
    --shadow-sm: 0 2px 4px rgba(0,0,0,0.1);
    --shadow-md: 0 4px 8px rgba(0,0,0,0.12);
    --shadow-lg: 0 8px 16px rgba(0,0,0,0.15);
    
    /* Border Radius */
    --radius-sm: 4px;
    --radius-md: 8px;
    --radius-lg: 16px;
    
    /* Transitions */
    --transition-fast: 0.2s ease;
    --transition-base: 0.3s ease;
    --transition-slow: 0.5s ease;
}
```

---

## Admin Panel Features

### Dashboard
- Website statistics overview
- Recent contact messages
- Recent investment inquiries
- Quick actions

### Project Management
- Add new project
- Edit existing projects
- Upload project images
- Set project status
- Delete projects

### Blog Management
- Create new posts
- Edit posts
- Set post status (draft/published)
- Manage categories
- Delete posts

### Message Management
- View contact form submissions
- Mark as read/responded
- Export to CSV
- Delete messages

### Media Library
- Upload images
- Organize in folders
- Delete unused images
- Image optimization tools

### Settings
- Update site information
- Manage social media links
- Edit contact details
- SEO settings
- Analytics integration

---

## Hosting Requirements

### Recommended Plan: Deluxe
- **Storage**: 30GB
- **Bandwidth**: 60GB/month
- **Subdomains**: 20
- **Email Accounts**: Unlimited
- **Databases**: MySQL 5.7+
- **PHP**: Version 7.4+
- **SSL**: Free Let's Encrypt

### Domain: halibizsmarthomes.com
- Auto-renewal enabled
- DNS management
- Email forwarding
- Privacy protection (optional)

---

## Training & Documentation

### Training Session Topics
1. Website navigation and structure
2. Admin panel login and dashboard
3. Adding/editing projects
4. Creating blog posts
5. Managing contact messages
6. Uploading and managing images
7. Updating site content
8. SEO best practices
9. Backup procedures

### Documentation Provided
- User guide (PDF)
- Admin panel manual (PDF)
- Technical documentation
- Video tutorials (if requested)
- Quick reference cards

---

## Post-Launch Checklist

### Pre-Launch
- [ ] All pages completed and tested
- [ ] Content proofread and approved
- [ ] Images optimized and uploaded
- [ ] Forms tested and working
- [ ] Admin panel tested
- [ ] Cross-browser testing complete
- [ ] Mobile responsiveness verified
- [ ] SSL certificate installed
- [ ] SEO implementation complete
- [ ] Analytics setup

### Launch Day
- [ ] Final content backup
- [ ] Domain DNS updated
- [ ] Monitor site performance
- [ ] Test all links
- [ ] Submit sitemap to search engines
- [ ] Social media announcement

### Post-Launch (First 30 Days)
- [ ] Monitor analytics
- [ ] Check for broken links
- [ ] Respond to user feedback
- [ ] Minor content adjustments
- [ ] Performance optimization
- [ ] Training session conducted
- [ ] Documentation delivered

---

## Maintenance & Support

### Included (30 Days Post-Launch)
- Bug fixes
- Minor content updates
- Technical support
- Performance monitoring

### Optional Ongoing Maintenance
- Monthly content updates
- Regular backups
- Security updates
- SEO monitoring and optimization
- Analytics reporting
- Technical support

---

## Contact Information

**Developer**: Collins Okoroafor  
**Company**: CORE INFO-TECH & DIGITAL SOLUTIONS  
**Email**: coresystechng@gmail.com  
**Phone**: +234 902 436 4876  

**Client**: HALIBIZ Flexible & Smart Homes  
**Project Start Date**: January 31, 2026  
**Expected Launch**: 3 weeks from start

---

**Document Version**: 1.0  
**Last Updated**: January 28, 2026  
**Status**: Ready for Development

