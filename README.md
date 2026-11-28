<html lang="en" dir="ltr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>CollabSpace AI — Smart Workspace & Analytics</title>

  <style>
    /* ==========================================================================
       1. DESIGN TOKENS & RESET
       ========================================================================== */
    :root {
      --bg-canvas: #dfe5ee;
      --surface-light: #ffffff;
      --surface-soft: #f8fafc;
      --surface-dark: #050a18;
      --surface-navy: #0f1f4b;
      --glass-bg: rgba(15, 23, 42, 0.68);
      --glass-border: rgba(148, 163, 184, 0.18);
      --text-main: #0f172a;
      --text-muted: #64748b;
      --text-light: #f8fafc;
      --accent-indigo: #3730a3;
      --accent-blue: #2563eb;
      --border-subtle: #e2e8f0;
      --border-input: #cbd5e1;
      --radius-lg: 18px;
      --radius-md: 14px;
      --radius-sm: 10px;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      min-height: 100vh;
      background: var(--bg-canvas);
      color: var(--text-main);
      font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 20px;
      text-rendering: optimizeSpeed;
      -webkit-tap-highlight-color: transparent;
    }

    .app-shell {
      width: 100%;
      max-width: 1220px;
    }

    /* ==========================================================================
       2. AUTHENTICATION LAYOUT & FORMS
       ========================================================================== */
    .login-card {
      display: grid;
      grid-template-columns: 1fr 1.05fr;
      min-height: 600px;
      background: var(--surface-light);
      border-radius: var(--radius-lg);
      overflow: hidden;
      box-shadow: 0 24px 60px rgba(15, 23, 42, 0.14);
    }

    .login-panel {
      padding: 32px 44px;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      background: var(--surface-light);
    }

    .brand-header {
      display: flex;
      align-items: center;
      gap: 10px;
      font-size: 18px;
      font-weight: 700;
      color: var(--text-main);
    }

    .login-form-box {
      width: 100%;
      max-width: 370px;
      margin: 24px auto;
    }

    .login-title {
      font-size: 32px;
      font-weight: 800;
      text-align: center;
      letter-spacing: -0.02em;
      margin-bottom: 8px;
    }

    .login-title--compact {
      font-size: 27px;
    }

    .login-subtitle {
      font-size: 14px;
      color: var(--text-muted);
      text-align: center;
      margin-bottom: 24px;
    }

    .form-group {
      display: flex;
      flex-direction: column;
      gap: 6px;
      margin-bottom: 16px;
    }

    .form-label {
      font-size: 13px;
      font-weight: 600;
      color: #1e293b;
    }

    .form-input {
      width: 100%;
      height: 44px;
      padding: 0 14px;
      border-radius: var(--radius-sm);
      border: 1px solid var(--border-input);
      background: var(--surface-soft);
      font-size: 14px;
      color: var(--text-main);
      outline: none;
      transition: border-color 0.15s ease, background-color 0.15s ease;
    }

    .form-input:focus {
      border-color: var(--accent-indigo);
      background: var(--surface-light);
    }

    .form-input--password {
      padding-right: 54px;
    }

    .save-row {
      display: flex;
      align-items: center;
      justify-content: space-between;
      margin-top: 4px;
      font-size: 12px;
      color: #475569;
    }

    .save-checkbox-label {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      cursor: pointer;
      user-select: none;
    }

    .saved-emails-list {
      display: flex;
      flex-wrap: wrap;
      gap: 6px;
      margin-top: 8px;
    }

    .saved-email-chip {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      background: var(--surface-soft);
      border: 1px solid var(--border-input);
      border-radius: 999px;
      padding: 3px 8px 3px 10px;
      font-size: 11.5px;
      color: #334155;
    }

    .saved-email-select {
      background: none;
      border: none;
      color: inherit;
      font-size: inherit;
      font-weight: 500;
      cursor: pointer;
    }

    .saved-email-select:hover {
      color: var(--accent-indigo);
      text-decoration: underline;
    }

    .saved-email-remove {
      background: none;
      border: none;
      color: #94a3b8;
      font-size: 12px;
      line-height: 1;
      cursor: pointer;
      padding: 0 2px;
    }

    .saved-email-remove:hover {
      color: #b91c1c;
    }

    .password-row {
      position: relative;
      display: flex;
      align-items: center;
    }

    .toggle-btn {
      position: absolute;
      right: 12px;
      background: none;
      border: none;
      color: var(--text-muted);
      font-size: 12px;
      font-weight: 600;
      cursor: pointer;
    }

    .btn-primary {
      width: 100%;
      height: 46px;
      border: none;
      border-radius: var(--radius-sm);
      background: linear-gradient(90deg, #312e81 0%, var(--accent-indigo) 55%, #4338ca 100%);
      color: var(--text-light);
      font-size: 15px;
      font-weight: 700;
      cursor: pointer;
      margin-top: 6px;
      transform: translateZ(0);
    }

    .btn-primary:disabled {
      opacity: 0.65;
      cursor: not-allowed;
    }

    .divider-row {
      display: flex;
      align-items: center;
      gap: 10px;
      margin: 14px 0 12px;
      color: #94a3b8;
      font-size: 11px;
      font-weight: 600;
      text-transform: uppercase;
      letter-spacing: 0.06em;
    }

    .divider-row::before,
    .divider-row::after {
      content: "";
      flex: 1;
      height: 1px;
      background: var(--border-subtle);
    }

    .google-btn {
      width: 100%;
      height: 44px;
      border-radius: var(--radius-sm);
      border: 1px solid var(--border-input);
      background: var(--surface-light);
      color: var(--text-main);
      font-size: 13.5px;
      font-weight: 600;
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 10px;
      cursor: pointer;
      box-shadow: 0 2px 6px rgba(15, 23, 42, 0.04);
      transition: background-color 0.18s ease, border-color 0.18s ease, box-shadow 0.18s ease, transform 0.15s ease;
    }

    .google-btn:hover {
      background: var(--surface-soft);
      border-color: #94a3b8;
      box-shadow: 0 6px 14px rgba(15, 23, 42, 0.08);
      transform: translateY(-1px);
    }

    .helper-links {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-top: 14px;
      font-size: 12.5px;
    }

    .inline-action-link {
      background: none;
      border: none;
      color: #475569;
      font-size: 12.5px;
      font-weight: 500;
      cursor: pointer;
      padding: 0;
    }

    .inline-action-link:hover {
      color: var(--text-main);
      text-decoration: underline;
    }

    .secondary-actions {
      display: flex;
      flex-direction: column;
      gap: 10px;
      margin-top: 14px;
    }

    .back-link-btn {
      width: 100%;
      height: 40px;
      border-radius: var(--radius-sm);
      border: 1px solid var(--border-input);
      background: var(--surface-soft);
      color: #334155;
      font-size: 13px;
      font-weight: 600;
      cursor: pointer;
    }

    .info-banner {
      padding: 10px 12px;
      border-radius: 8px;
      background: #eff6ff;
      border: 1px solid #bfdbfe;
      color: #1d4ed8;
      font-size: 13px;
      margin-bottom: 14px;
    }

    .error-banner {
      padding: 10px 12px;
      border-radius: 8px;
      background: #fef2f2;
      color: #b91c1c;
      font-size: 13px;
      margin-bottom: 14px;
    }

    .boundary-card {
      max-width: 520px;
      margin: 40px auto;
      padding: 24px;
      border-radius: var(--radius-md);
      background: var(--surface-light);
      border: 1px solid var(--border-subtle);
      box-shadow: 0 18px 40px rgba(15, 23, 42, 0.12);
      display: flex;
      flex-direction: column;
      gap: 12px;
    }

    .login-footer {
      text-align: center;
      font-size: 13px;
      color: var(--text-muted);
    }

    .login-footer a {
      color: var(--text-muted);
      text-decoration: none;
    }

    /* ==========================================================================
       3. ANALYTICAL SHOWCASE & RADAR CHART
       ========================================================================== */
    .showcase-panel {
      padding: 26px;
      background:
        radial-gradient(circle at 22% 25%, rgba(29, 78, 216, 0.24) 0%, transparent 50%),
        linear-gradient(135deg, var(--surface-navy) 0%, var(--surface-dark) 75%);
      color: var(--text-light);
      display: flex;
      flex-direction: column;
      justify-content: space-between;
    }

    .showcase-grid {
      display: grid;
      grid-template-columns: 1.42fr 1fr;
      gap: 14px;
      align-items: stretch;
      flex: 1;
    }

    .radar-card {
      position: relative;
      background: var(--glass-bg);
      border: 1px solid var(--glass-border);
      border-radius: 16px;
      padding: 14px;
      min-height: 360px;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    .radar-svg-fallback {
      width: 100%;
      height: 100%;
      max-height: 320px;
    }

    .efficiency-badge {
      position: absolute;
      top: 50%;
      left: 50%;
      transform: translate(-50%, -50%);
      background: rgba(10, 17, 36, 0.92);
      border: 1px solid rgba(148, 163, 184, 0.25);
      border-radius: 8px;
      padding: 7px 11px;
      text-align: center;
      pointer-events: none;
      font-size: 10px;
    }

    .efficiency-badge strong {
      display: block;
      font-size: 12.5px;
      margin-top: 2px;
    }

    .side-column {
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      gap: 12px;
    }

    .axes-card {
      background: var(--glass-bg);
      border: 1px solid var(--glass-border);
      border-radius: var(--radius-md);
      padding: 14px;
      display: flex;
      flex-direction: column;
      gap: 10px;
      flex: 1;
      justify-content: center;
    }

    .axis-row {
      display: flex;
      align-items: center;
      gap: 8px;
      font-size: 12px;
    }

    .axis-dot {
      width: 7px;
      height: 7px;
      border-radius: 50%;
      flex-shrink: 0;
    }

    .axis-name {
      color: #e2e8f0;
      flex: 1;
    }

    .insight-box {
      background: linear-gradient(135deg, var(--accent-blue) 0%, #1d4ed8 100%);
      border-radius: var(--radius-md);
      padding: 14px;
      box-shadow: 0 12px 24px rgba(37, 99, 235, 0.3);
    }

    .insight-tag {
      font-size: 10px;
      color: #bfdbfe;
      font-weight: 600;
      margin-bottom: 6px;
    }

    .insight-body {
      display: flex;
      align-items: center;
      gap: 10px;
    }

    .insight-icon {
      width: 28px;
      height: 28px;
      border-radius: 50%;
      background: rgba(255, 255, 255, 0.16);
      display: flex;
      align-items: center;
      justify-content: center;
      flex-shrink: 0;
    }

    .insight-title {
      font-size: 13px;
      font-weight: 700;
    }

    .insight-text {
      font-size: 12.5px;
      color: #eff6ff;
      margin-top: 2px;
    }

    .showcase-caption {
      text-align: center;
      font-size: 13px;
      color: #cbd5e1;
      margin-top: 14px;
    }

    /* ==========================================================================
       4. WORKSPACE DASHBOARD, TABLES & NAVIGATION
       ========================================================================== */
    .dashboard-card {
      background: var(--surface-light);
      border-radius: var(--radius-lg);
      padding: 24px;
      box-shadow: 0 20px 45px rgba(15, 23, 42, 0.1);
      display: flex;
      flex-direction: column;
      gap: 20px;
    }

    .dashboard-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 12px;
    }

    .dashboard-title {
      font-size: 22px;
    }

    .dashboard-subtitle {
      font-size: 13px;
      color: var(--text-muted);
      margin-top: 4px;
    }

    .btn-outline {
      padding: 8px 16px;
      border-radius: 8px;
      border: 1px solid var(--border-input);
      background: var(--surface-light);
      font-weight: 600;
      cursor: pointer;
    }

    .btn-outline:hover {
      background: var(--surface-soft);
    }

    .btn-outline--compact {
      height: 36px;
      padding: 0 12px;
      font-size: 12px;
    }

    .btn-outline--xs {
      padding: 2px 8px;
      font-size: 11px;
    }

    .projects-card {
      border: 1px solid var(--border-subtle);
      border-radius: var(--radius-md);
      padding: 16px;
      background: var(--surface-light);
      overflow-x: auto;
    }

    .projects-card-top {
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 10px;
    }

    .section-heading {
      font-size: 16px;
      margin-bottom: 10px;
    }

    .section-heading--flush {
      font-size: 16px;
    }

    .efficiency-controls {
      display: flex;
      align-items: center;
      gap: 10px;
      flex-wrap: wrap;
    }

    .efficiency-slider {
      flex: 1;
      min-width: 140px;
    }

    .efficiency-number-input {
      width: 84px;
      height: 38px;
    }

    .projects-table {
      width: 100%;
      border-collapse: collapse;
      text-align: left;
      font-size: 14px;
      margin-top: 10px;
    }

    .projects-table th,
    .projects-table td {
      padding: 10px;
      border-bottom: 1px solid #f1f5f9;
    }

    .projects-table th {
      color: var(--text-muted);
      border-bottom-color: var(--border-subtle);
    }

    .nowrap-cell {
      white-space: nowrap;
    }

    .nav-tabs {
      display: flex;
      gap: 8px;
      flex-wrap: wrap;
      border-bottom: 1px solid var(--border-subtle);
      padding-bottom: 12px;
      scrollbar-width: none;
    }

    .nav-tabs::-webkit-scrollbar {
      display: none;
    }

    .nav-tab-btn {
      padding: 8px 16px;
      border-radius: 8px;
      border: 1px solid var(--border-subtle);
      background: var(--surface-soft);
      color: var(--text-muted);
      font-size: 13.5px;
      font-weight: 600;
      cursor: pointer;
      transition: all 0.15s ease;
      white-space: nowrap;
      flex-shrink: 0;
    }

    .nav-tab-btn.active {
      background: var(--accent-indigo);
      border-color: var(--accent-indigo);
      color: var(--text-light);
    }

    /* ==========================================================================
       5. TASKS KANBAN BOARD
       ========================================================================== */
    .api-status-pill {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      padding: 3px 10px;
      border-radius: 999px;
      font-size: 11px;
      font-weight: 600;
      background: #eff6ff;
      color: #1d4ed8;
      border: 1px solid #bfdbfe;
    }

    .tasks-board-shell {
      background: var(--surface-soft);
      border: 1px solid var(--border-subtle);
      border-radius: var(--radius-md);
      padding: 18px;
      display: flex;
      flex-direction: column;
      gap: 16px;
    }

    .tasks-toolbar {
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 12px;
    }

    .tasks-title-row {
      display: flex;
      align-items: center;
      gap: 8px;
      flex-wrap: wrap;
    }

    .tasks-title {
      font-size: 18px;
      font-weight: 700;
      color: var(--text-main);
    }

    .tasks-hint {
      font-size: 12.5px;
      color: var(--text-muted);
      margin-top: 3px;
    }

    .tasks-toolbar-actions {
      display: flex;
      align-items: center;
      gap: 10px;
      flex-wrap: wrap;
    }

    .tasks-toolbar-input {
      width: 170px;
      height: 36px;
      font-size: 12.5px;
    }

    .tasks-toolbar-select {
      width: 105px;
      height: 36px;
      font-size: 12.5px;
    }

    .tasks-add-btn {
      background: var(--accent-blue);
      color: #ffffff;
      border: none;
      border-radius: 8px;
      padding: 9px 14px;
      font-size: 13px;
      font-weight: 600;
      cursor: pointer;
      white-space: nowrap;
    }

    .tasks-add-btn:hover {
      background: #1d4ed8;
    }

    .kanban-grid-5 {
      display: grid;
      grid-template-columns: repeat(5, minmax(220px, 1fr));
      gap: 12px;
      overflow-x: auto;
      padding-bottom: 6px;
      scroll-snap-type: x proximity;
    }

    .kanban-col {
      background: #f1f5f9;
      border: 1px solid var(--border-subtle);
      border-radius: 12px;
      padding: 12px;
      display: flex;
      flex-direction: column;
      gap: 10px;
      min-height: 340px;
      scroll-snap-align: start;
      transition: background-color 0.15s ease, border-color 0.15s ease, box-shadow 0.15s ease;
    }

    .kanban-col.drag-over {
      background: #eff6ff;
      border-color: var(--accent-blue);
      box-shadow: inset 0 0 0 1px var(--accent-blue);
    }

    .kanban-col-header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      font-size: 13.5px;
      font-weight: 700;
      color: #1e293b;
      padding-bottom: 6px;
      border-bottom: 1px solid var(--border-subtle);
    }

    .kanban-count {
      background: var(--border-subtle);
      color: #334155;
      font-size: 11px;
      padding: 2px 7px;
      border-radius: 999px;
    }

    .task-card-v2 {
      background: #ffffff;
      border: 1px solid var(--border-subtle);
      border-radius: 10px;
      overflow: hidden;
      box-shadow: 0 2px 6px rgba(15, 23, 42, 0.04);
      display: flex;
      flex-direction: column;
      cursor: grab;
      transition: transform 0.14s ease, box-shadow 0.14s ease, opacity 0.14s ease;
    }

    .task-card-v2:active {
      cursor: grabbing;
    }

    .task-card-v2.dragging {
      opacity: 0.55;
      transform: scale(0.98);
      box-shadow: 0 10px 20px rgba(15, 23, 42, 0.14);
    }

    .task-top-strip {
      height: 5px;
      width: 100%;
    }

    .task-card-body {
      padding: 10px 12px;
      display: flex;
      flex-direction: column;
      gap: 8px;
    }

    .task-card-title {
      font-size: 13px;
      font-weight: 700;
      color: var(--text-main);
      line-height: 1.35;
    }

    .task-meta-row {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 6px;
      font-size: 11.5px;
      color: var(--text-muted);
    }

    .priority-pill {
      display: inline-block;
      padding: 2px 8px;
      border-radius: 6px;
      font-size: 11px;
      font-weight: 700;
      white-space: nowrap;
    }

    .priority-High,
    .priority-Critical,
    .priority-Urgent {
      background: #fee2e2;
      color: #b91c1c;
    }

    .priority-Medium {
      background: #fef3c7;
      color: #b45309;
    }

    .priority-Low {
      background: #dcfce7;
      color: #15803d;
    }

    .task-footer-row {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 6px;
      padding-top: 6px;
      border-top: 1px solid #f1f5f9;
      font-size: 11px;
      color: var(--text-muted);
    }

    .task-done-badge {
      color: #15803d;
      font-weight: 700;
    }

    .avatar-stack {
      display: inline-flex;
      align-items: center;
    }

    .avatar-circle {
      width: 22px;
      height: 22px;
      border-radius: 50%;
      background: #1e3a8a;
      color: #ffffff;
      font-size: 10px;
      font-weight: 700;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      border: 2px solid #ffffff;
      margin-left: -5px;
      flex-shrink: 0;
    }

    .avatar-circle:first-child {
      margin-left: 0;
    }

    .avatar-circle--msg {
      width: 28px;
      height: 28px;
      margin-left: 0;
    }

    /* ==========================================================================
       6. CHATS & REPORTS VIEWS
       ========================================================================== */
    .chats-window {
      display: grid;
      grid-template-columns: 310px 1fr;
      border: 1px solid var(--border-input);
      border-radius: var(--radius-md);
      overflow: hidden;
      background: #ffffff;
      min-height: 460px;
    }

    .chats-sidebar {
      border-right: 1px solid var(--border-subtle);
      background: var(--surface-soft);
      display: flex;
      flex-direction: column;
    }

    .chats-sidebar-top {
      padding: 14px;
      border-bottom: 1px solid var(--border-subtle);
      background: #ffffff;
      display: flex;
      flex-direction: column;
      gap: 8px;
    }

    .chats-search-input {
      height: 36px;
      font-size: 12.5px;
    }

    .chats-sync-btn {
      height: 32px;
      font-size: 11.5px;
      padding: 0 10px;
    }

    .chat-room-list {
      display: flex;
      flex-direction: column;
      overflow-y: auto;
      flex: 1;
    }

    .chat-room-item {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      padding: 12px 14px;
      border-bottom: 1px solid #f1f5f9;
      cursor: pointer;
      text-align: left;
      background: transparent;
      border-left: none;
      border-right: none;
      border-top: none;
      width: 100%;
    }

    .chat-room-item.active {
      background: var(--accent-blue);
      color: #ffffff;
    }

    .chat-room-item:not(.active):hover {
      background: #eef2ff;
    }

    .chat-room-left {
      display: flex;
      align-items: center;
      gap: 10px;
      min-width: 0;
    }

    .chat-room-info {
      min-width: 0;
    }

    .room-avatar {
      width: 36px;
      height: 36px;
      border-radius: 50%;
      background: #1e293b;
      color: #ffffff;
      font-size: 12px;
      font-weight: 700;
      display: flex;
      align-items: center;
      justify-content: center;
      flex-shrink: 0;
    }

    .chat-room-name {
      font-size: 13px;
      font-weight: 700;
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
    }

    .chat-room-sub {
      font-size: 11px;
      opacity: 0.82;
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
    }

    .chat-room-meta {
      display: flex;
      flex-direction: column;
      align-items: flex-end;
      gap: 4px;
      font-size: 11px;
      flex-shrink: 0;
    }

    .room-status-dot {
      font-size: 10.5px;
      font-weight: 600;
    }

    .unread-badge {
      background: #ef4444;
      color: #ffffff;
      font-size: 10px;
      font-weight: 700;
      padding: 1px 6px;
      border-radius: 999px;
    }

    .chats-main {
      display: flex;
      flex-direction: column;
      background: #ffffff;
      min-height: 320px;
    }

    .chats-main-header {
      padding: 12px 18px;
      border-bottom: 1px solid var(--border-subtle);
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      flex-wrap: wrap;
      background: #ffffff;
    }

    .chats-header-identity {
      display: flex;
      align-items: center;
      gap: 10px;
    }

    .chats-header-title {
      font-size: 14.5px;
      font-weight: 700;
      color: var(--text-main);
    }

    .chats-header-subtitle {
      font-size: 11.5px;
      color: var(--text-muted);
    }

    .channel-active-label {
      font-size: 12px;
      color: #15803d;
      font-weight: 600;
    }

    .chats-thread {
      flex: 1;
      padding: 18px;
      display: flex;
      flex-direction: column;
      gap: 14px;
      overflow-y: auto;
      background: var(--surface-soft);
      max-height: 380px;
    }

    .msg-row {
      display: flex;
      align-items: flex-start;
      gap: 10px;
      max-width: 82%;
    }

    .msg-row.outgoing {
      align-self: flex-end;
      flex-direction: row-reverse;
    }

    .msg-bubble {
      padding: 10px 14px;
      border-radius: 12px;
      font-size: 13px;
      line-height: 1.45;
      box-shadow: 0 1px 3px rgba(15, 23, 42, 0.05);
      word-break: break-word;
    }

    .msg-row:not(.outgoing) .msg-bubble {
      background: #ffffff;
      color: #1e293b;
      border: 1px solid var(--border-subtle);
    }

    .msg-row.outgoing .msg-bubble {
      background: var(--accent-blue);
      color: #ffffff;
    }

    .msg-header-info {
      font-size: 11px;
      color: var(--text-muted);
      margin-bottom: 4px;
    }

    .msg-row.outgoing .msg-header-info {
      text-align: right;
    }

    .chats-composer {
      padding: 12px 16px;
      border-top: 1px solid var(--border-subtle);
      display: flex;
      gap: 10px;
      background: #ffffff;
    }

    .chats-composer-input {
      height: 40px;
    }

    .chats-send-btn {
      width: 110px;
      height: 40px;
      margin-top: 0;
    }

    .reports-layout {
      display: flex;
      flex-direction: column;
      gap: 16px;
    }

    .kanban-grid-3 {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 14px;
    }

    .kpi-label {
      font-size: 12px;
      color: var(--text-muted);
    }

    .kpi-recommendation {
      margin-top: 6px;
      color: var(--accent-blue);
    }

    /* ==========================================================================
       7. RESPONSIVE BREAKPOINTS (CLEAN SPECIFICITY — NO !important)
       ========================================================================== */
    @media (max-width: 860px) {
      .login-card,
      .showcase-grid {
        grid-template-columns: 1fr;
      }

      .login-panel {
        padding: 24px;
      }

      .chats-window {
        grid-template-columns: 1fr;
        min-height: 420px;
      }

      .chats-sidebar {
        border-right: none;
        border-bottom: 1px solid var(--border-subtle);
        max-height: 185px;
      }
    }

    @media (max-width: 640px) {
      body {
        padding: 10px;
        align-items: flex-start;
      }

      .login-panel {
        padding: 18px 16px;
      }

      .login-form-box {
        margin: 14px auto;
      }

      .login-title {
        font-size: 25px;
      }

      .showcase-panel {
        padding: 14px;
      }

      .radar-card {
        min-height: 255px;
        padding: 10px;
      }

      .dashboard-card {
        padding: 14px;
        gap: 14px;
        border-radius: 14px;
      }

      .dashboard-header .dashboard-title {
        font-size: 18px;
      }

      .nav-tabs {
        flex-wrap: nowrap;
        overflow-x: auto;
        padding-bottom: 10px;
        gap: 6px;
      }

      .nav-tab-btn {
        padding: 8px 13px;
        font-size: 12.5px;
      }

      .projects-card {
        padding: 12px;
      }

      .projects-table {
        font-size: 12.5px;
      }

      .projects-table th,
      .projects-table td {
        padding: 8px 6px;
      }

      .tasks-board-shell {
        padding: 12px;
      }

      .tasks-toolbar-actions {
        width: 100%;
        flex-direction: column;
        align-items: stretch;
      }

      .tasks-toolbar-actions .tasks-toolbar-input,
      .tasks-toolbar-actions .tasks-toolbar-select,
      .tasks-toolbar-actions .btn-outline--compact,
      .tasks-toolbar-actions .tasks-add-btn {
        width: 100%;
      }

      .kanban-grid-5 {
        grid-template-columns: repeat(5, minmax(245px, 1fr));
      }

      .kanban-col {
        min-height: 270px;
      }

      .chats-main-header {
        padding: 10px 12px;
      }

      .chats-thread {
        padding: 12px;
        max-height: 290px;
      }

      .msg-row {
        max-width: 92%;
      }

      .chats-composer {
        padding: 10px;
        gap: 8px;
      }

      .chats-composer .chats-send-btn {
        width: 82px;
      }
    }
  </style>
</head>
<body>
  <div id="root" class="app-shell"></div>

  <script src="https://unpkg.com/react@18/umd/react.production.min.js" crossorigin></script>
  <script src="https://unpkg.com/react-dom@18/umd/react-dom.production.min.js" crossorigin></script>
  <script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.3/dist/chart.umd.min.js"></script>

  <script>
    /* ==========================================================================
       1. CONFIGURATION & SEED DATA
       ========================================================================== */
    const CONFIG = Object.freeze({
      API_BASE_URL: "https://collabspace.huma-volve.com",
      DEMO_PROVIDER_TAG: "google_demo_session",
      STORAGE_KEYS: Object.freeze({
        USER: "collabspace_active_user",
        TOKEN: "collabspace_auth_token",
        SAVED_EMAILS: "collabspace_saved_emails",
        EFFICIENCY: "collabspace_efficiency_score",
      }),
      LINKS: Object.freeze({
        DOCUMENTATION: "#documentation",
      }),
      TASK_COLUMNS: Object.freeze(["Backlog", "To Do", "In Progress", "Review", "Done"]),
      NAV_TABS: Object.freeze([
        { id: "dashboard", label: "Dashboard" },
        { id: "projects", label: "Projects" },
        { id: "tasks", label: "Tasks" },
        { id: "chats", label: "Chats" },
        { id: "meetings", label: "Meetings" },
        { id: "reports", label: "Reports" },
      ]),
    });

    const PERFORMANCE_AXES = Object.freeze([
      { key: "speed", label: "Completion Speed", score: 95, color: "#38bdf8" },
      { key: "delivery", label: "On-Time Delivery", score: 91, color: "#22d3ee" },
      { key: "stability", label: "Workflow Stability", score: 84, color: "#60a5fa" },
      { key: "balance", label: "Team Balance", score: 88, color: "#818cf8" },
      { key: "forecast", label: "Forecast Accuracy", score: 78, color: "#a78bfa" },
    ]);

    const INITIAL_PROJECTS = Object.freeze([
      { id: "p-1", name: "Alpha Platform Migration", status: "In Progress", priority: "High" },
      { id: "p-2", name: "Gamma Data Warehouse", status: "At Risk", priority: "Urgent" },
      { id: "p-3", name: "Delta UI Revamp", status: "On Track", priority: "Medium" },
    ]);

    const INITIAL_TASKS = Object.freeze([
      { id: "t-1", title: "Refactor API Gateway", assignee: "Sarah K.", status: "Backlog", priority: "High", due: "1d left", stripColor: "#2563eb", initials: ["SK", "AM"] },
      { id: "t-2", title: "User Onboarding Flow", assignee: "Omar T.", status: "Backlog", priority: "High", due: "3d left", stripColor: "#f59e0b", initials: ["OT", "NL"] },
      { id: "t-3", title: "Market Research Sync", assignee: "Nadia R.", status: "Backlog", priority: "Medium", due: "5d left", stripColor: "#22c55e", initials: ["NR"] },
      { id: "t-4", title: "API Refactor & Auth", assignee: "Ahmed M.", status: "To Do", priority: "High", due: "2d left", stripColor: "#2563eb", initials: ["AM", "SK"] },
      { id: "t-5", title: "User Testing Plan", assignee: "Laila H.", status: "To Do", priority: "Medium", due: "4d left", stripColor: "#f59e0b", initials: ["LH"] },
      { id: "t-6", title: "Dashboard Radar Analytics", assignee: "Omar T.", status: "In Progress", priority: "High", due: "Today", stripColor: "#2563eb", initials: ["OT", "AM"] },
      { id: "t-7", title: "Bug Bash: Mobile App", assignee: "Karim S.", status: "In Progress", priority: "Low", due: "6d left", stripColor: "#22c55e", initials: ["KS", "NL"] },
      { id: "t-8", title: "UI Component Audit", assignee: "Sarah K.", status: "Review", priority: "Medium", due: "2d left", stripColor: "#f59e0b", initials: ["SK"] },
      { id: "t-9", title: "Team Chat Real-time UI", assignee: "Nadia R.", status: "Done", priority: "High", due: "Completed", stripColor: "#2563eb", initials: ["NR", "LH"] },
      { id: "t-10", title: "Export Performance Report", assignee: "Ahmed M.", status: "Done", priority: "Low", due: "Completed", stripColor: "#22c55e", initials: ["AM"] },
    ]);

    const INITIAL_CHAT_ROOMS = Object.freeze([
      { id: "r-design", name: "Design Team", subtitle: "Alpha Team, Client Sync", statusText: "online", unread: 1, avatar: "DT" },
      { id: "r-alpha", name: "Alpha Migration", subtitle: "Alpha Team, Backend Guild", statusText: "online", unread: 9, avatar: "AM" },
      { id: "r-client-1", name: "Client Sync", subtitle: "Client Sync, Product Lead", statusText: "online", unread: 0, avatar: "CS" },
      { id: "r-apollo", name: "Project Apollo", subtitle: "Client Sync, QA Team", statusText: "online", unread: 0, avatar: "PA" },
      { id: "r-updates", name: "General Update", subtitle: "Workspace Announcements", statusText: "online", unread: 0, avatar: "GU" },
    ]);

    const INITIAL_MESSAGES_BY_ROOM = Object.freeze({
      "r-design": [
        { id: "m-1", sender: "Alice C.", avatar: "AC", time: "5:51 pm", text: "Alpha Migration update is ready for team review.", outgoing: false },
        { id: "m-2", sender: "You", avatar: "ME", time: "5:53 pm", text: "Looks great! Let us align the card spacing and status badges before the demo.", outgoing: true },
        { id: "m-3", sender: "Bob S.", avatar: "BS", time: "6:07 pm", text: "I just pushed the updated chart labels and responsive grid styles.", outgoing: false },
        { id: "m-4", sender: "David L.", avatar: "DL", time: "6:29 pm", text: "Forecast accuracy improved after adding the weekly sprint velocity filter.", outgoing: false },
        { id: "m-5", sender: "You", avatar: "ME", time: "6:31 pm", text: "Awesome work everyone. Ready to present the full workspace flow.", outgoing: true },
      ],
      "r-alpha": [
        { id: "m-a1", sender: "David L.", avatar: "DL", time: "2:15 pm", text: "Migration endpoints for projects and tasks are passing health checks.", outgoing: false },
        { id: "m-a2", sender: "You", avatar: "ME", time: "2:20 pm", text: "Verified local fallback too so demos work smoothly in any environment.", outgoing: true },
      ],
      "r-client-1": [
        { id: "m-c1", sender: "Alice C.", avatar: "AC", time: "11:40 am", text: "Client walkthrough is scheduled right after the analytics review.", outgoing: false },
      ],
      "r-apollo": [
        { id: "m-p1", sender: "Bob S.", avatar: "BS", time: "9:10 am", text: "Project Apollo sprint board is organized across all five workflow columns.", outgoing: false },
      ],
      "r-updates": [
        { id: "m-u1", sender: "Alice C.", avatar: "AC", time: "Yesterday", text: "Welcome to CollabSpace AI Workspace — Smart Performance Analytics.", outgoing: false },
      ],
    });

    const INITIAL_MEETINGS = Object.freeze([
      { id: "m-1", title: "Sprint Planning & KPIs Review", date: "Nov 25, 2026", time: "02:00 PM" },
      { id: "m-2", title: "Client Demo — CollabSpace AI", date: "Nov 28, 2026", time: "05:30 PM" },
    ]);

    /* ==========================================================================
       2. DOMAIN HELPERS & STORAGE SERVICE
       ========================================================================== */
    function logWarning(context, error) {
      if (window.console && typeof window.console.warn === "function") {
        window.console.warn(`[CollabSpace] ${context}:`, resolveErrorMessage(error, "Unexpected warning"));
      }
    }

    function resolveErrorMessage(error, fallback = "Something went wrong. Please try again.") {
      if (!error) return fallback;
      if (typeof error === "string" && error.trim()) return error.trim();
      if (typeof error.message === "string" && error.message.trim()) return error.message.trim();
      return fallback;
    }

    function getInitials(name, fallback = "CS") {
      const letters = String(name || "")
        .trim()
        .split(/\s+/)
        .map((part) => part[0])
        .join("")
        .slice(0, 2)
        .toUpperCase();
      return letters || fallback;
    }

    function formatDisplayNameFromEmail(email) {
      const localPart = String(email || "").split("@")[0] || "Workspace User";
      return localPart
        .replace(/[._-]+/g, " ")
        .replace(/\b\w/g, (ch) => ch.toUpperCase())
        .trim() || "Workspace User";
    }

    function createDemoSessionRef(email) {
      const seed = `${email || "guest"}_${Date.now().toString(36)}`;
      return `demo_session_${seed.replace(/[^a-zA-Z0-9_-]/g, "")}`;
    }

    function calculateBusinessSummary(axes, overrideEfficiency = null) {
      let sum = 0;
      let lowest = axes[0];

      for (let i = 0; i < axes.length; i += 1) {
        const current = axes[i];
        sum += current.score;
        if (current.score < lowest.score) {
          lowest = current;
        }
      }

      const baselineIndex = Math.round(sum / axes.length);
      const efficiencyIndex =
        overrideEfficiency !== null && Number.isFinite(overrideEfficiency)
          ? Math.max(0, Math.min(100, Math.round(overrideEfficiency)))
          : baselineIndex;

      let insightText = `Improve ${lowest.label.toLowerCase()}`;
      if (efficiencyIndex >= 92) {
        insightText = `Maintain ${lowest.label.toLowerCase()} momentum`;
      } else if (efficiencyIndex < 75) {
        insightText = `Prioritize ${lowest.label.toLowerCase()} recovery`;
      }

      return { efficiencyIndex, insightText };
    }

    const StorageService = {
      getJson(key, fallback = null) {
        try {
          const raw = localStorage.getItem(key);
          return raw ? JSON.parse(raw) : fallback;
        } catch (err) {
          logWarning(`Failed to read key "${key}"`, err);
          return fallback;
        }
      },

      setJson(key, value) {
        try {
          if (value === null || value === undefined) {
            localStorage.removeItem(key);
          } else {
            localStorage.setItem(key, JSON.stringify(value));
          }
        } catch (err) {
          logWarning(`Failed to write key "${key}"`, err);
        }
      },

      getString(key, fallback = "") {
        try {
          return localStorage.getItem(key) || fallback;
        } catch (err) {
          logWarning(`Failed to read string "${key}"`, err);
          return fallback;
        }
      },

      setString(key, value) {
        try {
          if (!value) {
            localStorage.removeItem(key);
          } else {
            localStorage.setItem(key, String(value));
          }
        } catch (err) {
          logWarning(`Failed to write string "${key}"`, err);
        }
      },
    };

    const readSavedUser = () => StorageService.getJson(CONFIG.STORAGE_KEYS.USER, null);
    const saveUser = (user) => StorageService.setJson(CONFIG.STORAGE_KEYS.USER, user);
    const readSavedToken = () => StorageService.getString(CONFIG.STORAGE_KEYS.TOKEN, "");
    const saveToken = (token) => StorageService.setString(CONFIG.STORAGE_KEYS.TOKEN, token);

    function readSavedEmails() {
      const list = StorageService.getJson(CONFIG.STORAGE_KEYS.SAVED_EMAILS, []);
      return Array.isArray(list) ? list : [];
    }

    function saveEmailToSystem(email) {
      const clean = (email || "").trim().toLowerCase();
      if (!clean) return readSavedEmails();
      const next = [clean, ...readSavedEmails().filter((item) => item !== clean)].slice(0, 6);
      StorageService.setJson(CONFIG.STORAGE_KEYS.SAVED_EMAILS, next);
      return next;
    }

    function removeSavedEmailFromSystem(email) {
      const target = (email || "").trim().toLowerCase();
      const next = readSavedEmails().filter((item) => item !== target);
      StorageService.setJson(CONFIG.STORAGE_KEYS.SAVED_EMAILS, next);
      return next;
    }

    function readSavedEfficiency(fallbackValue) {
      const raw = StorageService.getString(CONFIG.STORAGE_KEYS.EFFICIENCY, "");
      if (!raw) return fallbackValue;
      const num = Number(raw);
      return Number.isFinite(num) ? Math.max(0, Math.min(100, num)) : fallbackValue;
    }

    const saveEfficiencyToSystem = (value) =>
      StorageService.setString(CONFIG.STORAGE_KEYS.EFFICIENCY, String(value));

    /* ==========================================================================
       3. API CLIENT & WORKSPACE SERVICES
       ========================================================================== */
    function extractRows(res, nestedKey = "") {
      if (Array.isArray(res?.data)) return res.data;
      if (nestedKey && Array.isArray(res?.data?.[nestedKey])) return res.data[nestedKey];
      if (Array.isArray(res?.data?.data)) return res.data.data;
      return [];
    }

    async function requestApi(endpoint, { method = "GET", body = null, token = "" } = {}) {
      const headers = { Accept: "application/json" };
      if (body !== null) headers["Content-Type"] = "application/json";
      if (token) headers.Authorization = `Bearer ${token}`;

      const response = await fetch(`${CONFIG.API_BASE_URL}${endpoint}`, {
        method,
        headers,
        body: body !== null ? JSON.stringify(body) : null,
      });

      const data = await response.json().catch(() => ({}));
      if (!response.ok) {
        throw new Error(resolveErrorMessage(data, `Request failed (${response.status})`));
      }
      return data;
    }

    function extractAuthPayload(res, fallbackEmail = "", fallbackName = "") {
      const payload = res?.data && typeof res.data === "object" ? res.data : res || {};
      const token = payload.token || payload.access_token || res?.token || res?.access_token || "";
      const user = payload.user || res?.user || {
        name: fallbackName || (fallbackEmail ? fallbackEmail.split("@")[0] : "Workspace User"),
        email: fallbackEmail,
      };
      return { user, token };
    }

    async function authenticateUser({ email, password, remember = true }) {
      try {
        const res = await requestApi("/api/v1/auth/login", {
          method: "POST",
          body: { email, password, remember },
        });
        const auth = extractAuthPayload(res, email);
        if (auth.token) saveToken(auth.token);
        return auth;
      } catch (err) {
        if (err instanceof TypeError) {
          logWarning("Network fallback on login", err);
          return { user: { name: email.split("@")[0], email }, token: "" };
        }
        throw new Error(resolveErrorMessage(err, "Sign in failed. Please check your credentials."));
      }
    }

    async function loginWithGoogleCollection(typedEmail) {
      const chosenEmail = (typedEmail && typedEmail.trim()) || "demo.google@collabspace.ai";
      const sessionRef = createDemoSessionRef(chosenEmail);
      try {
        const res = await requestApi("/api/v1/auth/social/google/callback", {
          method: "POST",
          body: { provider: CONFIG.DEMO_PROVIDER_TAG, session_ref: sessionRef, email: chosenEmail },
        });
        const auth = extractAuthPayload(res, chosenEmail);
        if (auth.token) saveToken(auth.token);
        return auth;
      } catch (err) {
        logWarning("Using Google demo session fallback", err);
        await new Promise((resolve) => setTimeout(resolve, 200));
        saveToken(sessionRef);
        return {
          user: {
            name: formatDisplayNameFromEmail(chosenEmail),
            email: chosenEmail,
            provider: CONFIG.DEMO_PROVIDER_TAG,
          },
          token: sessionRef,
        };
      }
    }

    async function createUserAccount({ fullName, email, password }) {
      const cleanName = fullName.trim();
      const cleanEmail = email.trim();
      if (!cleanName || !cleanEmail || password.trim().length < 6) {
        throw new Error("Please enter your full name, email address, and a password (min 6 chars).");
      }

      try {
        const res = await requestApi("/api/v1/auth/register", {
          method: "POST",
          body: { name: cleanName, email: cleanEmail, password, password_confirmation: password },
        });
        const auth = extractAuthPayload(res, cleanEmail, cleanName);
        if (auth.token) saveToken(auth.token);
        return auth;
      } catch (err) {
        if (err instanceof TypeError) {
          logWarning("Network fallback on register", err);
          return { user: { name: cleanName, email: cleanEmail }, token: "" };
        }
        throw new Error(resolveErrorMessage(err, "Could not create account."));
      }
    }

    async function sendPasswordReset(email) {
      const cleanEmail = email.trim();
      if (!cleanEmail) {
        return { ok: false, message: "Please enter your registered email address first." };
      }

      try {
        const res = await requestApi("/api/v1/auth/forgot-password", {
          method: "POST",
          body: { email: cleanEmail },
        });
        return { ok: true, message: res.message || `Password reset code sent to ${cleanEmail}.` };
      } catch (err) {
        logWarning("Password reset fallback message", err);
        return { ok: true, message: `Password reset instructions prepared for ${cleanEmail}.` };
      }
    }

    async function fetchAuthenticatedProfile(token) {
      if (!token || String(token).startsWith("demo_session_")) return null;
      try {
        const res = await requestApi("/api/v1/auth/me", { method: "GET", token });
        const payload = res?.data && typeof res.data === "object" ? res.data : res;
        return payload?.user || payload || null;
      } catch (err) {
        logWarning("Could not refresh profile", err);
        return null;
      }
    }

    async function logoutFromApi(token) {
      if (!token || String(token).startsWith("demo_session_")) return;
      try {
        await requestApi("/api/v1/auth/logout", { method: "POST", token });
      } catch (err) {
        logWarning("Remote logout skipped", err);
      }
    }

    async function loadWorkspaceProjects(token) {
      if (!token) return INITIAL_PROJECTS;
      try {
        const res = await requestApi("/api/v1/projects?page=1&per_page=15&sort=newest", {
          method: "GET",
          token,
        });
        const rows = extractRows(res);
        if (!rows.length) return INITIAL_PROJECTS;

        return rows.map((p, idx) => ({
          id: p.id || `proj-${idx}`,
          name: p.name || "Untitled Project",
          status: p.status || "In Progress",
          priority: p.priority || "Medium",
        }));
      } catch (err) {
        logWarning("Fallback to initial projects", err);
        return INITIAL_PROJECTS;
      }
    }

    function normalizeTaskStatus(rawStatus) {
      const s = String(rawStatus || "").trim().toLowerCase();
      if (s === "backlog") return "Backlog";
      if (s === "todo" || s === "to_do" || s === "to do" || s === "pending") return "To Do";
      if (s === "in_progress" || s === "in progress" || s === "doing") return "In Progress";
      if (s === "review" || s === "in_review" || s === "in review") return "Review";
      if (s === "done" || s === "completed") return "Done";
      return "To Do";
    }

    function normalizeTaskPriority(rawPriority) {
      const p = String(rawPriority || "").trim().toLowerCase();
      if (p === "high" || p === "critical" || p === "urgent") return "High";
      if (p === "low") return "Low";
      return "Medium";
    }

    function getPriorityStripColor(priority) {
      if (priority === "High") return "#2563eb";
      if (priority === "Medium") return "#f59e0b";
      return "#22c55e";
    }

    async function loadUserTasksFromApi(token) {
      if (!token) return { items: INITIAL_TASKS, synced: false };
      try {
        const res = await requestApi("/api/v1/auth/profile/tasks", { method: "GET", token });
        const rows = extractRows(res, "tasks");
        if (!rows.length) {
          return { items: INITIAL_TASKS, synced: true, emptyRemote: true };
        }

        const mapped = rows.map((t, idx) => {
          const priority = normalizeTaskPriority(t.priority);
          const status = normalizeTaskStatus(t.status);
          const assigneeName = t.assignee?.name || t.assigned_to_name || "Assigned User";
          return {
            id: String(t.id || `api-task-${idx}`),
            title: t.title || t.name || `Task #${idx + 1}`,
            assignee: assigneeName,
            status,
            priority,
            due: status === "Done" ? "Completed" : (t.due_date || t.deadline || "Sprint"),
            stripColor: getPriorityStripColor(priority),
            initials: [getInitials(assigneeName, "US")],
            fromApi: true,
          };
        });

        return { items: mapped, synced: true, emptyRemote: false };
      } catch (err) {
        logWarning("Fallback to local tasks board", err);
        return { items: INITIAL_TASKS, synced: false };
      }
    }

    async function createTaskInApi(token, { title, priority, status, projectId }) {
      if (!token) return null;
      const payload = {
        title,
        priority,
        status: status.toLowerCase().replace(/\s+/g, "_"),
        ...(projectId ? { project_id: projectId } : {}),
      };
      try {
        const res = await requestApi("/api/v1/tasks", { method: "POST", token, body: payload });
        return res?.data || res;
      } catch (err) {
        logWarning("Task created locally only", err);
        return null;
      }
    }

    async function updateTaskStatusInApi(token, taskId, nextStatus) {
      if (!token || !taskId) return false;
      const apiStatus = nextStatus.toLowerCase().replace(/\s+/g, "_");
      try {
        await requestApi(`/api/v1/tasks/${taskId}`, { method: "PUT", token, body: { status: apiStatus } });
        return true;
      } catch {
        try {
          await requestApi(`/api/v1/tasks/${taskId}/status`, { method: "PATCH", token, body: { status: apiStatus } });
          return true;
        } catch (err) {
          logWarning(`Task "${taskId}" status updated locally only`, err);
          return false;
        }
      }
    }

    async function loadWorkspaceTeams(token) {
      if (!token) return { rooms: [], synced: false };
      try {
        const res = await requestApi("/api/v1/teams?page=1&per_page=15", { method: "GET", token });
        const rows = extractRows(res);
        const mapped = rows.map((t, idx) => {
          const name = t.name || `Team ${idx + 1}`;
          return {
            id: `api-team-${t.id || idx}`,
            rawTeamId: t.id || null,
            name,
            subtitle: t.description || "Workspace Team",
            statusText: "online",
            unread: 0,
            avatar: getInitials(name, "TM"),
            fromApi: true,
          };
        });
        return { rooms: mapped, synced: true };
      } catch (err) {
        logWarning("Fallback to default workspace channels", err);
        return { rooms: [], synced: false };
      }
    }

    async function loadRoomMessagesFromApi(token, room) {
      if (!token || !room?.rawTeamId) return null;
      const endpoints = [
        `/api/v1/teams/${room.rawTeamId}/messages`,
        `/api/v1/chats/${room.rawTeamId}/messages`,
      ];
      for (let i = 0; i < endpoints.length; i += 1) {
        try {
          const res = await requestApi(endpoints[i], { method: "GET", token });
          const rows = extractRows(res);
          return rows.map((m, idx) => {
            const senderName = m.sender?.name || m.user?.name || "Member";
            return {
              id: String(m.id || `api-msg-${idx}`),
              sender: senderName,
              avatar: getInitials(senderName, "MB"),
              time: m.created_at || "Recent",
              text: m.message || m.body || m.text || "",
              outgoing: Boolean(m.is_mine),
            };
          });
        } catch (err) {
          logWarning(`Messages endpoint ${endpoints[i]} unavailable`, err);
        }
      }
      return null;
    }

    async function sendRoomMessageToApi(token, room, text) {
      if (!token || !room?.rawTeamId) return false;
      const endpoints = [
        `/api/v1/teams/${room.rawTeamId}/messages`,
        `/api/v1/chats/${room.rawTeamId}/messages`,
      ];
      for (let i = 0; i < endpoints.length; i += 1) {
        try {
          await requestApi(endpoints[i], {
            method: "POST",
            token,
            body: { message: text, body: text },
          });
          return true;
        } catch (err) {
          logWarning(`Send message endpoint ${endpoints[i]} unavailable`, err);
        }
      }
      return false;
    }
  </script>

  <script>
    /* ==========================================================================
       4. REACT UI COMPONENTS, ERROR BOUNDARY & BOOTSTRAP
       ========================================================================== */
    (function bootCollabSpaceApp() {
      function startApp() {
        const ReactLib = window.React;
        const ReactDOMLib = window.ReactDOM;
        const rootEl = document.getElementById("root");

        if (!rootEl || !ReactLib || !ReactDOMLib) {
          if (rootEl) {
            rootEl.innerHTML =
              '<div style="padding:24px;background:#fff;border-radius:12px;text-align:center;">Unable to load React runtime. Check your connection and refresh.</div>';
          }
          return;
        }

        const { useState, useEffect, useMemo, useRef, memo, createElement: h } = ReactLib;

        /* --- Error Boundary --- */
        class WorkspaceErrorBoundary extends ReactLib.Component {
          constructor(props) {
            super(props);
            this.state = { hasError: false, message: "" };
          }

          static getDerivedStateFromError(error) {
            return {
              hasError: true,
              message: resolveErrorMessage(error, "An unexpected rendering error occurred."),
            };
          }

          componentDidCatch(error, info) {
            logWarning("WorkspaceErrorBoundary caught an error", {
              message: `${resolveErrorMessage(error)} (${info?.componentStack || ""})`,
            });
          }

          render() {
            if (this.state.hasError) {
              return h(
                "div",
                { className: "boundary-card" },
                h("h2", { className: "section-heading--flush" }, "Workspace Recovery"),
                h("p", { className: "dashboard-subtitle" }, this.state.message),
                h(
                  "button",
                  {
                    type: "button",
                    className: "btn-primary",
                    onClick: () => this.setState({ hasError: false, message: "" }),
                  },
                  "Reload Workspace View"
                )
              );
            }
            return this.props.children;
          }
        }

        /* --- Shared Branding, Icons & Form Primitives --- */
        const BrandHeader = memo(function BrandHeader() {
          return h(
            "div",
            { className: "brand-header" },
            h(
              "svg",
              { width: 26, height: 26, viewBox: "0 0 28 28", fill: "none", "aria-hidden": "true" },
              h("circle", { cx: 8, cy: 8, r: 3.5, stroke: "#0f172a", strokeWidth: 2 }),
              h("circle", { cx: 21, cy: 14, r: 3.5, stroke: "#0f172a", strokeWidth: 2 }),
              h("circle", { cx: 8, cy: 21, r: 3.5, stroke: "#0f172a", strokeWidth: 2 }),
              h("line", { x1: 11, y1: 9.5, x2: 18, y2: 12.8, stroke: "#0f172a", strokeWidth: 1.8 }),
              h("line", { x1: 11, y1: 19.5, x2: 18, y2: 15.2, stroke: "#0f172a", strokeWidth: 1.8 }),
              h("line", { x1: 8, y1: 11.5, x2: 8, y2: 17.5, stroke: "#0f172a", strokeWidth: 1.8 })
            ),
            h("span", null, "CollabSpace AI")
          );
        });

        const GoogleIcon = memo(function GoogleIcon() {
          return h(
            "svg",
            { width: 18, height: 18, viewBox: "0 0 24 24", "aria-hidden": "true" },
            h("path", { fill: "#4285F4", d: "M23.49 12.27c0-.79-.07-1.54-.19-2.27H12v4.51h6.47c-.29 1.5-1.14 2.77-2.4 3.62v3.01h3.88c2.27-2.09 3.54-5.17 3.54-8.87z" }),
            h("path", { fill: "#34A853", d: "M12 24c3.24 0 5.95-1.08 7.93-2.91l-3.88-3.01c-1.08.72-2.45 1.16-4.05 1.16-3.12 0-5.77-2.11-6.72-4.96H1.21v3.11C3.18 21.3 7.26 24 12 24z" }),
            h("path", { fill: "#FBBC05", d: "M5.28 14.28c-.24-.72-.38-1.49-.38-2.28s.14-1.56.38-2.28V6.61H1.21A11.97 11.97 0 0 0 0 12c0 1.93.46 3.75 1.21 5.39l4.07-3.11z" }),
            h("path", { fill: "#EA4335", d: "M12 4.75c1.77 0 3.35.61 4.6 1.8l3.42-3.42C17.95 1.19 15.24 0 12 0 7.26 0 3.18 2.7 1.21 6.61l4.07 3.11c.95-2.85 3.6-4.97 6.72-4.97z" })
          );
        });

        function FormField({ id, name, label, type = "text", autoComplete, value, onChange, placeholder, children }) {
          return h(
            "div",
            { className: "form-group" },
            h("label", { htmlFor: id, className: "form-label" }, label),
            h("input", {
              id,
              name: name || id,
              type,
              autoComplete,
              className: "form-input",
              value,
              onChange,
              placeholder,
            }),
            children || null
          );
        }

        function PasswordField({ id, name = "password", label = "Password", value, onChange, placeholder = "••••••••••" }) {
          const [visible, setVisible] = useState(false);
          return h(
            "div",
            { className: "form-group" },
            h("label", { htmlFor: id, className: "form-label" }, label),
            h(
              "div",
              { className: "password-row" },
              h("input", {
                id,
                name,
                type: visible ? "text" : "password",
                autoComplete: "current-password",
                className: "form-input form-input--password",
                value,
                onChange,
                placeholder,
              }),
              h(
                "button",
                {
                  type: "button",
                  className: "toggle-btn",
                  onClick: () => setVisible((prev) => !prev),
                },
                visible ? "Hide" : "Show"
              )
            )
          );
        }

        /* --- Analytics Radar & Showcase --- */
        const RadarChartComponent = memo(function RadarChartComponent({ axes, efficiencyIndex }) {
          const canvasRef = useRef(null);
          const chartRef = useRef(null);
          const [useFallbackSvg, setUseFallbackSvg] = useState(() => !window.Chart);

          useEffect(() => {
            if (!canvasRef.current) return;
            if (!window.Chart) {
              setUseFallbackSvg(true);
              return;
            }
            setUseFallbackSvg(false);

            try {
              const ctx = canvasRef.current.getContext("2d");
              if (!ctx) {
                setUseFallbackSvg(true);
                return;
              }
              const gradientFill = ctx.createLinearGradient(0, 30, 260, 290);
              gradientFill.addColorStop(0, "rgba(34, 211, 238, 0.55)");
              gradientFill.addColorStop(0.55, "rgba(59, 130, 246, 0.48)");
              gradientFill.addColorStop(1, "rgba(139, 92, 246, 0.55)");

              chartRef.current = new window.Chart(ctx, {
                type: "radar",
                data: {
                  labels: axes.map((a) => [a.label, String(a.score)]),
                  datasets: [
                    {
                      label: "Efficiency Index",
                      data: axes.map((a) => a.score),
                      backgroundColor: gradientFill,
                      borderColor: "#38bdf8",
                      borderWidth: 2,
                      pointRadius: 0,
                    },
                  ],
                },
                options: {
                  responsive: true,
                  maintainAspectRatio: false,
                  animation: { duration: 300 },
                  layout: { padding: { top: 8, bottom: 8, left: 6, right: 6 } },
                  scales: {
                    r: {
                      min: 0,
                      max: 100,
                      ticks: { display: false, stepSize: 25 },
                      grid: { color: "rgba(148, 163, 184, 0.18)" },
                      angleLines: { color: "rgba(148, 163, 184, 0.18)" },
                      pointLabels: { color: "#f1f5f9", font: { size: 11, weight: "600" }, padding: 8 },
                    },
                  },
                  plugins: { legend: { display: false }, tooltip: { enabled: true } },
                },
              });
            } catch (err) {
              logWarning("Radar chart fell back to SVG", err);
              setUseFallbackSvg(true);
            }

            return () => {
              if (chartRef.current) {
                chartRef.current.destroy();
                chartRef.current = null;
              }
            };
          }, []);

          useEffect(() => {
            const chart = chartRef.current;
            if (!chart) return;
            try {
              chart.data.labels = axes.map((a) => [a.label, String(a.score)]);
              chart.data.datasets[0].data = axes.map((a) => a.score);
              chart.update("none");
            } catch (err) {
              logWarning("Chart update fell back to SVG", err);
              setUseFallbackSvg(true);
            }
          }, [axes]);

          const cx = 130;
          const cy = 130;
          const maxR = 82;
          const points = axes.map((axis, idx) => {
            const angle = -Math.PI / 2 + (idx * 2 * Math.PI) / axes.length;
            const r = (Math.max(0, Math.min(100, axis.score)) / 100) * maxR;
            return {
              x: cx + r * Math.cos(angle),
              y: cy + r * Math.sin(angle),
              lx: cx + (maxR + 24) * Math.cos(angle),
              ly: cy + (maxR + 24) * Math.sin(angle),
              label: axis.label,
              score: axis.score,
            };
          });

          return h(
            "div",
            { className: "radar-card" },
            useFallbackSvg
              ? h(
                  "svg",
                  { viewBox: "0 0 260 260", className: "radar-svg-fallback" },
                  [0.25, 0.5, 0.75, 1].map((lvl) =>
                    h("circle", {
                      key: lvl,
                      cx,
                      cy,
                      r: maxR * lvl,
                      fill: "none",
                      stroke: "rgba(148, 163, 184, 0.2)",
                      strokeWidth: 1,
                    })
                  ),
                  h("polygon", {
                    points: points.map((p) => `${p.x.toFixed(1)},${p.y.toFixed(1)}`).join(" "),
                    fill: "rgba(56, 189, 248, 0.35)",
                    stroke: "#38bdf8",
                    strokeWidth: 2,
                  }),
                  points.map((p) =>
                    h(
                      "text",
                      {
                        key: p.label,
                        x: p.lx,
                        y: p.ly,
                        fill: "#f1f5f9",
                        fontSize: "9.5",
                        fontWeight: "600",
                        textAnchor: "middle",
                      },
                      `${p.score}`
                    )
                  )
                )
              : h("canvas", { ref: canvasRef }),
            h(
              "div",
              { className: "efficiency-badge" },
              h("span", null, "Efficiency Index"),
              h("strong", null, `${efficiencyIndex}/100`)
            )
          );
        });

        const AnalyticalShowcaseComponent = memo(function AnalyticalShowcaseComponent({ axes, summary }) {
          return h(
            "div",
            { className: "showcase-panel" },
            h(
              "div",
              { className: "showcase-grid" },
              h(RadarChartComponent, { axes, efficiencyIndex: summary.efficiencyIndex }),
              h(
                "div",
                { className: "side-column" },
                h(
                  "div",
                  { className: "axes-card" },
                  axes.map((axis) =>
                    h(
                      "div",
                      { key: axis.key, className: "axis-row" },
                      h("span", { className: "axis-dot", style: { backgroundColor: axis.color } }),
                      h("span", { className: "axis-name" }, axis.label),
                      h("strong", null, axis.score)
                    )
                  )
                ),
                h(
                  "div",
                  { className: "insight-box" },
                  h("div", { className: "insight-tag" }, "Highlight Box"),
                  h(
                    "div",
                    { className: "insight-body" },
                    h(
                      "div",
                      { className: "insight-icon", "aria-hidden": "true" },
                      h(
                        "svg",
                        { width: 15, height: 15, viewBox: "0 0 24 24", fill: "none" },
                        h("path", {
                          d: "M9 18h6M10 21h4M12 3a6 6 0 0 0-3.6 10.8c.7.5 1.2 1.3 1.3 2.2h4.6c.1-.9.6-1.7 1.3-2.2A6 6 0 0 0 12 3Z",
                          stroke: "#ffffff",
                          strokeWidth: 2,
                          strokeLinecap: "round",
                          strokeLinejoin: "round",
                        })
                      )
                    ),
                    h(
                      "div",
                      null,
                      h("div", { className: "insight-title" }, "Smart Insight:"),
                      h("div", { className: "insight-text" }, summary.insightText)
                    )
                  )
                )
              )
            ),
            h("div", { className: "showcase-caption" }, "Smart Performance Analytics")
          );
        });

        /* --- Auth Shell Wrapper --- */
        function AuthSplitLayout({ axes, summary, children }) {
          return h(
            "div",
            { className: "login-card" },
            h(
              "div",
              { className: "login-panel" },
              h(BrandHeader),
              h("div", { className: "login-form-box" }, children),
              h("div", { className: "login-footer" }, h("a", { href: CONFIG.LINKS.DOCUMENTATION }, "Documentation"))
            ),
            h(AnalyticalShowcaseComponent, { axes, summary })
          );
        }

        /* --- Auth Views --- */
        function LoginComponent({ axes, summary, onLoginSuccess, onNavigate }) {
          const [email, setEmail] = useState(() => readSavedEmails()[0] || "");
          const [password, setPassword] = useState("");
          const [saveEmailEnabled, setSaveEmailEnabled] = useState(true);
          const [savedEmails, setSavedEmails] = useState(readSavedEmails);
          const [loading, setLoading] = useState(false);
          const [error, setError] = useState("");

          const handleSubmit = async (e) => {
            e.preventDefault();
            const cleanEmail = email.trim();
            if (saveEmailEnabled && cleanEmail) {
              setSavedEmails(saveEmailToSystem(cleanEmail));
            }
            if (!cleanEmail || !password.trim()) {
              setError("Please enter your email address and password.");
              return;
            }

            setLoading(true);
            setError("");
            try {
              const authResult = await authenticateUser({
                email: cleanEmail,
                password,
                remember: saveEmailEnabled,
              });
              onLoginSuccess(authResult);
            } catch (err) {
              setError(resolveErrorMessage(err, "Sign in failed. Please check your credentials."));
            } finally {
              setLoading(false);
            }
          };

          const handleGoogleLogin = async () => {
            setError("");
            setLoading(true);
            try {
              const authResult = await loginWithGoogleCollection(email);
              setEmail(authResult.user.email);
              if (saveEmailEnabled && authResult.user?.email) {
                setSavedEmails(saveEmailToSystem(authResult.user.email));
              }
              onLoginSuccess(authResult);
            } catch (err) {
              setError(resolveErrorMessage(err, "Google sign-in failed."));
            } finally {
              setLoading(false);
            }
          };

          const handleRemoveSavedEmail = (targetEmail) => {
            const updated = removeSavedEmailFromSystem(targetEmail);
            setSavedEmails(updated);
            if (email.trim().toLowerCase() === targetEmail) {
              setEmail(updated[0] || "");
            }
          };

          return h(
            AuthSplitLayout,
            { axes, summary },
            h("h1", { className: "login-title" }, "Welcome Back"),
            h("p", { className: "login-subtitle" }, "Sign in to continue to your workspace dashboard"),
            error ? h("div", { className: "error-banner" }, error) : null,
            h(
              "form",
              { onSubmit: handleSubmit },
              h(
                FormField,
                {
                  id: "email",
                  type: "email",
                  label: "Email Address",
                  autoComplete: "username email",
                  value: email,
                  onChange: (e) => setEmail(e.target.value),
                  placeholder: "example@collab.ai",
                },
                h(
                  "div",
                  { className: "save-row" },
                  h(
                    "label",
                    { className: "save-checkbox-label" },
                    h("input", {
                      type: "checkbox",
                      checked: saveEmailEnabled,
                      onChange: (e) => setSaveEmailEnabled(e.target.checked),
                    }),
                    h("span", null, "Save email in system")
                  ),
                  savedEmails.length > 0 ? h("span", null, "Saved emails:") : null
                ),
                savedEmails.length > 0
                  ? h(
                      "div",
                      { className: "saved-emails-list" },
                      savedEmails.map((savedItem) =>
                        h(
                          "span",
                          { key: savedItem, className: "saved-email-chip" },
                          h(
                            "button",
                            {
                              type: "button",
                              className: "saved-email-select",
                              onClick: () => setEmail(savedItem),
                            },
                            savedItem
                          ),
                          h(
                            "button",
                            {
                              type: "button",
                              className: "saved-email-remove",
                              title: "Remove saved email",
                              onClick: () => handleRemoveSavedEmail(savedItem),
                            },
                            "×"
                          )
                        )
                      )
                    )
                  : null
              ),
              h(PasswordField, {
                id: "password",
                value: password,
                onChange: (e) => setPassword(e.target.value),
              }),
              h(
                "button",
                { type: "submit", className: "btn-primary", disabled: loading },
                loading ? "Signing In..." : "Sign In"
              ),
              h("div", { className: "divider-row" }, "or"),
              h(
                "button",
                {
                  type: "button",
                  className: "google-btn",
                  disabled: loading,
                  onClick: handleGoogleLogin,
                },
                h(GoogleIcon),
                h("span", null, "Continue with Google")
              ),
              h(
                "div",
                { className: "helper-links" },
                h(
                  "button",
                  {
                    type: "button",
                    className: "inline-action-link",
                    onClick: () => onNavigate("forgot-password"),
                  },
                  "Forgot password?"
                ),
                h(
                  "button",
                  {
                    type: "button",
                    className: "inline-action-link",
                    onClick: () => onNavigate("create-account"),
                  },
                  "Create account"
                )
              )
            )
          );
        }

        function ForgotPasswordView({ axes, summary, onBackToLogin }) {
          const [email, setEmail] = useState("");
          const [loading, setLoading] = useState(false);
          const [feedback, setFeedback] = useState(null);

          const handleResetSubmit = async (e) => {
            e.preventDefault();
            setLoading(true);
            try {
              const result = await sendPasswordReset(email);
              setFeedback(result);
            } finally {
              setLoading(false);
            }
          };

          return h(
            AuthSplitLayout,
            { axes, summary },
            h("h1", { className: "login-title login-title--compact" }, "Forgot Password"),
            h("p", { className: "login-subtitle" }, "Enter your email address to receive a reset link"),
            feedback ? h("div", { className: feedback.ok ? "info-banner" : "error-banner" }, feedback.message) : null,
            h(
              "form",
              { onSubmit: handleResetSubmit },
              h(FormField, {
                id: "reset-email",
                type: "email",
                label: "Email Address",
                value: email,
                onChange: (e) => setEmail(e.target.value),
                placeholder: "example@collab.ai",
              }),
              h(
                "button",
                { type: "submit", className: "btn-primary", disabled: loading },
                loading ? "Sending..." : "Send Reset Link"
              )
            ),
            h(
              "div",
              { className: "secondary-actions" },
              h("button", { type: "button", className: "back-link-btn", onClick: onBackToLogin }, "Back to Sign In")
            )
          );
        }

        function CreateAccountView({ axes, summary, onAccountCreated, onBackToLogin }) {
          const [fullName, setFullName] = useState("");
          const [email, setEmail] = useState("");
          const [password, setPassword] = useState("");
          const [loading, setLoading] = useState(false);
          const [error, setError] = useState("");

          const handleCreateSubmit = async (e) => {
            e.preventDefault();
            setLoading(true);
            setError("");
            try {
              const authResult = await createUserAccount({ fullName, email, password });
              if (authResult.user?.email) {
                saveEmailToSystem(authResult.user.email);
              }
              onAccountCreated(authResult);
            } catch (err) {
              setError(resolveErrorMessage(err, "Could not create account."));
            } finally {
              setLoading(false);
            }
          };

          return h(
            AuthSplitLayout,
            { axes, summary },
            h("h1", { className: "login-title login-title--compact" }, "Create Account"),
            h("p", { className: "login-subtitle" }, "Create your CollabSpace AI workspace account"),
            error ? h("div", { className: "error-banner" }, error) : null,
            h(
              "form",
              { onSubmit: handleCreateSubmit },
              h(FormField, {
                id: "signup-name",
                type: "text",
                label: "Full Name",
                value: fullName,
                onChange: (e) => setFullName(e.target.value),
                placeholder: "Your Name",
              }),
              h(FormField, {
                id: "signup-email",
                type: "email",
                label: "Email Address",
                value: email,
                onChange: (e) => setEmail(e.target.value),
                placeholder: "example@collab.ai",
              }),
              h(PasswordField, {
                id: "signup-password",
                label: "Password",
                value: password,
                onChange: (e) => setPassword(e.target.value),
                placeholder: "At least 6 characters",
              }),
              h(
                "button",
                { type: "submit", className: "btn-primary", disabled: loading },
                loading ? "Creating Account..." : "Create Account"
              )
            ),
            h(
              "div",
              { className: "secondary-actions" },
              h("button", { type: "button", className: "back-link-btn", onClick: onBackToLogin }, "Back to Sign In")
            )
          );
        }

        /* --- Workspace Views --- */
        function TasksView({ tasks, apiStatus, onSyncTasks, onMoveTask, onAddTask }) {
          const [query, setQuery] = useState("");
          const [newTitle, setNewTitle] = useState("");
          const [newPriority, setNewPriority] = useState("High");
          const [draggedTaskId, setDraggedTaskId] = useState(null);
          const [dragOverCol, setDragOverCol] = useState(null);

          const filteredTasks = useMemo(() => {
            const q = query.trim().toLowerCase();
            if (!q) return tasks;
            return tasks.filter(
              (t) =>
                t.title.toLowerCase().includes(q) ||
                t.assignee.toLowerCase().includes(q) ||
                t.priority.toLowerCase().includes(q)
            );
          }, [tasks, query]);

          const handleQuickAdd = (e) => {
            e.preventDefault();
            if (!newTitle.trim()) return;
            onAddTask({
              title: newTitle.trim(),
              priority: newPriority,
              status: "To Do",
            });
            setNewTitle("");
          };

          const handleDragStart = (e, taskId) => {
            setDraggedTaskId(taskId);
            if (e.dataTransfer) {
              e.dataTransfer.effectAllowed = "move";
              e.dataTransfer.setData("text/plain", taskId);
            }
          };

          const handleDragOverCol = (e, col) => {
            e.preventDefault();
            if (e.dataTransfer) e.dataTransfer.dropEffect = "move";
            if (dragOverCol !== col) setDragOverCol(col);
          };

          const handleDropOnCol = (e, targetCol) => {
            e.preventDefault();
            const taskId = draggedTaskId || (e.dataTransfer ? e.dataTransfer.getData("text/plain") : "");
            if (taskId) onMoveTask(taskId, targetCol);
            setDraggedTaskId(null);
            setDragOverCol(null);
          };

          const handleDragEnd = () => {
            setDraggedTaskId(null);
            setDragOverCol(null);
          };

          return h(
            "div",
            { className: "tasks-board-shell" },
            h(
              "div",
              { className: "tasks-toolbar" },
              h(
                "div",
                null,
                h(
                  "div",
                  { className: "tasks-title-row" },
                  h("h3", { className: "tasks-title" }, "Tasks Management"),
                  h("span", { className: "api-status-pill" }, apiStatus || "API: /auth/profile/tasks")
                ),
                h(
                  "p",
                  { className: "tasks-hint" },
                  "Drag and drop cards across columns or sync directly with the Back-End"
                )
              ),
              h(
                "form",
                { onSubmit: handleQuickAdd, className: "tasks-toolbar-actions" },
                h(
                  "button",
                  { type: "button", className: "btn-outline btn-outline--compact", onClick: onSyncTasks },
                  "Sync Tasks API"
                ),
                h("input", {
                  type: "text",
                  className: "form-input tasks-toolbar-input",
                  placeholder: "Filter or search tasks...",
                  value: query,
                  onChange: (e) => setQuery(e.target.value),
                }),
                h("input", {
                  type: "text",
                  className: "form-input tasks-toolbar-input",
                  placeholder: "New task title...",
                  value: newTitle,
                  onChange: (e) => setNewTitle(e.target.value),
                }),
                h(
                  "select",
                  {
                    className: "form-input tasks-toolbar-select",
                    value: newPriority,
                    onChange: (e) => setNewPriority(e.target.value),
                  },
                  h("option", { value: "High" }, "High"),
                  h("option", { value: "Medium" }, "Medium"),
                  h("option", { value: "Low" }, "Low")
                ),
                h("button", { type: "submit", className: "tasks-add-btn" }, "+ Add New Task")
              )
            ),
            h(
              "div",
              { className: "kanban-grid-5" },
              CONFIG.TASK_COLUMNS.map((col, colIdx) => {
                const colTasks = filteredTasks.filter((t) => t.status === col);
                const nextCol = CONFIG.TASK_COLUMNS[colIdx + 1];
                const isOver = dragOverCol === col;

                return h(
                  "div",
                  {
                    key: col,
                    className: `kanban-col ${isOver ? "drag-over" : ""}`,
                    onDragOver: (e) => handleDragOverCol(e, col),
                    onDragLeave: () => {
                      if (dragOverCol === col) setDragOverCol(null);
                    },
                    onDrop: (e) => handleDropOnCol(e, col),
                  },
                  h(
                    "div",
                    { className: "kanban-col-header" },
                    h("span", null, col),
                    h("span", { className: "kanban-count" }, colTasks.length)
                  ),
                  colTasks.map((task) => {
                    const isDragging = draggedTaskId === task.id;
                    return h(
                      "div",
                      {
                        key: task.id,
                        draggable: true,
                        className: `task-card-v2 ${isDragging ? "dragging" : ""}`,
                        onDragStart: (e) => handleDragStart(e, task.id),
                        onDragEnd: handleDragEnd,
                      },
                      h("div", {
                        className: "task-top-strip",
                        style: { backgroundColor: task.stripColor || "#2563eb" },
                      }),
                      h(
                        "div",
                        { className: "task-card-body" },
                        h("div", { className: "task-card-title" }, task.title),
                        h(
                          "div",
                          { className: "task-meta-row" },
                          h("span", null, `Assignee: ${task.assignee}`),
                          h("span", { className: `priority-pill priority-${task.priority}` }, task.priority)
                        ),
                        h(
                          "div",
                          { className: "task-footer-row" },
                          h(
                            "div",
                            { className: "avatar-stack" },
                            (task.initials || ["CS"]).map((ini, idx) =>
                              h("span", { key: `${task.id}-${idx}`, className: "avatar-circle" }, ini)
                            )
                          ),
                          h("span", { className: "nowrap-cell" }, task.due || "Sprint"),
                          nextCol
                            ? h(
                                "button",
                                {
                                  type: "button",
                                  className: "btn-outline btn-outline--xs nowrap-cell",
                                  onClick: () => onMoveTask(task.id, nextCol),
                                },
                                `${nextCol} →`
                              )
                            : h("span", { className: "task-done-badge" }, "Done ✓")
                        )
                      )
                    );
                  })
                );
              })
            )
          );
        }

        function ChatsView({ rooms, messagesByRoom, activeRoomId, teamsApiStatus, onSyncTeams, onSelectRoom, onSendMessage }) {
          const [draft, setDraft] = useState("");
          const [searchRoom, setSearchRoom] = useState("");

          const activeRoom = rooms.find((r) => r.id === activeRoomId) || rooms[0];
          const thread = messagesByRoom[activeRoom.id] || [
            {
              id: `welcome-${activeRoom.id}`,
              sender: "CollabSpace Bot",
              avatar: "AI",
              time: "Now",
              text: `Connected to #${activeRoom.name}. Start collaborating with your team!`,
              outgoing: false,
            },
          ];

          const visibleRooms = useMemo(() => {
            const q = searchRoom.trim().toLowerCase();
            if (!q) return rooms;
            return rooms.filter(
              (r) => r.name.toLowerCase().includes(q) || r.subtitle.toLowerCase().includes(q)
            );
          }, [rooms, searchRoom]);

          const handleSend = (e) => {
            e.preventDefault();
            if (!draft.trim()) return;
            onSendMessage(activeRoom, draft.trim());
            setDraft("");
          };

          return h(
            "div",
            { className: "chats-window" },
            h(
              "div",
              { className: "chats-sidebar" },
              h(
                "div",
                { className: "chats-sidebar-top" },
                h("input", {
                  type: "text",
                  className: "form-input chats-search-input",
                  placeholder: "Search Chats & Teams...",
                  value: searchRoom,
                  onChange: (e) => setSearchRoom(e.target.value),
                }),
                h(
                  "button",
                  {
                    type: "button",
                    className: "btn-outline chats-sync-btn",
                    onClick: onSyncTeams,
                  },
                  "Sync Teams (/api/v1/teams)"
                )
              ),
              h(
                "div",
                { className: "chat-room-list" },
                visibleRooms.map((room) => {
                  const isActive = room.id === activeRoom.id;
                  return h(
                    "button",
                    {
                      key: room.id,
                      type: "button",
                      className: `chat-room-item ${isActive ? "active" : ""}`,
                      onClick: () => onSelectRoom(room),
                    },
                    h(
                      "div",
                      { className: "chat-room-left" },
                      h("div", { className: "room-avatar" }, room.avatar),
                      h(
                        "div",
                        { className: "chat-room-info" },
                        h("div", { className: "chat-room-name" }, room.name),
                        h("div", { className: "chat-room-sub" }, room.subtitle)
                      )
                    ),
                    h(
                      "div",
                      { className: "chat-room-meta" },
                      h("span", { className: "room-status-dot" }, `● ${room.statusText}`),
                      room.unread > 0 ? h("span", { className: "unread-badge" }, room.unread) : null
                    )
                  );
                })
              )
            ),
            h(
              "div",
              { className: "chats-main" },
              h(
                "div",
                { className: "chats-main-header" },
                h(
                  "div",
                  { className: "chats-header-identity" },
                  h("div", { className: "room-avatar" }, activeRoom.avatar),
                  h(
                    "div",
                    null,
                    h("div", { className: "chats-header-title" }, activeRoom.name),
                    h("div", { className: "chats-header-subtitle" }, teamsApiStatus || "CollabSpace AI Workspace")
                  )
                ),
                h("span", { className: "channel-active-label" }, "● Active Channel")
              ),
              h(
                "div",
                { className: "chats-thread" },
                thread.map((msg) =>
                  h(
                    "div",
                    { key: msg.id, className: `msg-row ${msg.outgoing ? "outgoing" : ""}` },
                    h("div", { className: "avatar-circle avatar-circle--msg" }, msg.avatar),
                    h(
                      "div",
                      null,
                      h("div", { className: "msg-header-info" }, `${msg.sender} • ${msg.time}`),
                      h("div", { className: "msg-bubble" }, msg.text)
                    )
                  )
                )
              ),
              h(
                "form",
                { onSubmit: handleSend, className: "chats-composer" },
                h("input", {
                  type: "text",
                  className: "form-input chats-composer-input",
                  value: draft,
                  onChange: (e) => setDraft(e.target.value),
                  placeholder: `Message #${activeRoom.name}...`,
                }),
                h(
                  "button",
                  { type: "submit", className: "btn-primary chats-send-btn" },
                  "Send"
                )
              )
            )
          );
        }

        function MeetingsView({ meetings }) {
          return h(
            "div",
            { className: "projects-card" },
            h("h3", { className: "section-heading" }, "Upcoming Meetings"),
            h(
              "table",
              { className: "projects-table" },
              h("thead", null, h("tr", null, h("th", null, "Meeting"), h("th", { className: "nowrap-cell" }, "Date"), h("th", { className: "nowrap-cell" }, "Time"))),
              h(
                "tbody",
                null,
                meetings.map((m) =>
                  h(
                    "tr",
                    { key: m.id },
                    h("td", null, h("strong", null, m.title)),
                    h("td", { className: "nowrap-cell" }, m.date),
                    h("td", { className: "nowrap-cell" }, m.time)
                  )
                )
              )
            )
          );
        }

        function ReportsView({ axes, summary, tasks }) {
          const completedCount = tasks.filter((t) => t.status === "Done").length;
          return h(
            "div",
            { className: "reports-layout" },
            h(
              "div",
              { className: "kanban-grid-3" },
              h("div", { className: "projects-card" }, h("span", { className: "kpi-label" }, "Efficiency Index"), h("h2", null, `${summary.efficiencyIndex}%`)),
              h("div", { className: "projects-card" }, h("span", { className: "kpi-label" }, "Completed Tasks"), h("h2", null, `${completedCount} / ${tasks.length}`)),
              h("div", { className: "projects-card" }, h("span", { className: "kpi-label" }, "AI Recommendation"), h("h4", { className: "kpi-recommendation" }, summary.insightText))
            ),
            h(AnalyticalShowcaseComponent, { axes, summary })
          );
        }

        /* --- Main Authenticated Workspace --- */
        const DashboardComponent = memo(function DashboardComponent({
          user,
          axes,
          summary,
          efficiencyScore,
          onEfficiencyChange,
          projects,
          onRefreshProjects,
          onLogout,
        }) {
          const [activeTab, setActiveTab] = useState("dashboard");
          const [tasks, setTasks] = useState(INITIAL_TASKS);
          const [tasksApiStatus, setTasksApiStatus] = useState("Loading /api/v1/auth/profile/tasks...");
          const [rooms, setRooms] = useState(INITIAL_CHAT_ROOMS);
          const [teamsApiStatus, setTeamsApiStatus] = useState("CollabSpace AI Workspace");
          const [activeRoomId, setActiveRoomId] = useState(INITIAL_CHAT_ROOMS[0].id);
          const [messagesByRoom, setMessagesByRoom] = useState(INITIAL_MESSAGES_BY_ROOM);

          const syncTasksNow = () => {
            const token = readSavedToken();
            setTasksApiStatus("Syncing /api/v1/auth/profile/tasks...");
            loadUserTasksFromApi(token).then((res) => {
              setTasks(res.items);
              if (res.synced && res.emptyRemote) {
                setTasksApiStatus("Connected (0 remote tasks — showing board)");
              } else if (res.synced) {
                setTasksApiStatus("Synced with /api/v1/auth/profile/tasks");
              } else {
                setTasksApiStatus("Local Board Mode");
              }
            });
          };

          const syncTeamsNow = () => {
            const token = readSavedToken();
            setTeamsApiStatus("Syncing /api/v1/teams...");
            loadWorkspaceTeams(token).then((res) => {
              if (res.synced && res.rooms.length) {
                setRooms((prev) => {
                  const existingNames = new Set(prev.map((r) => r.name.toLowerCase()));
                  const fresh = res.rooms.filter((t) => !existingNames.has(t.name.toLowerCase()));
                  return fresh.length ? [...fresh, ...prev] : prev;
                });
                setTeamsApiStatus(`Synced ${res.rooms.length} team(s) from /api/v1/teams`);
              } else if (res.synced) {
                setTeamsApiStatus("Connected (/api/v1/teams)");
              } else {
                setTeamsApiStatus("CollabSpace AI Workspace");
              }
            });
          };

          useEffect(() => {
            syncTasksNow();
            syncTeamsNow();
          }, []);

          const handleMoveTask = (taskId, nextStatus) => {
            setTasks((prev) =>
              prev.map((t) =>
                t.id === taskId
                  ? { ...t, status: nextStatus, due: nextStatus === "Done" ? "Completed" : t.due }
                  : t
              )
            );
            updateTaskStatusInApi(readSavedToken(), taskId, nextStatus);
          };

          const handleAddTask = async ({ title, priority, status }) => {
            const tempId = `t-${Date.now()}`;
            const newTask = {
              id: tempId,
              title,
              assignee: user.name || "Team Member",
              status,
              priority,
              due: "3d left",
              stripColor: getPriorityStripColor(priority),
              initials: [getInitials(user.name, "CS")],
            };
            setTasks((prev) => [newTask, ...prev]);

            const firstProjectId = projects[0]?.id && !String(projects[0].id).startsWith("p-") ? projects[0].id : null;
            const created = await createTaskInApi(readSavedToken(), { title, priority, status, projectId: firstProjectId });
            if (created && created.id) {
              setTasks((prev) => prev.map((t) => (t.id === tempId ? { ...t, id: String(created.id), fromApi: true } : t)));
            }
          };

          const handleSelectRoom = async (room) => {
            setActiveRoomId(room.id);
            setRooms((prev) => prev.map((r) => (r.id === room.id ? { ...r, unread: 0 } : r)));
            const apiMsgs = await loadRoomMessagesFromApi(readSavedToken(), room);
            if (apiMsgs && apiMsgs.length) {
              setMessagesByRoom((prev) => ({ ...prev, [room.id]: apiMsgs }));
            }
          };

          const handleSendMessage = async (room, text) => {
            setMessagesByRoom((prev) => ({
              ...prev,
              [room.id]: [
                ...(prev[room.id] || []),
                {
                  id: `m-${Date.now()}`,
                  sender: user.name || "You",
                  avatar: getInitials(user.name, "ME"),
                  time: "Just now",
                  text,
                  outgoing: true,
                },
              ],
            }));
            await sendRoomMessageToApi(readSavedToken(), room, text);
          };

          return h(
            "div",
            { className: "dashboard-card" },
            h(
              "div",
              { className: "dashboard-header" },
              h(
                "div",
                null,
                h("h1", { className: "dashboard-title" }, "CollabSpace AI Workspace"),
                h("p", { className: "dashboard-subtitle" }, `Signed in as ${user.name} (${user.email})`)
              ),
              h("button", { type: "button", className: "btn-outline", onClick: onLogout }, "Sign Out")
            ),
            h(
              "div",
              { className: "nav-tabs" },
              CONFIG.NAV_TABS.map((tab) =>
                h(
                  "button",
                  {
                    key: tab.id,
                    type: "button",
                    className: `nav-tab-btn ${activeTab === tab.id ? "active" : ""}`,
                    onClick: () => setActiveTab(tab.id),
                  },
                  tab.label
                )
              )
            ),
            activeTab === "dashboard"
              ? h(
                  ReactLib.Fragment,
                  null,
                  h(AnalyticalShowcaseComponent, { axes, summary }),
                  h(
                    "div",
                    { className: "projects-card" },
                    h("h3", { className: "section-heading" }, "Live Center Efficiency Score"),
                    h(
                      "div",
                      { className: "efficiency-controls" },
                      h("button", { type: "button", className: "btn-outline", onClick: () => onEfficiencyChange(efficiencyScore - 5) }, "-5"),
                      h("input", {
                        type: "range",
                        min: 0,
                        max: 100,
                        value: efficiencyScore,
                        onChange: (e) => onEfficiencyChange(e.target.value),
                        className: "efficiency-slider",
                      }),
                      h("input", {
                        type: "number",
                        min: 0,
                        max: 100,
                        value: efficiencyScore,
                        onChange: (e) => onEfficiencyChange(e.target.value),
                        className: "form-input efficiency-number-input",
                      }),
                      h("button", { type: "button", className: "btn-outline", onClick: () => onEfficiencyChange(efficiencyScore + 5) }, "+5")
                    )
                  )
                )
              : null,
            activeTab === "projects"
              ? h(
                  "div",
                  { className: "projects-card" },
                  h(
                    "div",
                    { className: "projects-card-top" },
                    h("h3", { className: "section-heading--flush" }, "Active Projects"),
                    h(
                      "button",
                      { type: "button", className: "btn-outline", onClick: onRefreshProjects },
                      "Sync API (/api/v1/projects)"
                    )
                  ),
                  h(
                    "table",
                    { className: "projects-table" },
                    h("thead", null, h("tr", null, h("th", null, "Project"), h("th", { className: "nowrap-cell" }, "Status"), h("th", null, "Priority"))),
                    h(
                      "tbody",
                      null,
                      projects.map((p) =>
                        h(
                          "tr",
                          { key: p.id },
                          h("td", null, h("strong", null, p.name)),
                          h("td", { className: "nowrap-cell" }, p.status),
                          h("td", null, p.priority)
                        )
                      )
                    )
                  )
                )
              : null,
            activeTab === "tasks"
              ? h(TasksView, {
                  tasks,
                  apiStatus: tasksApiStatus,
                  onSyncTasks: syncTasksNow,
                  onMoveTask: handleMoveTask,
                  onAddTask: handleAddTask,
                })
              : null,
            activeTab === "chats"
              ? h(ChatsView, {
                  rooms,
                  messagesByRoom,
                  activeRoomId,
                  teamsApiStatus,
                  onSyncTeams: syncTeamsNow,
                  onSelectRoom: handleSelectRoom,
                  onSendMessage: handleSendMessage,
                })
              : null,
            activeTab === "meetings" ? h(MeetingsView, { meetings: INITIAL_MEETINGS }) : null,
            activeTab === "reports" ? h(ReportsView, { axes, summary, tasks }) : null
          );
        });

        /* --- Root Application Controller --- */
        function App() {
          const [user, setUser] = useState(readSavedUser);
          const [token, setToken] = useState(readSavedToken);
          const [projects, setProjects] = useState(INITIAL_PROJECTS);
          const [page, setPage] = useState("login");

          const baselineSummary = useMemo(() => calculateBusinessSummary(PERFORMANCE_AXES), []);
          const [efficiencyScore, setEfficiencyScore] = useState(() =>
            readSavedEfficiency(baselineSummary.efficiencyIndex)
          );

          const summary = useMemo(
            () => calculateBusinessSummary(PERFORMANCE_AXES, efficiencyScore),
            [efficiencyScore]
          );

          const handleEfficiencyChange = (nextVal) => {
            const clamped = Math.max(0, Math.min(100, Number(nextVal) || 0));
            setEfficiencyScore(clamped);
            saveEfficiencyToSystem(clamped);
          };

          const syncProjectsNow = () => {
            const activeToken = token || readSavedToken();
            loadWorkspaceProjects(activeToken).then((apiProjects) => setProjects(apiProjects));
          };

          useEffect(() => {
            let active = true;
            if (user && token) {
              loadWorkspaceProjects(token).then((apiProjects) => {
                if (active) setProjects(apiProjects);
              });
              fetchAuthenticatedProfile(token).then((profile) => {
                if (!active || !profile || !profile.email) return;
                const mergedUser = {
                  ...user,
                  name: profile.name || user.name,
                  email: profile.email || user.email,
                };
                saveUser(mergedUser);
                setUser(mergedUser);
              });
            } else {
              setProjects(INITIAL_PROJECTS);
            }
            return () => {
              active = false;
            };
          }, [user, token]);

          const handleAuthSuccess = ({ user: loggedInUser, token: authToken }) => {
            saveUser(loggedInUser);
            setUser(loggedInUser);
            if (authToken) setToken(authToken);
          };

          const handleLogout = async () => {
            await logoutFromApi(token || readSavedToken());
            saveUser(null);
            saveToken("");
            setUser(null);
            setToken("");
            setProjects(INITIAL_PROJECTS);
            setPage("login");
          };

          let currentView;
          if (user) {
            currentView = h(DashboardComponent, {
              user,
              axes: PERFORMANCE_AXES,
              summary,
              efficiencyScore,
              onEfficiencyChange: handleEfficiencyChange,
              projects,
              onRefreshProjects: syncProjectsNow,
              onLogout: handleLogout,
            });
          } else if (page === "forgot-password") {
            currentView = h(ForgotPasswordView, {
              axes: PERFORMANCE_AXES,
              summary,
              onBackToLogin: () => setPage("login"),
            });
          } else if (page === "create-account") {
            currentView = h(CreateAccountView, {
              axes: PERFORMANCE_AXES,
              summary,
              onAccountCreated: (authResult) => {
                handleAuthSuccess(authResult);
                setPage("dashboard");
              },
              onBackToLogin: () => setPage("login"),
            });
          } else {
            currentView = h(LoginComponent, {
              axes: PERFORMANCE_AXES,
              summary,
              onLoginSuccess: handleAuthSuccess,
              onNavigate: setPage,
            });
          }

          return h(WorkspaceErrorBoundary, null, currentView);
        }

        ReactDOMLib.createRoot(rootEl).render(h(App));
      }

      if (document.readyState === "loading") {
        document.addEventListener("DOMContentLoaded", startApp);
      } else {
        startApp();
      }
    })();
  </script>
</body>
</html> 
