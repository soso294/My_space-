<!DOCTYPE html>
<html lang="en" dir="ltr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>My Space</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Agbalumo&family=IBM+Plex+Sans+Arabic:wght@400;500;600;700&display=swap" rel="stylesheet" />
  <style>
    :root {
      --bg-espresso: #120604;
      --bg-choco: #210A07;
      --card-burgundy: #3D1210;
      --card-deep: #2A0B09;
      --accent-rose: #7C2B2C;
      --accent-warm: #E5A96A;
      --cream: #F3D5C0;
      --cream-muted: #C9A58E;
      --border-soft: rgba(243, 213, 192, 0.14);
      --font-display: 'Agbalumo', 'IBM Plex Sans Arabic', cursive;
      --font-body: 'IBM Plex Sans Arabic', -apple-system, BlinkMacSystemFont, sans-serif;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      -webkit-tap-highlight-color: transparent;
    }

    body {
      background: var(--bg-espresso);
      color: var(--cream);
      font-family: var(--font-body);
      min-height: 100vh;
      display: flex;
      justify-content: center;
    }

    .app-shell {
      width: 100%;
      max-width: 480px;
      min-height: 100vh;
      background: linear-gradient(180deg, #280B09 0%, #140605 28%, #100403 100%);
      position: relative;
      padding-bottom: 96px;
    }

    /* Splash Screen */
    #splash-screen {
      position: fixed;
      inset: 0;
      z-index: 100;
      background: radial-gradient(circle at 50% 25%, #6B2324 0%, #260908 55%, #110403 100%);
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      gap: 18px;
      transition: opacity 0.45s ease, visibility 0.45s ease;
    }

    #splash-screen.hidden {
      opacity: 0;
      visibility: hidden;
      pointer-events: none;
    }

    .splash-ring {
      width: 150px;
      height: 150px;
      border-radius: 999px;
      border: 1px solid rgba(243, 213, 192, 0.14);
      display: flex;
      align-items: center;
      justify-content: center;
    }

    .splash-box {
      width: 84px;
      height: 84px;
      border-radius: 22px;
      background: #2C0C0A;
      border: 1px solid rgba(243, 213, 192, 0.22);
      display: flex;
      align-items: center;
      justify-content: center;
      font-family: var(--font-display);
      font-size: 40px;
      color: var(--cream);
    }

    .splash-title {
      font-family: var(--font-display);
      font-size: 32px;
      color: var(--cream);
    }

    .splash-btn {
      margin-top: 8px;
      background: var(--accent-rose);
      color: var(--cream);
      border: 1px solid var(--border-soft);
      padding: 10px 22px;
      border-radius: 999px;
      font-family: var(--font-body);
      font-size: 14px;
      cursor: pointer;
    }

    /* Top Header */
    .top-bar {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 20px 20px 10px;
    }

    .brand-title {
      font-family: var(--font-display);
      font-size: 30px;
      color: var(--cream);
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .star-icon {
      font-size: 16px;
      color: var(--cream-muted);
    }

    .icon-circle-btn {
      width: 44px;
      height: 44px;
      border-radius: 999px;
      background: var(--card-burgundy);
      border: 1px solid var(--border-soft);
      color: var(--cream);
      font-size: 19px;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      cursor: pointer;
    }

    .icon-circle-btn:active {
      transform: scale(0.96);
    }

    /* Views */
    .view {
      display: none;
      padding: 8px 18px 16px;
      animation: fadeIn 0.2s ease;
    }

    .view.active {
      display: block;
    }

    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(4px); }
      to { opacity: 1; transform: translateY(0); }
    }

    /* Cards */
    .card {
      background: rgba(58, 16, 14, 0.72);
      border: 1px solid var(--border-soft);
      border-radius: 22px;
      padding: 18px;
      margin-bottom: 16px;
    }

    .streak-card {
      display: flex;
      justify-content: space-between;
      align-items: flex-start;
      gap: 12px;
    }

    .streak-heading {
      font-family: var(--font-display);
      font-size: 24px;
      color: var(--cream);
      display: flex;
      align-items: baseline;
      gap: 8px;
    }

    .streak-sub-tag {
      font-family: var(--font-display);
      font-size: 14px;
      color: var(--cream-muted);
    }

    .muted-text {
      color: var(--cream-muted);
      font-size: 13px;
      margin-top: 4px;
      line-height: 1.5;
    }

    .streak-count-box {
      text-align: right;
      min-width: 68px;
    }

    .streak-num {
      font-family: var(--font-display);
      font-size: 32px;
      line-height: 1;
      color: var(--accent-warm);
    }

    .streak-unit {
      font-size: 13px;
      color: var(--cream-muted);
      margin-top: 2px;
    }

    .week-row {
      display: grid;
      grid-template-columns: repeat(7, 1fr);
      gap: 6px;
      margin-top: 16px;
      text-align: center;
    }

    .day-col {
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 6px;
    }

    .day-circle {
      width: 34px;
      height: 34px;
      border-radius: 999px;
      background: rgba(20, 6, 5, 0.65);
      border: 1px solid var(--border-soft);
      color: var(--cream-muted);
      font-size: 12px;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    .day-circle.done {
      background: var(--accent-warm);
      color: #1A0706;
      border-color: var(--accent-warm);
      font-weight: 700;
    }

    .day-bar {
      width: 2px;
      height: 8px;
      background: rgba(243, 213, 192, 0.25);
      border-radius: 2px;
    }

    /* Section Grid */
    .section-header-row {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin: 6px 2px 12px;
    }

    .section-title-display {
      font-family: var(--font-display);
      font-size: 23
