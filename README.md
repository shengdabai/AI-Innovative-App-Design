# AI Innovative App Design

Three product prototypes for exploring shopping recommendations, fitness advice, and virtual try-on tasks. Start with the shopping demo if you want to try one locally without model credentials.

| Prototype | What you can explore | Project guide |
| --- | --- | --- |
| Need-first shopping guide | Describe what you need in Chinese and get suggestions from a sample catalogue. The demo uses keyword rules, not a live AI model or live prices. | [Shopping guide](AI需求购物导购/README.md) |
| Fitness coach | Expo screens for diet, activity statistics, and coach chat. The separate NestJS API uses PostgreSQL and Redis. The workout logging screen is not connected. | [Fitness project notes](AI运动健康/README.md) |
| Virtual outfit try-on | Inspect the authenticated backend task flow. It simulates progress and returns an external placeholder image. The frontend upload controls are not wired, and the project guide's configuration templates are missing. | [Backend smoke test](AI情绪运动教练/ai-outfit-assistant/backend/tests/test_app_smoke.py) and [task tests](AI情绪运动教练/ai-outfit-assistant/backend/tests/test_tryon_security.py) |

## Directory Structure

```text
AI-Innovative-App-Design/
├── AI需求购物导购/                       # Need-first shopping guide prototype
│   ├── backend/                         # FastAPI keyword-rule API, sample data & Python tests
│   ├── frontend/                        # Static HTML/JS UI and Node client test (chat.test.cjs)
│   └── README.md                        # Shopping demo setup and usage notes
├── AI运动健康/                           # Personal fitness coach prototype
│   ├── backend/                         # NestJS + Prisma API (PostgreSQL & Redis)
│   ├── frontend/                        # Expo / React Native mobile screens
│   ├── docs/                            # API and deployment notes
│   ├── nginx/                           # Reverse-proxy config
│   ├── docker-compose.yml               # Local stack definition
│   └── README.md                        # Fitness prototype notes
├── AI情绪运动教练/ai-outfit-assistant/   # Virtual outfit try-on prototype
│   ├── backend/                         # FastAPI task-flow backend & pytest smoke/security tests
│   ├── frontend/                        # Next.js TypeScript frontend scaffold
│   └── README.md                        # Outfit prototype overview
├── .github/workflows/                   # CI workflows (fitness backend/frontend, repository hygiene)
├── package.json                         # Root npm test entrypoint
├── wave0-security.test.mjs              # Repository-level security regression check
├── SECURITY.md                          # Security reporting policy
└── LICENSE                              # MIT License
```

## Try the shopping demo

Use Python 3.12 for the shopping backend. From the repository root, start the API in one terminal:

```bash
cd AI需求购物导购/backend
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m uvicorn app.main:app --host 127.0.0.1 --port 8000
```

In another terminal, start the static page from the repository root:

```bash
cd AI需求购物导购/frontend
python3 -m http.server 8080 --bind 127.0.0.1
```

Open `http://localhost:8080` and try `想要个遮光眼罩，预算100元以内`. The page calls the local API on port 8000. Use sample inputs and images; do not submit credentials or private data to these prototypes.

## Development checks

There is no single command to start all three prototypes. The root `npm test` runs repository-level checks, not all application tests. The fitness backend, fitness frontend, and outfit frontend each have a committed `package-lock.json`; install dependencies from the relevant directory.

| Directory | Checks |
| --- | --- |
| `AI需求购物导购/backend` | `python3 test_logic.py` and `python3 -m unittest -v test_api test_api_http` after installing `requirements.txt` |
| `AI需求购物导购/frontend` | `node --test chat.test.cjs` with Node.js 18 or newer; no package install needed |
| `AI运动健康/backend` | `npm run build`, `npm test -- --runInBand`, `npm run lint -- --no-fix` |
| `AI运动健康/frontend` | `npm test -- --runInBand`, `npm run lint` |
| `AI情绪运动教练/ai-outfit-assistant/frontend` | `npm run build`, `npm run lint` |

The shopping backend HTTP tests exercise the ASGI routes in process. The frontend tests exercise client behavior without a browser. Neither replaces a browser trial with both local services running. The [fitness backend workflow](.github/workflows/fitness-backend.yml) and [fitness frontend workflow](.github/workflows/fitness-frontend.yml) specify the CI setup, including Node.js 22.

## License

These are product experiments, not production services. See the [security policy](SECURITY.md) and [MIT license](LICENSE).
