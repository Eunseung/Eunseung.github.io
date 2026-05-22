# Eunseung.github.io

[배경및필요성_슬라이드 (1).html](https://github.com/user-attachments/files/28139200/_.1.html)

<style>
  * { box-sizing: border-box; margin: 0; padding: 0; }
  .slide {
    background: #fff;
    width: 100%;
    min-height: 520px;
    padding: 24px 28px 28px;
    font-family: 'Apple SD Gothic Neo', 'Noto Sans KR', sans-serif;
    border: 0.5px solid var(--color-border-tertiary);
    border-radius: var(--border-radius-lg);
  }
  .slide-header {
    display: flex;
    align-items: flex-start;
    gap: 12px;
    margin-bottom: 6px;
  }
  .section-icon {
    width: 38px; height: 38px;
    background: linear-gradient(135deg, #4a90d9, #2563c5);
    border-radius: 8px;
    display: flex; align-items: center; justify-content: center;
    color: #fff; font-size: 18px; font-weight: 700;
    flex-shrink: 0; margin-top: 2px;
    font-style: italic;
  }
  .section-meta { flex: 1; }
  .section-label {
    font-size: 11px; color: #888; letter-spacing: 0.04em; margin-bottom: 2px;
  }
  .section-title {
    font-size: 20px; font-weight: 700; color: #1a1a2e; line-height: 1.2;
  }
  .headline {
    font-size: 13px; color: #444;
    margin: 4px 0 16px 50px;
    line-height: 1.6;
  }
  .headline strong { color: #2563c5; font-weight: 700; }
  .cards-row {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 14px;
    margin-bottom: 14px;
  }
  .card {
    border: 1.5px solid #c7d9f0;
    border-radius: 12px;
    overflow: hidden;
    background: #fff;
  }
  .card-header {
    background: linear-gradient(135deg, #3a82d8 0%, #2563c5 100%);
    padding: 10px 14px;
    text-align: center;
    color: #fff;
    font-size: 12.5px;
    font-weight: 600;
    line-height: 1.4;
    min-height: 52px;
    display: flex; align-items: center; justify-content: center;
  }
  .card-body {
    padding: 12px 14px 10px;
  }
  .check-item {
    display: flex; align-items: flex-start; gap: 7px;
    font-size: 11.5px; color: #333;
    margin-bottom: 7px; line-height: 1.5;
  }
  .check-item:last-of-type { margin-bottom: 10px; }
  .check-icon {
    color: #2563c5; font-size: 13px; margin-top: 1px; flex-shrink: 0;
  }
  .tags {
    display: flex; flex-wrap: wrap; gap: 5px; padding-top: 8px;
    border-top: 0.5px solid #e0eaf7;
  }
  .tag {
    background: #e8f0fc; color: #2563c5;
    font-size: 10px; font-weight: 600;
    padding: 3px 8px; border-radius: 20px;
    border: 0.5px solid #b8d0f0;
  }
  .arrows-row {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 14px;
    margin-bottom: 10px;
  }
  .arrow-cell {
    display: flex; justify-content: center;
  }
  .double-chevron {
    color: #2563c5; font-size: 18px; opacity: 0.7;
    display: flex; flex-direction: column; align-items: center; gap: 0;
    line-height: 0.8;
  }
  .summary-row {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 14px;
  }
  .summary-cell {
    text-align: center;
  }
  .summary-line {
    font-size: 11px; color: #555;
    background: #f4f8fd;
    border-radius: 20px;
    padding: 5px 10px;
    margin-bottom: 5px;
    line-height: 1.4;
  }
</style>
<div class="slide">
  <div class="slide-header">
    <div class="section-icon">II</div>
    <div class="section-meta">
      <div class="section-label">사업 이해</div>
      <div class="section-title">배경 및 필요성</div>
    </div>
  </div>
  <div class="headline">
    <strong>베트남 내 한국어 교육 수요 확대</strong>와 디지털 이용 환경 변화에 대응한 홈페이지 개편 필요
  </div>
  <div class="cards-row">
    <div class="card">
      <div class="card-header">한국어 교육 관심 증가에 따른<br>정보 탐색 수요 확대</div>
      <div class="card-body">
        <div class="check-item">
          <span class="check-icon">✓</span>
          <span>베트남, 세계 최초 한국어를 제1외국어 시범교과로 지정 (2021)</span>
        </div>
        <div class="check-item">
          <span class="check-icon">✓</span>
          <span>중남부 한국어 채택교 학교 수 156%, 학생 수 114% 급증</span>
        </div>
        <div class="check-item">
          <span class="check-icon">✓</span>
          <span>학생·학부모·교원의 직관적 정보 탐색을 위한 구조 개편 필요</span>
        </div>
        <div class="tags">
          <span class="tag"># 한국어교육확산</span>
          <span class="tag"># TOPIK</span>
          <span class="tag"># 정보탐색</span>
        </div>
      </div>
    </div>
    <div class="card">
      <div class="card-header">모바일·인터넷 이용 환경에 맞춘<br>반응형 웹 전환 필요</div>
      <div class="card-body">
        <div class="check-item">
          <span class="check-icon">✓</span>
          <span>베트남 인터넷 이용자 8,560만 명, 침투율 84.2%, 5G 커버리지 90% 이상</span>
        </div>
        <div class="check-item">
          <span class="check-icon">✓</span>
          <span>현행 홈페이지는 PC 고정폭 1,400px 설계로 모바일 화면 미최적화</span>
        </div>
        <div class="check-item">
          <span class="check-icon">✓</span>
          <span>반응형 웹 디자인으로 모든 기기에서 동일한 서비스 품질 제공 필요</span>
        </div>
        <div class="tags">
          <span class="tag"># 반응형웹</span>
          <span class="tag"># 모바일최적화</span>
          <span class="tag"># 디지털환경</span>
        </div>
      </div>
    </div>
    <div class="card">
      <div class="card-header">관리 채널 분산에 따른<br>일원화된 운영 체계 필요</div>
      <div class="card-body">
        <div class="check-item">
          <span class="check-icon">✓</span>
          <span>신청·접수 업무가 공식 SNS 등 외부 채널로 비공식 처리</span>
        </div>
        <div class="check-item">
          <span class="check-icon">✓</span>
          <span>현행 홈페이지에 관리자 시스템 부재로 운영 업무 일원화 불가</span>
        </div>
        <div class="check-item">
          <span class="check-icon">✓</span>
          <span>CMS 기반 통합 관리자 시스템으로 콘텐츠·신청·상담 통합 관리 필요</span>
        </div>
        <div class="tags">
          <span class="tag"># CMS관리</span>
          <span class="tag"># 개인정보보호</span>
          <span class="tag"># 통합운영</span>
        </div>
      </div>
    </div>
  </div>
  <div class="arrows-row">
    <div class="arrow-cell"><div class="double-chevron"><span>∨</span><span>∨</span></div></div>
    <div class="arrow-cell"><div class="double-chevron"><span>∨</span><span>∨</span></div></div>
    <div class="arrow-cell"><div class="double-chevron"><span>∨</span><span>∨</span></div></div>
  </div>
  <div class="summary-row">
    <div class="summary-cell">
      <div class="summary-line">공교육 내 한국어 교육 급속 확산</div>
      <div class="summary-line">이용자 중심 정보 탐색 구조 재편 필요</div>
    </div>
    <div class="summary-cell">
      <div class="summary-line">스마트폰 중심 디지털 이용 환경</div>
      <div class="summary-line">모든 기기 동일한 공공서비스 품질 구현</div>
    </div>
    <div class="summary-cell">
      <div class="summary-line">외부 채널 의존 운영의 한계 명확</div>
      <div class="summary-line">통합 CMS 기반 일원화 운영 체계 구축</div>
    </div>
  </div>
</div>
