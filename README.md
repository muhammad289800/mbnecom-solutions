# MBnecom Solutions - Official Website

A modern, responsive website for MBnecom Solutions, founded by Muhammad Bin Nazeer. This website showcases the company's services, portfolio, and provides a platform for potential clients to get in touch.

## Features

- **Modern Design**: Clean, professional design with gradient accents and smooth animations
- **Fully Responsive**: Optimized for all devices (mobile, tablet, desktop)
- **Dark Mode Support**: Automatic dark mode based on user preferences
- **Multiple Pages**:
  - Home: Hero section with services overview and call-to-action
  - About: Company story, mission, vision, and team information
  - Services: Detailed service offerings including web development, e-commerce, mobile apps, cloud solutions, IT consulting, and digital marketing
  - Portfolio: Showcase of completed projects across various industries
  - Contact: Contact form and business information
- **Interactive Elements**: Hover effects, animations, and smooth transitions
- **SEO Optimized**: Proper meta tags and semantic HTML structure

## Technology Stack

- **Framework**: Next.js 15 (React 19)
- **Language**: TypeScript
- **Styling**: Tailwind CSS v4
- **Font**: Geist Sans & Geist Mono

## Getting Started

First, install the dependencies:

```bash
npm install
# or
yarn install
# or
pnpm install
# or
bun install
```

Then, run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

## Project Structure

```
src/
├── app/
│   ├── about/
│   │   └── page.tsx          # About page
│   ├── services/
│   │   └── page.tsx          # Services page
│   ├── portfolio/
│   │   └── page.tsx          # Portfolio page
│   ├── contact/
│   │   └── page.tsx          # Contact page
│   ├── layout.tsx            # Root layout with navigation and footer
│   ├── page.tsx              # Homepage
│   └── globals.css           # Global styles
└── components/
    ├── Navigation.tsx        # Header navigation component
    └── Footer.tsx            # Footer component
```

## Pages Overview

### Home Page
- Hero section with company tagline
- Statistics showcase (projects completed, clients, experience, support)
- Services overview with 6 main service categories
- Why choose us section
- Call-to-action section

### About Page
- Company story and background
- Achievements and milestones
- Mission and vision statements
- Core values
- Founder information (Muhammad Bin Nazeer)
- Team structure overview

### Services Page
Detailed information about six core services:
1. Web Development
2. E-Commerce Solutions
3. Mobile App Development
4. Cloud Solutions
5. IT Consulting
6. Digital Marketing

Each service includes detailed descriptions and specific offerings.

### Portfolio Page
- Project showcase with 9 featured projects
- Industry coverage display (10+ industries)
- Client testimonials
- Success statistics

### Contact Page
- Interactive contact form with validation
- Company contact information (email, phone, address)
- Business hours
- Social media links
- Map placeholder for location

## Customization

### Company Information
Update contact details in:
- `src/components/Footer.tsx`
- `src/app/contact/page.tsx`

### Services
Modify service offerings in:
- `src/app/services/page.tsx`
- `src/app/page.tsx` (services overview section)

### Portfolio Projects
Add or modify projects in:
- `src/app/portfolio/page.tsx` (update the `projects` array)

### Colors and Branding
The site uses a blue-purple gradient theme. To customize:
- Update Tailwind classes in components
- Modify gradient values in `src/app/globals.css`

## Build for Production

```bash
npm run build
# or
yarn build
# or
pnpm build
# or
bun build
```

## Deploy

The easiest way to deploy this Next.js app is to use the [Vercel Platform](https://vercel.com/new).

You can also deploy to:
- **Netlify**: Connect your repository and deploy
- **AWS Amplify**: Connect your repository and deploy
- **Custom Server**: Use `npm run start` after building

Check out the [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for more details.

## Features to Add (Future Enhancements)

- [ ] Blog section for company updates and tech articles
- [ ] Case studies with detailed project information
- [ ] Client testimonials carousel
- [ ] Newsletter subscription
- [ ] Live chat integration
- [ ] Multi-language support
- [ ] Google Maps integration for contact page
- [ ] Backend API for contact form
- [ ] Admin dashboard for content management

## License

Copyright © 2024 MBnecom Solutions. All rights reserved.

Founded by Muhammad Bin Nazeer.

---

For questions or support, please contact: info@mbnecom.com
