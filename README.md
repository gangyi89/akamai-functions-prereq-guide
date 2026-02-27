# Workshop Prerequisites

Welcome to the **Akamai Functions Workshop**! To ensure you have a smooth and productive experience during our session, please complete the following prerequisites before we begin.

## 📋 Pre-Session Checklist

### 1. Share Your GitHub Handle

Please send your **GitHub username** to the workshop instructor before the session begins. Your GitHub account will be used to authenticate with Akamai Functions during the hands-on labs.

> **Why?** Akamai Functions uses GitHub OAuth for authentication, so we'll need your GitHub handle to set up your account access.

### 2. Install Spin CLI

Please ensure that **Spin CLI** is installed and working on your device before the workshop. Spin is the developer tool we'll use throughout the session to build and deploy WebAssembly applications.

#### Installation Instructions

**For detailed, platform-specific installation instructions, please visit:**
- **Workshop Setup Guide:** [`developer-machine-setup/README.md`](./developer-machine-setup/README.md)
- **Official Spin Documentation:** [https://spinframework.dev/v3/install](https://spinframework.dev/v3/install)

#### Quick Installation Options

**macOS:**
```bash
# Option 1: Using Homebrew (recommended)
brew tap spinframework/tap
brew install spinframework/tap/spin

# Option 2: Using installer script
curl -fsSL https://spinframework.dev/downloads/install.sh | bash
sudo mv spin /usr/local/bin/
```

**Linux:**
```bash
curl -fsSL https://spinframework.dev/downloads/install.sh | bash
sudo mv spin /usr/local/bin/
```

**Windows:**
Download the Windows binary from [Spin releases](https://github.com/spinframework/spin/releases/latest) and add it to your system path.

#### Verify Installation

After installation, verify that Spin is working correctly:

```bash
spin --version
```

You should see a version number (e.g., `3.0.0` or higher).

### 3. Additional Requirements

- **Code Editor/IDE:** Any editor you're comfortable with (VS Code, IntelliJ, Vim, etc.)
- **Terminal Access:** Ability to run commands in a terminal
- **Port Availability:** Local port `3000` should be available for testing applications
- **Internet Connection:** Required for deploying applications to Akamai Functions

## 🎯 What We'll Cover

During this session, we'll complete:
- **Lab 1:** Build & Deploy in 4 Steps
- **Lab 2:** Edge-Native Use Cases

## ❓ Need Help?

If you encounter any issues during setup, please reach out to the workshop instructor before the session starts. We're here to help ensure you're ready to go!

---

**Looking forward to building edge-native applications with you!** 🚀
