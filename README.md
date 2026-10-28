
# AllToolDeck

**Your everyday toolkit for PDF, image, text, and web utilities — all in one place.**

AllToolDeck is a web-based collection of productivity tools built with React, TypeScript, and Node.js. It brings common file-processing and developer utilities into a single, organized interface.

<p align="center">
  <img src="https://raw.githubusercontent.com/afrozmiddya/AllToolDeck/main/apps/client/public/AllToolDecklogo.png" alt="AllToolDeck Logo" width="180" />
</p>

<p align="center">
  <a href="https://github.com/afrozmiddya/AllToolDeck/stargazers">
    <img src="https://img.shields.io/github/stars/afrozmiddya/AllToolDeck?style=for-the-badge&color=6366f1" alt="GitHub Stars" />
  </a>
  <a href="https://github.com/afrozmiddya/AllToolDeck/issues">
    <img src="https://img.shields.io/github/issues/afrozmiddya/AllToolDeck?style=for-the-badge" alt="GitHub Issues" />
  </a>
  <a href="https://github.com/afrozmiddya/AllToolDeck">
    <img src="https://img.shields.io/github/languages/top/afrozmiddya/AllToolDeck?style=for-the-badge" alt="Top Language" />
  </a>
</p>

---

## 🌐 Overview

AllToolDeck aims to make everyday digital tasks easier by bringing frequently used utilities together in one web application.

The project includes categorized tool pages, reusable React components, search and navigation features, SEO metadata, and an Express API for supported file-processing operations.

- **Repository:** [GitHub](https://github.com/afrozmiddya/AllToolDeck)
- **Developer:** [Afroz Middya](https://github.com/afrozmiddya)
- **Live Demo:** Add your verified production URL here.

## ✨ Features

### 📄 PDF Utilities
- Merge PDF documents
- Split PDF files
- Rotate and compress PDFs
- Convert PDF pages to JPG images
- Convert images to PDF
- Protect and unlock PDFs
- PDF-to-Word and Word-to-PDF utilities

### 🖼️ Image Utilities
- Convert image formats
- Resize images
- Crop and rotate images
- Compress images
- Remove image backgrounds

### 📝 Text Utilities
- Word counter
- Text case converter
- JSON formatter
- Text difference checker
- Remove duplicate lines
- Remove extra spaces
- Sort and reverse lines
- Generate URL-friendly slugs
- Generate Lorem Ipsum text

### 🔐 Security and Developer Utilities
- QR code generator and scanner
- Password strength checker
- SHA-256 hash generator
- URL encoder and decoder
- Additional tools organized by category

> The availability, supported formats, and behavior of individual utilities depend on their current implementation. Check each tool before relying on it for important work.

## 🛠️ Tech Stack

| Layer | Technologies |
|---|---|
| Frontend | React 19, TypeScript, Vite |
| Styling and UI | Tailwind CSS, Radix UI, Lucide React |
| Routing | React Router |
| Data fetching | TanStack Query |
| Backend | Node.js, Express 5, TypeScript |
| File processing | PDF.js, pdf-lib, Sharp |
| Middleware and validation | Helmet, CORS, Morgan, Multer, Zod |
| Code quality | TypeScript, Oxlint |
| Package management | npm workspaces |
| Deployment configuration | Netlify |

## 🏗️ Project Structure

This repository uses an npm-workspaces monorepo architecture.

```text
AllToolDeck/
├── apps/
│   ├── client/
│   │   ├── public/
│   │   └── src/
│   │       ├── components/
│   │       ├── data/
│   │       ├── features/
│   │       ├── pages/
│   │       └── utils/
│   └── server/
│       └── src/
│           ├── middleware/
│           ├── modules/
│           │   ├── image/
│           │   ├── pdf/
│           │   └── security/
│           └── server.ts
├── package.json
├── package-lock.json
└── netlify.toml
```

## 🚀 Getting Started

### Prerequisites

Install the following before running the project:

- Node.js compatible with the project's Vite version
- npm
- Git

### 1. Clone the repository

```bash
git clone https://github.com/afrozmiddya/AllToolDeck.git
cd AllToolDeck
```

### 2. Install dependencies

Run the command from the repository root:

```bash
npm install
```

### 3. Start the development environment

```bash
npm run dev
```

This runs the frontend and backend development processes concurrently.

To start them separately:

**Frontend**
```bash
npm run dev:client
```

**Backend**
```bash
npm run dev:server
```

The frontend runs on the Vite development port shown in your terminal. The Express API defaults to port `5000`, unless overridden by the `PORT` environment variable.

### 4. Build the frontend

```bash
npm run build
```

To run the client build directly:

```bash
npm run build:client
```

### 5. Check the backend

Once the server is running, visit:

```text
http://localhost:5000/api/v1/health
```

The health endpoint returns the server status, uptime, and timestamp.

## 🔌 API Overview

The Express backend organizes supported operations into versioned API routes.

| Route | Purpose |
|---|---|
| `/api/v1/health` | API health check |
| `/api/v1/pdf` | PDF-related operations |
| `/api/v1/image` | Image-related operations |
| `/api/v1/security` | Security and utility operations |

The exact endpoints and request formats are defined by the route and controller implementations in `apps/server/src/modules/`.

## 🔒 Privacy and File Handling

File handling can differ between tools. Some operations may run in the browser, while others use the backend API.

Do not assume every operation is entirely client-side or that uploaded files are never transmitted. Review the implementation and privacy policy before processing confidential or sensitive documents.

## 🌍 Deployment

The repository includes Netlify configuration for the frontend.

A typical deployment process is:

1. Connect the repository to your hosting provider.
2. Configure the build command and publish directory according to `netlify.toml`.
3. Deploy the Express API separately if required.
4. Configure the frontend's API URL for the deployed environment.
5. Test navigation, file processing, API responses, and mobile layouts.

Keep API credentials and other secrets out of source control. Use environment variables for deployment-specific configuration.

## 🧪 Quality and Testing

The frontend provides build and lint scripts. Run the available checks before submitting changes:

```bash
npm run build
npm run --workspace=apps/client lint
```

The backend test script is not yet configured with a real test suite. Add automated tests for key file-processing workflows, validation, and error handling as the project matures.

## 🤝 Contributing

Contributions, bug reports, and suggestions are welcome.

1. Fork the repository.
2. Create a branch for your changes.
3. Make a focused change and test the affected functionality.
4. Commit your work with a descriptive message.
5. Open a pull request explaining the change.

For bug reports, include reproduction steps, expected behavior, actual behavior, and screenshots where useful. Never attach private documents or credentials.

## 🗺️ Potential Improvements

- Improve responsive layouts and accessibility
- Expand automated tests for file-processing workflows
- Standardize validation and error messages
- Document each tool's supported formats and limitations
- Improve API configuration and deployment reliability

## 📄 License

No repository license file was found during preparation of this README. Until a license is added, do not assume that others have permission to reuse, distribute, or modify this project.

---

**Built by [Afroz Middya](https://github.com/afrozmiddya).**
