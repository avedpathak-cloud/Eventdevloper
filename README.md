Here are the remaining credentials and integration points, along with the exact locations where they belong:

1. Live Preview App (Current Workspace)
Add environment secrets in the AI Studio Secrets panel (never paste secrets into .env.example or client src/ files):
GEMINI_API_KEY — Required for Aarya Assistant, AI Daily Briefing, and AI Bill Scanner (server.ts, getGeminiClient()).
SESSION_SECRET — Recommended random string so signed login sessions remain valid across server restarts (server.ts, SERVER_SESSION_SECRET).
ADMIN_PASSCODE (optional) — Environment-level Admin override passcode (server.ts, getEnvAdminPasscode()). Your database user aniruddh1524 is already active in .data/utsavos-auth.json.
External Messaging / Payment APIs (not yet wired to live providers) — Currently, WhatsApp, Email, SMS, AI Voice Calls, and Bank/UPI reconciliation log and simulate dispatches inside src/context/AppContext.tsx. When ready for production delivery, add your provider keys (e.g., WhatsApp Cloud API token, Twilio SID/Token, SMTP credentials, Razorpay/payment webhook secret) to Secrets and add server-side dispatch endpoints in server.ts.
2. Standalone Export Stack (export_stack/ — Python FastAPI + Angular + MySQL)
Copy export_stack/.env.example to export_stack/.env and fill in the credentials there (automatically read by export_stack/docker-compose.yml and export_stack/backend/app/config.py):
MySQL 8 Credentials (export_stack/.env → export_stack/docker-compose.yml & export_stack/backend/app/database.py):
MYSQL_DATABASE (default utsavos_erp)
MYSQL_USER & MYSQL_PASSWORD
MYSQL_ROOT_PASSWORD
DATABASE_URL (e.g., mysql+pymysql://<user>:<password>@mysql:3306/utsavos_erp)
Backend Auth & CORS (export_stack/.env → export_stack/backend/app/config.py):
JWT_SECRET (long random string for signing bearer tokens in export_stack/backend/app/security.py)
ADMIN_PASSCODE (optional)
CORS_ORIGINS (defaults to http://localhost:4200 for Angular)
GEMINI_API_KEY (when wiring AI endpoints into export_stack/backend/app/main.py)
Provision aniruddh1524 in MySQL:
Once MySQL is running, execute python export_stack/backend/scripts/create_user.py --username aniruddh1524 --name "Aniruddh" --role Admin --module-access both (it prompts securely for the password and stores a salted hash in the users table defined in export_stack/database/schema.sql).


run it locally
if require : Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned

otherwise : 
# 1. Use Python on Windows instead of python3
(Get-Content server.ts) -replace "spawn\('python3'", "spawn(process.platform === 'win32' ? 'python' : 'python3'" | Set-Content server.ts

# 2. Fix the dependency conflict
"legacy-peer-deps=true" | Out-File -Encoding ascii .npmrc

# 3. Install packages (this must finish without errors)
npm install

# 4. Check Python is available
python --version

# 5. Run
npm run dev
