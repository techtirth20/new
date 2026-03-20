# Proton - Private Education Institute Website

A modern, responsive, and professional website for Proton, a private education institute. This website showcases courses, features, testimonials, and provides contact information.

## 📋 Features

- **Responsive Design**: Fully responsive layout that works on desktop, tablet, and mobile devices
- **Modern Navigation**: Sticky navigation bar with mobile hamburger menu
- **Hero Section**: Eye-catching landing page with call-to-action
- **Features Showcase**: Display key features of the institute
- **Course Listings**: Detailed course cards with pricing and duration
- **Testimonials**: Student success stories and reviews
- **Team Section**: Leadership team information
- **Contact Form**: Functional contact form with validation
- **FAQ Section**: Frequently asked questions
- **Smooth Animations**: Page elements animate in smoothly on scroll
- **SEO Optimized**: Proper HTML structure and meta tags

## 📁 File Structure

```
proton-website/
├── index.html          # Homepage
├── about.html          # About page
├── courses.html        # Courses listing page
├── contact.html        # Contact page
├── style.css           # Main stylesheet
├── script.js           # JavaScript functionality
└── README.md           # This file
```

## 🎨 Color Scheme

- **Primary Blue**: #2563eb
- **Secondary Blue**: #1e40af
- **Accent Orange**: #f59e0b
- **Dark Gray**: #1f2937
- **Light Gray**: #f9fafb
- **Text Color**: #374151

## 🚀 How to Use

### 1. Open in Browser
Simply open `index.html` in your web browser to view the website.

### 2. Navigation
- Use the top navigation bar to navigate between pages
- On mobile devices, click the hamburger menu icon to toggle navigation
- Click logo to go back to homepage

### 3. Current Pages

#### **Homepage (index.html)**
- Hero section with main CTA
- Features section highlighting what makes Proton special
- Featured courses preview
- Student testimonials
- Call-to-action section

#### **About Page (about.html)**
- Company history and mission
- Vision statement
- Impact statistics
- Core values
- Leadership team information

#### **Courses Page (courses.html)**
- Complete course listings with details
- Course requirements and topics
- Duration and pricing information
- Course benefits section
- FAQ about courses

#### **Contact Page (contact.html)**
- Contact information
- Functional contact form
- Business hours
- Social media links
- FAQ section

## 💻 Customization

### Change Institute Name
Replace "Proton" throughout the files:
- In HTML files: Update the `<title>`, `.logo`, and footer text
- In CSS if needed for branding

### Update Colors
Edit the CSS variables in `style.css`:
```css
:root {
    --primary-color: #2563eb;
    --secondary-color: #1e40af;
    --accent-color: #f59e0b;
    --dark-color: #1f2937;
    --light-color: #f9fafb;
    --text-color: #374151;
}
```

### Add/Modify Courses
In `courses.html`, edit the course cards in the `.courses-all-grid` section:
```html
<div class="course-detail-card">
    <!-- Update course details -->
</div>
```

### Update Contact Information
In `contact.html`, modify the `.contact-info` section with your actual details:
- Address
- Phone numbers
- Email addresses
- Business hours
- Social media links

### Customize Team Members
In `about.html`, update the `.team-grid` section with your actual team members.

## 📱 Responsive Breakpoints

- **Desktop**: 1024px and above
- **Tablet**: 768px to 1023px
- **Mobile**: Below 768px
- **Small Mobile**: Below 480px

## 🔧 JavaScript Features

- **Mobile Menu Toggle**: Hamburger menu for mobile devices
- **Form Validation**: Contact form validation with email checking
- **Smooth Scrolling**: Smooth navigation between sections
- **Scroll Animations**: Elements animate in as you scroll
- **Form Submission**: Contact form with success/error messages
- **Active Link Highlighting**: Current page is highlighted in navigation

## 📧 Contact Form

The contact form includes:
- Name field (required)
- Email field (required, with validation)
- Phone field (optional)
- Subject dropdown (required)
- Message textarea (required)
- Success/error messaging

**Note**: Currently, the form simulates submission. To make it functional with a backend:
1. Set up a backend endpoint
2. Modify the form submission handler in `script.js`
3. Send form data to your backend for processing

## 🎯 SEO Optimization

- Proper heading hierarchy
- Meta descriptions on all pages
- Semantic HTML structure
- Alt text ready for images
- Mobile-first responsive design
- Fast loading performance

## 🌐 Deployment

To deploy this website:

1. **Static Hosting** (Recommended)
   - Upload all files to platforms like:
     - GitHub Pages
     - Vercel
     - Netlify
     - AWS S3 + CloudFront

2. **Traditional Web Server**
   - Upload files via FTP to your hosting provider
   - Ensure all file links are correct

3. **Backend Integration** (Optional)
   - Set up a backend server for contact form processing
   - Update the form handler in `script.js`

## 📝 Tips for Customization

1. **Add More Courses**: Copy course cards in `courses.html` and update details
2. **Update Testimonials**: Modify the testimonials grid in `index.html`
3. **Add More Team Members**: Extend the team grid in `about.html`
4. **Custom Fonts**: Add Google Fonts link in HTML `<head>`
5. **Social Links**: Update all social media links in footer
6. **Logo/Branding**: Replace text logo with image logo using an `<img>` tag

## 🐛 Troubleshooting

**Mobile menu not working?**
- Ensure `script.js` is loaded in all HTML files
- Check browser console for errors

**Form not submitting?**
- Check browser console for JavaScript errors
- Verify all required fields are filled
- Check email format validation

**Styles not applying?**
- Verify `style.css` is in the same directory
- Clear browser cache (Ctrl+Shift+Delete or Cmd+Shift+Delete)
- Check for CSS path errors

## 📄 License

This website template is provided as-is for Proton Education Institute.

## 👥 Support

For customization or integration help, consult with a web developer.

---

**Last Updated**: March 2026

**Version**: 1.0

Happy learning with Proton! 🎓
