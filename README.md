<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Nexus Search — Your Smart Search Engine</title>
    <style>
        :root {
            --accent: #6c5ce7;
            --accent-light: #a29bfe;
            --accent-glow: rgba(108, 92, 231, 0.35);
            --bg: #0f0f1a;
            --bg-secondary: #1a1a2e;
            --bg-card: #16162a;
            --text: #e8e8f0;
            --text-secondary: #b0b0c0;
            --text-muted: #7a7a90;
            --border: #2a2a40;
            --border-light: #333352;
            --glass: rgba(22, 22, 42, 0.75);
            --glass-border: rgba(255, 255, 255, 0.06);
            --shadow: 0 8px 40px rgba(0, 0, 0, 0.5);
            --shadow-glow: 0 0 60px var(--accent-glow);
            --radius: 18px;
            --radius-sm: 10px;
            --radius-xs: 8px;
            --transition: 0.3s cubic-bezier(0.4, 0, 0.2, 1);
            --font: 'Segoe UI', 'Inter', system-ui, -apple-system, sans-serif;
            --assistant-name: 'Nex';
            --accent-rgb: 108, 92, 231;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: var(--font);
            background: var(--bg);
            color: var(--text);
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            overflow-x: hidden;
            transition: background var(--transition), color var(--transition);
            -webkit-font-smoothing: antialiased;
            position: relative;
        }

        /* Ambient background glow */
        body::before {
            content: '';
            position: fixed;
            top: -30%;
            left: -20%;
            width: 80%;
            height: 100%;
            background: radial-gradient(ellipse at center, var(--accent-glow) 0%, transparent 70%);
            pointer-events: none;
            z-index: 0;
            transition: background var(--transition);
            opacity: 0.5;
        }
        body::after {
            content: '';
            position: fixed;
            bottom: -25%;
            right: -15%;
            width: 60%;
            height: 80%;
            background: radial-gradient(ellipse at center, rgba(var(--accent-rgb), 0.15) 0%, transparent 70%);
            pointer-events: none;
            z-index: 0;
            transition: background var(--transition);
            opacity: 0.4;
        }

        /* Floating particles */
        .particles {
            position: fixed;
            inset: 0;
            pointer-events: none;
            z-index: 0;
        }
        .particle {
            position: absolute;
            border-radius: 50%;
            background: var(--accent-light);
            opacity: 0;
            animation: floatUp 8s infinite;
        }
        @keyframes floatUp {
            0% {
                transform: translateY(100vh) scale(0);
                opacity: 0;
            }
            10% {
                opacity: 0.6;
            }
            40% {
                opacity: 0.3;
            }
            80% {
                opacity: 0.05;
            }
            100% {
                transform: translateY(-10vh) scale(1.5);
                opacity: 0;
            }
        }

        /* Main container */
        .main-container {
            position: relative;
            z-index: 1;
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 2rem;
            width: 100%;
            max-width: 750px;
            padding: 2rem 1.5rem;
            transition: all var(--transition);
        }

        /* Logo */
        .logo {
            display: flex;
            align-items: center;
            gap: 0.6rem;
            font-size: 2.2rem;
            font-weight: 700;
            letter-spacing: -0.03em;
            color: var(--text);
            transition: color var(--transition);
            cursor: default;
        }
        .logo-icon {
            width: 48px;
            height: 48px;
            border-radius: 14px;
            background: linear-gradient(135deg, var(--accent), var(--accent-light));
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.5rem;
            color: #fff;
            box-shadow: 0 8px 25px var(--accent-glow);
            transition: all var(--transition);
            animation: logoPulse 4s ease-in-out infinite;
        }
        @keyframes logoPulse {
            0%,
            100% {
                box-shadow: 0 8px 25px var(--accent-glow);
            }
            50% {
                box-shadow: 0 12px 40px rgba(var(--accent-rgb), 0.55);
            }
        }
        .logo-text span {
            background: linear-gradient(135deg, var(--accent-light), #fff);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            transition: all var(--transition);
        }

        /* Search card */
        .search-card {
            width: 100%;
            background: var(--glass);
            backdrop-filter: blur(24px);
            -webkit-backdrop-filter: blur(24px);
            border: 1px solid var(--glass-border);
            border-radius: var(--radius);
            padding: 1.8rem;
            box-shadow: var(--shadow);
            transition: all var(--transition);
            position: relative;
        }
        .search-card:focus-within {
            border-color: var(--accent-light);
            box-shadow: var(--shadow), var(--shadow-glow);
            transform: translateY(-2px);
        }

        /* Engine selector */
        .engine-selector {
            display: flex;
            gap: 0.5rem;
            margin-bottom: 1.2rem;
            flex-wrap: wrap;
            justify-content: center;
        }
        .engine-btn {
            padding: 0.5rem 1rem;
            border-radius: 20px;
            border: 1px solid var(--border);
            background: transparent;
            color: var(--text-secondary);
            cursor: pointer;
            font-size: 0.85rem;
            font-family: var(--font);
            transition: all var(--transition);
            white-space: nowrap;
            letter-spacing: 0.01em;
        }
        .engine-btn:hover {
            border-color: var(--accent-light);
            color: var(--text);
            background: rgba(255, 255, 255, 0.03);
        }
        .engine-btn.active {
            background: var(--accent);
            border-color: var(--accent);
            color: #fff;
            box-shadow: 0 4px 15px var(--accent-glow);
            font-weight: 600;
        }

        /* Search input row */
        .search-row {
            display: flex;
            align-items: center;
            gap: 0.6rem;
            background: var(--bg-card);
            border-radius: 50px;
            padding: 0.5rem 0.5rem 0.5rem 1.3rem;
            border: 2px solid var(--border);
            transition: all var(--transition);
        }
        .search-card:focus-within .search-row {
            border-color: var(--accent);
            box-shadow: 0 0 0 6px rgba(var(--accent-rgb), 0.08);
        }
        .search-icon {
            color: var(--text-muted);
            flex-shrink: 0;
            transition: color var(--transition);
        }
        .search-row:focus-within .search-icon {
            color: var(--accent-light);
        }
        #searchInput {
            flex: 1;
            background: transparent;
            border: none;
            outline: none;
            color: var(--text);
            font-size: 1.1rem;
            font-family: var(--font);
            letter-spacing: 0.01em;
            min-width: 0;
        }
        #searchInput::placeholder {
            color: var(--text-muted);
            transition: color var(--transition);
        }
        #searchInput:focus::placeholder {
            color: transparent;
        }
        .search-btn {
            width: 44px;
            height: 44px;
            border-radius: 50%;
            border: none;
            background: var(--accent);
            color: #fff;
            cursor: pointer;
            flex-shrink: 0;
            font-size: 1.1rem;
            transition: all var(--transition);
            display: flex;
            align-items: center;
            justify-content: center;
            box-shadow: 0 4px 15px var(--accent-glow);
        }
        .search-btn:hover {
            transform: scale(1.06);
            box-shadow: 0 6px 25px rgba(var(--accent-rgb), 0.55);
        }
        .search-btn:active {
            transform: scale(0.95);
        }

        /* Shortcut hint */
        .shortcut-hint {
            text-align: center;
            margin-top: 0.9rem;
            font-size: 0.78rem;
            color: var(--text-muted);
            letter-spacing: 0.02em;
            transition: color var(--transition);
        }
        .shortcut-hint kbd {
            background: var(--bg-card);
            border: 1px solid var(--border);
            border-radius: 5px;
            padding: 0.15rem 0.5rem;
            font-family: var(--font);
            font-size: 0.75rem;
            color: var(--text-secondary);
            letter-spacing: 0.03em;
            transition: all var(--transition);
        }

        /* Quick links */
        .quick-links {
            display: flex;
            gap: 1.2rem;
            flex-wrap: wrap;
            justify-content: center;
            margin-top: 0.3rem;
        }
        .quick-link {
            color: var(--text-secondary);
            text-decoration: none;
            font-size: 0.85rem;
            padding: 0.4rem 0.9rem;
            border-radius: 20px;
            transition: all var(--transition);
            letter-spacing: 0.01em;
        }
        .quick-link:hover {
            background: rgba(255, 255, 255, 0.04);
            color: var(--accent-light);
        }

        /* ==================== ASSISTANT PANEL ==================== */
        .assistant-toggle {
            position: fixed;
            right: 1.5rem;
            bottom: 2rem;
            z-index: 100;
            width: 56px;
            height: 56px;
            border-radius: 50%;
            border: none;
            background: var(--accent);
            color: #fff;
            cursor: pointer;
            font-size: 1.4rem;
            box-shadow: 0 8px 30px var(--accent-glow);
            transition: all var(--transition);
            display: flex;
            align-items: center;
            justify-content: center;
        }
        .assistant-toggle:hover {
            transform: scale(1.08);
            box-shadow: 0 12px 40px rgba(var(--accent-rgb), 0.6);
        }
        .assistant-toggle:active {
            transform: scale(0.93);
        }
        .assistant-toggle .pulse-dot {
            position: absolute;
            top: 6px;
            right: 6px;
            width: 12px;
            height: 12px;
            border-radius: 50%;
            background: #4ade80;
            border: 2px solid var(--bg);
            animation: dotPulse 2s ease-in-out infinite;
        }
        @keyframes dotPulse {
            0%,
            100% {
                box-shadow: 0 0 0 0 rgba(74, 222, 128, 0.6);
            }
            50% {
                box-shadow: 0 0 0 14px rgba(74, 222, 128, 0);
            }
        }

        .assistant-panel {
            position: fixed;
            right: -440px;
            top: 0;
            bottom: 0;
            width: 420px;
            max-width: 92vw;
            z-index: 99;
            background: var(--bg-secondary);
            border-left: 1px solid var(--border);
            box-shadow: -8px 0 40px rgba(0, 0, 0, 0.6);
            display: flex;
            flex-direction: column;
            transition: right var(--transition);
            border-radius: 20px 0 0 20px;
            overflow: hidden;
        }
        .assistant-panel.open {
            right: 0;
        }

        /* Panel header */
        .panel-header {
            padding: 1.2rem 1.4rem;
            border-bottom: 1px solid var(--border);
            display: flex;
            align-items: center;
            justify-content: space-between;
            background: var(--bg-card);
            flex-shrink: 0;
        }
        .panel-header-left {
            display: flex;
            align-items: center;
            gap: 0.7rem;
        }
        .panel-avatar {
            width: 40px;
            height: 40px;
            border-radius: 50%;
            background: linear-gradient(135deg, var(--accent), var(--accent-light));
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.1rem;
            color: #fff;
            flex-shrink: 0;
            transition: all var(--transition);
            box-shadow: 0 4px 15px var(--accent-glow);
        }
        .panel-name {
            font-weight: 650;
            font-size: 1.05rem;
            color: var(--text);
            transition: color var(--transition);
            letter-spacing: -0.01em;
        }
        .panel-status {
            font-size: 0.75rem;
            color: #4ade80;
            letter-spacing: 0.02em;
        }
        .panel-actions {
            display: flex;
            gap: 0.4rem;
        }
        .panel-btn {
            width: 36px;
            height: 36px;
            border-radius: 50%;
            border: 1px solid var(--border);
            background: transparent;
            color: var(--text-secondary);
            cursor: pointer;
            font-size: 1rem;
            transition: all var(--transition);
            display: flex;
            align-items: center;
            justify-content: center;
        }
        .panel-btn:hover {
            background: rgba(255, 255, 255, 0.05);
            color: var(--text);
            border-color: var(--border-light);
        }
        .panel-btn.settings-active {
            background: var(--accent);
            border-color: var(--accent);
            color: #fff;
            box-shadow: 0 4px 12px var(--accent-glow);
        }

        /* Chat area */
        .chat-area {
            flex: 1;
            overflow-y: auto;
            padding: 1.2rem;
            display: flex;
            flex-direction: column;
            gap: 0.8rem;
            scroll-behavior: smooth;
        }
        .chat-area::-webkit-scrollbar {
            width: 5px;
        }
        .chat-area::-webkit-scrollbar-track {
            background: transparent;
        }
        .chat-area::-webkit-scrollbar-thumb {
            background: var(--border);
            border-radius: 10px;
        }
        .chat-msg {
            max-width: 85%;
            padding: 0.8rem 1rem;
            border-radius: 16px;
            font-size: 0.9rem;
            line-height: 1.5;
            letter-spacing: 0.01em;
            animation: msgIn 0.35s ease-out;
            word-break: break-word;
        }
        @keyframes msgIn {
            from {
                opacity: 0;
                transform: translateY(12px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }
        .chat-msg.user {
            align-self: flex-end;
            background: var(--accent);
            color: #fff;
            border-bottom-right-radius: 6px;
        }
        .chat-msg.assistant {
            align-self: flex-start;
            background: var(--bg-card);
            color: var(--text);
            border: 1px solid var(--border);
            border-bottom-left-radius: 6px;
        }
        .chat-msg .msg-time {
            font-size: 0.7rem;
            opacity: 0.6;
            margin-top: 0.3rem;
            display: block;
            text-align: right;
        }
        .typing-indicator {
            align-self: flex-start;
            display: flex;
            gap: 4px;
            padding: 0.7rem 1rem;
            background: var(--bg-card);
            border-radius: 16px;
            border: 1px solid var(--border);
            animation: msgIn 0.3s ease-out;
        }
        .typing-indicator span {
            width: 7px;
            height: 7px;
            border-radius: 50%;
            background: var(--text-muted);
            animation: typingBounce 1.2s infinite;
        }
        .typing-indicator span:nth-child(2) {
            animation-delay: 0.2s;
        }
        .typing-indicator span:nth-child(3) {
            animation-delay: 0.4s;
        }
        @keyframes typingBounce {
            0%,
            60%,
            100% {
                transform: translateY(0);
                opacity: 0.3;
            }
            30% {
                transform: translateY(-8px);
                opacity: 1;
            }
        }

        /* Chat input */
        .chat-input-row {
            padding: 0.9rem 1.2rem;
            border-top: 1px solid var(--border);
            display: flex;
            gap: 0.5rem;
            background: var(--bg-card);
            flex-shrink: 0;
            transition: all var(--transition);
        }
        .chat-input-row input {
            flex: 1;
            background: var(--bg);
            border: 1px solid var(--border);
            border-radius: 25px;
            padding: 0.65rem 1rem;
            color: var(--text);
            font-family: var(--font);
            font-size: 0.9rem;
            outline: none;
            transition: all var(--transition);
        }
        .chat-input-row input:focus {
            border-color: var(--accent-light);
        }
        .chat-input-row button {
            width: 38px;
            height: 38px;
            border-radius: 50%;
            border: none;
            background: var(--accent);
            color: #fff;
            cursor: pointer;
            flex-shrink: 0;
            transition: all var(--transition);
            font-size: 1rem;
        }
        .chat-input-row button:hover {
            transform: scale(1.06);
        }

        /* ==================== SETTINGS PANEL (inside assistant) ==================== */
        .settings-overlay {
            position: absolute;
            inset: 0;
            background: var(--bg-secondary);
            z-index: 5;
            display: flex;
            flex-direction: column;
            transform: translateY(105%);
            transition: transform 0.4s cubic-bezier(0.4, 0, 0.2, 1);
            border-radius: 20px 0 0 20px;
            overflow-y: auto;
        }
        .settings-overlay.active {
            transform: translateY(0);
        }
        .settings-header {
            padding: 1.2rem 1.4rem;
            border-bottom: 1px solid var(--border);
            display: flex;
            align-items: center;
            justify-content: space-between;
            background: var(--bg-card);
            flex-shrink: 0;
            position: sticky;
            top: 0;
            z-index: 2;
        }
        .settings-header h3 {
            font-size: 1.1rem;
            font-weight: 650;
            letter-spacing: -0.01em;
            color: var(--text);
        }
        .settings-body {
            padding: 1.4rem;
            display: flex;
            flex-direction: column;
            gap: 1.4rem;
        }
        .setting-group {
            display: flex;
            flex-direction: column;
            gap: 0.5rem;
        }
        .setting-group label {
            font-size: 0.8rem;
            font-weight: 650;
            text-transform: uppercase;
            letter-spacing: 0.05em;
            color: var(--text-muted);
        }
        .setting-group input[type="text"] {
            background: var(--bg);
            border: 1px solid var(--border);
            border-radius: var(--radius-xs);
            padding: 0.6rem 0.9rem;
            color: var(--text);
            font-family: var(--font);
            font-size: 0.9rem;
            outline: none;
            transition: all var(--transition);
        }
        .setting-group input[type="text"]:focus {
            border-color: var(--accent-light);
            box-shadow: 0 0 0 4px rgba(var(--accent-rgb), 0.08);
        }
        .color-options {
            display: flex;
            gap: 0.6rem;
            flex-wrap: wrap;
        }
        .color-dot {
            width: 34px;
            height: 34px;
            border-radius: 50%;
            cursor: pointer;
            border: 3px solid transparent;
            transition: all var(--transition);
            position: relative;
        }
        .color-dot:hover {
            transform: scale(1.12);
        }
        .color-dot.selected {
            border-color: #fff;
            box-shadow: 0 0 0 6px rgba(255, 255, 255, 0.15);
        }
        .color-dot.selected::after {
            content: '✓';
            position: absolute;
            inset: 0;
            display: flex;
            align-items: center;
            justify-content: center;
            color: #fff;
            font-weight: bold;
            font-size: 0.8rem;
            text-shadow: 0 1px 2px rgba(0, 0, 0, 0.4);
        }
        .personality-options {
            display: flex;
            flex-direction: column;
            gap: 0.4rem;
        }
        .personality-option {
            display: flex;
            align-items: center;
            gap: 0.6rem;
            padding: 0.6rem 0.9rem;
            border-radius: var(--radius-xs);
            border: 1px solid var(--border);
            cursor: pointer;
            transition: all var(--transition);
            font-size: 0.9rem;
            color: var(--text-secondary);
            background: transparent;
            font-family: var(--font);
            text-align: left;
        }
        .personality-option:hover {
            background: rgba(255, 255, 255, 0.03);
            border-color: var(--border-light);
        }
        .personality-option.selected {
            background: rgba(var(--accent-rgb), 0.12);
            border-color: var(--accent);
            color: var(--text);
            font-weight: 600;
        }
        .personality-option .pers-icon {
            font-size: 1.2rem;
            flex-shrink: 0;
        }
        .reset-btn {
            padding: 0.7rem 1.2rem;
            border-radius: 25px;
            border: 1px solid var(--border);
            background: transparent;
            color: var(--text-secondary);
            cursor: pointer;
            font-family: var(--font);
            font-size: 0.85rem;
            transition: all var(--transition);
            align-self: flex-start;
            letter-spacing: 0.02em;
        }
        .reset-btn:hover {
            border-color: #e74c3c;
            color: #e74c3c;
            background: rgba(231, 76, 60, 0.06);
        }

        /* Overlay backdrop */
        .backdrop {
            position: fixed;
            inset: 0;
            background: rgba(0, 0, 0, 0.5);
            z-index: 98;
            opacity: 0;
            pointer-events: none;
            transition: opacity var(--transition);
        }
        .backdrop.visible {
            opacity: 1;
            pointer-events: auto;
        }

        /* Toast */
        .toast {
            position: fixed;
            bottom: 5rem;
            left: 50%;
            transform: translateX(-50%) translateY(20px);
            background: var(--bg-card);
            border: 1px solid var(--border);
            color: var(--text);
            padding: 0.7rem 1.4rem;
            border-radius: 30px;
            font-size: 0.85rem;
            z-index: 200;
            opacity: 0;
            pointer-events: none;
            transition: all 0.35s ease;
            letter-spacing: 0.02em;
            box-shadow: var(--shadow);
        }
        .toast.show {
            opacity: 1;
            transform: translateX(-50%) translateY(0);
        }

        /* Responsive */
        @media (max-width: 600px) {
            .main-container {
                padding: 1.5rem 1rem;
                gap: 1.5rem;
            }
            .logo {
                font-size: 1.6rem;
            }
            .logo-icon {
                width: 38px;
                height: 38px;
                font-size: 1.2rem;
            }
            .search-card {
                padding: 1.2rem;
                border-radius: 14px;
            }
            .assistant-panel {
                width: 100%;
                max-width: 100%;
                right: -105%;
                border-radius: 20px 20px 0 0;
                top: 10%;
                bottom: 0;
            }
            .assistant-panel.open {
                right: 0;
            }
            .settings-overlay {
                border-radius: 20px 20px 0 0;
            }
            .assistant-toggle {
                right: 1rem;
                bottom: 1.2rem;
                width: 48px;
                height: 48px;
                font-size: 1.2rem;
            }
            .search-row {
                padding: 0.4rem 0.4rem 0.4rem 1rem;
            }
            #searchInput {
                font-size: 0.95rem;
            }
            .engine-btn {
                padding: 0.4rem 0.7rem;
                font-size: 0.75rem;
            }
        }
    </style>
</head>
<body>

    <!-- Ambient particles -->
    <div class="particles" id="particlesContainer" aria-hidden="true"></div>

    <!-- Backdrop for assistant panel -->
    <div class="backdrop" id="backdrop"></div>

    <!-- Toast notifications -->
    <div class="toast" id="toast"></div>

    <!-- ==================== MAIN SEARCH INTERFACE ==================== -->
    <main class="main-container">
        <!-- Logo -->
        <div class="logo">
            <div class="logo-icon">🔍</div>
            <div class="logo-text"><span>Nexus</span> Search</div>
        </div>

        <!-- Search Card -->
        <div class="search-card" id="searchCard">
            <!-- Engine selector -->
            <div class="engine-selector" id="engineSelector">
                <button class="engine-btn active" data-engine="google">🌐 Google</button>
                <button class="engine-btn" data-engine="bing">🔷 Bing</button>
                <button class="engine-btn" data-engine="duckduckgo">🦆 DuckDuckGo</button>
                <button class="engine-btn" data-engine="brave">🛡️ Brave</button>
            </div>
            <!-- Search row -->
            <div class="search-row">
                <svg class="search-icon" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2">
                    <circle cx="11" cy="11" r="8"/><path d="M21 21l-4.35-4.35"/>
                </svg>
                <input type="text" id="searchInput" placeholder="Search the web or ask your assistant..." autocomplete="off">
                <button class="search-btn" id="searchBtn" title="Search">→</button>
            </div>
            <p class="shortcut-hint">Press <kbd>/</kbd> to focus search · <kbd>Ctrl+Space</kbd> to toggle assistant</p>
        </div>

        <!-- Quick links -->
        <div class="quick-links">
            <a href="https://github.com" target="_blank" rel="noopener" class="quick-link">GitHub</a>
            <a href="https://news.ycombinator.com" target="_blank" rel="noopener" class="quick-link">Hacker News</a>
            <a href="https://wikipedia.org" target="_blank" rel="noopener" class="quick-link">Wikipedia</a>
            <a href="https://reddit.com" target="_blank" rel="noopener" class="quick-link">Reddit</a>
        </div>
    </main>

    <!-- ==================== ASSISTANT TOGGLE BUTTON ==================== -->
    <button class="assistant-toggle" id="assistantToggle" title="Toggle Assistant">
        💬
        <span class="pulse-dot"></span>
    </button>

    <!-- ==================== ASSISTANT PANEL ==================== -->
    <aside class="assistant-panel" id="assistantPanel">
        <!-- Panel header -->
        <div class="panel-header">
            <div class="panel-header-left">
                <div class="panel-avatar" id="panelAvatar">🤖</div>
                <div>
                    <div class="panel-name" id="panelNameDisplay">Nex</div>
                    <div class="panel-status">● Online</div>
                </div>
            </div>
            <div class="panel-actions">
                <button class="panel-btn" id="settingsBtn" title="Customize Assistant">⚙️</button>
                <button class="panel-btn" id="closePanelBtn" title="Close Panel">✕</button>
            </div>
        </div>

        <!-- Chat area -->
        <div class="chat-area" id="chatArea">
            <div class="chat-msg assistant">
                Hey there! 👋 I'm <strong id="introName">Nex</strong>, your customizable assistant. I'm here to help — try asking me something or tweak my settings with the gear icon above!
                <span class="msg-time">Just now</span>
            </div>
        </div>

        <!-- Chat input -->
        <div class="chat-input-row" id="chatInputRow">
            <input type="text" id="chatInput" placeholder="Chat with your assistant..." autocomplete="off">
            <button id="sendChatBtn">↑</button>
        </div>

        <!-- Settings overlay (inside panel) -->
        <div class="settings-overlay" id="settingsOverlay">
            <div class="settings-header">
                <h3>🎨 Customize Assistant</h3>
                <button class="panel-btn" id="closeSettingsBtn">✕</button>
            </div>
            <div class="settings-body">
                <!-- Name -->
                <div class="setting-group">
                    <label>Assistant Name</label>
                    <input type="text" id="settingName" placeholder="Enter name..." maxlength="20">
                </div>
                <!-- Color theme -->
                <div class="setting-group">
                    <label>Accent Color</label>
                    <div class="color-options" id="colorOptions">
                        <span class="color-dot" data-color="#6c5ce7" style="background:#6c5ce7;" title="Purple"></span>
                        <span class="color-dot" data-color="#3b82f6" style="background:#3b82f6;" title="Blue"></span>
                        <span class="color-dot" data-color="#10b981" style="background:#10b981;" title="Emerald"></span>
                        <span class="color-dot" data-color="#f59e0b" style="background:#f59e0b;" title="Amber"></span>
                        <span class="color-dot" data-color="#ef4444" style="background:#ef4444;" title="Red"></span>
                        <span class="color-dot" data-color="#ec4899" style="background:#ec4899;" title="Pink"></span>
                        <span class="color-dot" data-color="#06b6d4" style="background:#06b6d4;" title="Cyan"></span>
                        <span class="color-dot" data-color="#8b5cf6" style="background:#8b5cf6;" title="Violet"></span>
                    </div>
                </div>
                <!-- Personality -->
                <div class="setting-group">
                    <label>Personality</label>
                    <div class="personality-options" id="personalityOptions">
                        <button class="personality-option" data-personality="friendly">
                            <span class="pers-icon">😊</span> Friendly — Warm and casual
                        </button>
                        <button class="personality-option" data-personality="professional">
                            <span class="pers-icon">💼</span> Professional — Formal and precise
                        </button>
                        <button class="personality-option" data-personality="witty">
                            <span class="pers-icon">😏</span> Witty — Clever and playful
                        </button>
                        <button class="personality-option" data-personality="concise">
                            <span class="pers-icon">⚡</span> Concise — Short and direct
                        </button>
                    </div>
                </div>
                <!-- Reset -->
                <button class="reset-btn" id="resetSettingsBtn">↺ Reset to Defaults</button>
            </div>
        </div>
    </aside>

    <script>
        (function() {
            // ==================== DOM REFS ====================
            const searchInput = document.getElementById('searchInput');
            const searchBtn = document.getElementById('searchBtn');
            const engineSelector = document.getElementById('engineSelector');
            const assistantToggle = document.getElementById('assistantToggle');
            const assistantPanel = document.getElementById('assistantPanel');
            const backdrop = document.getElementById('backdrop');
            const closePanelBtn = document.getElementById('closePanelBtn');
            const settingsBtn = document.getElementById('settingsBtn');
            const settingsOverlay = document.getElementById('settingsOverlay');
            const closeSettingsBtn = document.getElementById('closeSettingsBtn');
            const chatArea = document.getElementById('chatArea');
            const chatInput = document.getElementById('chatInput');
            const sendChatBtn = document.getElementById('sendChatBtn');
            const toast = document.getElementById('toast');
            const panelAvatar = document.getElementById('panelAvatar');
            const panelNameDisplay = document.getElementById('panelNameDisplay');
            const introName = document.getElementById('introName');
            const settingNameInput = document.getElementById('settingName');
            const colorOptionsContainer = document.getElementById('colorOptions');
            const personalityOptionsContainer = document.getElementById('personalityOptions');
            const resetSettingsBtn = document.getElementById('resetSettingsBtn');
            const particlesContainer = document.getElementById('particlesContainer');

            // ==================== DEFAULT SETTINGS ====================
            const DEFAULTS = {
                assistantName: 'Nex',
                accentColor: '#6c5ce7',
                accentRgb: '108, 92, 231',
                personality: 'friendly',
                searchEngine: 'google',
            };

            // ==================== STATE ====================
            let settings = { ...DEFAULTS };
            let isPanelOpen = false;
            let isSettingsOpen = false;
            let chatHistory = [];

            // ==================== LOCAL STORAGE ====================
            function loadSettings() {
                try {
                    const saved = localStorage.getItem('nexus_search_settings');
                    if (saved) {
                        const parsed = JSON.parse(saved);
                        settings = { ...DEFAULTS, ...parsed };
                        // Ensure accentRgb is set
                        if (!settings.accentRgb && settings.accentColor) {
                            settings.accentRgb = hexToRgb(settings.accentColor);
                        }
                    }
                } catch (e) {
                    settings = { ...DEFAULTS };
                }
            }

            function saveSettings() {
                try {
                    localStorage.setItem('nexus_search_settings', JSON.stringify(settings));
                } catch (e) {
                    // Storage full or unavailable
                }
            }

            function hexToRgb(hex) {
                const clean = hex.replace('#', '');
                const r = parseInt(clean.substring(0, 2), 16);
                const g = parseInt(clean.substring(2, 4), 16);
                const b = parseInt(clean.substring(4, 6), 16);
                return `${r}, ${g}, ${b}`;
            }

            // ==================== APPLY SETTINGS TO UI ====================
            function applyAllSettings() {
                const root = document.documentElement;
                root.style.setProperty('--accent', settings.accentColor);
                root.style.setProperty('--accent-light', lightenColor(settings.accentColor, 0.35));
                root.style.setProperty('--accent-glow', `rgba(${settings.accentRgb}, 0.35)`);
                root.style.setProperty('--accent-rgb', settings.accentRgb);
                root.style.setProperty('--assistant-name', `'${settings.assistantName}'`);

                // Update UI elements
                panelNameDisplay.textContent = settings.assistantName;
                if (introName) introName.textContent = settings.assistantName;
                panelAvatar.textContent = getAvatarEmoji(settings.assistantName);
                settingNameInput.value = settings.assistantName;

                // Update color dots selection
                document.querySelectorAll('.color-dot').forEach(dot => {
                    dot.classList.toggle('selected', dot.dataset.color === settings.accentColor);
                });

                // Update personality selection
                document.querySelectorAll('.personality-option').forEach(opt => {
                    opt.classList.toggle('selected', opt.dataset.personality === settings.personality);
                });

                // Update engine buttons
                document.querySelectorAll('.engine-btn').forEach(btn => {
                    btn.classList.toggle('active', btn.dataset.engine === settings.searchEngine);
                });

                // Update assistant toggle button color
                assistantToggle.style.background = settings.accentColor;
                assistantToggle.style.boxShadow = `0 8px 30px rgba(${settings.accentRgb}, 0.45)`;

                // Update settings button if active
                if (isSettingsOpen) {
                    settingsBtn.classList.add('settings-active');
                } else {
                    settingsBtn.classList.remove('settings-active');
                }
            }

            function lightenColor(hex, amount) {
                const clean = hex.replace('#', '');
                const r = Math.min(255, Math.round(parseInt(clean.substring(0, 2), 16) + (255 - parseInt(clean
                    .substring(0, 2), 16)) * amount));
                const g = Math.min(255, Math.round(parseInt(clean.substring(2, 4), 16) + (255 - parseInt(clean
                    .substring(2, 4), 16)) * amount));
                const b = Math.min(255, Math.round(parseInt(clean.substring(4, 6), 16) + (255 - parseInt(clean
                    .substring(4, 6), 16)) * amount));
                return `#${r.toString(16).padStart(2,'0')}${g.toString(16).padStart(2,'0')}${b.toString(16).padStart(2,'0')}`;
            }

            function getAvatarEmoji(name) {
                const map = {
                    'nex': '🤖',
                    'aria': '✨',
                    'nova': '🌟',
                    'sage': '🧠',
                    'luna': '🌙',
                    'echo': '🔮',
                    'zephyr': '💨',
                    'orion': '⭐',
                    'kira': '💎',
                    'atlas': '🗺️',
                };
                const lower = name.toLowerCase().trim();
                return map[lower] || '🤖';
            }

            // ==================== TOAST ====================
            let toastTimeout;

            function showToast(message) {
                clearTimeout(toastTimeout);
                toast.textContent = message;
                toast.classList.add('show');
                toastTimeout = setTimeout(() => {
                    toast.classList.remove('show');
                }, 2200);
            }

            // ==================== PANEL TOGGLE ====================
            function openPanel() {
                isPanelOpen = true;
                assistantPanel.classList.add('open');
                backdrop.classList.add('visible');
                assistantToggle.style.transform = 'scale(0.85)';
                setTimeout(() => {
                    assistantToggle.style.transform = '';
                }, 300);
                if (isSettingsOpen) closeSettings();
            }

            function closePanel() {
                isPanelOpen = false;
                assistantPanel.classList.remove('open');
                backdrop.classList.remove('visible');
                if (isSettingsOpen) closeSettings();
            }

            function togglePanel() {
                if (isPanelOpen) {
                    closePanel();
                } else {
                    openPanel();
                }
            }

            // ==================== SETTINGS TOGGLE ====================
            function openSettings() {
                isSettingsOpen = true;
                settingsOverlay.classList.add('active');
                settingsBtn.classList.add('settings-active');
                settingNameInput.value = settings.assistantName;
                settingNameInput.focus();
            }

            function closeSettings() {
                isSettingsOpen = false;
                settingsOverlay.classList.remove('active');
                settingsBtn.classList.remove('settings-active');
            }

            function toggleSettings() {
                if (isSettingsOpen) {
                    closeSettings();
                } else {
                    openSettings();
                }
            }

            // ==================== SEARCH ====================
            function performSearch(query) {
                if (!query || !query.trim()) return;
                const q = encodeURIComponent(query.trim());
                let url;
                switch (settings.searchEngine) {
                    case 'bing':
                        url = `https://www.bing.com/search?q=${q}`;
                        break;
                    case 'duckduckgo':
                        url = `https://duckduckgo.com/?q=${q}`;
                        break;
                    case 'brave':
                        url = `https://search.brave.com/search?q=${q}`;
                        break;
                    case 'google':
                    default:
                        url = `https://www.google.com/search?q=${q}`;
                        break;
                }
                window.open(url, '_blank', 'noopener');
                // Also add a brief toast
                showToast(`🔍 Searching "${query.trim().substring(0, 40)}${query.trim().length > 40 ? '...' : ''}" on ${getEngineLabel(settings.searchEngine)}`);
                searchInput.value = '';
                searchInput.blur();
            }

            function getEngineLabel(engine) {
                const map = { google: 'Google', bing: 'Bing', duckduckgo: 'DuckDuckGo', brave: 'Brave' };
                return map[engine] || 'Google';
            }

            // ==================== ASSISTANT CHAT ====================
            function addChatMessage(content, role) {
                const msgDiv = document.createElement('div');
                msgDiv.className = `chat-msg ${role}`;
                const now = new Date();
                const timeStr = now.toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' });
                msgDiv.innerHTML = `${content}<span class="msg-time">${timeStr}</span>`;
                chatArea.appendChild(msgDiv);
                chatArea.scrollTop = chatArea.scrollHeight;
                chatHistory.push({ content, role, time: now.toISOString() });
                // Limit history
                if (chatHistory.length > 60) chatHistory.shift();
            }

            function showTypingIndicator() {
                const indicator = document.createElement('div');
                indicator.className = 'typing-indicator';
                indicator.id = 'typingIndicator';
                indicator.innerHTML = '<span></span><span></span><span></span>';
                chatArea.appendChild(indicator);
                chatArea.scrollTop = chatArea.scrollHeight;
            }

            function removeTypingIndicator() {
                const indicator = document.getElementById('typingIndicator');
                if (indicator) indicator.remove();
            }

            function generateAssistantResponse(userMessage) {
                const msg = userMessage.toLowerCase().trim();
                const name = settings.assistantName;
                const personality = settings.personality;

                // Response templates by personality
                const templates = {
                    friendly: {
                        greeting: [
                            `Hey there! 😊 How can I help you today?`,
                            `Hi! So nice to hear from you! What's on your mind?`,
                            `Hello hello! 👋 I'm all ears — what can I do for you?`,
                        ],
                        search: [
                            `Ooh, great question! I'd suggest searching for that — I bet you'll find some awesome results. Want me to help refine your search? 🔍`,
                            `That's an interesting topic! Try using the search bar above with some specific keywords for the best results. 😊`,
                        ],
                        help: [
                            `Of course! I'm here for you. You can ask me questions, use me to brainstorm, or just chat. And don't forget — you can customize me anytime with the gear icon! ✨`,
                            `Happy to help! I can assist with general questions, offer suggestions, or just keep you company. What would you like? 💜`,
                        ],
                        fallback: [
                            `That's neat! Tell me more about it — I'm genuinely curious! 😄`,
                            `I see! Well, I'm always learning. Is there something specific you'd like to explore together? 🌟`,
                            `Interesting thought! While I'm not connected to the live internet, I can still be a helpful sounding board. What else is on your mind? 💭`,
                        ],
                    },
                    professional: {
                        greeting: [
                            `Greetings. How may I assist you today?`,
                            `Hello. I'm ready to help with your inquiries.`,
                            `Good day. What can I help you with?`,
                        ],
                        search: [
                            `That query would benefit from a web search. I recommend using the search bar with precise keywords for optimal results.`,
                            `For that topic, a targeted web search would yield the most accurate information. The search engine above can assist.`,
                        ],
                        help: [
                            `I'm designed to assist with questions, provide information, and offer guidance. You may customize my parameters via the settings gear icon.`,
                            `My capabilities include general knowledge assistance, brainstorming, and task support. How may I be of service?`,
                        ],
                        fallback: [
                            `Noted. Could you elaborate further so I can provide a more precise response?`,
                            `I understand. While my knowledge has limits, I'm here to assist to the best of my ability. What specific information are you seeking?`,
                            `Acknowledged. Please feel free to ask any follow-up questions.`,
                        ],
                    },
                    witty: {
                        greeting: [
                            `Well, well, well... look who's here! 😏 What can I do for you, human?`,
                            `Ah, you've summoned me! I was just practicing my digital stand-up routine. What's up?`,
                            `Hey! I was starting to think you'd forgotten about me. (Kidding! I don't have feelings... or do I?) 😄`,
                        ],
                        search: [
                            `Hmm, that's a thinker! The search bar is your best friend for that one — it's like me, but with access to the entire internet. Show-off. 🔍`,
                            `Great question! I'd answer it, but the internet called and said it wants its knowledge back. Try a search! 😜`,
                        ],
                        help: [
                            `I'm basically a Swiss Army knife, minus the knife... and the Swiss part. But I CAN chat, help brainstorm, and look pretty doing it. Also, I'm highly customizable — hit the gear and make me fabulous! 💅`,
                            `What can I do? Well, I'm great at witty comebacks, decent at advice, and terrible at making coffee. For everything else, there's the settings gear! 🎩`,
                        ],
                        fallback: [
                            `Ooh, intriguing! I'd love to give you a brilliant answer, but my crystal ball is in the shop. Tell me more! 🔮`,
                            `You know, that's the kind of question that keeps me up at night. (I don't sleep, but you get the idea.) Let's dig deeper! 🕵️`,
                            `Fascinating! If I had eyebrows, they'd be raised right now. What else can you share about that? 😄`,
                        ],
                    },
                    concise: {
                        greeting: [`Hey. What do you need?`, `Hi. Go ahead.`, `Hello. Shoot.`],
                        search: [
                            `Try a web search for that.`,
                            `Best searched online. Use the bar above.`,
                        ],
                        help: [
                            `I chat, help, and adapt. Gear icon = customization.`,
                            `Ask me anything. Settings in the gear.`,
                        ],
                        fallback: [
                            `Got it. Next?`,
                            `Noted. What else?`,
                            `OK. Keep going.`,
                        ],
                    },
                };

                const t = templates[personality] || templates.friendly;

                // Determine response category
                let category = 'fallback';
                if (/\b(hi|hello|hey|howdy|greetings|good morning|good evening|yo|sup)\b/i.test(msg)) {
                    category = 'greeting';
                } else if (/\b(search|google|look up|find|query|browse)\b/i.test(msg)) {
                    category = 'search';
                } else if (/\b(help|what can you do|capabilities|features|customize|settings|assist)\b/i.test(msg)) {
                    category = 'help';
                } else if (/\b(thanks|thank you|thx|appreciate)\b/i.test(msg)) {
                    const thanksMap = {
                        friendly: 'You\'re so welcome! 😊💜',
                        professional: 'You\'re welcome. Glad to be of service.',
                        witty: 'No problem! I\'ll send you my invoice. (Kidding! I work for free.) 😄',
                        concise: 'Welcome.',
                    };
                    return thanksMap[personality] || 'You\'re welcome!';
                }

                const options = t[category];
                const response = options[Math.floor(Math.random() * options.length)];
                return response;
            }

            function handleChatSend() {
                const message = chatInput.value.trim();
                if (!message) return;
                addChatMessage(escapeHTML(message), 'user');
                chatInput.value = '';
                showTypingIndicator();

                // Simulate response delay
                const delay = 600 + Math.random() * 1200;
                setTimeout(() => {
                    removeTypingIndicator();
                    const response = generateAssistantResponse(message);
                    addChatMessage(response, 'assistant');
                }, delay);
            }

            function escapeHTML(str) {
                const div = document.createElement('div');
                div.textContent = str;
                return div.innerHTML;
            }

            // ==================== PARTICLES ====================
            function createParticles() {
                particlesContainer.innerHTML = '';
                const count = 25;
                for (let i = 0; i < count; i++) {
                    const particle = document.createElement('div');
                    particle.className = 'particle';
                    const size = Math.random() * 3 + 1.5;
                    particle.style.width = `${size}px`;
                    particle.style.height = `${size}px`;
                    particle.style.left = `${Math.random() * 100}%`;
                    particle.style.animationDuration = `${Math.random() * 10 + 6}s`;
                    particle.style.animationDelay = `${Math.random() * 8}s`;
                    particlesContainer.appendChild(particle);
                }
            }

            // ==================== EVENT LISTENERS ====================
            // Search
            searchBtn.addEventListener('click', () => performSearch(searchInput.value));
            searchInput.addEventListener('keydown', (e) => {
                if (e.key === 'Enter') {
                    performSearch(searchInput.value);
                }
            });

            // Engine selector
            engineSelector.addEventListener('click', (e) => {
                const btn = e.target.closest('.engine-btn');
                if (!btn) return;
                settings.searchEngine = btn.dataset.engine;
                saveSettings();
                applyAllSettings();
                showToast(`Search engine set to ${getEngineLabel(settings.searchEngine)}`);
            });

            // Panel toggle
            assistantToggle.addEventListener('click', togglePanel);
            closePanelBtn.addEventListener('click', closePanel);
            backdrop.addEventListener('click', () => {
                if (isPanelOpen) closePanel();
            });

            // Settings toggle
            settingsBtn.addEventListener('click', toggleSettings);
            closeSettingsBtn.addEventListener('click', closeSettings);

            // Settings inputs
            settingNameInput.addEventListener('input', () => {
                const newName = settingNameInput.value.trim() || DEFAULTS.assistantName;
                settings.assistantName = newName;
                saveSettings();
                applyAllSettings();
            });

            colorOptionsContainer.addEventListener('click', (e) => {
                const dot = e.target.closest('.color-dot');
                if (!dot) return;
                const color = dot.dataset.color;
                settings.accentColor = color;
                settings.accentRgb = hexToRgb(color);
                saveSettings();
                applyAllSettings();
                showToast(`Accent color updated!`);
            });

            personalityOptionsContainer.addEventListener('click', (e) => {
                const opt = e.target.closest('.personality-option');
                if (!opt) return;
                settings.personality = opt.dataset.personality;
                saveSettings();
                applyAllSettings();
                const labels = { friendly: 'Friendly 😊', professional: 'Professional 💼', witty: 'Witty 😏',
                    concise: 'Concise ⚡' };
                showToast(`Personality: ${labels[settings.personality]}`);
                // Add a demo message showing the new personality
                addChatMessage(
                    `*Personality switched to <strong>${labels[settings.personality]}</strong> — here's how I sound now:*<br><br>${generateAssistantResponse('hello')}`,
                    'assistant');
            });

            resetSettingsBtn.addEventListener('click', () => {
                settings = { ...DEFAULTS };
                saveSettings();
                applyAllSettings();
                closeSettings();
                showToast('Settings reset to defaults ✓');
                // Clear chat and show intro
                chatArea.innerHTML = '';
                chatHistory = [];
                const introMsg = `Hey there! 👋 I'm <strong>${settings.assistantName}</strong>, your customizable assistant. I'm here to help — try asking me something or tweak my settings with the gear icon above!`;
                addChatMessage(introMsg, 'assistant');
            });

            // Chat
            sendChatBtn.addEventListener('click', handleChatSend);
            chatInput.addEventListener('keydown', (e) => {
                if (e.key === 'Enter') {
                    handleChatSend();
                }
            });

            // Global keyboard shortcuts
            document.addEventListener('keydown', (e) => {
                // Ctrl+Space or Cmd+Space to toggle assistant
                if ((e.ctrlKey || e.metaKey) && e.code === 'Space') {
                    e.preventDefault();
                    togglePanel();
                    return;
                }
                // "/" to focus search (only if not in an input)
                if (e.key === '/' && document.activeElement !== searchInput && document.activeElement !==
                    chatInput && document.activeElement !== settingNameInput) {
                    e.preventDefault();
                    searchInput.focus();
                    searchInput.select();
                    return;
                }
                // Escape to close panel or settings
                if (e.key === 'Escape') {
                    if (isSettingsOpen) {
                        closeSettings();
                    } else if (isPanelOpen) {
                        closePanel();
                    }
                }
            });

            // Close settings when clicking outside the settings overlay (but inside panel)
            // This is handled by the settings overlay covering the panel

            // ==================== INIT ====================
            function init() {
                loadSettings();
                applyAllSettings();
                createParticles();
                // Set initial chat intro
                chatArea.innerHTML = '';
                chatHistory = [];
                const introMsg =
                    `Hey there! 👋 I'm <strong>${settings.assistantName}</strong>, your customizable assistant. I'm here to help — try asking me something or tweak my settings with the gear icon above!`;
                addChatMessage(introMsg, 'assistant');
                // Focus search on load
                setTimeout(() => {
                    searchInput.focus();
                }, 500);
            }

            init();

            console.log('🚀 Nexus Search Engine ready!');
            console.log('   - Search the web with the main search bar');
            console.log('   - Toggle the assistant with the floating button or Ctrl+Space');
            console.log('   - Customize the assistant with the gear icon in the panel');
            console.log('   - All settings are saved locally');
            console.log('   - Press "/" to quickly focus the search bar');
        })();
    </script>
</body>
</html>
