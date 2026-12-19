
<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="theme-color" content="#15233B">
  <title>GStudy - 공부가 실력이 되는 순간</title>
  <meta name="description" content="공부 시간, 출석, 업적을 기록하고 전국 학생들과 함께 성장하는 GStudy">
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      font-family: -apple-system, BlinkMacSystemFont,
        "Segoe UI", "Noto Sans KR", sans-serif;
      background: #f4f6fa;
      color: #15233b;
    }

    a {
      text-decoration: none;
      color: inherit;
    }

    .navbar {
      height: 76px;
      background: #15233b;
      color: white;
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 0 8%;
    }

    .logo {
      font-size: 27px;
      font-weight: 900;
      letter-spacing: -1px;
    }

    .logo span {
      color: #60b7ff;
    }

    .nav-right {
      display: flex;
      align-items: center;
      gap: 25px;
      font-size: 14px;
      color: #d4deed;
    }

    .rank-label {
      background: #254b47;
      color: #8ce2bd;
      padding: 8px 13px;
      border-radius: 20px;
      font-size: 11px;
      font-weight: bold;
    }

    .hero {
      background: linear-gradient(135deg, #15233b, #203c60);
      color: white;
      padding: 85px 8% 100px;
    }

    .hero-content {
      max-width: 1100px;
      margin: auto;
    }

    .eyebrow {
      color: #72c4ff;
      font-size: 13px;
      font-weight: bold;
      letter-spacing: 3px;
      margin-bottom: 22px;
    }

    .hero h1 {
      font-size: clamp(36px, 6vw, 58px);
      line-height: 1.3;
      letter-spacing: -2px;
      margin-bottom: 20px;
    }

    .hero p {
      color: #c3d0e2;
      line-height: 1.8;
      font-size: 16px;
      margin-bottom: 35px;
    }

    .primary-btn {
      display: inline-block;
      background: white;
      color: #15233b;
      padding: 16px 30px;
      border-radius: 10px;
      font-weight: bold;
      transition: 0.2s;
    }

    .primary-btn:hover {
      background: #dceeff;
      transform: translateY(-2px);
    }

    .container {
      max-width: 1100px;
      margin: -45px auto 0;
      padding: 0 22px;
      position: relative;
    }

    .stats {
      background: white;
      border-radius: 18px;
      padding: 30px;
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 20px;
      box-shadow: 0 12px 35px rgba(0,0,0,0.08);
    }

    .stat-item {
      padding: 10px;
    }

    .stat-title {
      color: #8290a3;
      font-size: 13px;
      margin-bottom: 12px;
    }

    .stat-number {
      font-size: 34px;
      font-weight: 900;
      letter-spacing: -1px;
    }

    .gold {
      color: #d49a25;
    }

    .section {
      max-width: 1100px;
      margin: 75px auto;
      padding: 0 22px;
    }

    .section h2 {
      font-size: 25px;
      margin-bottom: 12px;
    }

    .section-desc {
      color: #8490a1;
      font-size: 14px;
      margin-bottom: 28px;
    }

    .menu-grid {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 18px;
    }

    .menu-card {
      background: white;
      padding: 28px 20px;
      border-radius: 15px;
      border: 1px solid #e9edf3;
      transition: 0.2s;
    }

    .menu-card:hover {
      transform: translateY(-5px);
      box-shadow: 0 10px 25px rgba(0,0,0,0.06);
      border-color: #9acfff;
    }

    .menu-icon {
      font-size: 30px;
      margin-bottom: 18px;
    }

    .menu-card h3 {
      font-size: 17px;
      margin-bottom: 9px;
    }

    .menu-card p {
      font-size: 12px;
      color: #8995a6;
      line-height: 1.6;
    }

    .bottom-banner {
      background: #15233b;
      color: white;
      border-radius: 18px;
      padding: 40px 30px;
      text-align: center;
    }

    .bottom-banner h2 {
      margin-bottom: 12px;
    }

    .bottom-banner p {
      color: #bdcbe0;
      font-size: 14px;
      margin-bottom: 25px;
    }

    footer {
      text-align: center;
      padding: 35px 15px;
      color: #8b96a7;
      font-size: 12px;
    }

    @media (max-width: 700px) {
      .navbar {
        padding: 0 20px;
        height: 65px;
      }

      .nav-right {
        gap: 10px;
        font-size: 12px;
      }

      .rank-label {
        display: none;
      }

      .hero {
        padding: 65px 23px 85px;
      }

      .stats {
        padding: 20px;
        gap: 12px;
      }

      .stat-number {
        font-size: 27px;
      }

      .menu-grid {
        grid-template-columns: repeat(2, 1fr);
        gap: 12px;
      }

      .menu-card {
        padding: 22px 15px;
      }

      .section {
        margin: 55px auto;
      }
    }
  </style>
</head>

<body>

  <header class="navbar">
    <a href="#" class="logo">G<span>Study</span></a>

    <div class="nav-right">
      <span class="rank-label">STUDY RANKING</span>
      <a href="#features">서비스 소개</a>
    </div>
  </header>

  <main>
    <section class="hero">
      <div class="hero-content">
        <div class="eyebrow">YOUR STUDY, YOUR RANK</div>

        <h1>공부가 실력이 되는 순간.<br>
          GStudy</h1>

        <p>
          나의 노력이 점수가 되고,<br>
          전국의 학생들과 함께 성장하는 곳.
        </p>

        <a href="#features" class="primary-btn">
          GStudy 시작하기 →
        </a>
      </div>
    </section>

    <div class="container">
      <section class="stats">
        <div class="stat-item">
          <div class="stat-title">나의 학습 점수 (예시)</div>
          <div class="stat-number">1,250 P</div>
        </div>

        <div class="stat-item">
          <div class="stat-title">나의 현재 등급 (예시)</div>
          <div class="stat-number gold">GOLD</div>
        </div>
      </section>
    </div>

    <section class="section" id="features">
      <h2>GStudy 서비스</h2>
      <p class="section-desc">
        나의 공부를 기록하고, 성장을 확인해 보세요.
      </p>

      <div class="menu-grid">

        <a href="#features" class="menu-card">
          <div class="menu-icon">⏱️</div>
          <h3>공부 시간</h3>
          <p>나의 학습 시간을 기록하고 관리해요.</p>
        </a>

        <a href="#features" class="menu-card">
          <div class="menu-icon">📅</div>
          <h3>출석 관리</h3>
          <p>매일 꾸준한 출석으로 점수를 쌓아요.</p>
        </a>

        <a href="#features" class="menu-card">
          <div class="menu-icon">🏆</div>
          <h3>업적 시스템</h3>
          <p>다양한 목표를 달성하고 업적을 획득해요.</p>
        </a>

        <a href="#features" class="menu-card">
          <div class="menu-icon">📊</div>
          <h3>전국 랭킹</h3>
          <p>전국 학생들과 나의 순위를 비교해요.</p>
        </a>

      </div>
    </section>

    <section class="section">
      <div class="bottom-banner">
        <h2>오늘의 공부가 내일의 실력이 됩니다.</h2>
        <p>지금부터 GStudy와 함께 성장해 보세요.</p>
        <a href="#features" class="primary-btn">
          GStudy 둘러보기
        </a>
      </div>
    </section>
  </main>

  <footer>
    <strong>GStudy</strong><br><br>
    Study Hard. Grow Together.<br>
    © 2026 GStudy. All rights reserved.
  </footer>

</body>
</html>
