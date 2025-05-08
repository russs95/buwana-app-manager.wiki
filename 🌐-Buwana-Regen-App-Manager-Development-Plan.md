

*A meta-platform to empower developers to create, manage, and monitor regenerative apps within the Buwana ecosystem.*

---

## 🧩 COMPONENTS OVERVIEW

---

### 1. 🔐 Buwana App Manager Login

**Purpose:**  
Allow developers to log into the App Manager using their existing **Buwana account credentials**.

**Features:**
- Buwana-based authentication (JWT or session-based)
- Redirect after login
- Session persistence
- Secure `signup-login_process.php` integration

---

### 2. 🧭 App Manager Dashboard

**Purpose:**  
Display a summary of all apps managed by the current user.

**Features:**
- List apps created by the user (`apps_tb`)
- Display key stats per app
- Show total registered users and growth comparison
- Link to detailed app view

**Backend Logic:**
- Query `apps_tb` where `creator_buwana_id = $_SESSION['buwana_id']`
- Join with `user_app_connections_tb` for usage stats

---

### 3. 📈 Graphical User Growth Analytics

**Purpose:**  
Visualize registration trends per app and across the Buwana ecosystem.

**Features:**
- Line chart for user registrations over time
- Date range and app filters
- Compare app-specific vs global registrations

**Tech:**
- Chart.js or Google Charts
- JSON API endpoint: `/analytics/get-growth-data.php?app_id=x&range=monthly`

**Data Source:**
- `user_app_connections_tb`
- Optional: timestamps from `users_tb`

---

### 4. 🧱 App Creation Wizard

**Purpose:**  
Allow developers to register and configure new apps within Buwana.

**Fields Collected:**
- `app_name`, `app_display_name`
- `app_url`, `app_login_url`
- Logos and wordmarks (light/dark)
- Terms of Service text
- Optional: `app_emojis_array`

**Post-Submission Actions:**
- Create entry in `apps_tb`
- Generate `client_id`
- Link app to developer via `creator_buwana_id`
- Redirect to app overview

---

### 5. 🧬 Single App Overview Page

**Purpose:**  
Detailed management view for a selected app.

**Features:**
- View branding assets
- Regenerate `client_id`
- Show total connections
- Show historical growth chart
- Edit and update app data

**Route:**  
`/app/view.php?app_id=xxx`

---

### 6. 🌱 Buwana Users Explorer

**Purpose:**  
Enable authenticated users to explore all public Buwana accounts.

**Features:**
- List Buwana users (from `users_tb`)
- Filter by country, language, community
- Show: name, emoji, country, community, language
- Optionally export anonymized stats

**Access:**
- Public for logged-in users
- Admins get full export options

---

## 📐 DATABASE TABLES

- `apps_tb` — Metadata and configuration for registered apps
- `users_tb` — Global user database for Buwana
- `credentials_tb` — Email/phone login credentials
- `user_app_connections_tb` — Links users to apps

---

## 📊 DEVELOPMENT PHASES

---

### 🚀 Phase 1: MVP
- [ ] App Manager login via Buwana
- [ ] App creation form
- [ ] Dashboard listing user-created apps

---

### 🔄 Phase 2: Analytics & Management
- [ ] Single app overview page
- [ ] Growth line chart
- [ ] Data API endpoint

---

### 🌍 Phase 3: Global Tools
- [ ] Public Buwana User Explorer
- [ ] Admin search and export tools
- [ ] TOS editor for developers
- [ ] Multi-app connection support

---

### ✅ Phase 4: Final Polish
- [ ] Dark/light logo previews
- [ ] Markdown support for TOS field
- [ ] App deletion and revocation flow
- [ ] Theming and accessibility testing

---

## 📝 LICENSE

All code and platform components are released under the **GNU AGPL v3** license.  
Built and maintained by the Global Ecobrick Alliance for the regenerative app developer community.

---

