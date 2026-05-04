<!DOCTYPE html>  
  
<html lang="en">  
<head>  
<meta charset="UTF-8">  
<meta name="viewport" content="width=device-width, initial-scale=1.0">  
<title>Respiratory System – Study Checklist</title>  
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@700;900&family=DM+Sans:wght@300;400;500&display=swap" rel="stylesheet">  
<style>  
  :root {  
    --bg: #f5f0eb;  
    --card: #fffdf9;  
    --ink: #1a1410;  
    --muted: #7a6e64;  
    --accent: #c0392b;  
    --accent2: #2471a3;  
    --tutorial: #1a5276;  
    --lecture: #7b241c;  
    --border: #d9cfc5;  
    --check-border: #bfb5aa;  
    --week-bg: #1a1410;  
    --week-text: #f5f0eb;  
  }  
  
- { box-sizing: border-box; margin: 0; padding: 0; }  
  
body {  
background: var(–bg);  
font-family: ‘DM Sans’, sans-serif;  
color: var(–ink);  
min-height: 100vh;  
padding: 0 0 60px;  
}  
  
header {  
background: var(–week-bg);  
color: var(–week-text);  
padding: 48px 40px 36px;  
position: relative;  
overflow: hidden;  
}  
  
header::before {  
content: ‘🫁’;  
font-size: 160px;  
position: absolute;  
right: -20px;  
top: -20px;  
opacity: 0.07;  
line-height: 1;  
}  
  
header .course-code {  
font-family: ‘DM Sans’, sans-serif;  
font-size: 11px;  
font-weight: 500;  
letter-spacing: 3px;  
text-transform: uppercase;  
color: #c0a890;  
margin-bottom: 10px;  
}  
  
header h1 {  
font-family: ‘Playfair Display’, serif;  
font-size: clamp(28px, 5vw, 52px);  
font-weight: 900;  
line-height: 1.1;  
margin-bottom: 14px;  
}  
  
header .subtitle {  
font-size: 13px;  
color: #a89880;  
font-weight: 300;  
letter-spacing: 0.5px;  
}  
  
.progress-bar-wrap {  
margin-top: 24px;  
background: rgba(255,255,255,0.1);  
border-radius: 2px;  
height: 4px;  
max-width: 400px;  
}  
.progress-bar-fill {  
height: 4px;  
background: var(–accent);  
border-radius: 2px;  
width: 0%;  
transition: width 0.4s ease;  
}  
.progress-label {  
font-size: 12px;  
color: #a89880;  
margin-top: 8px;  
}  
  
.container {  
max-width: 860px;  
margin: 0 auto;  
padding: 0 20px;  
}  
  
.week-block {  
margin-top: 32px;  
}  
  
.week-label {  
display: inline-flex;  
align-items: center;  
gap: 8px;  
background: var(–week-bg);  
color: var(–week-text);  
font-size: 11px;  
font-weight: 500;  
letter-spacing: 2.5px;  
text-transform: uppercase;  
padding: 6px 14px;  
border-radius: 2px;  
margin-bottom: 12px;  
}  
  
.item {  
background: var(–card);  
border: 1px solid var(–border);  
border-radius: 4px;  
padding: 14px 18px;  
margin-bottom: 8px;  
display: grid;  
grid-template-columns: 1fr auto;  
gap: 12px;  
align-items: center;  
transition: box-shadow 0.15s ease;  
}  
  
.item:hover {  
box-shadow: 0 2px 12px rgba(0,0,0,0.07);  
}  
  
.item.done .topic-text {  
text-decoration: line-through;  
color: var(–muted);  
}  
  
.item-left {  
display: flex;  
flex-direction: column;  
gap: 4px;  
}  
  
.item-meta {  
display: flex;  
align-items: center;  
gap: 8px;  
flex-wrap: wrap;  
}  
  
.type-badge {  
font-size: 10px;  
font-weight: 500;  
letter-spacing: 1.5px;  
text-transform: uppercase;  
padding: 2px 7px;  
border-radius: 2px;  
}  
  
.type-L {  
background: #fdecea;  
color: var(–lecture);  
border: 1px solid #f5c6c2;  
}  
  
.type-T {  
background: #eaf2f8;  
color: var(–tutorial);  
border: 1px solid #c2d9ec;  
}  
  
.dept-tag {  
font-size: 10px;  
color: var(–muted);  
font-weight: 400;  
letter-spacing: 0.3px;  
}  
  
.date-tag {  
font-size: 10px;  
color: var(–muted);  
}  
  
.topic-text {  
font-size: 14px;  
font-weight: 400;  
line-height: 1.4;  
color: var(–ink);  
}  
  
.tutor-text {  
font-size: 11px;  
color: var(–muted);  
margin-top: 2px;  
font-style: italic;  
}  
  
.checkboxes {  
display: flex;  
gap: 8px;  
flex-shrink: 0;  
}  
  
.checkbox-wrap {  
display: flex;  
flex-direction: column;  
align-items: center;  
gap: 3px;  
}  
  
.checkbox-wrap span {  
font-size: 9px;  
color: var(–muted);  
letter-spacing: 0.5px;  
text-transform: uppercase;  
font-weight: 500;  
}  
  
.cb {  
width: 22px;  
height: 22px;  
border: 2px solid var(–check-border);  
border-radius: 3px;  
appearance: none;  
-webkit-appearance: none;  
cursor: pointer;  
position: relative;  
background: white;  
transition: all 0.15s ease;  
}  
  
.cb:checked {  
background: var(–ink);  
border-color: var(–ink);  
}  
  
.cb:checked::after {  
content: ‘✓’;  
position: absolute;  
top: 50%;  
left: 50%;  
transform: translate(-50%, -50%);  
color: white;  
font-size: 13px;  
font-weight: 700;  
line-height: 1;  
}  
  
.cb:hover:not(:checked) {  
border-color: var(–ink);  
}  
  
.exam-banner {  
background: var(–accent);  
color: white;  
border-radius: 4px;  
padding: 12px 18px;  
font-size: 13px;  
font-weight: 500;  
margin-bottom: 8px;  
display: flex;  
align-items: center;  
gap: 10px;  
}  
  
.exam-banner .exam-icon { font-size: 18px; }  
  
.legend {  
display: flex;  
gap: 20px;  
padding: 20px 0 4px;  
flex-wrap: wrap;  
}  
  
.legend-item {  
display: flex;  
align-items: center;  
gap: 6px;  
font-size: 12px;  
color: var(–muted);  
}  
  
.legend-dot {  
width: 10px;  
height: 10px;  
border-radius: 2px;  
}  
  
@media (max-width: 600px) {  
header { padding: 32px 20px 24px; }  
.item { grid-template-columns: 1fr; }  
.checkboxes { justify-content: flex-end; }  
}  
</style>  
  
</head>  
<body>  
  
<header>  
  <div class="course-code">MEDI4205 · Sultan Qaboos University · Spring 2026</div>  
  <h1>Respiratory<br>System</h1>  
  <div class="subtitle">Lectures &amp; Tutorials Checklist · Dr. Raya Al Maskari</div>  
  <div class="progress-bar-wrap">  
    <div class="progress-bar-fill" id="progressFill"></div>  
  </div>  
  <div class="progress-label" id="progressLabel">0 of 0 tasks completed</div>  
</header>  
  
<div class="container">  
  
  <div class="legend">  
    <div class="legend-item"><div class="legend-dot" style="background:#fdecea;border:1px solid #f5c6c2"></div> Lecture</div>  
    <div class="legend-item"><div class="legend-dot" style="background:#eaf2f8;border:1px solid #c2d9ec"></div> Tutorial</div>  
  </div>  
  
  <!-- WEEK 1 -->  
  
  <div class="week-block">  
    <div class="week-label">Week 1</div>  
  
```  
<div class="item" data-id="1">  
  <div class="item-left">  
    <div class="item-meta">  
      <span class="type-badge type-L">L1</span>  
      <span class="dept-tag">Anatomy</span>  
      <span class="date-tag">Mon 2.2.26</span>  
    </div>  
    <div class="topic-text">Histology of the lower respiratory tract</div>  
    <div class="tutor-text">Dr. Ruqaiya</div>  
  </div>  
  <div class="checkboxes">  
    <div class="checkbox-wrap"><input type="checkbox" class="cb" onchange="update()"><span>Study</span></div>  
    <div class="checkbox-wrap"><input type="checkbox" class="cb" onchange="update()"><span>Review</span></div>  
  </div>  
</div>  
  
<div class="item" data-id="2">  
  <div class="item-left">  
    <div class="item-meta">  
      <span class="type-badge type-L">L2</span>  
      <span class="dept-tag">Anatomy</span>  
      <span class="date-tag">Tue 3.2.26</span>  
    </div>  
    <div class="topic-text">Embryology of the respiratory system</div>  
    <div class="tutor-text">Dr. Ruqaiya</div>  
  </div>  
  <div class="checkboxes">  
    <div class="checkbox-wrap"><input type="checkbox" class="cb" onchange="update()"><span>Study</span></div>  
    <div class="checkbox-wrap"><input type="checkbox" class="cb" onchange="update()"><span>Review</span></div>  
  </div>  
</div>  
```  
  
  </div>  
  
  <!-- WEEK 2 -->  
  
  <div class="week-block">  
    <div class="week-label">Week 2</div>  
  
```  
<div class="item" data-id="3">  
  <div class="item-left">  
    <div class="item-meta">  
      <span class="type-badge type-L">L3</span>  
      <span class="dept-tag">Physiology</span>  
      <span class="date-tag">Mon 9.2.26</span>  
    </div>  
    <div class="topic-text">Airway and tissue resistance to airflow and the work of breathing</div>  
    <div class="tutor-text">Prof. Mohammed Al Abri</div>  
  </div>  
  <div class="checkboxes">  
    <div class="checkbox-wrap"><input type="checkbox" class="cb" onchange="update()"><span>Study</span></div>  
    <div class="checkbox-wrap"><input type="checkbox" class="cb" onchange="update()"><span>Review</span></div>  
  </div>  
</div>  
  
<div class="item" data-id="4">  
  <div class="item-left">  
    <div class="item-meta">  
      <span class="type-badge type-L">L4</span>  
      <span class="dept-tag">Medicine</span>  
      <span class="date-tag">Tue 10.2.26</span>  
    </div>  
    <div class="topic-text">Clinical approach to the respiratory system</div>  
    <div class="tutor-text">Dr. Sujith</div>  
  </div>  
  <div class="checkboxes">  
    <div class="checkbox-wrap"><input type="checkbox" class="cb" onchange="update()"><span>Study</span></div>  
    <div class="checkbox-wrap"><input type="checkbox" class="cb" onchange="update()"><span>Review</span></div>  
  </div>  
</div>  
```  
  
  </div>  
  
  <!-- WEEK 3 -->  
  
  <div class="week-block">  
    <div class="week-label">Week 3 · Ramadhan</div>  
  
```  
<div class="item" data-id="5">  
  <div class="item-left">  
    <div class="item-meta">  
      <span class="type-badge type-L">L5</span>  
      <span class="dept-tag">Biochemistry</span>  
      <span class="date-tag">Mon 16.2.26</span>  
    </div>  
    <div class="topic-text">Role of respiration in the regulation of blood pH</div>  
    <div class="tutor-text">Dr. Amani Al Khaifi</div>  
  </div>  
  <div class="checkboxes">  
    <div class="checkbox-wrap"><input type="checkbox" class="cb" onchange="update()"><span>Study</span></div>  
    <div class="checkbox-wrap"><input type="checkbox" class="cb" onchange="update()"><span>Review</span></div>  
  </div>  
</div>  
  
<div class="item" data-id="6">  
  <div class="item-left">  
    <div class="item-meta">  
      <span class="type-badge type-L">L6</span>  
      <span class="dept-tag">Biochemistry</span>  
      <span class="date-tag">Tue 17.2.26</span>  
    </div>  
    <div class="topic-text">Hemoglobin carriage of respiratory gases &amp; O₂-Hb dissociation curve</div>  
    <div class="tutor-text">Dr. Amani Al Khaifi</div>  
  </div>  
  <div class="checkboxes">  
    <div class="checkbox-wrap"><input type="checkbox" class="cb" onchange="update()"><span>Study</span></div>  
    <div class="checkbox-wrap"><input type="checkbox" class="cb" onchange="update()"><span>Review</span></div>  
  </div>  
</div>  
  
<div class="item" data-id="7">  
  <div class="item-left">  
    <div class="item-meta">  
      <span class="type-badge type-T">T1</span>  
      <span class="dept-tag">Anatomy</span>  
      <span class="date-tag">Mon–Wed 16–18.2.26</span>  
    </div>  
    <div class="topic-text">Applied Anatomy of respiration</div>  
    <div class="tutor-text">Dr. Ruqaiya</div>  
  </div>  
  <div class="checkboxes">  
    <div class="checkbox-wrap"><input type="checkbox" class="cb" onchange="update()"><span>Study</span></div>  
    <div class="checkbox-wrap"><input type="checkbox" class="cb" onchange="update()"><span>Review</span></div>  
  </div>  
</div>  
```  
  
  </div>  
  
  <!-- WEEK 4 -->  
  
  <div class="week-block">  
    <div class="week-label">Week 4</div>  
  
```  
<div class="item" data-id="8">  
  <div class="item-left">  
    <div class="item-meta">  
      <span class="type-badge type-L">L7</span>  
      <span class="dept-tag">Pul. Medicine</span>  
      <span class="date-tag">Mon 23.2.26</span>  
    </div>  
    <div class="topic-text">Obstructive airway disease I – Asthma: Clinical presentation &amp; pathophysiology</div>  
    <div class="tutor-text">Dr. Nisreen</div>  
  </div>  
  <div class="checkboxes">  
    <div class="checkbox-wrap"><input type="checkbox" class="cb" onchange="update()"><span>Study</span></div>  
    <div class="checkbox-wrap"><input type="checkbox" class="cb" onchange="update()"><span>Review</span></div>  
  </div>  
</div>  
  
<div class="item" data-id="9">  
  <div class="item-left">  
    <div class="item-meta">  
      <span class="type-badge type-L">L8</span>  
      <span class="dept-tag">Pul. Medicine</span>  
      <span class="date-tag">Tue 24.2.26</span>  
    </div>  
    <div class="topic-text">Obstructive airway disease II – COPD: Clinical presentation and pathophysiology</div>  
    <div class="tutor-text">Dr. Saif</div>  
  </div>  
  <div class="checkboxes">  
    <div class="checkbox-wrap"><input type="checkbox" class="cb" onchange="update()"><span>Study</span></div>  
    <div class="checkbox-wrap"><input type="checkbox" class="cb" onchange="update()"><span>Review</span></div>  
  </div>  
</div>  
```  
  
  </div>  
  
  <!-- WEEK 5 -->  
  
  <div class="week-block">  
    <div class="week-label">Week 5</div>  
  
```  
<div class="item" data-id="10">  
  <div class="item-left">  
    <div class="item-meta">  
      <span class="type-badge type-L">L9</span>  
      <span class="dept-tag">Pathology</span>  
      <span class="date-tag">Mon 2.3.26</span>  
    </div>  
    <div class="topic-text">Pathology of obstructive airway diseases: Asthma, COPD and bronchiectasis</div>  
    <div class="tutor-text">Dr. Asmaa Al Shehhi</div>  
  </div>  
  <div class="checkboxes">  
    <div class="checkbox-wrap"><input type="checkbox" class="cb" onchange="update()"><span>Study</span></div>  
    <div class="checkbox-wrap"><input type="checkbox" class="cb" onchange="update()"><span>Review</span></div>  
  </div>  
</div>  
  
<div class="item" data-id="11">  
  <div class="item-left">  
    <div class="item-meta">  
      <span class="type-badge type-L">L10</span>  
      <span class="dept-tag">Pharmacology</span>  
      <span class="date-tag">Tue 3.3.26</span>  
    </div>  
    <div class="topic-text">Drug therapy for cough and asthma – I</div>  
    <div class="tutor-text">Dr. Raya</div>  
  </div>  
  <div class="checkboxes">  
    <div class="checkbox-wrap"><input type="checkbox" class="cb" onchange="update()"><span>Study</span></div>  
    <div class="checkbox-wrap"><input type="checkbox" class="cb" onchange="update()"><span>Review</span></div>  
  </div>  
</div>  
  
<div class="item" data-id="12">  
  <div class="item-left">  
    <div class="item-meta">  
      <span class="type-badge type-T">T2</span>  
      <span class="dept-tag">Physiology</span>  
      <span class="date-tag">Mon–Wed 2–4.3.26</span>  
    </div>  
    <div class="topic-text">Control of respiration</div>  
    <div class="tutor-text">Prof. Mohammed Al Abri</div>  
  </div>  
  <div class="checkboxes">  
    <div class="checkbox-wrap"><input type="checkbox" class="cb" onchange="update()"><span>Study</span></div>  
    <div class="checkbox-wrap"><input type="checkbox" class="cb" onchange="update()"><span>Review</span></div>  
  </div>  
</div>  
```  
  
  </div>  
  
  <!-- WEEK 6 -->  
  
  <div class="week-block">  
    <div class="week-label">Week 6</div>  
  
```  
<div class="item" data-id="13">  
  <div class="item-left">  
    <div class="item-meta">  
      <span class="type-badge type-L">L11</span>  
      <span class="dept-tag">Pharmacology</span>  
      <span class="date-tag">Mon 9.3.26</span>  
    </div>  
    <div class="topic-text">Drug therapy for cough and asthma – II</div>  
    <div class="tutor-text">Dr. Raya</div>  
  </div>  
  <div class="checkboxes">  
    <div class="checkbox-wrap"><input type="checkbox" class="cb" onchange="update()"><span>Study</span></div>  
    <div class="checkbox-wrap"><input type="checkbox" class="cb" onchange="update()"><span>Review</span></div>  
  </div>  
</div>  
  
<div class="item" data-id="14">  
  <div class="item-left">  
    <div class="item-meta">  
      <span class="type-badge type-L">L12</span>  
      <span class="dept-tag">Immunology</span>  
      <span class="date-tag">Tue 10.3.26</span>  
    </div>  
    <div class="topic-text">Protective mechanisms in the lungs</div>  
    <div class="tutor-text">Prof. Ali Al Jabri</div>  
  </div>  
  <div class="checkboxes">  
    <div class="checkbox-wrap"><input type="checkbox" class="cb" onchange="update()"><span>Study</span></div>  
    <div class="checkbox-wrap"><input type="checkbox" class="cb" onchange="update()"><span>Review</span></div>  
  </div>  
</div>  
  
<div class="item" data-id="15">  
  <div class="item-left">  
    <div class="item-meta">  
      <span class="type-badge type-T">T3</span>  
      <span class="dept-tag">Pul. Medicine</span>  
      <span class="date-tag">Mon–Wed 9–11.3.26</span>  
    </div>  
    <div class="topic-text">Asthma</div>  
    <div class="tutor-text">Dr. George</div>  
  </div>  
  <div class="checkboxes">  
    <div class="checkbox-wrap"><input type="checkbox" class="cb" onchange="update()"><span>Study</span></div>  
    <div class="checkbox-wrap"><input type="checkbox" class="cb" onchange="update()"><span>Review</span></div>  
  </div>  
</div>  
```  
  
  </div>  
  
  <!-- WEEK 7 -->  
  
  <div class="week-block">  
    <div class="week-label">Week 7 · End of Ramadhan</div>  
  
```  
<div class="item" data-id="16">  
  <div class="item-left">  
    <div class="item-meta">  
      <span class="type-badge type-L">L13</span>  
      <span class="dept-tag">Microbiology</span>  
      <span class="date-tag">Mon 16.3.26</span>  
    </div>  
    <div class="topic-text">Bacterial Infections of the upper respiratory tract – I</div>  
    <div class="tutor-text">Dr. Meher</div>  
  </div>  
  <div class="checkboxes">  
    <div class="checkbox-wrap"><input type="checkbox" class="cb" onchange="update()"><span>Study</span></div>  
    <div class="checkbox-wrap"><input type="checkbox" class="cb" onchange="update()"><span>Review</span></div>  
  </div>  
</div>  
  
<div class="item" data-id="17">  
  <div class="item-left">  
    <div class="item-meta">  
      <span class="type-badge type-L">L14</span>  
      <span class="dept-tag">Microbiology</span>  
      <span class="date-tag">Tue 17.3.26</span>  
    </div>  
    <div class="topic-text">Bacterial Infections of the upper respiratory tract – II</div>  
    <div class="tutor-text">Dr. Meher</div>  
  </div>  
  <div class="checkboxes">  
    <div class="checkbox-wrap"><input type="checkbox" class="cb" onchange="update()"><span>Study</span></div>  
    <div class="checkbox-wrap"><input type="checkbox" class="cb" onchange="update()"><span>Review</span></div>  
  </div>  
</div>  
  
<div class="item" data-id="18">  
  <div class="item-left">  
    <div class="item-meta">  
      <span class="type-badge type-T">T4</span>  
      <span class="dept-tag">Pul. Medicine</span>  
      <span class="date-tag">Mon–Wed 16–18.3.26</span>  
    </div>  
    <div class="topic-text">Interstitial lung disease</div>  
    <div class="tutor-text">Dr. Jamal</div>  
  </div>  
  <div class="checkboxes">  
    <div class="checkbox-wrap"><input type="checkbox" class="cb" onchange="update()"><span>Study</span></div>  
    <div class="checkbox-wrap"><input type="checkbox" class="cb" onchange="update()"><span>Review</span></div>  
  </div>  
</div>  
```  
  
  </div>  
  
  <!-- WEEK 8 -->  
  
  <div class="week-block">  
    <div class="week-label">Week 8</div>  
  
```  
<div class="item" data-id="19">  
  <div class="item-left">  
    <div class="item-meta">  
      <span class="type-badge type-L">L15</span>  
      <span class="dept-tag">Microbiology</span>  
      <span class="date-tag">Mon 23.3.26</span>  
    </div>  
    <div class="topic-text">Bacterial Infections of the lower respiratory tract</div>  
    <div class="tutor-text">Dr. Meher</div>  
  </div>  
  <div class="checkboxes">  
    <div class="checkbox-wrap"><input type="checkbox" class="cb" onchange="update()"><span>Study</span></div>  
    <div class="checkbox-wrap"><input type="checkbox" class="cb" onchange="update()"><span>Review</span></div>  
  </div>  
</div>  
  
<div class="item" data-id="20">  
  <div class="item-left">  
    <div class="item-meta">  
      <span class="type-badge type-L">L16</span>  
      <span class="dept-tag">Immunology</span>  
      <span class="date-tag">Tue 24.3.26</span>  
    </div>  
    <div class="topic-text">Inflammation and airways hypersensitivity in obstructive airways diseases</div>  
    <div class="tutor-text">Prof. Ali Al Jabri</div>  
  </div>  
  <div class="checkboxes">  
    <div class="checkbox-wrap"><input type="checkbox" class="cb" onchange="update()"><span>Study</span></div>  
    <div class="checkbox-wrap"><input type="checkbox" class="cb" onchange="update()"><span>Review</span></div>  
  </div>  
</div>  
```  
  
  </div>  
  
  <!-- WEEK 9 -->  
  
  <div class="week-block">  
    <div class="week-label">Week 9</div>  
    <div class="exam-banner"><span class="exam-icon">📝</span> In-Course Assessment 1 · Sun 29.3.26 · 09:00</div>  
  
```  
<div class="item" data-id="21">  
  <div class="item-left">  
    <div class="item-meta">  
      <span class="type-badge type-L">L17</span>  
      <span class="dept-tag">Pathology</span>  
      <span class="date-tag">Mon 30.3.26</span>  
    </div>  
    <div class="topic-text">Pneumonias: Pathology and clinical presentation</div>  
    <div class="tutor-text">Dr. Asmaa Al Shehhi</div>  
  </div>  
  <div class="checkboxes">  
    <div class="checkbox-wrap"><input type="checkbox" class="cb" onchange="update()"><span>Study</span></div>  
    <div class="checkbox-wrap"><input type="checkbox" class="cb" onchange="update()"><span>Review</span></div>  
  </div>  
</div>  
  
<div class="item" data-id="22">  
  <div class="item-left">  
    <div class="item-meta">  
      <span class="type-badge type-L">L18</span>  
      <span class="dept-tag">Pharmacology</span>  
      <span class="date-tag">Tue 31.3.26</span>  
    </div>  
    <div class="topic-text">Antibiotic treatment of pneumonia</div>  
    <div class="tutor-text">Dr. Raya</div>  
  </div>  
  <div class="checkboxes">  
    <div class="checkbox-wrap"><input type="checkbox" class="cb" onchange="update()"><span>Study</span></div>  
    <div class="checkbox-wrap"><input type="checkbox" class="cb" onchange="update()"><span>Review</span></div>  
  </div>  
</div>  
  
<div class="item" data-id="23">  
  <div class="item-left">  
    <div class="item-meta">  
      <span class="type-badge type-T">T5</span>  
      <span class="dept-tag">Microbiology</span>  
      <span class="date-tag">Mon–Wed 30.3–1.4.26</span>  
    </div>  
    <div class="topic-text">Microbiology and Pharmacology of Pneumonias</div>  
    <div class="tutor-text">Dr. Meher</div>  
  </div>  
  <div class="checkboxes">  
    <div class="checkbox-wrap"><input type="checkbox" class="cb" onchange="update()"><span>Study</span></div>  
    <div class="checkbox-wrap"><input type="checkbox" class="cb" onchange="update()"><span>Review</span></div>  
  </div>  
</div>  
```  
  
  </div>  
  
  <!-- WEEK 10 -->  
  
  <div class="week-block">  
    <div class="week-label">Week 10</div>  
  
```  
<div class="item" data-id="24">  
  <div class="item-left">  
    <div class="item-meta">  
      <span class="type-badge type-L">L19</span>  
      <span class="dept-tag">Microbiology</span>  
      <span class="date-tag">Mon 6.4.26</span>  
    </div>  
    <div class="topic-text">Pulmonary tuberculosis</div>  
    <div class="tutor-text">Dr. Meher</div>  
  </div>  
  <div class="checkboxes">  
    <div class="checkbox-wrap"><input type="checkbox" class="cb" onchange="update()"><span>Study</span></div>  
    <div class="checkbox-wrap"><input type="checkbox" class="cb" onchange="update()"><span>Review</span></div>  
  </div>  
</div>  
  
<div class="item" data-id="25">  
  <div class="item-left">  
    <div class="item-meta">  
      <span class="type-badge type-L">L20</span>  
      <span class="dept-tag">Pathology</span>  
      <span class="date-tag">Tue 7.4.26</span>  
    </div>  
    <div class="topic-text">Pathology of pulmonary Tuberculosis</div>  
    <div class="tutor-text">Dr. Asmaa Al Shehhi</div>  
  </div>  
  <div class="checkboxes">  
    <div class="checkbox-wrap"><input type="checkbox" class="cb" onchange="update()"><span>Study</span></div>  
    <div class="checkbox-wrap"><input type="checkbox" class="cb" onchange="update()"><span>Review</span></div>  
  </div>  
</div>  
  
<div class="item" data-id="26">  
  <div class="item-left">  
    <div class="item-meta">  
      <span class="type-badge type-T">T6</span>  
      <span class="dept-tag">Physiology</span>  
      <span class="date-tag">Mon–Wed 6–8.4.26</span>  
    </div>  
    <div class="topic-text">Pulmonary circulation &amp; pathophysiology of pulmonary fluid</div>  
    <div class="tutor-text">Prof. Mohammed Al Abri</div>  
  </div>  
  <div class="checkboxes">  
    <div class="checkbox-wrap"><input type="checkbox" class="cb" onchange="update()"><span>Study</span></div>  
    <div class="checkbox-wrap"><input type="checkbox" class="cb" onchange="update()"><span>Review</span></div>  
  </div>  
</div>  
```  
  
  </div>  
  
  <!-- WEEK 11 -->  
  
  <div class="week-block">  
    <div class="week-label">Week 11</div>  
  
```  
<div class="item" data-id="27">  
  <div class="item-left">  
    <div class="item-meta">  
      <span class="type-badge type-L">L21</span>  
      <span class="dept-tag">FAMCO</span>  
      <span class="date-tag">Tue 13.4.26</span>  
    </div>  
    <div class="topic-text">Prevention and control of environmentally-related lung diseases. Asthma and occupational lung diseases</div>  
    <div class="tutor-text">Dr. Yaqoub Al Saidi</div>  
  </div>  
  <div class="checkboxes">  
    <div class="checkbox-wrap"><input type="checkbox" class="cb" onchange="update()"><span>Study</span></div>  
    <div class="checkbox-wrap"><input type="checkbox" class="cb" onchange="update()"><span>Review</span></div>  
  </div>  
</div>  
  
<div class="item" data-id="28">  
  <div class="item-left">  
    <div class="item-meta">  
      <span class="type-badge type-L">L22</span>  
      <span class="dept-tag">Microbiology</span>  
      <span class="date-tag">Tue 14.4.26</span>  
    </div>  
    <div class="topic-text">Viral infections of the respiratory tract – I</div>  
    <div class="tutor-text">Dr. Ahmed S. Abdel Moneim</div>  
  </div>  
  <div class="checkboxes">  
    <div class="checkbox-wrap"><input type="checkbox" class="cb" onchange="update()"><span>Study</span></div>  
    <div class="checkbox-wrap"><input type="checkbox" class="cb" onchange="update()"><span>Review</span></div>  
  </div>  
</div>  
```  
  
  </div>  
  
  <!-- WEEK 12 -->  
  
  <div class="week-block">  
    <div class="week-label">Week 12</div>  
  
```  
<div class="item" data-id="29">  
  <div class="item-left">  
    <div class="item-meta">  
      <span class="type-badge type-L">L23</span>  
      <span class="dept-tag">Microbiology</span>  
      <span class="date-tag">Mon 20.4.26</span>  
    </div>  
    <div class="topic-text">Viral infections of the respiratory tract – II</div>  
    <div class="tutor-text">Dr. Ahmed S. Abdel Moneim</div>  
  </div>  
  <div class="checkboxes">  
    <div class="checkbox-wrap"><input type="checkbox" class="cb" onchange="update()"><span>Study</span></div>  
    <div class="checkbox-wrap"><input type="checkbox" class="cb" onchange="update()"><span>Review</span></div>  
  </div>  
</div>  
  
<div class="item" data-id="30">  
  <div class="item-left">  
    <div class="item-meta">  
      <span class="type-badge type-L">L24</span>  
      <span class="dept-tag">Pharmacology</span>  
      <span class="date-tag">Mon 21.4.26</span>  
    </div>  
    <div class="topic-text">Drug treatment of pulmonary Tuberculosis</div>  
    <div class="tutor-text">Dr. Raya</div>  
  </div>  
  <div class="checkboxes">  
    <div class="checkbox-wrap"><input type="checkbox" class="cb" onchange="update()"><span>Study</span></div>  
    <div class="checkbox-wrap"><input type="checkbox" class="cb" onchange="update()"><span>Review</span></div>  
  </div>  
</div>  
  
<div class="item" data-id="31">  
  <div class="item-left">  
    <div class="item-meta">  
      <span class="type-badge type-T">T7</span>  
      <span class="dept-tag">Physiology</span>  
      <span class="date-tag">Mon–Wed 20–22.4.26</span>  
    </div>  
    <div class="topic-text">Physiology of respiratory gases diffusion and pathophysiology of ventilation/perfusion mismatch</div>  
    <div class="tutor-text">Prof. Mohammed Al Abri</div>  
  </div>  
  <div class="checkboxes">  
    <div class="checkbox-wrap"><input type="checkbox" class="cb" onchange="update()"><span>Study</span></div>  
    <div class="checkbox-wrap"><input type="checkbox" class="cb" onchange="update()"><span>Review</span></div>  
  </div>  
</div>  
```  
  
  </div>  
  
  <!-- WEEK 13 -->  
  
  <div class="week-block">  
    <div class="week-label">Week 13</div>  
  
```  
<div class="item" data-id="32">  
  <div class="item-left">  
    <div class="item-meta">  
      <span class="type-badge type-L">L25</span>  
      <span class="dept-tag">Pathology</span>  
      <span class="date-tag">Mon 27.4.26</span>  
    </div>  
    <div class="topic-text">Pathology of lung neoplasms</div>  
    <div class="tutor-text">Dr. Radiya Al Ajmi</div>  
  </div>  
  <div class="checkboxes">  
    <div class="checkbox-wrap"><input type="checkbox" class="cb" onchange="update()"><span>Study</span></div>  
    <div class="checkbox-wrap"><input type="checkbox" class="cb" onchange="update()"><span>Review</span></div>  
  </div>  
</div>  
  
<div class="item" data-id="33">  
  <div class="item-left">  
    <div class="item-meta">  
      <span class="type-badge type-L">L26</span>  
      <span class="dept-tag">Pathology</span>  
      <span class="date-tag">Tue 28.4.26</span>  
    </div>  
    <div class="topic-text">Diseases of the pleura</div>  
    <div class="tutor-text">Dr. Radiya Al Ajmi</div>  
  </div>  
  <div class="checkboxes">  
    <div class="checkbox-wrap"><input type="checkbox" class="cb" onchange="update()"><span>Study</span></div>  
    <div class="checkbox-wrap"><input type="checkbox" class="cb" onchange="update()"><span>Review</span></div>  
  </div>  
</div>  
```  
  
  </div>  
  
  <!-- WEEK 14 -->  
  
  <div class="week-block">  
    <div class="week-label">Week 14</div>  
    <div class="exam-banner"><span class="exam-icon">🔬</span> OSPE (All practical components) · Sun 3.5.26 · 09:00</div>  
  
```  
<div class="item" data-id="34">  
  <div class="item-left">  
    <div class="item-meta">  
      <span class="type-badge type-L">L27</span>  
      <span class="dept-tag">FAMCO</span>  
      <span class="date-tag">Mon 4.5.26</span>  
    </div>  
    <div class="topic-text">Prevention &amp; control of respiratory diseases including TB</div>  
    <div class="tutor-text">Dr. Sanaa</div>  
  </div>  
  <div class="checkboxes">  
    <div class="checkbox-wrap"><input type="checkbox" class="cb" onchange="update()"><span>Study</span></div>  
    <div class="checkbox-wrap"><input type="checkbox" class="cb" onchange="update()"><span>Review</span></div>  
  </div>  
</div>  
  
<div class="item" data-id="35">  
  <div class="item-left">  
    <div class="item-meta">  
      <span class="type-badge type-L">L28</span>  
      <span class="dept-tag">FAMCO</span>  
      <span class="date-tag">Tue 5.5.26</span>  
    </div>  
    <div class="topic-text">Prevention &amp; control of smoking-related lung diseases: COPD, Cancer</div>  
    <div class="tutor-text">Dr. Sanaa</div>  
  </div>  
  <div class="checkboxes">  
    <div class="checkbox-wrap"><input type="checkbox" class="cb" onchange="update()"><span>Study</span></div>  
    <div class="checkbox-wrap"><input type="checkbox" class="cb" onchange="update()"><span>Review</span></div>  
  </div>  
</div>  
  
<div class="item" data-id="36">  
  <div class="item-left">  
    <div class="item-meta">  
      <span class="type-badge type-T">T8</span>  
      <span class="dept-tag">Pul. Medicine</span>  
      <span class="date-tag">Mon–Wed 4–6.5.26</span>  
    </div>  
    <div class="topic-text">Pleural effusion</div>  
    <div class="tutor-text">Dr. Saifullah</div>  
  </div>  
  <div class="checkboxes">  
    <div class="checkbox-wrap"><input type="checkbox" class="cb" onchange="update()"><span>Study</span></div>  
    <div class="checkbox-wrap"><input type="checkbox" class="cb" onchange="update()"><span>Review</span></div>  
  </div>  
</div>  
```  
  
  </div>  
  
  <!-- WEEK 15 -->  
  
  <div class="week-block">  
    <div class="week-label">Week 15</div>  
  
```  
<div class="item" data-id="37">  
  <div class="item-left">  
    <div class="item-meta">  
      <span class="type-badge type-L">L29</span>  
      <span class="dept-tag">Behavioral Medicine</span>  
      <span class="date-tag">Mon 11.5.26</span>  
    </div>  
    <div class="topic-text">Psychological manifestations and principles of respiratory diseases management</div>  
    <div class="tutor-text">Ms. Maryam Al Wardi</div>  
  </div>  
  <div class="checkboxes">  
    <div class="checkbox-wrap"><input type="checkbox" class="cb" onchange="update()"><span>Study</span></div>  
    <div class="checkbox-wrap"><input type="checkbox" class="cb" onchange="update()"><span>Review</span></div>  
  </div>  
</div>  
```  
  
  </div>  
  
</div>  
  
<script>  
  function update() {  
    const allCbs = document.querySelectorAll('.cb');  
    const total = allCbs.length;  
    const checked = Array.from(allCbs).filter(c => c.checked).length;  
    const pct = total ? Math.round((checked / total) * 100) : 0;  
    document.getElementById('progressFill').style.width = pct + '%';  
    document.getElementById('progressLabel').textContent = checked + ' of ' + total + ' tasks completed (' + pct + '%)';  
  
    document.querySelectorAll('.item').forEach(item => {  
      const boxes = item.querySelectorAll('.cb');  
      item.classList.toggle('done', Array.from(boxes).every(b => b.checked));  
    });  
  }  
  
  update();  
</script>  
  
</body>  
</html>  
