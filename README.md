# LinkedIn Authority Building 🚀

A modern, responsive **LinkedIn personal-brand and authority-building
landing page** built with HTML, CSS, and JavaScript.

The page includes a professional hero section, growth statistics,
lead-generation form, LinkedIn audit offer, testimonials, and an
interactive FAQ section.

## 🌐 Project Preview

![LinkedIn Authority
Building](https://www.figma.com/api/mcp/asset/d7e3e667-97a7-49dc-b9c9-45b94d797475)

> The project currently uses externally hosted Figma assets. If you
> replace them with local images later, update the image paths in
> `index.html`.

------------------------------------------------------------------------

## ✨ Features

-   🎯 Professional LinkedIn authority-building landing page
-   📱 Responsive desktop, tablet, and mobile layout
-   🦸 Hero section with CTA buttons
-   📈 Growth and achievement statistics
-   📝 Lead-generation form
-   💼 LinkedIn audit offer
-   🔗 Audit booking button
-   ⭐ Client testimonials
-   ❓ Interactive FAQ accordion
-   ✅ Required-field form validation
-   🔔 Success and error messages
-   🎨 Modern blue, white, and yellow UI
-   ⚡ Lightweight single-page project

------------------------------------------------------------------------

## 🛠️ Technologies

-   **HTML5** --- Page structure
-   **CSS3** --- Styling, responsive layout, animations
-   **JavaScript** --- Form handling and FAQ interaction
-   **Google Apps Script** --- Lead form submission
-   **Figma Assets** --- Images and icons
-   **Cashfree** --- Audit booking CTA

------------------------------------------------------------------------

## 📂 Project Structure

``` text
Bike-Management-System/
│
├── index.html
└── README.md
```

> Add your other project files/folders here if your repository contains
> them. The README does not require any additional files to work.

------------------------------------------------------------------------

## 🖥️ Main Sections

### 1. Hero Section

The landing page introduces the LinkedIn authority-building service
with:

-   Main headline
-   Supporting description
-   Profile audit CTA
-   Growth CTA
-   Professional hero image
-   Visibility statistic

### 2. Real Growth. Real Results.

The page displays three achievement cards:

-   100+ Professionals Guided
-   Thousands of Organic Reach
-   Consistent Inbound Leads

### 3. Lead Generation Form

The form collects:

-   Full Name
-   Email Address
-   Phone Number

The JavaScript validates the required fields and submits the information
to the configured Google Apps Script endpoint.

### 4. LinkedIn Audit

The audit section contains:

-   Profile Review
-   Content Gap Analysis
-   Brand Direction
-   Action Steps

It also contains a booking CTA.

### 5. Client Testimonials

The page contains testimonial cards with:

-   Client name
-   Professional role
-   Testimonial
-   Star rating

### 6. FAQ

The FAQ section uses JavaScript to open and close answers.

------------------------------------------------------------------------

## 📱 Responsive Design

The project contains a responsive breakpoint:

``` css
@media (max-width: 768px)
```

The layout automatically adjusts for smaller screens.

------------------------------------------------------------------------

## 🔗 External Services

The current project uses:

1.  **Figma-hosted image assets**
2.  **Google Apps Script** for lead form submission
3.  **Cashfree** for the audit booking CTA

Make sure these external services remain available when deploying the
project.

------------------------------------------------------------------------

## 📝 Lead Form

The form sends:

``` text
name
email
phone
```

to the configured Google Apps Script endpoint.

The JavaScript also provides:

-   Empty-field validation
-   Submit-button loading state
-   Success notification
-   Error notification
-   Form reset after submission

------------------------------------------------------------------------

## 🚀 Run Locally

### Method 1 --- Browser

Open:

``` text
index.html
```

directly in your browser.

### Method 2 --- VS Code

Open the project in VS Code and use **Live Server**.

Right-click:

``` text
index.html
```

and select:

``` text
Open with Live Server
```

------------------------------------------------------------------------

## 📤 Upload / Update on GitHub

If your GitHub repository is already connected, use:

``` bash
git status
git add .
git commit -m "Update project and README"
git push
```

This updates both your project files and README on GitHub.

### First-time Git setup

Only if Git is not already initialized:

``` bash
git init
git branch -M main
git remote add origin https://github.com/mdmohasir2407/Bike-Management-System.git
git add .
git commit -m "Initial project upload"
git push -u origin main
```

### If `origin` already exists

Do **not** run:

``` bash
git remote add origin ...
```

again.

Use:

``` bash
git add .
git commit -m "Update project"
git push
```

------------------------------------------------------------------------

## 🔧 Common Git Commands

### Check project status

``` bash
git status
```

### Add all changed files

``` bash
git add .
```

### Commit changes

``` bash
git commit -m "Update project"
```

### Push changes

``` bash
git push
```

### Check remote repository

``` bash
git remote -v
```

### Check current branch

``` bash
git branch
```

------------------------------------------------------------------------

## ⚠️ Branch Error Fix

If you see:

``` text
fatal: main cannot be resolved to branch
```

check your branch:

``` bash
git branch
```

If the branch is `Main` with a capital `M`, either push:

``` bash
git push -u origin Main
```

or rename it to the standard lowercase branch:

``` bash
git branch -M main
git push -u origin main
```

------------------------------------------------------------------------

## 🔄 Normal Project Update Workflow

Whenever you change `index.html`, CSS, JavaScript, images, or README:

``` bash
git status
git add .
git commit -m "Update project"
git push
```

Then refresh your GitHub repository page to see the changes.

------------------------------------------------------------------------

## 👨‍💻 Author

**Mohamed Mohasir**

MCA Student \| Software Development Enthusiast

------------------------------------------------------------------------

## 📄 License

This project is intended for educational and project-development
purposes.
