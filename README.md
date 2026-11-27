# VIRALITY
### AI-Powered Short-Form Video Performance Predictor

**Predict before you publish. Optimize before you go viral.**

VIRALITY is an intelligent video analysis platform designed to estimate the potential performance of short-form content across TikTok, Instagram Reels, and YouTube Shorts.

The platform helps creators evaluate their content before publishing through performance scoring, engagement estimates, audience retention analysis, simulated audience reactions, and actionable optimization recommendations.

Powered by Fastn workflow integration, VIRALITY combines interactive video analysis with automated insights to help creators make more informed content decisions.

**Important:** VIRALITY is currently a demonstration project. Its predictions and audience simulations are illustrative estimates and do not guarantee real-world social media performance.

---

## Table of Contents

- Overview
- Key Features
- How It Works
- Demo Videos
- Technology Stack
- Fastn Integration
- Local Installation
- Project Structure
- Available Scripts
- Current Limitations
- Security
- Future Development

---

## Overview

VIRALITY provides an interactive environment where users can evaluate short-form videos before publishing them.

Users can select a social media platform, preview their content, initiate an analysis, and explore a detailed performance report.

The analysis covers five major performance indicators:

- Hook Strength
- Audience Retention
- Video Pacing
- Audio and Trend Relevance
- Emotional Impact

The platform also provides estimated engagement metrics and content improvement recommendations.

## Key Features

- **Multi-Platform Support:** Analyze content for TikTok, Instagram Reels, and YouTube Shorts.
- **Video Preview:** Upload videos through drag-and-drop or the file picker.
- **Performance Scoring:** Generate a viral score and performance verdict.
- **Engagement Forecasting:** View estimated views, likes, comments, and shares.
- **Retention Analysis:** Compare audience retention predictions against a viral benchmark.
- **Audience Simulation:** Explore simulated audience sentiment and example comments.
- **Content Optimization:** Receive actionable recommendations for improving videos.
- **Score Recalculation:** Preview cumulative score improvements by selecting suggested edits.
- **Fastn Workflow Integration:** Connect a custom Fastn endpoint for workflow-based analysis.

## How It Works

1. Select a target social media platform.
2. Choose a sample video or upload a local video.
3. Start the analysis using Predict Virality.
4. Review the generated performance report.
5. Explore retention predictions and audience insights.
6. Apply suggested improvements using Fix & Recalculate.

## Demo Videos

The application includes three sample videos:

| Sample Video | Content Category |
|---|---|
| Street Food Flop | Food and Lifestyle |
| Tech Gadget Unboxing | Technology and Products |
| Fitness Quick Tip | Fitness and Education |

Built-in demo data is used when a Fastn endpoint is not configured.

## Technology Stack

| Technology | Purpose |
|---|---|
| React | Frontend interface |
| TypeScript | Type-safe development |
| TanStack Start | Application framework |
| Tailwind CSS | Styling |
| Recharts | Data visualization |
| shadcn/ui | UI components |
| Radix UI | Accessible interface primitives |
| Fastn | Workflow integration |
| Vite | Development tooling |
| Vitest | Testing |

## Fastn Integration

VIRALITY integrates with Fastn through the `analyze-virality` workflow.

Users can configure their own Fastn connection through the application's settings dialog.

### Configuration

1. Open the Fastn settings dialog.
2. Enter the Workflow Endpoint URL.
3. Provide the API Key / Auth Token.
4. Enter the Fastn Space ID.
5. Test the connection.
6. Configure mock or live execution.
7. Save the settings.

### Workflow Input

The application sends a JSON request containing:

| Field | Type | Description |
|---|---|---|
| `title` | String | Video title |
| `platform` | String | Selected social platform |
| `use_mock` | Boolean | Mock or live execution |
| `video_url` | String | Video URL accessible to the workflow |

The workflow can return performance scores, engagement estimates, retention data, simulated audience reactions, and optimization recommendations.

## Local Installation

### Requirements

- Node.js and npm, or Bun
- Internet connection

### Install Dependencies

Using npm:

```bash
npm install
npm run dev
```

Using Bun:

```bash
bun install
bun run dev
```

Open the local development URL displayed in your terminal.

The default Vite development port is `8080`.

## Project Structure

```text
src/
├── components/
│   └── virality/
│       ├── Dashboard.tsx
│       └── SettingsModal.tsx
├── lib/
│   ├── fastn.functions.ts
│   └── virality.ts
├── routes/
│   ├── __root.tsx
│   └── index.tsx
├── styles.css
└── test/
```

## Available Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start development server |
| `npm test` | Run automated tests |
| `npm run build` | Generate production build |
| `npm run lint` | Run ESLint |

## Current Limitations

**Local Video Upload**

Uploaded videos are currently previewed locally and are not transmitted to Fastn.

For locally uploaded files, the application currently sends the Tech Gadget Unboxing sample video URL to the workflow.

Actual uploaded-video analysis requires an additional storage and upload mechanism that generates an accessible video URL.

**Demo Predictions**

When Fastn is not configured, the application uses built-in deterministic demo data. These predictions are illustrative and should not be interpreted as actual performance guarantees.

## Security Considerations

- Fastn credentials are stored in browser-local storage.
- API keys should never be committed to source control.
- Avoid storing credentials in shared or public browsers.
- Fastn settings must be configured separately in each browser.

## Future Development

- Cloud-based video storage and upload.
- Actual video-content analysis.
- Advanced AI-powered performance predictions.
- More detailed audience behavior modeling.
- Historical performance tracking.
- Creator analytics dashboard.
- Platform-specific content optimization.

## Project Vision

VIRALITY aims to make short-form content creation more data-driven by providing creators with insights into their videos before publication.

**Create Smarter. Analyze Better. Publish with Confidence.**

---

*Developed as a demonstration of AI-driven content analysis and workflow automation using Fastn.*
