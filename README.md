# AlgoCity — Explore Code in 3D

**AlgoCity** is a full-stack web application that transforms any public GitHub repository into an interactive, deterministic 3D city. Folders become raised districts, subfolders become nested neighborhoods, and source files become architectural buildings whose height, footprint, and color encode file size, physical line count, and programming language.

---

## Architecture Overview

AlgoCity uses a separated client/server TypeScript architecture:

- **`client/`** — React 18, Vite, Tailwind CSS, Three.js, React Three Fiber (`@react-three/fiber`), Drei (`@react-three/drei`), Zustand, Recharts, and Lucide React.
- **`server/`** — Node.js, Express, TypeScript, Mongoose (MongoDB), Zod, JWT (`jsonwebtoken`), `bcryptjs`, Helmet, and `express-rate-limit`.

### End-to-End Data Flow

1. User submits a public GitHub repository URL (`https://github.com/owner/repo`).
2. `githubUrl.ts` validates and sanitizes the URL, rejecting non-GitHub hosts (SSRF protection).
3. `githubService.ts` queries the GitHub REST API for repository metadata, default branch commit SHA, recursive Git tree, and repository-wide language bytes.
4. `cacheService.ts` checks MongoDB (`Repository` collection) using `(owner, name, commitSha, configKey)`. If a cached analysis exists for that exact commit, it returns immediately.
5. Otherwise, `fileFilter.ts` excludes binary assets, lockfiles, and dependency/build directories (`node_modules`, `dist`, `.git`, etc.) and caps the visualization at 500 eligible files (disclosing partial visualizations).
6. `languageDetector.ts` maps extensions and special filenames (`Dockerfile`, `Makefile`, etc.) to languages and a curated color palette.
7. `treeBuilder.ts` converts flat Git paths into a nested `TreeNode` hierarchy in $O(N)$ using a hash map, then runs a DFS post-order traversal to aggregate folder-level file counts and sizes.
8. `cityLayout.ts` runs a deterministic, recursive shelf-grid packing algorithm to generate non-overlapping district platforms and building coordinates.
9. The frontend renders the city via an `InstancedMesh` (single draw call for all buildings) with procedural canvas window textures, day/night lighting, raycasting hover/selection, smooth camera fly-to animations, and on-demand rendering.

---

## Core Algorithms

### 1. Tree Construction & DFS Aggregation (`server/src/utils/treeBuilder.ts`)
- Splits each file path into segments and uses a `Map<string, TreeNode>` keyed by folder path for $O(1)$ parent lookup.
- Runs a post-order Depth-First Search (`aggregateDfs`) to accumulate `size`, `fileCount`, and `lineCount` bottom-up, sorting folders before files alphabetically at every level.

### 2. Deterministic Hierarchical Grid Layout (`server/src/utils/cityLayout.ts`)
- **Logarithmic Height Scaling:** Prevents large files from dwarfing the skyline:
  $$\text{height} = \max(0.5,\ \log_{10}(\text{metric} + 1) \times \text{scaleFactor})$$
- **Footprint Scaling:** Logarithmic width/depth clamped between `1.1` and `3.6` units.
- **Recursive Shelf-Grid Packing:** Each folder recursively lays out its child districts and direct files into non-overlapping rows bounded by a square-ish target width ($\approx \sqrt{\text{totalArea}} \times 1.25$), wrapping to the next row with explicit street gaps (`FILE_GAP`, `DISTRICT_GAP`) and `DISTRICT_PADDING`.
- **Zero-Overlap & Determinism:** Items are sorted deterministically before packing, guaranteeing identical coordinates for identical repository state and zero building/district collisions.

### 3. Physical Line Counting (`server/src/utils/lineCounter.ts`)
- Line counts are **never estimated** from byte size. When the user switches to `Lines` mode, the backend fetches eligible text blobs with bounded concurrency (`concurrency = 8`, 512 KB per-file cap) and counts actual normalized `\n` line breaks while rejecting binary files containing null bytes.

---

## API Documentation

| Method | Endpoint | Auth | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/health` | No | Service health check |
| `POST` | `/api/repositories/analyze` | No | Analyze a public GitHub URL (`{ url, includeLineCounts?, forceRefresh? }`) |
| `GET` | `/api/repositories/:id` | No | Retrieve a cached repository analysis by ID |
| `POST` | `/api/repositories/:id/refresh` | No | Re-fetch from GitHub and refresh analysis |
| `GET` | `/api/repositories/:id/stats` | No | Retrieve repository statistics & language breakdowns |
| `POST` | `/api/repositories/:id/line-counts` | No | Fetch physical line counts for eligible text files |
| `POST` | `/api/auth/register` | No | Register a new user (`{ name, email, password }`) |
| `POST` | `/api/auth/login` | No | Authenticate and receive a JWT (`{ email, password }`) |
| `GET` | `/api/saved` | JWT | List authenticated user's saved repositories |
| `POST` | `/api/saved` | JWT | Save a repository analysis (`{ repositoryId }`) |
| `DELETE` | `/api/saved/:id` | JWT | Remove a saved repository |

---

## Local Setup

### Prerequisites
- Node.js 20+ (tested on Node 22)
- MongoDB (optional for anonymous exploration; required for persistent caching, authentication, and saved repositories)

### 1. Environment Variables
Copy the example environment files:

```bash
cp server/.env.example server/.env
cp client/.env.example client/.env
```

Edit `server/.env`:
- `PORT=5000`
- `MONGODB_URI=mongodb://127.0.0.1:27017/algocity`
- `JWT_SECRET=<your-long-random-secret>`
- `GITHUB_TOKEN=<optional-personal-access-token-for-higher-rate-limits>`
- `CLIENT_ORIGIN=http://localhost:5173`

### 2. Install Dependencies

```bash
npm --prefix server install
npm --prefix client install
```

### 3. Run Development Servers

In two terminals:

```bash
npm run dev:server
npm run dev:client
```

Open `http://localhost:5173`.

---

## Running Tests & Production Build

```bash
# Run server unit & integration tests (Vitest + Supertest)
npm run test:server

# Build both server and client for production
npm run build
```

---

## Deployment Notes

- **Backend:** Build with `npm run build:server` and run `node server/dist/index.js`. Set `NODE_ENV=production`, `MONGODB_URI`, `JWT_SECRET`, `CLIENT_ORIGIN` (your frontend origin), and `GITHUB_TOKEN` (recommended to raise GitHub API rate limits from 60 to 5,000 req/hr).
- **Frontend:** Build with `npm run build:client` to produce `client/dist/`. Set `VITE_API_BASE_URL` to your deployed backend `/api` URL and serve via Vercel, Netlify, or Nginx.
