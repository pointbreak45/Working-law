# 🔧 Git Guide for Indian Legal System

## 📋 What Gets Committed (Tracked by Git)

### ✅ **Essential Source Files:**
```
📁 Project Structure:
├── 📖 README.md                    # Updated project documentation
├── 📋 SETUP_GUIDE.md              # Setup instructions  
├── 📄 IMPLEMENTATION_SUMMARY.md    # Technical overview
├── 🔧 .gitignore                   # This file! Git exclusion rules
├── 🔧 GIT_GUIDE.md                # This guide
├── 🚀 quick_start.bat              # Startup script
│
├── 🖥️ frontend/                   # React Frontend
│   ├── 📦 package.json            # Dependencies
│   ├── 🌐 public/                 # Static assets
│   └── ⚛️ src/                    # React source code
│
├── ⚙️ backend/                     # Python Backend  
│   ├── 📋 requirements.txt        # Python dependencies
│   ├── 🚀 run_system.py           # Main orchestrator
│   └── 📁 src/                    # Python source code
│
└── 📊 dataset/                    # Legal Data
    ├── 📄 legal-documents/        # 🔥 YOUR CORE JSON FILES
    │   ├── constitution-of-india.json
    │   ├── indian-penal-code.json
    │   ├── criminal-procedure-code.json
    │   ├── education-law-provisions.json
    │   └── constitution-articles-52-78.json
    │
    ├── 📖 README.md               # Dataset documentation
    └── 🔧 config.json             # System configuration
```

## ❌ **What Gets Ignored (Not Committed)**

### 🔄 **Regeneratable Files:**
```
# AI/ML Generated (can be rebuilt):
dataset/vector-database/           # FAISS vector indexes
dataset/models/                    # Trained AI models  
dataset/processed-data/            # Processed JSON data
dataset/training-data/             # Generated training data

# Build Artifacts:
frontend/node_modules/             # Node.js dependencies
frontend/build/                    # Production React build
backend/__pycache__/               # Python cache
backend/checkpoints/               # Training checkpoints
```

### 🗂️ **System Files:**
```
# Logs and Temp Files:
*.log                              # System logs
*.tmp                              # Temporary files
system.log                         # Root system log

# OS Specific:
Thumbs.db                          # Windows thumbnails
.DS_Store                          # macOS system files

# Editor Config:
.vscode/                           # VS Code settings
.idea/                             # PyCharm settings
```

### 🔐 **Sensitive Files:**
```
# Environment Variables:
.env                               # Environment secrets
frontend/.env.local                # Local React config
backend/.env                       # Backend secrets

# Personal Config:
config.local.*                     # Local configuration
*.secret                           # Secret files
```

## 🚀 **Git Workflow Commands**

### **Initial Setup:**
```bash
# Initialize git repository (if not already done)
git init

# Check what's tracked/ignored
git status

# Add all essential files
git add .

# First commit
git commit -m "🎉 Initial commit: Indian Legal System with comprehensive legal database"
```

### **Regular Development:**
```bash
# Check changes
git status

# Add specific changes
git add backend/src/api/main.py
git add frontend/src/components/ChatInput.js

# Or add all changes (respects .gitignore)
git add .

# Commit with descriptive message
git commit -m "✨ Add improved section disambiguation"

# Push to remote (if using GitHub/GitLab)
git push origin main
```

### **Adding New Legal Documents:**
```bash
# Add new JSON legal documents
git add dataset/legal-documents/new-law.json

# Commit just the legal data
git commit -m "📚 Add new legal document: XYZ Act"

# Note: Processed data will be regenerated automatically
```

## 📊 **Repository Size Optimization**

### **What Keeps Repo Small:**
✅ **Source JSON files**: ~200KB total (your legal documents)  
✅ **Source code**: ~500KB (Python + React)  
✅ **Documentation**: ~100KB (README, guides)  
**Total repo size**: < 1MB 📦

### **What Would Bloat Repo (Now Excluded):**
❌ **AI Models**: 500MB+ (regenerated from source)  
❌ **Vector Indexes**: 100MB+ (built from legal documents)  
❌ **Node Modules**: 200MB+ (downloaded via npm install)  
❌ **Processed Data**: 50MB+ (generated from source JSON)

## 🔧 **Maintenance Commands**

### **Clean Up Ignored Files:**
```bash
# Remove all ignored files (BE CAREFUL!)
git clean -Xfd

# Preview what would be removed (safer)
git clean -Xfdn
```

### **Check Git Status:**
```bash
# Show tracked vs untracked files
git status

# Show ignored files
git status --ignored

# Show what's actually tracked
git ls-files
```

### **Update .gitignore:**
```bash
# After modifying .gitignore, remove cached versions
git rm -r --cached .
git add .
git commit -m "🔧 Update .gitignore rules"
```

## 🎯 **Best Practices**

### **✅ DO:**
- Commit source JSON legal documents
- Commit source code changes
- Write descriptive commit messages
- Use semantic commit prefixes (✨ 🐛 📚 🔧)
- Keep the repository clean and small

### **❌ DON'T:**
- Commit large AI model files
- Commit generated/processed data
- Commit node_modules/
- Commit personal config files
- Commit log files

## 🏆 **Perfect Repository Structure**

Your git repository should contain:
```
📊 Repository Size: < 1MB
📁 Files Tracked: ~50 essential files
🔄 Regeneratable: Everything else excluded
🚀 Clone Time: < 30 seconds
💻 Setup Time: 5 minutes (just run scripts)
```

## 🎉 **Ready to Share!**

Your repository is now optimized for:
- **👥 Team collaboration** - Fast clones, clean history
- **📦 Distribution** - Small size, easy to share
- **🔄 Reproducibility** - Everything rebuilds from source
- **🛡️ Security** - No secrets or sensitive data committed

---

**💡 Pro Tip**: This .gitignore ensures your repository stays professional, lightweight, and contains only the essential source files while excluding all the large regeneratable data!