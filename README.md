# AI Innovative App Design

Three product prototypes for exploring how people shop, plan workouts, and try on outfits. Start with the shopping demo if you want to try one locally without model credentials.

| Prototype | What you can explore | Project guide |
| --- | --- | --- |
| Need-first shopping guide | Describe what you need in Chinese and get suggestions from a sample catalogue. The demo uses keyword rules, not a live AI model or live prices. | [Shopping guide](AI需求购物导购/README.md) |
| Fitness coach | Explore workout and nutrition flows in an Expo app with a separate NestJS API. The backend setup uses PostgreSQL and Redis. | [Fitness guide](AI运动健康/README.md) |
| Virtual outfit try-on | Explore the task submission and progress flow. The current API simulates generation and returns an external placeholder image, not a generated try-on. | [Outfit guide](AI情绪运动教练/ai-outfit-assistant/README.md) |

## Try the shopping demo

From the repository root, start the Python API in one terminal:

```bash
cd AI需求购物导购/backend
python3 -m venv .venv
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
| `AI需求购物导购/backend` | `python3 test_logic.py` and `python3 -m unittest discover -s . -p 'test_api.py' -v` after installing Python dependencies |
| `AI需求购物导购/frontend` | `node --test chat.test.cjs` with Node.js 18 or newer; no package install needed |
| `AI运动健康/backend` | `npm run build`, `npm test -- --runInBand`, `npm run lint -- --no-fix` |
| `AI运动健康/frontend` | `npm test -- --runInBand`, `npm run lint` |
| `AI情绪运动教练/ai-outfit-assistant/frontend` | `npm run build`, `npm run lint` |

The shopping unit tests exercise input handling and client behavior without starting a server. They do not verify browser rendering, CORS, or a running API. The [fitness backend workflow](.github/workflows/fitness-backend.yml) and [fitness frontend workflow](.github/workflows/fitness-frontend.yml) specify the CI setup, including Node.js 22.

These are product experiments, not production services. See the [security policy](SECURITY.md) and [MIT license](LICENSE).
