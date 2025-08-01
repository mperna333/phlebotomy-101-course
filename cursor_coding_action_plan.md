# Cursor Development Action Plan: Phlebotomy 101 Website

## Tech Stack Decision
**Recommended:** Next.js + Tailwind CSS + Supabase + Stripe
- Next.js: Modern React framework with SSR
- Tailwind: Utility-first CSS framework
- Supabase: Backend-as-a-service (auth, database, storage)
- Stripe: Payment processing

## Project Structure Setup

### Initial Cursor Commands

```bash
# Create new Next.js project
npx create-next-app@latest phlebotomy-course --typescript --tailwind --eslint --app

cd phlebotomy-course

# Install security-focused dependencies
npm install helmet express-rate-limit express-validator bcryptjs jsonwebtoken
npm install csrf morgan compression
npm install -D @types/bcryptjs @types/jsonwebtoken
```

## Phase 1: Project Foundation (Day 1)

### 1.1 Secure Environment Setup
**Cursor Prompt:**
```
Set up secure environment variables for phlebotomy course website:
- Supabase URL and anon key with proper access controls
- Stripe publishable and secret keys with webhook secrets
- JWT secret key with strong entropy (256-bit minimum)
- Database encryption keys
- CSRF token secrets
- Session secret with rotation capability
- API rate limiting configurations
Create .env.local file with proper structure, add .env.local to .gitignore
Include environment variable validation and type checking
```

### 1.2 Secure Database Schema Design
**Cursor Prompt:**
```
Create secure Supabase database schema for online course platform:
- Users table with proper constraints and RLS policies
- Courses table with access controls
- Lessons table with enrollment verification
- User_progress table with data integrity checks
- Purchases table with audit trails
- Certificates table with digital signatures
- Session_logs table for security monitoring
- Failed_attempts table for brute force tracking
Include Row Level Security policies for every table
Add database triggers for audit logging
Implement proper foreign key constraints and data validation
```

### 1.3 Basic Project Structure
**Cursor Prompt:**
```
Set up Next.js 13+ app directory structure for phlebotomy course website:
- app/(auth) - login/signup pages
- app/(dashboard) - student dashboard
- app/(marketing) - public pages
- components/ui - reusable components
- lib/ - utilities and configurations
- types/ - TypeScript definitions
```

## Phase 2: Authentication & Security Foundation (Day 2)

### 2.1 Supabase Configuration with Security
**Cursor Prompt:**
```
Set up secure Supabase client configuration for Next.js:
- Create lib/supabase.ts with proper client setup and RLS policies
- Add authentication helpers with rate limiting
- Set up middleware for protected routes with CSRF protection
- Configure secure session management with httpOnly cookies
- Implement Row Level Security (RLS) policies for all tables
- Add request validation and sanitization
- Set up proper CORS configuration
```

### 2.2 Secure Authentication System
**Cursor Prompt:**
```
Create secure authentication system for course website:
- Login page with email/password, rate limiting, and brute force protection
- Signup page with email verification and strong password requirements
- Password reset with secure token generation and expiration
- Two-factor authentication setup (optional but recommended)
- Protected route middleware with proper session validation
- Account lockout after failed attempts
- Secure password hashing verification
- Input validation and XSS prevention
Use Tailwind for medical/professional styling
```

## Phase 3: UI Components Library (Day 3)

### 3.1 Design System Setup
**Cursor Prompt:**
```
Create UI component library with medical/healthcare theme:
- Button variants (primary, secondary, outline)
- Input components with validation
- Card components for course content
- Navigation components
- Modal/dialog components
- Loading states and spinners
Use blue/white/medical green color scheme
```

### 3.2 Layout Components
**Cursor Prompt:**
```
Build main layout components:
- Header with navigation and user menu
- Footer with course info and links
- Sidebar for course navigation
- Responsive mobile menu
- Breadcrumb navigation
Professional medical aesthetic with Tailwind
```

## Phase 4: Public Marketing Pages (Day 4)

### 4.1 Homepage
**Cursor Prompt:**
```
Create homepage for Phlebotomy 101 course:
- Hero section with compelling headline and CTA
- Course overview with key benefits
- Instructor credentials section
- Student testimonials carousel
- Pricing section with clear value proposition
- FAQ accordion
- Contact form
Optimize for conversions, mobile-responsive
```

### 4.2 Course Information Pages
**Cursor Prompt:**
```
Build course information pages:
- Detailed curriculum page with module breakdown
- Course preview with sample lesson
- About instructor page with credentials
- Student success stories page
- Course requirements and prerequisites
Include progress indicators and learning objectives
```

## Phase 5: Course Platform (Days 5-6)

### 5.1 Student Dashboard
**Cursor Prompt:**
```
Create student dashboard for enrolled users:
- Course progress overview
- Next lesson recommendations
- Achievement badges and certificates
- Discussion forum access
- Resource downloads section
- Progress tracking charts
Clean, organized interface for learning
```

### 5.2 Video Lesson Player
**Cursor Prompt:**
```
Build video lesson player component:
- Video controls and progress tracking
- Lesson notes and resources sidebar
- Mark as complete functionality
- Next/previous lesson navigation
- Playback speed controls
- Mobile-optimized player
Integrate with progress tracking system
```

### 5.3 Secure Quiz and Assessment System
**Cursor Prompt:**
```
Create secure quiz and assessment components:
- Multiple choice questions with anti-cheating measures
- Progress tracking and scoring with server-side validation
- Instant feedback system with secure answer verification
- Certificate generation with digital signatures and verification
- Retake functionality with time delays and attempt limits
- Results analytics with data encryption
- Session timeout protection during quizzes
- Prevent tab switching and copy/paste detection
```

## Phase 6: Payment Integration (Day 7)

### 6.1 Secure Stripe Integration
**Cursor Prompt:**
```
Integrate Stripe payment processing with maximum security:
- Product and price configuration with server-side validation
- Checkout session creation with CSRF tokens
- Payment success/cancel pages with secure redirects
- Webhook handling with signature verification for enrollment
- Subscription management with proper access controls
- Invoice and receipt generation with data encryption
- PCI compliance measures and secure payment flow
- Input sanitization and SQL injection prevention
- Rate limiting on payment endpoints
```

### 6.2 Secure Course Access Control
**Cursor Prompt:**
```
Implement bulletproof course access control system:
- Purchase verification middleware with JWT validation
- Course enrollment with encrypted user sessions
- Access level management with role-based permissions
- Trial period handling with secure time tracking
- Refund processing workflow with audit trails
- Session hijacking prevention
- Content piracy protection measures
- API endpoint security with proper authentication
```

## Phase 7: Content Management (Day 8)

### 7.1 Secure Admin Dashboard
**Cursor Prompt:**
```
Create secure admin dashboard for course management:
- Multi-factor authentication for admin access
- Upload and manage video lessons with virus scanning
- Edit course content with XSS protection and input validation
- View student progress with data privacy controls
- Manage user accounts with audit logging
- Generate completion certificates with tamper-proof signatures
- Course analytics with encrypted data storage
- Role-based access control for different admin levels
- Session timeout and automatic logout
```

### 7.2 Secure Content Management System
**Cursor Prompt:**
```
Build secure content management system:
- Video upload to Supabase storage with file type validation
- PDF resource management with malware scanning
- Course outline editor with SQL injection prevention
- Lesson scheduling with secure cron job implementation
- Bulk content operations with transaction rollback
- Preview functionality with sandboxed execution
- File size limits and upload rate limiting
- Content encryption at rest and in transit
```

## Phase 8: Security Optimization & Monitoring (Day 9-10)

### 8.1 Performance & Security Optimization
**Cursor Prompt:**
```
Optimize website performance with security focus:
- Image optimization with secure CDN configuration
- Code splitting with integrity checks
- Database query optimization with prepared statements
- Secure caching strategies with proper headers
- SEO meta tags without information disclosure
- Core Web Vitals improvements with security headers
- Content delivery with DDoS protection
- API response sanitization and rate limiting
```

### 8.2 Security Testing & Validation
**Cursor Prompt:**
```
Implement comprehensive security testing:
- Form validation with server-side verification
- Payment flow security testing with penetration testing
- Mobile security testing for app-like behavior
- Cross-browser security compatibility testing
- Security-focused error boundaries and secure fallbacks
- Loading states with timeout protection
- Input fuzzing and boundary testing
- Authentication bypass attempt detection
```

## Daily Cursor Workflow

**Each Day:**
1. Start with clear, specific prompts
2. Build one feature completely before moving on
3. Test functionality after each major component
4. Commit code regularly with descriptive messages
5. Use Cursor's suggestions but review all code

**Effective Cursor Prompting Tips:**
- Be specific about styling (Tailwind classes, color schemes)
- Mention responsive design requirements
- Include accessibility considerations
- Specify error handling needs
- Request TypeScript types and interfaces

## Key Files to Create

```
/lib
  ├── supabase.ts
  ├── stripe.ts
  ├── auth.ts
  └── utils.ts

/components
  ├── ui/
  ├── auth/
  ├── course/
  └── dashboard/

/app
  ├── (auth)/
  ├── (dashboard)/
  ├── (marketing)/
  └── api/
```

## Additional Security Phase: Day 11 - Security Hardening

### Security Headers & Middleware
**Cursor Prompt:**
```
Implement comprehensive security middleware:
- Content Security Policy (CSP) headers
- X-Frame-Options to prevent clickjacking
- X-XSS-Protection headers
- Strict-Transport-Security (HSTS)
- X-Content-Type-Options: nosniff
- Referrer-Policy configuration
- Feature-Policy headers
- Rate limiting middleware for all API routes
- Request logging and monitoring
```

### Security Monitoring & Alerts
**Cursor Prompt:**
```
Set up security monitoring system:
- Failed login attempt tracking
- Unusual access pattern detection
- Payment fraud monitoring
- File upload virus scanning
- Real-time security alerts
- Automated threat response
- Security audit logging
- Intrusion detection system
- Regular security health checks
```

## Security Testing Checklist

- [ ] SQL injection prevention tested
- [ ] XSS attack prevention verified
- [ ] CSRF protection implemented
- [ ] Authentication bypass attempts blocked
- [ ] File upload security validated
- [ ] Payment processing security confirmed
- [ ] Session hijacking prevention tested
- [ ] Rate limiting functionality verified
- [ ] Data encryption at rest confirmed
- [ ] SSL/TLS configuration validated
- [ ] Security headers properly set
- [ ] Input validation comprehensive
- [ ] Error messages don't leak information
- [ ] Admin access properly restricted
- [ ] Audit logging functional

This plan gives you specific, actionable prompts to use with Cursor each day while building a complete, functional course website.