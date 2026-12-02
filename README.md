
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Digital Economy | Interactive Exam Bank</title>
<style>
:root{
 --bg:#0b1020;--panel:#141c30;--panel2:#1b2740;--text:#eef3ff;
 --muted:#9eacc7;--accent:#7c9cff;--accent2:#a78bfa;
 --green:#35c995;--red:#ff6b7a;--yellow:#f5c66b;--border:#2b3957;
}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--text);font-family:Inter,Arial,sans-serif;line-height:1.55}
button,select{font:inherit}
button{cursor:pointer}
.app{max-width:1150px;margin:auto;padding:22px}
header{display:flex;justify-content:space-between;align-items:center;gap:15px;flex-wrap:wrap;margin-bottom:22px}
.brand{display:flex;gap:12px;align-items:center}
.logo{width:46px;height:46px;border-radius:14px;background:linear-gradient(135deg,#7c9cff,#a78bfa);display:grid;place-items:center;font-size:23px}
h1{font-size:21px;margin:0}
.subtitle{font-size:13px;color:var(--muted)}
.topstats{display:flex;gap:9px;flex-wrap:wrap}
.stat{background:var(--panel);border:1px solid var(--border);padding:9px 13px;border-radius:12px;font-size:13px}
.stat b{color:var(--accent)}
.tabs{display:flex;gap:8px;flex-wrap:wrap;margin-bottom:18px}
.tab,.btn{border:1px solid var(--border);background:var(--panel);color:var(--text);padding:10px 15px;border-radius:11px}
.tab.active,.btn.primary{background:var(--accent);color:#081126;border-color:var(--accent);font-weight:700}
.btn.secondary{background:var(--panel2)}
.btn.danger{border-color:#713d4a;color:#ff9aa5}
.btn:disabled{opacity:.45;cursor:not-allowed}
.panel{background:var(--panel);border:1px solid var(--border);border-radius:17px;padding:20px;margin-bottom:16px}
h2{font-size:19px;margin:0 0 12px}
h3{font-size:15px;margin:0 0 8px}
.muted{color:var(--muted)}
.small{font-size:12px;color:var(--muted)}
.grid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:13px}
.field label{display:block;color:var(--muted);font-size:13px;margin-bottom:6px}
select{width:100%;padding:11px;border:1px solid var(--border);border-radius:10px;background:var(--panel2);color:var(--text)}
.actions{display:flex;gap:9px;flex-wrap:wrap;margin-top:17px}
.cards{display:grid;grid-template-columns:repeat(4,1fr);gap:10px;margin:15px 0}
.metric{background:var(--panel2);border-radius:13px;padding:14px}
.metric strong{display:block;font-size:24px;color:var(--accent)}
.metric span{font-size:12px;color:var(--muted)}
.progress{height:9px;background:#27334d;border-radius:20px;overflow:hidden;margin:9px 0}
.progress>div{height:100%;background:linear-gradient(90deg,var(--accent),var(--accent2));width:0%}
.hidden{display:none!important}
.quiztop{display:flex;justify-content:space-between;gap:10px;flex-wrap:wrap;align-items:center}
.pill{display:inline-block;padding:5px 9px;border-radius:20px;background:#273653;color:#cbd8ff;font-size:11px;margin-right:5px}
.pill.tf{background:#3b3157;color:#e1d2ff}
.pill.hard{background:#56343c;color:#ffc0c8}
.question{font-size:20px;font-weight:700;margin:18px 0}
.options{display:grid;gap:10px}
.option{width:100%;text-align:left;border:1px solid var(--border);background:var(--panel2);color:var(--text);padding:13px 15px;border-radius:12px;display:flex;gap:11px;align-items:center}
.option:hover:not(:disabled){border-color:var(--accent)}
.option .letter{width:27px;height:27px;border-radius:8px;background:#2a3856;display:grid;place-items:center;font-weight:700;flex-shrink:0}
.option.correct{border-color:var(--green);background:#153b35}
.option.wrong{border-color:var(--red);background:#452630}
.option:disabled{cursor:default}
.feedback{padding:14px;border-radius:12px;margin-top:15px}
.feedback.good{background:#153b35;border:1px solid var(--green)}
.feedback.bad{background:#452630;border:1px solid var(--red)}
.source{font-size:12px;color:var(--muted);margin-top:12px}
.quizfooter{display:flex;justify-content:space-between;align-items:center;gap:10px;flex-wrap:wrap;margin-top:18px}
.timer{font-weight:700;color:var(--yellow)}
.topicrow{display:flex;justify-content:space-between;gap:10px;margin:12px 0;font-size:13px}
.mistake{padding:13px 0;border-bottom:1px solid var(--border)}
.mistake:last-child{border:0}
.badges{display:flex;gap:8px;flex-wrap:wrap}
.badge{background:#273653;border:1px solid var(--border);padding:9px 12px;border-radius:12px;font-size:12px}
.badge.locked{opacity:.35}
footer{text-align:center;color:var(--muted);font-size:12px;padding:20px}
@media(max-width:700px){
 .app{padding:13px}.grid{grid-template-columns:1fr}.cards{grid-template-columns:repeat(2,1fr)}
 .question{font-size:18px}.panel{padding:15px}
}
</style>
</head>
<body>
<div class="app">
<header>
 <div class="brand">
  <div class="logo">📚</div>
  <div><h1>Digital Economy Exam Bank</h1><div class="subtitle">Interactive study and exam practice · 4 lectures</div></div>
 </div>
 <div class="topstats">
  <div class="stat">⭐ XP: <b id="headerXP">0</b></div>
  <div class="stat">🔥 Streak: <b id="headerStreak">0</b></div>
 </div>
</header>

<nav class="tabs">
 <button class="tab active" data-page="dashboard">Dashboard</button>
 <button class="tab" data-page="setup">Start Quiz</button>
 <button class="tab" data-page="mistakes">Wrong Answers</button>
 <button class="tab" data-page="achievements">Achievements</button>
</nav>

<section id="dashboard" class="page">
 <div class="panel">
  <h2>Your Study Dashboard</h2>
  <p class="muted">Track your practice across all four Digital Economy lectures.</p>
  <div class="cards">
   <div class="metric"><strong id="totalAnswered">0</strong><span>Questions answered</span></div>
   <div class="metric"><strong id="totalCorrect">0</strong><span>Correct answers</span></div>
   <div class="metric"><strong id="overallAccuracy">0%</strong><span>Overall accuracy</span></div>
   <div class="metric"><strong id="mistakeCount">0</strong><span>Questions to revise</span></div>
  </div>
  <h3>Overall progress</h3>
  <div class="progress"><div id="overallBar"></div></div>
  <div class="small" id="progressText">No questions answered yet.</div>
 </div>
 <div class="panel">
  <h2>Lecture Coverage</h2>
  <div id="lectureProgress"></div>
 </div>
 <div class="panel">
  <h2>Question Bank</h2>
  <div class="cards">
   <div class="metric"><strong id="mcqCount">32</strong><span>Multiple Choice</span></div>
   <div class="metric"><strong id="tfCount">32</strong><span>True / False</span></div>
   <div class="metric"><strong>4</strong><span>Lectures / Chapters</span></div>
   <div class="metric"><strong>2</strong><span>Difficulty levels</span></div>
  </div>
  <p class="small">The bank contains questions from the uploaded lecture files. Each question displays its source filename and page or slide number.</p>
  <button class="btn primary" onclick="showPage('setup')">Start practising →</button>
 </div>
</section>

<section id="setup" class="page hidden">
 <div class="panel">
  <h2>Set Up Your Quiz</h2>
  <p class="muted">Choose what you want to practise. Mixed mode includes both question types.</p>
  <div class="grid">
   <div class="field"><label for="lectureSelect">Lecture / Chapter</label>
    <select id="lectureSelect">
     <option value="all">All lectures</option>
     <option value="L1">Lecture 1 — Information Economy</option>
     <option value="C3">Chapter 3 — Information Products</option>
     <option value="C4">Chapter 4 — Patent Economics</option>
     <option value="L2">Lecture 2 — Knowledge Society</option>
    </select>
   </div>
   <div class="field"><label for="typeSelect">Question Type</label>
    <select id="typeSelect">
     <option value="mixed">Mixed — MCQs + True/False</option>
     <option value="mcq">MCQs only</option>
     <option value="tf">True / False only</option>
    </select>
   </div>
   <div class="field"><label for="difficultySelect">Difficulty</label>
    <select id="difficultySelect">
     <option value="all">Medium + Hard</option>
     <option value="Medium">Medium only</option>
     <option value="Hard">Hard only</option>
    </select>
   </div>
   <div class="field"><label for="modeSelect">Quiz Mode</label>
    <select id="modeSelect">
     <option value="study">Study Mode — no timer</option>
     <option value="exam">Exam Mode — 20-minute timer</option>
    </select>
   </div>
   <div class="field"><label for="countSelect">Number of Questions</label>
    <select id="countSelect">
     <option value="10">10 questions</option>
     <option value="20" selected>20 questions</option>
     <option value="30">30 questions</option>
     <option value="40">40 questions</option>
     <option value="all">All available questions</option>
    </select>
   </div>
   <div class="field"><label for="orderSelect">Question Order</label>
    <select id="orderSelect">
     <option value="random">Random order</option>
     <option value="sequential">Lecture order</option>
    </select>
   </div>
  </div>
  <div class="actions">
   <button class="btn primary" onclick="startQuiz()">Start Quiz</button>
   <button class="btn secondary" onclick="startRetry()">Retry Wrong Answers</button>
  </div>
  <p class="small">Important: In Mixed mode, the app selects both MCQs and True/False questions whenever at least one of each is available and you choose two or more questions.</p>
 </div>
</section>

<section id="quiz" class="page hidden">
 <div class="panel">
  <div class="quiztop">
   <div><span class="pill" id="quizLecture">Lecture</span><span class="pill" id="quizType">MCQ</span><span class="pill" id="quizDifficulty">Medium</span></div>
   <div class="timer" id="timer"></div>
  </div>
  <div class="topicrow"><span id="questionNumber">Question 1 of 20</span><span id="quizScore">Score: 0</span></div>
  <div class="progress"><div id="quizBar"></div></div>
  <div class="question" id="questionText"></div>
  <div class="options" id="options"></div>
  <div id="feedback"></div>
  <div class="source" id="questionSource"></div>
  <div class="quizfooter">
   <button class="btn secondary" onclick="quitQuiz()">Exit Quiz</button>
   <button class="btn primary" id="nextButton" onclick="nextQuestion()" disabled>Next Question →</button>
  </div>
 </div>
</section>

<section id="results" class="page hidden">
 <div class="panel">
  <h2>Quiz Results</h2>
  <div class="cards">
   <div class="metric"><strong id="resultScore">0%</strong><span>Final score</span></div>
   <div class="metric"><strong id="resultCorrect">0/0</strong><span>Correct answers</span></div>
   <div class="metric"><strong id="resultTime">0:00</strong><span>Time used</span></div>
   <div class="metric"><strong id="resultMastery">—</strong><span>Mastery level</span></div>
  </div>
  <div id="resultMessage"></div>
  <div class="actions">
   <button class="btn primary" onclick="startRetry()">Retry Incorrect Questions</button>
   <button class="btn secondary" onclick="showPage('setup')">New Quiz</button>
   <button class="btn secondary" onclick="showPage('dashboard')">Dashboard</button>
  </div>
 </div>
 <div class="panel">
  <h2>Review Your Answers</h2>
  <div id="resultReview"></div>
 </div>
</section>

<section id="mistakes" class="page hidden">
 <div class="panel">
  <h2>Wrong Answers Revision</h2>
  <p class="muted">Your incorrect answers are saved here for revision.</p>
  <div id="mistakeList"></div>
  <div class="actions">
   <button class="btn primary" onclick="startRetry()">Retry All Wrong Answers</button>
   <button class="btn danger" onclick="clearMistakes()">Clear Wrong Answers</button>
  </div>
 </div>
</section>

<section id="achievements" class="page hidden">
 <div class="panel">
  <h2>Your Achievements</h2>
  <p class="muted">Earn achievements by practising and improving your accuracy.</p>
  <div class="badges" id="badgeList"></div>
 </div>
</section>

<footer>Digital Economy Study Project · Use your lecture slides as the main revision source.</footer>
</div>

<script>
const BANK = [];
function add(id,lecture,topic,type,difficulty,q,opts,answer,why,file,ref){
 BANK.push({id,lecture,topic,type,difficulty,q,opts,answer,why,file,ref});
}
const T="True",F="False";

/* =====================================================
   LECTURE 1 — INFORMATION ECONOMY
   Source: lecture1-information-economy-20slides.pdf
   ===================================================== */
const L1="Lecture 1 — Information Economy";
const P1="lecture1-information-economy-20slides.pdf";
add("l1m1",L1,"Information Economy","MCQ","Medium","What is the main focus of the Information Economy?",["Only the production of physical goods","Knowledge creation, processing and distribution","Only agricultural activities","The elimination of all services"],1,"The lecture defines the Information Economy through the growing importance of information activities and the information industry.",P1,"Page 4");
add("l1m2",L1,"Economic Foundations","MCQ","Hard","Which assumption is associated with neoclassical theory as described in the lecture?",["Markets always have imperfect information","Information is costly and inaccessible","Market participants have complete information","Information is always privately owned"],2,"The lecture says neoclassical theory assumes complete information, perfect price information and frictionless access.",P1,"Page 3");
add("l1m3",L1,"Terminology","MCQ","Medium","Which term describes economic activity resulting from hyper-connected digital links?",["Traditional economy","Digital economy","Primary sector","Industrial economy"],1,"The lecture describes the Digital Economy as economic activity resulting from hyper-connected digital links.",P1,"Page 5");
add("l1m4",L1,"Perspectives","MCQ","Hard","The symbolic view of the Information Economy mainly operates at which level?",["Individual product level","Macro level","Factory level only","Retail level only"],1,"The symbolic view describes broad economic and social transformation at the macro level.",P1,"Page 6");
add("l1m5",L1,"Old vs New Economy","MCQ","Medium","What is the main source of wealth in the New Economy comparison?",["Natural resources","Physical machinery only","Knowledge","Agricultural land"],2,"The lecture's comparison identifies knowledge as the wealth source in the New Economy.",P1,"Page 8");
add("l1m6",L1,"ICT Infrastructure","MCQ","Medium","Which ICT pillar includes remote servers, storage and processing?",["Hardware","Cloud computing","Data","Digital transactions"],1,"Cloud computing provides remote servers, storage and processing.",P1,"Page 11");
add("l1m7",L1,"Economic Sectors","MCQ","Medium","Which traditional sector includes education, research and specialized information?",["Primary","Secondary","Tertiary","Quaternary"],3,"The quaternary sector includes intellectual activities such as education and research.",P1,"Page 12");
add("l1m8",L1,"Digital Economy Classification","MCQ","Hard","Which of the following is one of the four core activities in the Digital Economy classification?",["Mining","Digital services","Forestry","Factory assembly"],1,"The four activities are resources (data), infrastructure, digital services, and customers/end users.",P1,"Page 13");

add("l1t1",L1,"Economic Foundations","TF","Medium","Neoclassical theory assumes that information is complete and universally accessible.",null,true,"This is the assumption described in the lecture. Real markets may instead have information gaps.",P1,"Page 3");
add("l1t2",L1,"Information Economy","TF","Medium","Information Economics is a branch of macroeconomics.",null,false,"The lecture defines Information Economics as a branch of microeconomic theory.",P1,"Page 4");
add("l1t3",L1,"Perspectives","TF","Hard","The sectoral view treats the Information Economy as a distinct revenue-generating business sector.",null,true,"The sectoral view focuses on the Information Economy sector and its value-adding structure.",P1,"Page 6");
add("l1t4",L1,"Old vs New Economy","TF","Medium","The Old Economy is described as knowledge-based and driven mainly by IT networks.",null,false,"The Old Economy is production-based and focused on industrial manufacturing. The New Economy is knowledge-based.",P1,"Pages 7–8");
add("l1t5",L1,"Information Flow","TF","Medium","Electronic fund transfers are an example of digital information flow.",null,true,"The lecture lists electronic fund transfers and digital currency as New Economy digital flows.",P1,"Page 9");
add("l1t6",L1,"ICT Infrastructure","TF","Hard","Hardware includes broadband, fiber and wireless connectivity.",null,false,"Those are examples of Internet access. Hardware includes computers, servers and mobile devices.",P1,"Page 11");
add("l1t7",L1,"Economic Sectors","TF","Medium","The tertiary sector supplies services such as retail, financial services and transportation.",null,true,"These are the examples given for the tertiary sector.",P1,"Page 12");
add("l1t8",L1,"Digital Transformation","TF","Hard","In a connected economy, digital ordering can be combined with physical delivery.",null,true,"The lecture describes this combination as the interim connected-economy stage.",P1,"Page 14");

/* =====================================================
   CHAPTER 3 — ECONOMIC ASPECTS OF INFORMATION PRODUCTS
   Source: chapter_3-v2.pptx
   ===================================================== */
const C3="Chapter 3 — Economic Aspects of Information Products";
const P3="chapter_3-v2.pptx";
add("c3m1",C3,"Definition","MCQ","Medium","According to the chapter, where does the utility of an information product mainly come from?",["The physical carrier only","Its unique arrangement of symbols","The weight of the product","The factory location"],1,"The symbol utility principle says that an information product provides utility through its unique arrangement of symbols.",P3,"Slide 3");
add("c3m2",C3,"Information Product Categories","MCQ","Medium","Which of these is an example of an information product category mentioned in the chapter?",["Computer software","Raw wheat","A steel beam","Fresh vegetables"],0,"Computer software is one of the digital goods and software examples in the chapter's taxonomy.",P3,"Slide 4");
add("c3m3",C3,"Product Characteristics","MCQ","Hard","Why must information products use a transmission medium?",["Symbols cannot be transmitted in a void","The medium creates all the information's value","The medium prevents copying completely","Information products are always physical goods"],0,"The chapter explains that information products must be traded or transmitted through a material carrier or medium.",P3,"Slide 5");
add("c3m4",C3,"Fixed Costs","MCQ","Medium","Which cost is usually high when creating the first unit of an information product?",["Marginal copying cost","Upfront creation and development cost","Cost of each additional download","Retail delivery cost only"],1,"The first unit can require substantial R&D, coding or production investment.",P3,"Slide 6");
add("c3m5",C3,"Intellectual Property","MCQ","Hard","What is the economic role of IPR protection in the chapter?",["To remove all competition permanently","To grant temporary exclusive rights to creators","To make information impossible to copy","To eliminate creation costs"],1,"Intellectual property rights give creators temporary exclusive rights to help address weak incentives to create.",P3,"Slide 7");
add("c3m6",C3,"Returns to Scale","MCQ","Medium","Under constant returns to scale, a 10% increase in inputs produces what change in output?",["5% increase","10% increase","20% increase","No change"],1,"Constant returns means output changes in the same proportion as inputs.",P3,"Slide 8");
add("c3m7",C3,"Public and Private Goods","MCQ","Hard","A good that is non-rival but can be restricted through a paywall is best described as a:",["Pure private good","Club good","Common-pool resource","Rival public good"],1,"Club goods are non-rival in consumption but excludable through mechanisms such as paywalls or licenses.",P3,"Slide 13");
add("c3m8",C3,"Market Policy","MCQ","Hard","What is the chapter's broad policy conclusion about many information products?",["They are always pure public goods","They are always ordinary private goods","They often behave as hybrid quasi-public or club goods","They cannot be sold in markets"],2,"The chapter's synthesis describes many information products as hybrid quasi-public or club goods.",P3,"Slide 15");

add("c3t1",C3,"Definition","TF","Medium","An information product's utility comes from its symbols, not simply from the physical carrier.",null,true,"The chapter separates the symbolic content from the material medium used to transmit it.",P3,"Slide 3");
add("c3t2",C3,"Product Characteristics","TF","Medium","Information products can be bought and sold without any transmission medium.",null,false,"The chapter says they must be traded through a material carrier or transmission medium.",P3,"Slide 5");
add("c3t3",C3,"Fixed Costs","TF","Hard","The chapter identifies high upfront creation costs as one reason free markets may fail to provide enough information products.",null,true,"Large creation costs and easy copying can weaken the incentive to invest in creating new products.",P3,"Slide 6");
add("c3t4",C3,"Intellectual Property","TF","Medium","TRIPS is discussed in connection with intellectual property rights protection.",null,true,"The chapter connects statutory IPR protection with the TRIPS Agreement.",P3,"Slide 7");
add("c3t5",C3,"Returns to Scale","TF","Medium","Under constant returns to scale, a 10% increase in inputs produces a 20% increase in output.",null,false,"Constant returns means a 10% input increase produces a 10% output increase.",P3,"Slide 8");
add("c3t6",C3,"Information Products","TF","Hard","Information products may have very low marginal costs for producing additional copies.",null,true,"The chapter contrasts high initial creation costs with very low costs of additional reproduction.",P3,"Slides 6, 9");
add("c3t7",C3,"Public and Private Goods","TF","Medium","A rivalrous good is one where one person's consumption reduces what is available to others.",null,true,"That is the definition of rivalry used in the chapter.",P3,"Slide 12");
add("c3t8",C3,"Public and Private Goods","TF","Hard","A paywall or encryption can make a non-rival information product excludable.",null,true,"The chapter explains that access controls can create excludability, making information behave like a club good.",P3,"Slide 13");

/* =====================================================
   CHAPTER 4 — CLASSICAL ANALYSIS OF PATENT ECONOMICS
   Source: chapter_4_lecture_1.pptx
   ===================================================== */
const C4="Chapter 4 — Classical Analysis of Patent Economics";
const P4="chapter_4_lecture_1.pptx";
add("c4m1",C4,"Patent Rights","MCQ","Medium","What economic problem are patent rights designed to address?",["Excessive consumer demand","Underinvestment in research and development","A shortage of physical land","High transportation costs"],1,"Patent rights provide an incentive remedy for the problem of insufficient investment in R&D.",P4,"Slide 3");
add("c4m2",C4,"Monopoly Theory","MCQ","Hard","In the chapter's monopoly model, which relationship is assumed for long-run costs?",["C = MC = AC","MC is always zero","AC is greater than price","C changes with every unit"],0,"The model assumes constant returns to scale, with cost, marginal cost and average cost equal.",P4,"Slide 4");
add("c4m3",C4,"Patent Monopoly","MCQ","Medium","Under patent monopoly, the price is represented as:",["Equal to zero","Greater than marginal cost","Always below marginal cost","Equal to average consumer income"],1,"The patent monopoly model has monopoly price P0 above cost C.",P4,"Slides 4–5");
add("c4m4",C4,"Surplus Analysis","MCQ","Medium","What does consumer surplus represent?",["The firm's total production cost","The difference between willingness to pay and the price paid","The government's tax revenue","The cost of patent registration"],1,"Consumer surplus is the difference between the maximum willingness to pay and the market price.",P4,"Slide 6");
add("c4m5",C4,"Deadweight Loss","MCQ","Hard","What does area W represent in the patent monopoly diagram?",["Total consumer income","Deadweight loss or social waste","The patent holder's full revenue","Research expenditure"],1,"Area W represents social surplus lost because monopoly pricing restricts output.",P4,"Slide 7");
add("c4m6",C4,"Second-Best Policy","MCQ","Hard","Why does the lecture describe patent protection as a second-best solution?",["It creates no market distortion","Monopoly waste is accepted to avoid a situation with zero invention","It removes the need for R&D","It guarantees perfect competition"],1,"The lecture argues that some monopoly waste may be preferable to a no-patent situation where copying removes incentives to invent.",P4,"Slide 8");
add("c4m7",C4,"Optimal Patent Term","MCQ","Medium","At what point is the optimal patent term identified in the marginal analysis?",["When MB = MC","When price = zero","When monopoly profit is highest","When output is zero"],0,"The optimal term is at the intersection where marginal benefit equals marginal cost.",P4,"Slides 10–11");
add("c4m8",C4,"Other Forms of IP","MCQ","Medium","Which intellectual property protection is granted automatically when a qualifying work is created, according to the lecture?",["Patent","Copyright","Trade secret","Trademark registration"],1,"The lecture explains that copyright protection is automatic at the moment of creation.",P4,"Slide 12");

add("c4t1",C4,"Patent Rights","TF","Medium","The lecture presents patents as a way to encourage investment in research and development.",null,true,"Patent rights provide temporary exclusive rights intended to address underinvestment in R&D.",P4,"Slide 3");
add("c4t2",C4,"Monopoly Theory","TF","Hard","The patent monopoly model assumes that long-run average cost is constant and equal to marginal cost.",null,true,"The model states C = MC = AC under constant returns to scale.",P4,"Slide 4");
add("c4t3",C4,"Surplus Analysis","TF","Medium","Producer surplus or profit is represented by area B in the lecture's diagram.",null,true,"The lecture identifies consumer surplus as A and producer surplus/profit as B.",P4,"Slide 6");
add("c4t4",C4,"Deadweight Loss","TF","Medium","Deadweight loss is created because monopoly pricing restricts output compared with the competitive outcome.",null,true,"The reduction in output creates a loss in total social surplus, represented by area W.",P4,"Slide 7");
add("c4t5",C4,"Second-Best Policy","TF","Hard","The lecture argues that a no-patent scenario can lead to zero invention because competitors may copy instantly.",null,true,"The no-patent counterfactual in the lecture explains that copying can remove the incentive to invest in invention.",P4,"Slide 8");
add("c4t6",C4,"Optimal Patent Term","TF","Medium","A patent term that is too short may fail to provide enough incentive for some inventions.",null,true,"The lecture describes the trade-off between encouraging invention and the social cost of monopoly.",P4,"Slide 9");
add("c4t7",C4,"Optimal Patent Term","TF","Hard","The marginal benefit curve slopes upward because longer patent terms always create more valuable inventions.",null,false,"The lecture says MB slopes downward because longer terms bring increasingly marginal, less profitable inventions.",P4,"Slide 10");
add("c4t8",C4,"Other Forms of IP","TF","Medium","A trade secret can remain protected as long as secrecy is maintained.",null,true,"The lecture explains that trade secrets have no fixed statutory expiration while secrecy is maintained.",P4,"Slide 13");

/* =====================================================
   LECTURE 2 — ECONOMIC FUNDAMENTALS OF KNOWLEDGE SOCIETY
   Source: lec2.pptx
   ===================================================== */
const L2="Lecture 2 — Economic Fundamentals of the Knowledge Society";
const P2="lec2.pptx";
add("l2m1",L2,"Knowledge Production","MCQ","Medium","What is described as a major driver of modern economic growth?",["Slower knowledge production","Accelerating creation of new knowledge","A return to paper-only systems","Reduced innovation"],1,"The lecture identifies the accelerating speed of knowledge creation as a root driver of the modern economy.",P2,"Slide 3");
add("l2m2",L2,"Intangible Capital","MCQ","Hard","According to the lecture, when did intangible capital's macroeconomic value surpass tangible physical assets?",["1950s","Late 1960s","1990s","After 2010"],1,"The lecture identifies the late 1960s as the historical turning point.",P2,"Slide 4");
add("l2m3",L2,"ICT Breakthroughs","MCQ","Medium","Which is one of the three ICT-enabled developments discussed in the lecture?",["Remote access to information","Eliminating all communication","Ending distance education","Removing digital storage"],0,"The lecture discusses remote access, digitizable asset transmission and interactive tele-education.",P2,"Slide 5");
add("l2m4",L2,"Data and Information","MCQ","Medium","What is data?",["A wise future decision","Unprocessed facts, numbers and figures","A combination of experience and expert values","A fully interpreted recommendation"],1,"Data is raw, unprocessed facts without interpretation or context.",P2,"Slide 6");
add("l2m5",L2,"DIKW Hierarchy","MCQ","Medium","Which DIKW level applies knowledge to make wise, forward-looking decisions?",["Data","Information","Knowledge","Wisdom"],3,"Wisdom is the application of knowledge to make decisions for future or new situations.",P2,"Slide 7");
add("l2m6",L2,"Codification","MCQ","Hard","What does codification do to tacit knowledge?",["Makes it impossible to share","Expresses it in formal symbolic language that can be recorded","Turns it into physical machinery","Removes the need for learning"],1,"Codification expresses internal knowledge in formal language and records it on physical or digital media.",P2,"Slide 8");
add("l2m7",L2,"Knowledge Communities","MCQ","Medium","Which group is described as a driver of economic change?",["Knowledge communities","Only isolated individuals","Only factory owners","Unconnected consumers"],0,"Knowledge communities bring experts and practitioners together for shared problem-solving and knowledge creation.",P2,"Slide 10");
add("l2m8",L2,"Knowledge Challenges","MCQ","Hard","What is one response to the digital divide described in the lecture?",["Reducing Internet access","Universal access to high-speed Internet","Restricting public knowledge","Ending telecommunications"],1,"The lecture identifies universal technical access to high-speed Internet as important for overcoming the digital gap.",P2,"Slide 11");

add("l2t1",L2,"Knowledge Production","TF","Medium","The lecture says innovation is now a routine and primary business function, not only an occasional event.",null,true,"The lecture describes innovation as having become a primary routine business function.",P2,"Slide 4");
add("l2t2",L2,"Intangible Capital","TF","Medium","Intangible capital includes investment in higher education, professional training and scientific R&D.",null,true,"These are listed as investments in knowledge production and diffusion.",P2,"Slide 4");
add("l2t3",L2,"ICT Breakthroughs","TF","Hard","The lecture says digital distribution of digitizable assets always requires physical delivery.",null,false,"Text, music, audio, images and software can be distributed electronically over digital networks.",P2,"Slide 5");
add("l2t4",L2,"Data and Information","TF","Medium","Information is data that has been given context and purpose.",null,true,"The lecture distinguishes information from raw data by its context and meaningful use.",P2,"Slide 6");
add("l2t5",L2,"DIKW Hierarchy","TF","Medium","The DIKW hierarchy places wisdom below data.",null,false,"The sequence is Data, Information, Knowledge and Wisdom.",P2,"Slide 7");
add("l2t6",L2,"Codification","TF","Hard","Codification can make knowledge less dependent on the physical presence and memory of its original creator.",null,true,"Recording knowledge in symbolic form allows it to be stored, communicated and reused.",P2,"Slide 8");
add("l2t7",L2,"Digital Divide","TF","Medium","The lecture says access to knowledge bases is equal across all social groups and countries.",null,false,"The lecture describes persistent disparities between social groups and between developing and developed nations.",P2,"Slide 11");
add("l2t8",L2,"Trust and Authenticity","TF","Hard","Digital signatures, watermarking and credentialing are mentioned as ways to support verification and trust.",null,true,"The lecture identifies these tools as institutional responses to authenticity and verification challenges.",P2,"Slide 13");

/* =====================================================
   APPLICATION STATE AND LOGIC
   ===================================================== */
const $=id=>document.getElementById(id);
const STORE="digitalEconomyExamBank_v2";
let saved={answered:{},mistakes:[],xp:0,streak:0,bestStreak:0,quizzes:0};
try{saved={...saved,...JSON.parse(localStorage.getItem(STORE)||"{}")}}catch(e){}
let quiz=[],index=0,answers=[],quizStart=0,timerInterval=null,timeLeft=1200,mode="study",quizFinished=false;
let currentWrongOnly=false;

function persist(){localStorage.setItem(STORE,JSON.stringify(saved));updateDashboard()}
function showPage(page){
 document.querySelectorAll(".page").forEach(p=>p.classList.add("hidden"));
 $(page).classList.remove("hidden");
 document.querySelectorAll(".tab").forEach(t=>t.classList.toggle("active",t.dataset.page===page));
 if(page==="dashboard")updateDashboard();
 if(page==="mistakes")renderMistakes();
 if(page==="achievements")renderBadges();
}
document.querySelectorAll(".tab").forEach(t=>t.addEventListener("click",()=>showPage(t.dataset.page)));

function shuffle(a){let b=[...a];for(let i=b.length-1;i>0;i--){let j=Math.floor(Math.random()*(i+1));[b[i],b[j]]=[b[j],b[i]]}return b}
function lectureName(code){return ({L1:"Lecture 1",C3:"Chapter 3",C4:"Chapter 4",L2:"Lecture 2"})[code]||"All lectures"}
function questionPool(){
 let l=$("lectureSelect").value,t=$("typeSelect").value,d=$("difficultySelect").value;
 return BANK.filter(q=>(l==="all"||q.id.startsWith(l.toLowerCase()))&&(t==="mixed"||(t==="mcq"&&q.type==="MCQ")||(t==="tf"&&q.type==="TF"))&&(d==="all"||q.difficulty===d));
}
function balancedSelection(pool,count){
 if($("typeSelect").value!=="mixed"||count<2)return shuffle(pool).slice(0,count);
 const mcq=shuffle(pool.filter(q=>q.type==="MCQ"));
 const tf=shuffle(pool.filter(q=>q.type==="TF"));
 if(!mcq.length||!tf.length)return shuffle(pool).slice(0,count);
 let nTF=Math.max(1,Math.floor(count/2));
 let nMCQ=count-nTF;
 if(nMCQ>mcq.length){nTF+=nMCQ-mcq.length;nMCQ=mcq.length}
 if(nTF>tf.length){nMCQ+=nTF-tf.length;nTF=tf.length}
 return shuffle([...mcq.slice(0,nMCQ),...tf.slice(0,nTF)]);
}
function startQuiz(){
 let pool=questionPool();
 if(!pool.length){alert("No questions match these filters. Please change your selection.");return}
 let wanted=$("countSelect").value==="all"?pool.length:Number($("countSelect").value);
 let count=Math.min(wanted,pool.length);
 quiz=balancedSelection(pool,count);
 if($("orderSelect").value==="sequential")quiz.sort((a,b)=>BANK.indexOf(a)-BANK.indexOf(b));
 beginQuiz(false);
}
function startRetry(){
 let ids=new Set(saved.mistakes);
 let pool=BANK.filter(q=>ids.has(q.id));
 if(!pool.length){alert("You have no saved wrong answers. Great work!");return}
 quiz=shuffle(pool);
 beginQuiz(true);
}
function beginQuiz(retry){
 currentWrongOnly=retry;index=0;answers=[];quizFinished=false;
 mode=retry?"study":$("modeSelect").value;
 quizStart=Date.now();timeLeft=1200;
 clearInterval(timerInterval);
 if(mode==="exam"){
  timerInterval=setInterval(()=>{
   timeLeft--;
   $("timer").textContent="⏱ "+formatTime(timeLeft);
   if(timeLeft<=0){clearInterval(timerInterval);finishQuiz(true)}
  },1000);
 }
 showPage("quiz");renderQuestion();
}
function formatTime(s){s=Math.max(0,s);return Math.floor(s/60)+":"+String(s%60).padStart(2,"0")}
function renderQuestion(){
 let q=quiz[index],chosen=answers[index];
 $("quizLecture").textContent=q.lecture;
 $("quizType").textContent=q.type==="TF"?"TRUE / FALSE":"MULTIPLE CHOICE";
 $("quizType").className="pill"+(q.type==="TF"?" tf":"");
 $("quizDifficulty").textContent=q.difficulty.toUpperCase();
 $("quizDifficulty").className="pill"+(q.difficulty==="Hard"?" hard":"");
 $("questionNumber").textContent=`Question ${index+1} of ${quiz.length}`;
 $("quizScore").textContent="Correct: "+answers.filter((a,i)=>a===quiz[i].answer).length;
 $("quizBar").style.width=(index/quiz.length*100)+"%";
 $("questionText").textContent=q.q;
 $("questionSource").textContent="Source: "+q.file+" · "+q.ref;
 $("feedback").innerHTML="";
 $("nextButton").disabled=chosen===undefined;
 $("nextButton").textContent=index===quiz.length-1?"Finish Quiz":"Next Question →";
 $("options").innerHTML="";
 const opts=q.type==="TF"?["True","False"]:q.opts;
 opts.forEach((op,i)=>{
  let b=document.createElement("button");b.className="option";
  let letter=q.type==="TF"?(i===0?"T":"F"):String.fromCharCode(65+i);
  b.innerHTML='<span class="letter">'+letter+'</span><span></span>';
  b.querySelector("span:last-child").textContent=op;
  b.onclick=()=>chooseAnswer(i);
  if(chosen!==undefined){
   b.disabled=true;
   if(i===q.answer)b.classList.add("correct");
   else if(i===chosen&&chosen!==q.answer)b.classList.add("wrong");
  }
  $("options").appendChild(b);
 });
 if(chosen!==undefined)showFeedback(q,chosen);
 $("timer").textContent=mode==="exam"?"⏱ "+formatTime(timeLeft):"Study Mode · Untimed";
}
function chooseAnswer(choice){
 if(answers[index]!==undefined)return;
 const q=quiz[index];answers[index]=choice;
 let correct=choice===q.answer;
 if(correct){
  saved.xp+=10;saved.streak++;saved.bestStreak=Math.max(saved.bestStreak,saved.streak);
  saved.answered[q.id]=true;
  saved.mistakes=saved.mistakes.filter(id=>id!==q.id);
 }else{
  saved.streak=0;
  if(!saved.mistakes.includes(q.id))saved.mistakes.push(q.id);
 }
 persist();renderQuestion();
}
function showFeedback(q,choice){
 let correct=choice===q.answer;
 let answerLabel=q.type==="TF"?(q.answer?"True":"False"):q.opts[q.answer];
 let yourLabel=q.type==="TF"?(choice===0?"True":"False"):q.opts[choice];
 $("feedback").innerHTML=`<div class="feedback ${correct?"good":"bad"}">
 <strong>${correct?"✓ Correct!":"✗ Not quite."}</strong>
 <div style="margin-top:6px">Your answer: <b>${escapeHTML(yourLabel)}</b></div>
 <div>Correct answer: <b>${escapeHTML(answerLabel)}</b></div>
 <div style="margin-top:8px">${escapeHTML(q.why)}</div></div>`;
}
function escapeHTML(s){return String(s).replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]))}
function nextQuestion(){
 if(answers[index]===undefined)return;
 if(index<quiz.length-1){index++;renderQuestion()}
 else finishQuiz(false);
}
function quitQuiz(){
 if(confirm("Exit this quiz? Your answers already submitted will remain saved.")){
  clearInterval(timerInterval);showPage("dashboard");
 }
}
function finishQuiz(timedOut){
 if(quizFinished)return;
 quizFinished=true;clearInterval(timerInterval);
 let correct=answers.filter((a,i)=>a!==undefined&&a===quiz[i].answer).length;
 let attempted=answers.filter(a=>a!==undefined).length;
 let pct=attempted?Math.round(correct/attempted*100):0;
 let elapsed=Math.round((Date.now()-quizStart)/1000);
 saved.quizzes++;persist();
 $("resultScore").textContent=pct+"%";
 $("resultCorrect").textContent=correct+"/"+attempted;
 $("resultTime").textContent=formatTime(elapsed);
 $("resultMastery").textContent=pct>=90?"Excellent":pct>=75?"Strong":pct>=60?"Developing":"Needs revision";
 $("resultMessage").textContent=timedOut?"Time is up. Review the questions you answered and revise the remaining topics.":pct>=90?"Excellent work! You have mastered most of this quiz.":pct>=75?"Good work! Review your incorrect answers to improve.":"Keep practising. Review the explanations and try again.";
 $("resultReview").innerHTML="";
 quiz.forEach((q,i)=>{
  let a=answers[i],ok=a===q.answer;
  let correctLabel=q.type==="TF"?(q.answer?"True":"False"):q.opts[q.answer];
  let yourLabel=a===undefined?"Not answered":q.type==="TF"?(a===0?"True":"False"):q.opts[a];
  let div=document.createElement("div");div.className="mistake";
  div.innerHTML=`<b>${i+1}. ${escapeHTML(q.q)}</b><div class="small">${q.type==="TF"?"TRUE / FALSE":"MCQ"} · ${q.difficulty} · ${escapeHTML(q.ref)}</div>
  <div style="color:${ok?"var(--green)":"var(--red)"};margin-top:5px">${ok?"Correct":"Incorrect"} · Your answer: ${escapeHTML(yourLabel)}</div>
  <div class="small">Correct answer: ${escapeHTML(correctLabel)}</div>
  <div class="small">${escapeHTML(q.why)}</div>
  <div class="small">Source: ${escapeHTML(q.file)} · ${escapeHTML(q.ref)}</div>`;
  $("resultReview").appendChild(div);
 });
 showPage("results");
}
function renderMistakes(){
 let box=$("mistakeList");box.innerHTML="";
 let qs=BANK.filter(q=>saved.mistakes.includes(q.id));
 if(!qs.length){box.innerHTML='<p class="muted">No incorrect answers saved. Keep it up!</p>';return}
 qs.forEach(q=>{
  let correct=q.type==="TF"?(q.answer?"True":"False"):q.opts[q.answer];
  let div=document.createElement("div");div.className="mistake";
  div.innerHTML=`<b>${escapeHTML(q.q)}</b><div class="small">${q.lecture} · ${q.type==="TF"?"True / False":"MCQ"} · ${q.difficulty}</div>
  <div style="margin-top:6px">Correct answer: <b>${escapeHTML(correct)}</b></div>
  <div class="small">${escapeHTML(q.why)}</div><div class="small">Source: ${escapeHTML(q.file)} · ${escapeHTML(q.ref)}</div>`;
  box.appendChild(div);
 });
}
function clearMistakes(){
 if(confirm("Clear your saved wrong-answer list?")){saved.mistakes=[];persist();renderMistakes()}
}
function updateDashboard(){
 let attempted=Object.keys(saved.answered).length;
 let correct=attempted;
 $("totalAnswered").textContent=attempted;
 $("totalCorrect").textContent=correct;
 $("overallAccuracy").textContent=attempted?"100%":"0%";
 $("mistakeCount").textContent=saved.mistakes.length;
 $("headerXP").textContent=saved.xp;
 $("headerStreak").textContent=saved.streak;
 let pct=Math.round(attempted/BANK.length*100);
 $("overallBar").style.width=pct+"%";
 $("progressText").textContent=attempted+" of "+BANK.length+" unique questions answered correctly at least once.";
 $("lectureProgress").innerHTML="";
 [["L1","Lecture 1 — Information Economy"],["C3","Chapter 3 — Information Products"],["C4","Chapter 4 — Patent Economics"],["L2","Lecture 2 — Knowledge Society"]].forEach(([code,name])=>{
  let ids=BANK.filter(q=>q.id.startsWith(code.toLowerCase()));
  let done=ids.filter(q=>saved.answered[q.id]).length;
  let row=document.createElement("div");row.innerHTML=`<div class="topicrow"><span>${name}</span><b>${done}/${ids.length}</b></div><div class="progress"><div style="width:${done/ids.length*100}%"></div></div>`;
  $("lectureProgress").appendChild(row);
 });
}
function renderBadges(){
 let total=Object.keys(saved.answered).length;
 let items=[
  ["First Step",total>=1,"Answer your first question"],
  ["Getting Started",total>=10,"Answer 10 questions correctly"],
  ["Halfway Hero",total>=32,"Answer 32 questions correctly"],
  ["Question Master",total>=64,"Answer all 64 questions correctly"],
  ["XP Collector",saved.xp>=200,"Earn 200 XP"],
  ["Perfect Streak",saved.bestStreak>=10,"Get 10 correct answers in a row"]
 ];
 $("badgeList").innerHTML=items.map(([name,ok,desc])=>`<div class="badge ${ok?"":"locked"}">${ok?"🏆":"🔒"} <b>${name}</b><br><span class="small">${desc}</span></div>`).join("");
}
updateDashboard();
</script>
</body>
</html>
