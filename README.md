# CrewReport
construction
# ============================
#   GLOBAL
# ============================

# OS files
.DS_Store
Thumbs.db

# Env files
.env
.env.* 
*.env

# Logs
logs
*.log
npm-debug.log*
yarn-debug.log*
yarn-error.log*

# IDE / Editor
.vscode/
.idea/
*.swp

# Python cache
__pycache__/
*.py[cod]
*.pyo
*.pyd
*.pdb
*.egg-info/
*.egg

# Node cache
node_modules/
npm-debug.log
yarn.lock
pnpm-lock.yaml

# ============================
#   BACKEND (FastAPI)
# ============================

# Python virtual environment
venv/
env/
.venv/

# Alembic migrations cache
alembic/versions/*.pyc

# Uploaded files
uploads/
*.sqlite3

# Byte-compiled
*.pyc

# Build artifacts
dist/
build/

# Redis dump
dump.rdb

# ============================
#   FRONTEND (React + Vite)
# ============================

# Vite build
dist/
build/

# Local dev server cache
.vite/

# React build
*.cache
*.parcel-cache

# Coverage
coverage/
*.lcov

# ============================
#   MOBILE (Expo / React Native)
# ============================

# Expo
.expo/
.expo-shared/

# Metro bundler cache
.metro/
*.metro-cache/

# React Native build
android/
ios/
*.keystore
*.jks

# Expo EAS build artifacts
build/
*.apk
*.aab
*.ipa

# ============================
#   GIT
# ============================

# Ignore local git config
.gitconfig
