# Helping AI

An AI-powered assistance application built with Next.js 14 and integrated with Vercel Speed Insights.

## Features

- ✨ Built with Next.js 14 App Router
- 🚀 Vercel Speed Insights integration for performance monitoring
- 💅 Tailwind CSS for styling
- 📝 TypeScript for type safety

## Getting Started

### Prerequisites

- Node.js 18.x or higher
- npm, yarn, pnpm, or bun

### Installation

1. Clone the repository:
```bash
git clone https://github.com/sr1905817-jpg/Helping-ai-.git
cd Helping-ai-
```

2. Install dependencies:
```bash
npm install
# or
yarn install
# or
pnpm install
# or
bun install
```

3. Run the development server:
```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

4. Open [http://localhost:3000](http://localhost:3000) in your browser to see the application.

## Vercel Speed Insights

This application is integrated with Vercel Speed Insights to monitor and track performance metrics.

### How it works

The `SpeedInsights` component from `@vercel/speed-insights/next` is included in the root layout (`app/layout.tsx`) to automatically track performance metrics across all pages.

### Enabling Speed Insights on Vercel

1. Deploy your app to Vercel
2. Go to your project dashboard on Vercel
3. Navigate to the **Speed Insights** tab
4. Click **Enable**

Once enabled and deployed, Speed Insights will:
- Track Core Web Vitals (LCP, FID, CLS, FCP, TTFB, INP)
- Provide real user monitoring data
- Help identify performance bottlenecks
- Show performance trends over time

For more information, visit the [Vercel Speed Insights documentation](https://vercel.com/docs/speed-insights).

## Deployment

### Deploy to Vercel

The easiest way to deploy this Next.js app is to use the [Vercel Platform](https://vercel.com):

```bash
vercel deploy
```

Or connect your GitHub repository to Vercel for automatic deployments on every push to the main branch.

### Verify Speed Insights Installation

After deployment, verify that Speed Insights is working by:
1. Visiting your deployed site
2. Checking for the `/_vercel/speed-insights/script.js` script in the page source
3. Viewing data in the Vercel dashboard after some user traffic

## Project Structure

```
.
├── app/
│   ├── layout.tsx       # Root layout with SpeedInsights
│   ├── page.tsx         # Home page
│   └── globals.css      # Global styles
├── public/              # Static assets
├── package.json         # Dependencies and scripts
├── tsconfig.json        # TypeScript configuration
├── tailwind.config.ts   # Tailwind CSS configuration
└── next.config.js       # Next.js configuration
```

## Learn More

- [Next.js Documentation](https://nextjs.org/docs)
- [Vercel Speed Insights](https://vercel.com/docs/speed-insights)
- [Tailwind CSS](https://tailwindcss.com/docs)

## License

This project is open source and available under the MIT License.
