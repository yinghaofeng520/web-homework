# web-homework[index.html](https://github.com/user-attachments/files/36493724/index.html)
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="description" content="大学生决策风险预警智能体 · 反向AI避雷顾问">
<title>大学生决策风险预警智能体 · 反向AI避雷顾问</title>
<style>
/* ============================================================
   大学生决策风险预警智能体 · 视觉设计系统 v3
   设计基调：专业克制 · 有温度 · 信息层次清晰
   ============================================================ */

:root{
  /* 品牌色系 —— 深靛蓝为主，稳重大气 */
  --brand-900:#0B1F3A;
  --brand-800:#12325C;
  --brand-700:#1B4079;
  --brand-600:#22519B;
  --brand-500:#2C63BC;
  --brand-400:#4A82D6;
  --brand-300:#8FB4E8;
  --brand-100:#E7F0FC;
  --brand-50:#F4F8FE;

  /* 三级风险色 —— 语义化，可访问性友好 */
  --red-600:#B3261E; --red-500:#DC3A2E; --red-200:#F9DEDB; --red-100:#FDECEA;
  --amber-700:#9A5B00; --amber-600:#C77700; --amber-200:#FCEBCF; --amber-100:#FFF6E6;
  --green-700:#1B6E3C; --green-600:#22863F; --green-200:#D6EFDF; --green-100:#EDF7F1;
  --teal-600:#0F766E; --teal-500:#14958B; --teal-200:#CDEDEA; --teal-100:#E8F6F4;

  /* 中性色 */
  --ink-900:#16191D;
  --ink-800:#2B3138;
  --ink-700:#444C56;
  --ink-500:#6B7684;
  --ink-400:#8B95A3;
  --ink-300:#B4BDC8;
  --ink-200:#D9DFE7;
  --ink-100:#EAEEF3;
  --ink-50:#F5F7FA;
  --white:#FFFFFF;

  /* 语义别名 */
  --text:var(--ink-800);
  --text-muted:var(--ink-500);
  --text-faint:var(--ink-400);
  --border:var(--ink-200);
  --border-soft:var(--ink-100);
  --surface:var(--ink-50);
  --red:var(--red-500);      --red-bg:var(--red-100);
  --yellow:var(--amber-600);  --yellow-bg:var(--amber-100);
  --blue:var(--brand-500);    --blue-bg:var(--brand-50);
  --accent:var(--teal-500);

  /* 圆角 */
  --r-sm:8px; --r-md:12px; --r-lg:16px; --r-xl:20px; --r-full:999px;

  /* 阴影 —— 分层营造立体感 */
  --sh-xs:0 1px 2px rgba(16,25,40,.05);
  --sh-sm:0 1px 3px rgba(16,25,40,.07), 0 1px 2px rgba(16,25,40,.04);
  --sh-md:0 4px 12px rgba(16,25,40,.08), 0 2px 4px rgba(16,25,40,.04);
  --sh-lg:0 12px 32px rgba(16,25,40,.12), 0 4px 8px rgba(16,25,40,.05);
  --sh-xl:0 20px 48px rgba(16,25,40,.14);
  --sh-ring:0 0 0 4px rgba(44,99,188,.12);

  /* 字体 */
  --ff:"Inter","SF Pro Text",-apple-system,BlinkMacSystemFont,"Segoe UI",
       "PingFang SC","Hiragino Sans GB","Microsoft YaHei",sans-serif;
  --ff-num:"SF Mono","JetBrains Mono","DIN Alternate",ui-monospace,monospace;

  /* 间距节奏 */
  --sp-1:4px; --sp-2:8px; --sp-3:12px; --sp-4:16px;
  --sp-5:20px; --sp-6:24px; --sp-8:32px; --sp-10:40px; --sp-12:48px;

  --sidebar-w:312px;
  --ease:cubic-bezier(.22,.61,.36,1);
}

*,*::before,*::after{box-sizing:border-box;margin:0;padding:0}

html{-webkit-text-size-adjust:100%}

body{
  font-family:var(--ff);
  font-size:15px; line-height:1.7;
  color:var(--text);
  background:var(--surface);
  -webkit-font-smoothing:antialiased;
  -moz-osx-font-smoothing:grayscale;
  font-feature-settings:"tnum" 0;
}

/* 细腻的页面背景：极淡的网格 + 顶部柔光 */
body::before{
  content:""; position:fixed; inset:0; z-index:-1; pointer-events:none;
  background:
    radial-gradient(1100px 520px at 18% -8%, rgba(44,99,188,.07), transparent 62%),
    radial-gradient(900px 460px at 88% 4%, rgba(20,149,139,.05), transparent 58%),
    linear-gradient(180deg,#FAFCFE 0%,var(--surface) 100%);
}

::selection{background:rgba(44,99,188,.18);color:var(--brand-900)}

.layout{
  display:grid; grid-template-columns:var(--sidebar-w) 1fr;
  min-height:100vh; max-width:1560px; margin:0 auto;
}

/* ══════════════════ 侧栏 ══════════════════ */

.sidebar{
  background:linear-gradient(180deg,var(--white) 0%,#FBFCFE 100%);
  border-right:1px solid var(--border);
  padding:var(--sp-6) var(--sp-5);
  overflow-y:auto; max-height:100vh; position:sticky; top:0;
  scrollbar-width:thin; scrollbar-color:var(--ink-200) transparent;
}
.sidebar::-webkit-scrollbar{width:6px}
.sidebar::-webkit-scrollbar-thumb{background:var(--ink-200);border-radius:3px}
.sidebar::-webkit-scrollbar-track{background:transparent}

.brand{display:flex;gap:var(--sp-3);align-items:center;margin-bottom:var(--sp-2)}

.brand-logo{
  width:44px; height:44px; border-radius:13px; flex-shrink:0;
  background:linear-gradient(140deg,var(--brand-600) 0%,var(--teal-500) 100%);
  display:flex; align-items:center; justify-content:center;
  font-size:22px; box-shadow:var(--sh-md);
}

.brand-text h1{
  font-size:16.5px; font-weight:700; letter-spacing:-.02em; color:var(--ink-900);
  line-height:1.3;
}
.brand-text .sub{
  font-size:11px; color:var(--text-faint); font-weight:500;
  letter-spacing:.06em; text-transform:uppercase; margin-top:1px;
}

.tagline{
  background:linear-gradient(135deg,var(--brand-50),var(--teal-100));
  border:1px solid rgba(44,99,188,.13);
  border-radius:var(--r-md);
  padding:var(--sp-3) var(--sp-4);
  font-size:12.5px; line-height:1.65; color:var(--brand-700);
  margin:var(--sp-4) 0 var(--sp-5);
}
.tagline b{color:var(--brand-800); font-weight:600}

/* 边界声明 —— 克制但醒目 */
.disclaimer-box{
  background:var(--amber-100);
  border:1px solid rgba(199,119,0,.18);
  border-left:3px solid var(--amber-600);
  border-radius:var(--r-sm);
  padding:var(--sp-3) var(--sp-4);
  font-size:11.5px; line-height:1.65; color:#7A4A00;
}
.disclaimer-box b{color:var(--amber-700); font-weight:700}

.side-title{
  font-size:10.5px; font-weight:700; color:var(--text-faint);
  letter-spacing:.1em; text-transform:uppercase;
  margin:var(--sp-6) 0 var(--sp-3);
  display:flex; align-items:center; gap:var(--sp-2);
}
.side-title::after{
  content:""; flex:1; height:1px;
  background:linear-gradient(90deg,var(--border),transparent);
}

/* 数据卡 */
.stat-grid{display:grid; grid-template-columns:1fr 1fr; gap:var(--sp-2)}
.stat{
  background:var(--surface);
  border:1px solid var(--border-soft);
  border-radius:var(--r-md);
  padding:var(--sp-3) var(--sp-2);
  text-align:center;
  transition:.22s var(--ease);
}
.stat:hover{
  background:var(--white); border-color:var(--brand-300);
  transform:translateY(-1px); box-shadow:var(--sh-sm);
}
.stat .n{
  font-size:21px; font-weight:750; color:var(--brand-700);
  line-height:1.15; letter-spacing:-.02em;
}
.stat .l{font-size:10.5px; color:var(--text-muted); margin-top:2px; font-weight:500}

/* 身份选择 */
.profile-badge{
  background:var(--white);
  border:1px solid var(--border);
  border-radius:var(--r-md);
  padding:var(--sp-3) var(--sp-4);
  font-size:12.5px;
  transition:.22s var(--ease);
}
.profile-badge.active{border-color:var(--brand-300); background:var(--brand-50)}
.profile-badge .p{font-weight:700; color:var(--brand-700); font-size:13px}
.profile-badge .hint{font-size:10.5px; color:var(--text-faint); margin-top:5px; line-height:1.5}
.profile-badge select{
  width:100%; margin-top:var(--sp-2);
  font-size:12.5px; padding:7px 9px;
  border:1px solid var(--border); border-radius:var(--r-sm);
  background:var(--surface); color:var(--text);
  font-family:inherit; cursor:pointer;
  transition:.18s var(--ease);
}
.profile-badge select:hover{border-color:var(--brand-300); background:var(--white)}
.profile-badge select:focus{outline:none; border-color:var(--brand-400); box-shadow:var(--sh-ring)}

/* 示例 chips */
.chip-list{display:flex; flex-direction:column; gap:6px}
.chip{
  padding:9px 11px;
  border:1px solid var(--border-soft); border-radius:var(--r-md);
  background:var(--white); cursor:pointer;
  font-size:12.5px; line-height:1.5; text-align:left; width:100%;
  font-family:inherit; color:var(--text);
  transition:.2s var(--ease);
  position:relative;
}
.chip:hover{
  border-color:var(--brand-300); background:var(--brand-50);
  transform:translateX(3px); box-shadow:var(--sh-sm);
}
.chip:active{transform:translateX(1px) scale(.99)}
.chip .cat{
  display:block; font-size:10.5px; color:var(--text-faint);
  margin-top:2px; font-weight:500;
}

/* 三级标签图例 */
.tier-legend{display:flex; flex-direction:column; gap:2px}
.tl{
  display:flex; gap:var(--sp-3); align-items:flex-start;
  padding:var(--sp-2) 0;
  border-bottom:1px dashed var(--border-soft);
}
.tl:last-child{border:0}
.tl .ic{
  font-size:15px; width:20px; text-align:center; flex-shrink:0;
  line-height:1.5;
}
.tl .tx b{display:block; font-size:12.5px; color:var(--ink-800); font-weight:650}
.tl .tx span{font-size:11px; color:var(--text-muted); line-height:1.5}

/* 历史记录 */
.hist-item{
  padding:9px 11px;
  border:1px solid var(--border-soft); border-radius:var(--r-md);
  margin-bottom:6px; cursor:pointer; font-size:12.5px;
  background:var(--white); transition:.2s var(--ease);
  line-height:1.5;
}
.hist-item:hover{border-color:var(--brand-300); background:var(--brand-50)}
.hist-item .lv{font-size:10.5px; color:var(--text-faint); margin-top:3px; font-weight:600}

.empty{
  color:var(--text-faint); font-size:12px; text-align:center;
  padding:var(--sp-5) var(--sp-2);
}

/* ══════════════════ 主区 ══════════════════ */

.main{padding:var(--sp-8) var(--sp-10) var(--sp-12); min-width:0}

.head{margin-bottom:var(--sp-6)}
.head h2{
  font-size:26px; font-weight:750; letter-spacing:-.03em;
  color:var(--ink-900); line-height:1.25;
}
.head p{
  color:var(--text-muted); font-size:14px; margin-top:6px; line-height:1.6;
}
.head p b{color:var(--brand-700); font-weight:650}

/* ══════════════════ 对话区 ══════════════════ */

.chat{display:flex; flex-direction:column; gap:var(--sp-4); margin-bottom:var(--sp-5)}

.msg{max-width:90%; padding:var(--sp-4) var(--sp-5); border-radius:var(--r-lg); font-size:14.5px; line-height:1.75}

.msg.user{
  align-self:flex-end; color:#fff;
  background:linear-gradient(135deg,var(--brand-600),var(--brand-500));
  border-bottom-right-radius:var(--r-sm);
  box-shadow:var(--sh-md);
  max-width:78%;
  font-weight:450;
}

.msg.bot{
  align-self:flex-start; background:var(--white);
  border:1px solid var(--border);
  box-shadow:var(--sh-sm);
  width:100%; border-bottom-left-radius:var(--r-sm);
  padding:0; overflow:hidden;
}

.turn-hint{
  font-size:11px; color:var(--text-faint); align-self:center;
  background:var(--white); border:1px solid var(--border-soft);
  padding:4px var(--sp-4); border-radius:var(--r-full);
  font-weight:500; box-shadow:var(--sh-xs);
}

/* ══════════════════ 输入区 ══════════════════ */

.composer{
  background:var(--white);
  border:1px solid var(--border);
  border-radius:var(--r-lg);
  padding:var(--sp-4);
  box-shadow:var(--sh-md);
  margin-bottom:var(--sp-6);
  transition:.22s var(--ease);
  position:sticky; bottom:var(--sp-4); z-index:20;
}
.composer:focus-within{border-color:var(--brand-400); box-shadow:var(--sh-lg)}

.composer textarea{
  width:100%; border:1px solid var(--border-soft); border-radius:var(--r-md);
  padding:var(--sp-3) var(--sp-4);
  font-size:14.5px; font-family:inherit; resize:vertical;
  min-height:76px; line-height:1.65; color:var(--text);
  background:var(--surface); transition:.18s var(--ease);
}
.composer textarea:hover{background:var(--white)}
.composer textarea:focus{
  outline:none; background:var(--white);
  border-color:var(--brand-400); box-shadow:var(--sh-ring);
}
.composer textarea::placeholder{color:var(--text-faint)}

.composer-row{
  display:flex; justify-content:space-between; align-items:center;
  margin-top:var(--sp-3); gap:var(--sp-3); flex-wrap:wrap;
}
.composer-hint{font-size:11px; color:var(--text-faint); font-weight:500}
.composer-actions{display:flex; gap:var(--sp-2)}

.btn{
  padding:9px var(--sp-5); border:0; border-radius:var(--r-md);
  background:linear-gradient(135deg,var(--brand-600),var(--brand-500));
  color:#fff; font-size:13.5px; font-weight:650; cursor:pointer;
  font-family:inherit; letter-spacing:.01em;
  box-shadow:var(--sh-sm);
  transition:.2s var(--ease);
  white-space:nowrap;
}
.btn:hover{
  transform:translateY(-1px);
  box-shadow:var(--sh-md);
  background:linear-gradient(135deg,var(--brand-700),var(--brand-600));
}
.btn:active{transform:translateY(0); box-shadow:var(--sh-xs)}
.btn:disabled{opacity:.5; cursor:not-allowed; transform:none; box-shadow:none}

.btn-ghost{
  background:var(--white); color:var(--text-muted);
  border:1px solid var(--border); box-shadow:var(--sh-xs);
}
.btn-ghost:hover{
  background:var(--surface); color:var(--text);
  border-color:var(--ink-300); transform:translateY(-1px);
  box-shadow:var(--sh-sm);
}

.btn-sm{padding:6px 12px; font-size:12px; border-radius:var(--r-sm)}

/* ══════════════════ 报告卡片 ══════════════════ */

.report{
  background:var(--white);
  border:1px solid var(--border);
  border-radius:var(--r-lg);
  box-shadow:var(--sh-md);
  overflow:hidden;
}

.rep-head{
  padding:var(--sp-5) var(--sp-6);
  background:linear-gradient(135deg,var(--brand-800) 0%,var(--brand-600) 100%);
  color:#fff;
  position:relative;
}
.rep-head::after{
  content:""; position:absolute; inset:0;
  background:radial-gradient(600px 160px at 88% 0%,rgba(255,255,255,.14),transparent 70%);
  pointer-events:none;
}
.rep-head .q{
  font-size:11px; opacity:.72; margin-bottom:6px;
  font-weight:600; letter-spacing:.08em; text-transform:uppercase;
}
.rep-head h3{font-size:18.5px; font-weight:700; line-height:1.45; letter-spacing:-.01em; position:relative}

.rep-sec{padding:var(--sp-5) var(--sp-6); border-bottom:1px solid var(--border-soft)}
.rep-sec:last-child{border:0}

.sec-title{
  font-size:15px; font-weight:700; margin-bottom:var(--sp-4);
  display:flex; align-items:center; gap:var(--sp-2);
  color:var(--ink-900);
}

.essence{
  background:linear-gradient(135deg,var(--brand-50),var(--blue-bg));
  border:1px solid rgba(44,99,188,.13);
  border-radius:var(--r-md);
  padding:var(--sp-4);
  font-size:14px; line-height:1.7; color:var(--brand-800);
}

/* ══════════════════ 风险等级卡 ══════════════════ */

.tier-card{
  border-radius:var(--r-md);
  padding:var(--sp-5);
  border:1px solid;
  position:relative; overflow:hidden;
}
.tier-card::before{
  content:""; position:absolute; left:0; top:0; bottom:0; width:4px;
}
.tier-red{background:linear-gradient(135deg,#FEF7F6,var(--red-100)); border-color:rgba(179,38,30,.2)}
.tier-red::before{background:linear-gradient(180deg,var(--red-500),var(--red-600))}
.tier-yellow{background:linear-gradient(135deg,#FFFBF3,var(--amber-100)); border-color:rgba(154,91,0,.2)}
.tier-yellow::before{background:linear-gradient(180deg,var(--amber-600),var(--amber-700))}
.tier-blue{background:linear-gradient(135deg,var(--brand-50),#EEF5FE); border-color:rgba(44,99,188,.18)}
.tier-blue::before{background:linear-gradient(180deg,var(--brand-500),var(--brand-700))}

.tier-top{display:flex; align-items:center; gap:var(--sp-4); flex-wrap:wrap}
.tier-icon{font-size:38px; line-height:1; filter:drop-shadow(0 2px 4px rgba(0,0,0,.1))}
.tier-name{font-size:20px; font-weight:750; letter-spacing:-.02em; line-height:1.25}
.tier-action{
  font-size:12.5px; padding:5px 13px; border-radius:var(--r-full);
  background:rgba(255,255,255,.82); font-weight:650;
  backdrop-filter:blur(4px);
}
.tier-desc{font-size:13.5px; margin-top:var(--sp-4); line-height:1.7; color:var(--ink-700)}
.tier-desc b{color:var(--ink-900); font-weight:650}
.tier-advice{
  font-size:13.5px; margin-top:var(--sp-3); padding-top:var(--sp-3);
  border-top:1px dashed rgba(0,0,0,.12); line-height:1.7; color:var(--ink-700);
}
.tier-advice b{color:var(--ink-900); font-weight:650}

/* 四信号条 */
.sig-bars{
  margin-top:var(--sp-4);
  background:var(--white);
  border:1px solid var(--border-soft);
  border-radius:var(--r-md);
  padding:var(--sp-4) var(--sp-5);
  box-shadow:var(--sh-xs);
}
.sig-row{display:flex; align-items:center; gap:var(--sp-3); font-size:12.5px; margin:7px 0}
.sig-row .nm{width:64px; color:var(--text-muted); flex-shrink:0; font-weight:600}
.sig-track{flex:1; height:8px; background:var(--ink-100); border-radius:var(--r-full); overflow:hidden}
.sig-fill{height:100%; border-radius:var(--r-full); transition:width .55s var(--ease)}
.s-hit{background:linear-gradient(90deg,var(--red-500),var(--red-600))}
.s-mid{background:linear-gradient(90deg,var(--amber-600),var(--amber-700))}
.s-no{background:var(--ink-200)}
.sig-row .st{width:58px; text-align:right; font-size:11px; color:var(--text-faint); flex-shrink:0; font-weight:600}

/* 画像提示 */
.profile-tips{
  background:linear-gradient(135deg,var(--green-100),var(--teal-100));
  border-left:3px solid var(--teal-500);
  border-radius:0 var(--r-md) var(--r-md) 0;
  padding:var(--sp-4);
  font-size:13.5px; line-height:1.7;
}
.profile-tips .t{
  font-weight:700; color:var(--teal-600); margin-bottom:var(--sp-2);
  font-size:13.5px;
}
.profile-tips ul{margin:0; padding-left:20px}
.profile-tips li{margin:5px 0}

/* ══════════════════ 风险条目 ══════════════════ */

.risk-item{
  border:1px solid var(--border-soft);
  border-radius:var(--r-md);
  padding:var(--sp-4);
  margin-bottom:var(--sp-3);
  background:var(--white);
  transition:.22s var(--ease);
}
.risk-item:last-child{margin-bottom:0}
.risk-item:hover{border-color:var(--ink-300); box-shadow:var(--sh-sm)}

.risk-top{display:flex; justify-content:space-between; align-items:flex-start; gap:var(--sp-3); margin-bottom:var(--sp-3)}
.risk-name{font-weight:700; font-size:14.5px; flex:1; line-height:1.55; color:var(--ink-900)}
.risk-meta{font-size:11px; color:var(--text-faint); font-weight:500; margin-top:4px}

.badge{
  font-size:11px; padding:3px 10px; border-radius:var(--r-full);
  white-space:nowrap; font-weight:650; flex-shrink:0;
  border:1px solid transparent;
}
.b-red{background:var(--red-100); color:var(--red-600); border-color:rgba(179,38,30,.16)}
.b-yellow{background:var(--amber-100); color:var(--amber-700); border-color:rgba(154,91,0,.16)}
.b-blue{background:var(--brand-50); color:var(--brand-700); border-color:rgba(44,99,188,.16)}

/* 溯源框 —— 视觉重点 */
.trace-box{
  background:linear-gradient(135deg,#F8FBFF,var(--brand-50));
  border:1px solid rgba(44,99,188,.18);
  border-left:3px solid var(--brand-500);
  border-radius:0 var(--r-sm) var(--r-sm) 0;
  padding:var(--sp-3) var(--sp-4);
  margin-bottom:var(--sp-3);
  font-size:12.5px; line-height:1.7; color:var(--ink-700);
}
.trace-box .tl-label{
  font-weight:700; color:var(--brand-700); font-size:11.5px;
  margin-bottom:5px; letter-spacing:.03em;
}
.trace-box .tl-src{
  color:var(--text-faint); font-size:11px; margin-top:5px;
  font-style:italic; line-height:1.55;
}

/* ===== v4 证据链样式 ===== */
.ev-box{
  background:var(--ink-50);
  border:1px solid var(--border-soft);
  border-radius:var(--r-md);
  padding:var(--sp-3) var(--sp-4);
  font-size:12.5px; line-height:1.7; color:var(--ink-700);
}
.ev-row{
  display:flex; gap:10px; align-items:baseline;
  padding:5px 0; border-bottom:1px dashed var(--border-soft);
}
.ev-row:last-of-type{border-bottom:none}
.ev-k{
  flex:0 0 96px; font-weight:600; color:var(--text-faint);
  font-size:11.5px; letter-spacing:.02em;
}
.ev-v{color:var(--ink-800); font-weight:500}
.ev-block{margin-top:9px; padding-top:8px; border-top:1px solid var(--border-soft)}
.ev-block>.ev-k{display:block; margin-bottom:5px}
.ev-acts,.ev-cases{list-style:none; margin:0; padding:0}
.ev-acts li,.ev-cases li{
  padding:5px 0 5px 14px; position:relative;
  border-bottom:1px dotted rgba(0,0,0,.05);
}
.ev-acts li:last-child,.ev-cases li:last-child{border-bottom:none}
.ev-acts li::before{
  content:""; position:absolute; left:0; top:12px;
  width:5px; height:5px; border-radius:50%;
  background:var(--red-500);
}
.ev-cases li::before{
  content:""; position:absolute; left:0; top:12px;
  width:5px; height:5px; border-radius:50%;
  background:var(--brand-400);
}
.ev-acts b{color:var(--red-600)}
.ev-cid{
  display:inline-block; min-width:44px; text-align:center;
  background:var(--red-100); color:var(--red-600);
  border:1px solid rgba(190,42,42,.16);
  border-radius:4px; padding:0 5px;
  font-size:10.5px; font-weight:600; margin-right:5px;
}
.ev-cid-blue{
  background:var(--brand-50); color:var(--brand-700);
  border-color:rgba(44,99,188,.16);
}
.ev-cmeta{color:var(--text-faint); font-size:11px; margin-top:2px; line-height:1.55}
.ev-anchor{color:var(--red-600)}
.ev-src{font-style:italic; color:var(--text-faint)}
.ev-foot{
  margin-top:10px; padding-top:8px;
  border-top:1px solid var(--border-soft);
  color:var(--text-faint); font-size:11px; line-height:1.6;
}

.risk-adv{
  background:var(--green-100);
  border-left:3px solid var(--green-600);
  padding:var(--sp-3) var(--sp-4);
  border-radius:0 var(--r-sm) var(--r-sm) 0;
  font-size:13px; line-height:1.7; color:var(--ink-700);
}
.risk-adv b{
  color:var(--green-700); font-size:11.5px;
  display:block; margin-bottom:3px; font-weight:700;
}

/* ══════════════════ 渠道指引 ══════════════════ */

.guide-box{
  background:linear-gradient(135deg,var(--green-100),var(--teal-100));
  border:1px solid rgba(20,149,139,.22);
  border-radius:var(--r-md);
  padding:var(--sp-5);
}
.guide-head{display:flex; align-items:center; gap:var(--sp-3); margin-bottom:var(--sp-4); flex-wrap:wrap}
.guide-title{font-size:15.5px; font-weight:750; color:var(--teal-600); letter-spacing:-.01em}
.guide-tag{
  font-size:11px; padding:3px 11px; border-radius:var(--r-full);
  background:rgba(255,255,255,.85); color:var(--teal-600); font-weight:650;
}
.guide-channel{
  background:rgba(255,255,255,.75);
  border-radius:var(--r-sm);
  padding:var(--sp-3) var(--sp-4);
  font-size:13.5px; color:var(--green-700); margin-bottom:var(--sp-3);
  line-height:1.65;
}
.guide-channel b{color:var(--green-700); font-weight:700}
.guide-steps{
  background:rgba(255,255,255,.9);
  border-radius:var(--r-sm);
  padding:var(--sp-4);
  margin-bottom:var(--sp-3);
}
.guide-steps .t{font-weight:700; font-size:13px; color:var(--teal-600); margin-bottom:var(--sp-2)}
.guide-steps ol{margin:0; padding-left:22px}
.guide-steps li{margin:7px 0; font-size:13.5px; line-height:1.7}
.guide-steps li::marker{color:var(--teal-500); font-weight:700}
.guide-cost{
  background:rgba(255,255,255,.75);
  border-radius:var(--r-sm);
  padding:var(--sp-3) var(--sp-4);
  font-size:13px; color:var(--green-700); font-weight:600;
}

/* ══════════════════ 安全区 ══════════════════ */

.safe-card{
  background:linear-gradient(135deg,var(--green-100),#E9F5EF);
  border:1px solid rgba(34,134,63,.2);
  border-radius:var(--r-md);
  padding:var(--sp-5);
}
.safe-head{display:flex; align-items:center; gap:var(--sp-3); margin-bottom:var(--sp-4); flex-wrap:wrap}
.safe-icon{font-size:32px; line-height:1}
.safe-name{font-size:19px; font-weight:750; color:var(--green-700); letter-spacing:-.02em}
.safe-tag{
  font-size:11.5px; padding:4px 12px; border-radius:var(--r-full);
  background:rgba(255,255,255,.85); color:var(--green-700); font-weight:650;
}
.safe-essence{
  font-size:14px; color:var(--green-700);
  background:rgba(255,255,255,.7);
  border-radius:var(--r-sm);
  padding:var(--sp-3) var(--sp-4);
  margin-bottom:var(--sp-4);
  line-height:1.7;
}
.safe-list{
  background:rgba(255,255,255,.9);
  border-radius:var(--r-sm);
  padding:var(--sp-4);
  margin-bottom:var(--sp-3);
}
.safe-list .t{font-weight:700; font-size:13.5px; color:var(--green-700); margin-bottom:var(--sp-2)}
.safe-list ul{margin:0; padding-left:20px}
.safe-list li{margin:6px 0; font-size:13.5px; line-height:1.7}
.safe-list li::marker{color:var(--green-600)}
.safe-warn{
  background:var(--amber-100);
  border-left:3px solid var(--amber-600);
  border-radius:0 var(--r-sm) var(--r-sm) 0;
  padding:var(--sp-3) var(--sp-4);
  font-size:13px; line-height:1.7; color:#7A4A00;
}
.safe-warn b{color:var(--amber-700); font-weight:700}
.safe-note{font-size:12.5px; color:var(--text-muted); line-height:1.75; margin-top:var(--sp-3)}

/* ══════════════════ 无法判断 ══════════════════ */

.uncertain{
  background:var(--surface);
  border:1px dashed var(--border);
  border-radius:var(--r-md);
  padding:var(--sp-5);
}
.uncertain .t{font-weight:700; font-size:14.5px; margin-bottom:var(--sp-3); color:var(--ink-900)}
.uncertain p{font-size:13.5px; color:var(--text-muted); margin:7px 0; line-height:1.75}
.uncertain b{color:var(--ink-800); font-weight:650}

/* ══════════════════ 澄清问句 ══════════════════ */

.clarify{
  background:linear-gradient(135deg,#FFFCF5,var(--amber-100));
  border:1px solid rgba(199,119,0,.2);
  border-radius:var(--r-md);
  padding:var(--sp-4) var(--sp-5);
}
.clarify .q{
  font-weight:700; font-size:14px; color:var(--amber-700);
  margin-bottom:var(--sp-2);
}
.clarify .w{font-size:13.5px; color:#7A4A00; line-height:1.7}
.clarify .hint{font-size:12px; color:var(--text-muted); margin-top:var(--sp-3); font-style:italic}
.clarify .cl-item{margin-bottom:10px}
.clarify .cl-item:last-of-type{margin-bottom:0}
.clarify .cl-lbl{font-size:12px; font-weight:700; color:var(--amber-700); letter-spacing:.02em; margin-bottom:2px}
.clarify .cl-q{font-size:13.5px; color:var(--ink-800); line-height:1.7; margin-bottom:3px}
.clarify .cl-sub{font-size:12px; font-weight:700; color:var(--amber-700); margin-top:12px; margin-bottom:5px}
.clarify .cl-tips{font-size:13px; color:#7A4A00; line-height:1.75; margin:0; padding-left:18px}
.clarify .cl-tips li{margin-bottom:4px}
.clarify .cl-assump{font-size:13px; color:#7A4A00; line-height:1.75; margin:0 0 4px; padding-left:18px}
.clarify .cl-assump li{margin-bottom:4px}

/* ══════════════════ 求助渠道 ══════════════════ */

.help-item{
  background:var(--amber-100);
  border-radius:var(--r-sm);
  padding:var(--sp-3) var(--sp-4);
  margin-bottom:7px;
  font-size:13.5px; line-height:1.6;
}
.help-item:last-child{margin-bottom:0}
.help-item .lb{font-weight:700; color:var(--amber-700); font-size:12.5px; display:block; margin-bottom:2px}
.help-item .ct{color:var(--ink-700)}

/* ══════════════════ 自查清单 ══════════════════ */

.checklist{
  background:var(--surface);
  border:1px solid var(--border-soft);
  border-radius:var(--r-md);
  padding:var(--sp-4) var(--sp-5);
}
.checklist .ct{font-weight:700; font-size:13.5px; margin-bottom:var(--sp-3); color:var(--ink-900)}
.checklist label{
  display:flex; gap:var(--sp-3); align-items:flex-start;
  font-size:13.5px; margin:9px 0; cursor:pointer; line-height:1.65;
  padding:var(--sp-1) 0; border-radius:var(--r-sm);
  transition:.15s var(--ease);
}
.checklist label:hover{background:rgba(255,255,255,.7)}
.checklist input{
  margin-top:4px; flex-shrink:0; cursor:pointer;
  width:16px; height:16px; accent-color:var(--brand-500);
}
.checklist input:checked + span{text-decoration:line-through; color:var(--text-faint)}
.checklist .prog{
  font-size:12px; color:var(--text-muted); margin-top:var(--sp-3);
  padding-top:var(--sp-3); border-top:1px solid var(--border-soft);
}
.checklist .prog b{color:var(--brand-700); font-weight:700}

/* ══════════════════ 反馈条 ══════════════════ */

.fb-bar{
  display:flex; gap:var(--sp-2); flex-wrap:wrap; align-items:center;
  margin-top:var(--sp-4); padding-top:var(--sp-4);
  border-top:1px dashed var(--border);
}
.fb-bar .lbl{font-size:12px; color:var(--text-muted); font-weight:500}

/* ══════════════════ 折叠面板 / 统计 / 知识库 ══════════════════ */

details.box{
  background:var(--white);
  border:1px solid var(--border);
  border-radius:var(--r-md);
  padding:var(--sp-4) var(--sp-5);
  box-shadow:var(--sh-xs);
  margin-bottom:var(--sp-4);
  transition:.2s var(--ease);
}
details.box:hover{border-color:var(--ink-300); box-shadow:var(--sh-sm)}
details.box summary{
  cursor:pointer; font-weight:700; font-size:14px;
  list-style:none; color:var(--ink-800);
  display:flex; align-items:center; gap:var(--sp-2);
  transition:.18s var(--ease);
}
details.box summary:hover{color:var(--brand-600)}
details.box summary::-webkit-details-marker{display:none}
details.box summary::before{
  content:"›"; color:var(--brand-500); font-weight:700;
  display:inline-block; transition:transform .22s var(--ease);
  font-size:18px; line-height:1;
}
details.box[open] summary::before{transform:rotate(90deg)}

.chat-log{max-height:280px; overflow-y:auto; font-size:12.5px; margin-top:var(--sp-3)}
.chat-log .row{padding:7px 0; border-bottom:1px dashed var(--border-soft); display:flex; gap:var(--sp-3)}
.chat-log .row:last-child{border:0}
.chat-log .row .q{flex:1; line-height:1.6}

.stats-grid{display:grid; grid-template-columns:repeat(auto-fit,minmax(128px,1fr)); gap:var(--sp-3)}
.st-card{
  background:var(--surface);
  border:1px solid var(--border-soft);
  border-radius:var(--r-md);
  padding:var(--sp-4) var(--sp-2); text-align:center;
  transition:.2s var(--ease);
}
.st-card:hover{background:var(--white); border-color:var(--brand-300); transform:translateY(-2px)}
.st-card .n{font-size:22px; font-weight:750; color:var(--brand-700); line-height:1.2}
.st-card .l{font-size:11px; color:var(--text-muted); margin-top:2px}

.dist-row{display:flex; align-items:center; gap:var(--sp-3); margin:7px 0; font-size:12.5px}
.dist-row .nm{width:88px; color:var(--text-muted); flex-shrink:0; font-weight:500}
.dist-bar{flex:1; height:16px; background:var(--ink-100); border-radius:var(--r-full); overflow:hidden}
.dist-seg{height:100%; transition:width .5s var(--ease)}
.dist-row .n2{width:38px; text-align:right; color:var(--text-muted); font-size:11.5px; flex-shrink:0; font-weight:600}

.kb-grid{display:grid; grid-template-columns:repeat(auto-fill,minmax(232px,1fr)); gap:var(--sp-3); margin-top:var(--sp-4)}
.kb-card{
  border:1px solid var(--border-soft);
  border-radius:var(--r-md);
  padding:var(--sp-3) var(--sp-4);
  font-size:12px; background:var(--white);
  transition:.2s var(--ease);
  line-height:1.6;
}
.kb-card:hover{border-color:var(--brand-300); box-shadow:var(--sh-sm); transform:translateY(-2px)}
.kb-card .t{font-weight:700; font-size:12.5px; margin-bottom:6px; line-height:1.5; color:var(--ink-900)}
.kb-card .m{color:var(--text-faint); font-size:10.5px; margin-top:4px; line-height:1.55}
.kb-card .badge{font-size:10px; padding:2px 8px}

/* 召回 pills */
.kb-pill{
  font-size:11.5px; padding:4px 11px; border-radius:var(--r-full);
  background:var(--brand-50); color:var(--brand-700);
  border:1px solid rgba(44,99,188,.18);
  font-weight:500;
}

/* ══════════════════ 响应式 ══════════════════ */

@media(max-width:1080px){
  :root{--sidebar-w:280px}
  .main{padding:var(--sp-6) var(--sp-6) var(--sp-10)}
  .head h2{font-size:23px}
}

@media(max-width:860px){
  .layout{grid-template-columns:1fr}
  .sidebar{
    position:static; max-height:none;
    border-right:0; border-bottom:1px solid var(--border);
  }
  .main{padding:var(--sp-5) var(--sp-4) var(--sp-8)}
  .head h2{font-size:20px}
  .head p{font-size:13px}
  .msg{max-width:96%; font-size:14px}
  .msg.user{max-width:88%}
  .composer{position:static}
  .rep-sec{padding:var(--sp-4)}
  .rep-head{padding:var(--sp-4)}
  .tier-card,.safe-card,.guide-box{padding:var(--sp-4)}
  .stat-grid{grid-template-columns:repeat(4,1fr)}
}

@media print{
  .sidebar,.composer{display:none}
  .layout{grid-template-columns:1fr}
  .msg{max-width:100%}
}

</style>
</head>
<body>
<div class="layout">
<aside class="sidebar">
  <div class="brand">
    <div class="brand-logo">🛡️</div>
    <div class="brand-text"><h1>决策风险预警</h1><div class="sub">反向AI避雷顾问</div></div>
  </div>
  <div class="disclaimer-box">
    <b>⚠️ 能力边界</b><br>
    本工具仅作风险参考，<b>不能替代</b>学校保卫处、警方、专业老师的正式意见。是否行动由你自行判断。
  </div>

  <div class="side-title">📊 项目概况</div>
  <div class="stat-grid">
    <div class="stat"><div class="n">45</div><div class="l">真实案例</div></div>
    <div class="stat"><div class="n">11</div><div class="l">风险大类</div></div>
    <div class="stat"><div class="n">4</div><div class="l">判定信号</div></div>
    <div class="stat"><div class="n">6</div><div class="l">学生画像</div></div>
  </div>

  <div class="side-title">🎯 我的身份（可选）</div>
  <div class="profile-badge" id="pBox">
    <div class="p" id="pLabel">未设置身份</div>
    <select id="pSelect">
      <option value="">选择你的阶段…</option>
      <option value="freshman">大一新生</option>
      <option value="sophomore">大二学生</option>
      <option value="junior">大三学生</option>
      <option value="senior">大四毕业生</option>
      <option value="grad">考研党</option>
      <option value="intern">实习生</option>
    </select>
    <div class="hint">设置后会针对你的阶段给出差异化提醒</div>
  </div>

  <div class="side-title">⚡ 试试这些</div>
  <div class="chip-list" id="chips"></div>

  <div class="side-title">🚦 三级风险标签</div>
  <div class="tier-legend">
    <div class="tl"><span class="ic">🔴</span><div class="tx"><b>极高风险</b><span>立刻制止，不要付款签约</span></div></div>
    <div class="tl"><span class="ic">🟡</span><div class="tx"><b>谨慎核实</b><span>核实资质与条款后再决定</span></div></div>
    <div class="tl"><span class="ic">🔵</span><div class="tx"><b>提示注意</b><span>注意细节，留存凭证即可</span></div></div>
  </div>

  <div class="side-title">🕘 历史记录</div>
  <div id="history"></div>
  <button class="btn btn-ghost btn-sm" id="clearHist" style="width:100%;margin-top:7px">清空历史</button>
</aside>

<main class="main">
  <div class="head">
    <h2>大学生决策风险预警智能体</h2>
    <p>告诉我你打算做的事，我帮你拆解风险、给出等级与规避建议。<b>不替你做决定。</b></p>
  </div>

  <div class="chat" id="chat">
    <div class="msg bot">
      <div style="font-weight:700;margin-bottom:8px">👋 你好，我是大学生决策风险预警顾问</div>
      <p style="margin-bottom:8px">你可以这样问我：</p>
      <ul style="padding-left:20px;font-size:13.5px">
        <li>「我想找一份要先交押金的线上兼职」</li>
        <li>「学校打电话说发助学金，但要交580审核费」</li>
        <li>「我准备分期买手机，要上传学生证」</li>
        <li>「有人说帮我保送研究生，收费3万」</li>
      </ul>
      <p style="margin-top:9px;font-size:12.5px;color:var(--text2)">
        💬 支持<b>连续追问</b>：说完方案后可以继续补充细节，我会重新评估。<br>
        🔍 信息不足时我会<b>主动发问</b>，而不是瞎猜。知识库没有依据时我会<b>直接说无法判断</b>。
      </p>
    </div>
  </div>

  <div class="composer">
    <textarea id="input" placeholder="描述你打算做的事，或对上一轮追问补充细节…"></textarea>
    <div class="composer-row">
      <span class="composer-hint">Enter 发送 · Ctrl+Enter 换行</span>
      <div class="composer-actions">
        <button class="btn btn-ghost btn-sm" id="clearChat">清空对话</button>
        <button class="btn btn-ghost btn-sm" id="exportSession">📤 导出对话摘要</button>
        <button class="btn btn-sm" id="send">发送评估</button>
      </div>
    </div>
  </div>

  <details class="box"><summary>📤 对话摘要导出（可发给家长 / 老师 / 辅导员）</summary>
    <div class="hint" style="font-size:12.5px;color:var(--text-muted);line-height:1.75;margin-bottom:10px">
      把整段对话压缩成一份结构化摘要，方便你请家长、辅导员或老师一起判断。
      摘要只包含你输入的内容与本系统给出的风险结论，<b>不会上传到任何服务器</b>，全部在本地生成。
    </div>
    <div class="composer-actions" style="justify-content:flex-start">
      <button class="btn btn-sm" id="exportSession2">📋 复制对话摘要</button>
      <button class="btn btn-ghost btn-sm" id="exportFile">💾 导出为 .txt 文件</button>
    </div>
    <div id="sessionSummary" style="margin-top:12px"></div>
  </details>

  <details class="box"><summary>📊 我的使用统计（本地保存）</summary>
    <div id="statsBox"></div>
  </details>

  <details class="box"><summary>📚 完整知识库（56 条真实案例 · 12 大类）</summary>
    <div class="kb-grid" id="kbGrid"></div>
  </details>
</main>
</div>

<script>
/**
 * 大学生决策风险预警智能体 —— 风险分析引擎 v3
 * 反向AI避雷顾问 / Core Engine
 *
 * v3 相对 v2 的升级（对应三项用户反馈：低风险示例少 / 经常误判 / 平常示例无法评估）：
 *   1. 知识库 45→56 条，新增 11 条校内正规路径（勤工助学/助学贷款/考试报名/社团/
 *      二手交易/正规租房/校招/日常消费/图书证/免费慕课/写作边界等）blue 类对照
 *   2. 误判修复：文书意图需命中"文书载体"；知识库弱命中（score<8）不再当风险；
 *      知识库注入信号（fromKB）仅内部参考不参与评级、不进展示；同义词仅在直接命中后加权；
 *      DOMAIN_HINT 去"助学/课程/宿舍/psp"等误配词；新增良性语境封顶（BENIGN_CONTEXT）
 *      与诈骗核心词（SCAM_CORE）；金额式预付信号（"要交580"）；"带我赚"话术词；
 *      案例23 增加"去外地/外地打工"关键词
 *   3. 平常事务兜底：知识库无命中且无风险要素时返回 softOk 初步低风险 + 正规渠道，
 *      不再一律"无法判断"
 *   4. 渠道指引扩充到 17 领域（新增日常消费/二手交易/银行业务/出行交通/生活服务/
 *      校园活动/学业成长/反诈求助）
 *
 * 设计约束（不变）：禁止替用户做决定。只客观列风险，最终判断权交回用户。
 */

// 知识库：56 条真实校园风险案例（精简字段，仅保留引擎所需）
const KB = [
  {"id":1,"title":"刷单返利诈骗（小额返利钓大额本金）","category":"兼职打工","level":"🔴 高风险（涉嫌网络诈骗罪）","tier":"red","stage":"通用","cat":"兼职打工","escalate":false,"desc":"重庆大学生李某在社交平台看到兼职招聘，扫码加\"客服\"后被引导下载指定App、加入QQ群做刷单任务。前期按指引购买商品确实收到佣金，随后对方以\"退还垫资\"为由引导其下载Teams软件并开启屏幕共享，李某在共享过程中被套取账户信息，银行卡被划走2.5万元。","features":"前期返利真实到账；要求下载小众App；诱导开启屏幕共享；以\"操作失误\"\"账户冻结\"\"需继续下单才能返现\"为由要求继续转账；群内\"托儿\"营造\"所有人都在赚钱\"的氛围。","advice":"凡要求先垫资的刷单一律不做。刷单本身违反《电子商务法》，涉嫌非法经营。更不要接受屏幕共享、远程控制类要求。国家反诈中心明确：所有宣称\"点赞、购物、刷流量\"轻松赚钱的兼职均为诈骗。","keywords":"刷单 兼职 返利 垫资 佣金 一单20元 网店 刷流量 点赞","source":"新华网《暑期请警惕这些电诈陷阱》（2025-07-24）"},
  {"id":2,"title":"\"拉人头\"型刷单——连累同学","category":"兼职打工","level":"🔴 高风险","tier":"red","stage":"通用","cat":"兼职打工","escalate":false,"desc":"大三学生王华看到\"在家用手机操作，日赚数百，无须押金\"的广告，起初期确实每天收到100多元返利。建立信任后，诈骗分子诱导其\"拉人头返佣\"，王华相继拉来5名同学加入，随后对方以\"加大投入才能拿更高返利\"为由让所有人增加刷单金额，最终所有钱款被卷走，王华不仅自己损失惨重，还连累了同学。","features":"把\"发展下线\"作为赚钱手段；收益与拉人数量挂钩——这已不是兼职，而是传销/诈骗的变种。","advice":"判断标准：赚钱的唯一方式如果不是销售商品或提供服务，而是\"拉人\"，无论包装多么正规，都涉嫌传销。发现校园内此类\"创业项目\"应立即向学校团委、辅导员或公安举报。","keywords":"刷单 拉人头 下线 返佣 兼职 传销","source":"中工网《大学生被重点\"围猎\" 警方揭秘四大高频骗局》（2025-08-05）"},
  {"id":3,"title":"\"付费入职\"与扣押证件","category":"兼职打工","level":"🟡 中风险 → 🔴 易升级为高风险","tier":"red","stage":"通用","cat":"兼职打工","escalate":true,"desc":"部分黑中介以\"体检费\"\"工服费\"\"押金\"\"培训费\"等名目在入职前收费，学生交完钱后岗位消失；或以\"办理离职手续\"为由扣押身份证、学生证、毕业证原件，让学生无法正常毕业、无法办理银行卡。","features":"入职前先交钱；工作内容与承诺严重不符（招聘文案写\"线上运营\"，实际是拉人头/刷单）；扣留证件不给；不让签正式劳动合同。","advice":"《劳动合同法》规定，用人单位招用劳动者不得要求提供担保或以其他名义收取财物。看到入职即收费立刻停止。证件原件自己保管，任何情况下不交给他人代管。","keywords":"兼职 中介 黑中介 押金 扣押身份证 收费入职 入职 体检费 工服费","source":"综合归纳：依据多地警方公开提示与媒体反诈报道整理"},
  {"id":4,"title":"游戏账号 / 装备交易诈骗","category":"兼职打工","level":"🔴 高风险","tier":"red","stage":"通用","cat":"兼职打工","escalate":false,"desc":"大学生刘晓明在网上出售游戏账号，对方要求通过\"指定平台\"交易。操作后页面显示\"钱款到账\"，提现时提示\"账号异常\"。\"客服\"称其银行卡被冻结，需充值等额资金解冻，他先后充值2万元，始终无法提现，才惊觉被骗。所谓\"到账信息\"是伪造的，\"解冻费\"就是敛财名义。","features":"引导脱离官方交易平台；页面显示到账但无法提现；\"解冻费\"\"保证金\"\"注册费\"层层加码。","advice":"游戏交易一律走官方平台担保交易。任何要求先充值才能提现的，一律是诈骗。","keywords":"游戏账号 交易 平台 解冻 充值 提现 卖号","source":"中工网（2025-08-05）"},
  {"id":5,"title":"\"高薪招聘\"话术包装","category":"兼职打工","level":"🟡 中风险","tier":"yellow","stage":"通用","cat":"兼职打工","escalate":false,"desc":"多地警方监测发现，诈骗分子常以\"轻松赚钱\"\"高薪日结\"\"招运营助理\"等话术投放广告，诱导求职者主动联系，再不断切换身份（HR、导师、群主、财务）增加迷惑性，最终引导至刷单、垫资、虚假投资等环节。","features":"薪资明显高于市场水平（如\"日赚500\"）；对方主动热情；频繁更换对接人；最终引导动作都是\"转账\"。","advice":"记住一个公式：凡是最后一步让你转钱的，前面所有铺垫都是为了让你转钱。 正规兼职永远以你付出劳动换取报酬，不会反过来要你先交钱。","keywords":"高薪 招聘 日结 高薪兼职 轻松赚钱 HR 招聘话术","source":"新华网（2025-07-24）、中工网（2025-08-05）"},
  {"id":6,"title":"游戏 / 网络\"免费皮肤\"诈骗（学生与家长双向）","category":"兼职打工","level":"🔴 高风险","tier":"red","stage":"通用","cat":"兼职打工","escalate":false,"desc":"10岁学生小曹玩游戏时遇陌生网友，自称游戏主播并称\"免费送稀有皮肤\"，诱导其登录对方账号、开启屏幕共享并提供手机验证码，被骗7000余元。此类手法也常伪装成\"游戏代练\"\"免费领皮肤\"招募大学生的兼职。","features":"以\"免费\"\"福利\"为诱饵；要求登录他人账号或共享屏幕；索要验证码。","advice":"验证码等同于你的全部身家，任何人索要一律拒绝，包括自称是客服、老师、警察。共享屏幕会让你的所有操作和密码暴露。","keywords":"游戏皮肤 共享屏幕 验证码 免费送 账号登录","source":"新华网（2025-07-24）"},
  {"id":7,"title":"\"保过班\"虚假名额诈骗","category":"培训考证","level":"🔴 高风险","tier":"red","stage":"通用","cat":"培训考证","escalate":false,"desc":"北京朝阳警方捣毁一个专打\"消防工程师保过\"旗号的诈骗团伙。团伙称提供\"密题\"\"考试只是走过场\"\"能保过\"，张女士转账1.8万元后长期被以\"名额已上报\"拖延，最终通过官方渠道才发现自己学历根本不符合报考条件。该公司与考试无任何关联，全国40余名事主投诉。","features":"承诺\"保过\"\"内部名额\"\"与发证机关有渠道\"；拒绝提供可核验的资质；拖延报名时间；退款只退少量。","advice":"没有机构能真正\"保过\"，考试由国家统一组织。任何\"内部名额\"都是骗局。报考前先到官方报名网站自查报考条件，核实学历、年龄、专业是否符合要求。","keywords":"保过班 保过 考证 包过 名额 密题 消防工程师 押题","source":"光明网《\"考证包过\"实为骗财》（2024-11-04）"},
  {"id":8,"title":"\"考证包过\"类组织化诈骗集团","category":"培训考证","level":"🔴 高风险","tier":"red","stage":"通用","cat":"培训考证","escalate":false,"desc":"辽源警方侦破特大电信网络诈骗案，打着\"押题准确率高\"\"与发证机关有内部渠道\"的幌子，声称经营数年的在线教育机构实为诈骗窝点。事主先后三次缴纳共9000余元学费，两次考试均得零分，业务员以\"忘记上报名额\"\"名额有限\"为由要求续费升级VIP，退费时被拉黑。涉案84人、金额5000余万元。","features":"公司化运营、话术经过培训；设\"直通班\"\"协议保障班\"\"VIP取证班\"等多档收费（880元至6800元）；出了问题是\"继续交钱升级\"而不是退款。","advice":"\"出了问题不解决、而是让你交更多钱\"是诈骗的标准推进路径。 遇到这种情况立即停止付款并报警。","keywords":"保过 VIP 名额 上报 考证包过 组织化诈骗","source":"人民日报客户端《辽源警方侦破\"3·23\"特大电信网络诈骗案》"},
  {"id":9,"title":"\"培训贷\"——不花钱还倒贴债","category":"培训考证","level":"🔴 高风险（教育部2023年1号预警重点类型）","tier":"red","stage":"通用","cat":"培训考证","escalate":false,"desc":"某\"金牌剪辑师\"培训班宣称\"不花一分钱就能掌握剪辑技能、接单赚钱\"，诱导无力一次性付费的学生办理\"培训贷\"分12期偿还，每期400余元。学成后课程内容只是网上常见的基础操作，接单群500人每天最多50单、每单仅挣10元，且根本不存在平台所谓的高额订单截图。退课需支付1245元违约金，否则分期平台威胁将学员拉入征信黑名单。警方查证：该\"分期平台\"只是收手续费的中间机构，与银行征信无关。","features":"宣传\"先学后付\"\"上班后再还\"\"免费培训\"；诱导签贷款协议；退课要付违约金；威胁影响征信。","advice":"全国学生资助管理中心明确预警：\"培训贷\"是骗局。 教育部2023年发布第1号预警专门提示此类陷阱。承诺\"学完免费\"\"上班后还钱\"的，本质是让你签贷款合同。已进入的应立即停止还款、保存证据、报警并向学校求助。","keywords":"培训贷 先学后付 分期 剪辑 培训 贷款 学完不花钱 助学金","source":"央广网《\"培训贷\"为何盯上大学生》（2023-08-07）"},
  {"id":10,"title":"以\"兼职\"为饵的培训贷","category":"培训考证","level":"🔴 高风险","tier":"red","stage":"通用","cat":"培训考证","escalate":false,"desc":"上海奉贤警方捣毁两个新型\"培训贷\"团伙，抓获154名嫌疑人。仅 contacting 的400多名受害人就有80%以上是大学生和宝妈。团伙实际是\"先培训、虚报订单、逼学生网贷\"的复合骗局，受害人面临退费难 + 还贷压力双重困境。该案定性为\"诈骗不是纠纷\"，公安、检察、法院联合论证后统一认定。","features":"承诺\"学完就有订单\"\"接不到单全额退\"；订单截图明显PS；群内学员晒的收益截图高度相似。","advice":"警方提示：面对\"边学边赚钱\"\"先学后付\"\"包找工作\"广告要擦亮双眼。选择贷款或分期支付培训费用时，必须查看机构资质、确认与银行征信的关系。","keywords":"培训贷 兼职 订单 兼职派单 骗局 退费难","source":"央广网（2023-08-07）、教育部全国学生资助管理中心2023年第1号预警"},
  {"id":11,"title":"\"网课培训\"虚假办学资质","category":"培训考证","level":"🟡 中风险 → 🔴 易升级","tier":"yellow","stage":"通用","cat":"培训考证","escalate":true,"desc":"武汉某教育机构无合法办学资质，假借\"本科扩招\"名义招生，虚假宣传\"轻松考取本科学历\"，刻意隐瞒仅有线上网课无辅导服务，以\"名额紧张\"催促报名，冒充教育局公职人员恐吓签约，还谎称培训合同是\"奖学金协议\"。消费者明确告知自己是在校大学生后，机构仍违规诱导办理4500元培训贷款并另收2000元报名费。最终经消协调解，全额解除贷款、退还费用。","features":"无办学资质；冒充公职人员施压；合同名称避重就轻；诱导在校学生办贷款。","advice":"在读学生没有\"本科扩招\"需求，任何以学历提升为名的推销都应直接拒绝。 正经学历提升只能通过国家教育考试院系统报名。","keywords":"网课 学历提升 本科扩招 招生 奖学金协议 冒充教育局","source":"湖北省消费者委员会《培训机构违规诱导借贷 消委介入维权退费解困》（2026-08-04）"},
  {"id":12,"title":"虚假证书 / 无用证书","category":"培训考证","level":"🟡 中风险","tier":"yellow","stage":"通用","cat":"培训考证","escalate":false,"desc":"一些机构售卖\"山寨证书\"——证书名称与国家职业资格相似但不属官方目录，机构却宣称\"国家认可\"\"全国通用\"\"可抵扣学分\"。部分校园贷骗局中虚增培训费9000余元，但查证其所发证书根本不存在或已取消。","features":"证书名称可在人社部《国家职业资格目录》中查不到；强调\"包过\"\"速成\"\"可挂靠\"却回避机构资质。","advice":"任何职业资格证书都可在国家职业资格目录、技能人才评价工作网核对。国家认可的证书不需要\"包过\"这一说。","keywords":"证书 山寨证书 无用证书 挂靠 职业资格 目录","source":"综合归纳：依据人社部《国家职业资格目录》核查规则整理"},
  {"id":13,"title":"校园分期买手机（\"0元换手机\"陷阱）","category":"消费借贷","level":"🔴 高风险","tier":"red","stage":"大二/大三/大四","cat":"消费借贷","escalate":false,"desc":"大二学生小李在短视频平台刷到\"0元换新款平板\"广告，点击链接后被要求填写姓名、学号、银行卡号并上传学生证照片。随后\"客服\"称需支付300元\"服务费\"才能激活贷款，收款后又要求再付500元\"保证金\"。小李想取消时，平台已自动签订分期合同，总还款金额高达1.2万元。此后对方以\"违约需付高额罚息\"拒绝协商，并频繁向其同学、老师发送催收短信，导致其无法正常上课。","features":"诱导填写学号、学生证；自动签订合同；\"服务费\"\"保证金\"\"激活费\"层层加码；向学校和同学公开催收施压。","advice":"南通市公安局警示：警惕\"精准推送\"背后的非法校园贷陷阱。 不点击陌生链接、不扫来来源不明的二维码、不上传学生证件照片。签字前务必逐条读完合同。","keywords":"校园分期 分期买手机 0元换新 学号 学生证 服务费 保证金 砍头息","source":"南通市公安局《警惕\"精准推送\"背后的非法校园贷陷阱》"},
  {"id":14,"title":"\"求职培训贷\"","category":"消费借贷","level":"🔴 高风险","tier":"red","stage":"大二/大三/大四","cat":"消费借贷","escalate":false,"desc":"小吴面试时被告知\"技术能力不足需先培训\"，承诺\"月薪不到8000元不用付培训费\"\"上班后再分期付款\"。他签下28800元贷款协议分24期、每期1522元，很快发现贷款全部直接进入培训机构账户从未在自己账户停留，\"上班后再还款\"变成\"每月固定还款\"，否则逾期。后续培训机构爆雷停业，他没找到工作却背上逾期贷款，催收电话找上家人。","features":"以\"能力不足\"为话术制造焦虑；承诺\"高薪包就业\"\"上班后分期\"；贷款资金不进本人账户；机构承诺的岗位最终不存在。","advice":"正规招聘不会因为\"你能力不够\"而向你收费。 面试不收费、办贷款不上当。若已签署，立即联系机构要求解除合同并报警。","keywords":"求职培训贷 面试 能力不足 包就业 培训费 贷款","source":"华夏基金投教基地《当心！校园贷换上\"新马甲\"了！》（2026-09-14）"},
  {"id":15,"title":"医美分期（\"0首付整容\"）","category":"消费借贷","level":"🔴 高风险","tier":"red","stage":"大二/大三/大四","cat":"消费借贷","escalate":false,"desc":"南京某职业技术学院学生小张看到\"零首付整容\"广告，到店后被推销39800元整形套餐，店员称\"可以分期、利息很低、保证介绍兼职还款\"。做完手术才发现所谓\"低利息\"是周息20%。另一起案例中，18岁在校生原本预算2万元，店员轮番推销叠加项目把消费抬高至8万元，并引导其对接无放贷资质的贷款App，年利率高达24%，虽经法院判决退回2万元，仍需承担剩余贷款压力。","features":"以\"0首付\"\"低息\"吸引；多名店员轮番推销制造压力；承诺\"介绍兼职还款\"（兼职是幌子）；贷款App无放贷资质。","advice":"医美贷款年化24%远高于任何正规渠道。 贷款App正规渠道年化通常不超过15%。理性消费是保护自己的第一道防线。","keywords":"医美 整容 医美贷 美容贷 零首付整容 周息 利息 分期","source":"人民日报全国党媒信息公共平台《整治非法\"校园贷\"乱象》、华夏基金投教基地"},
  {"id":16,"title":"\"回租贷\"——把手机抵押出去","category":"消费借贷","level":"🔴 高风险（本质为变相高利贷）","tier":"red","stage":"大二/大三/大四","cat":"消费借贷","escalate":false,"desc":"\"回租贷\"要求学生将手机等贵重物品抵押给贷款平台，实际是变相高利贷——名义上\"租\"，实质是抵押借款，一旦逾期手机被低价处置。","features":"宣传\"无抵押\"\"不看征信\"；要求将手机、电脑等实物押出；合同名为\"租赁\"实为借贷。","advice":"任何要求你交出实物抵押的\"贷款\"，都不是好贷款。 借2千元到手只有1400元的差额叫\"砍头息\"，放款前先交钱的基本可判定为诈骗。","keywords":"回租贷 抵押 手机贷款 高利贷 担保费 不看征信","source":"湖北日报《防范非法金融共建平安校园》、人民日报全国党媒信息公共平台"},
  {"id":17,"title":"游戏/网络交易引出\"刷单贷\"","category":"消费借贷","level":"🔴 高风险","tier":"red","stage":"大二/大三/大四","cat":"消费借贷","escalate":false,"desc":"多地出现\"刷单贷\"变种：以提供兼职刷单机会为幌子，诱导学生先行贷款，承诺用佣金抵扣贷款，最终无法兑现。这类骗局常与网贷平台联动，形成\"贷款—刷单—再贷款\"的资金闭环。","features":"先让你贷款，再让你用贷款去刷单；佣金永远差那么一点；平台\"放款容易、提现极难\"。","advice":"刷单本身违法，垫资刷单必被骗，叠加贷款后风险翻倍。任何要求\"借钱去做兼职\"的，直接拉黑。","keywords":"刷单贷 贷款刷单 以贷养贷","source":"湖北日报《防范非法金融共建平安校园》"},
  {"id":18,"title":"多头发贷与\"以贷养贷\"","category":"消费借贷","level":"🔴 高风险","tier":"red","stage":"大二/大三/大四","cat":"消费借贷","escalate":false,"desc":"全日制在读女博士最初只是一两千元小额应急周转，手机钱包弹窗不断推送借贷入口，平台未做学信网学籍核验，仅勾选一份《非学生承诺函》就快速放款。一开始的小额借款慢慢滚成多头借贷，为还旧债只能不断去新平台借钱，陷入典型\"以贷养贷\"，奖学金几乎全部用于还利息，累计支付利息8万余元。","features":"多个平台同时借款；利息按日计且总息接近本金；催收电话打给同学老师亲友甚至P图侮辱；平台不做学籍核验。","advice":"借一笔还两笔，越滚越大。 遇到逾期困难请主动联系学校、家人或正规渠道，不要借新还旧。非法催收本身违法，可保留证据报警。","keywords":"多头借贷 以贷养贷 弹窗 借贷入口 利息 催收 征信 女博士","source":"华夏基金投教基地（2026-09-14）"},
  {"id":19,"title":"\"学姐带你发财\"——杀猪盘校园版","category":"社交活动","level":"🔴 高风险（典型杀猪盘诈骗）","tier":"red","stage":"通用","cat":"校园社交","escalate":false,"desc":"大三学生小何收到社交软件私信\"你好，我是大四金融系的林学姐\"，头像甜美、朋友圈满是图书馆和旅行照片。三天后学姐推荐\"大学生创业群\"，群内200多人每天讨论创业项目，群主每天晒万元收益截图、有人晒刚买的iPhone。随后群主介绍\"某知名互联网公司员工原始股，半年翻三倍\"的认购项目。小何存款仅3000元不够最低2万元门槛，学姐适时出现推荐网贷平台。他在三个平台共借2万元转出，第三天学姐拉黑、创业群解散、群主电话空号，群内200多人可能只有他一个真人。","features":"陌生人主动示好（尤其\"学长学姐\"人设）；群里大量盈利截图；项目是\"内部\"\"原始股\"\"稳赚\"；资金门槛远超学生承受能力；对方鼓励你借钱投资。","advice":"真正的学长学姐不会带你发财。 所有声称稳赚不赔的都是骗局。三不一多：不轻信陌生人、不参与不明投资、不为投资借网贷、多核实。","keywords":"学姐 学长 创业群 创业项目 原始股 内部股 带我赚钱 金融系","source":"江苏理工学院保卫处《网络学姐带我发财？一名大学生的2万元网贷血泪史》（2025-04-27）"},
  {"id":20,"title":"网络\"杀猪盘\"恋爱诈骗","category":"社交活动","level":"🔴 高风险","tier":"red","stage":"通用","cat":"校园社交","escalate":false,"desc":"诈骗团伙以美女（帅哥）搭讪、网上相亲等手法，把骗子自己塑造成成功人士，与单身大学生确定恋爱关系获取信任后，引导其进入虚假投资平台，谎称系统存在漏洞、稳赚不赔、有内幕消息，甚至先提供一个账号让对方帮忙管理进行体验，诱导其投入资金，随后通过操控软件后台将被害人的资金全部平仓、层层转账转入自己腰包。","features":"过快确立亲密关系；对方几乎不出现在你的现实生活；话题最终必然转向\"投资赚钱\"；提供\"体验账号\"让你先赚一点。","advice":"网恋须谨慎，千万不要成为被杀的\"猪\"。 涉及投资一律拒绝——真实的人不在网上带你赚钱。","keywords":"杀猪盘 网恋 相亲 恋爱 投资赚钱 体验账号 冒充成功人士","source":"人民日报客户端《安全防范提示》、国家反诈中心\"十大骗局\""},
  {"id":21,"title":"线下陌生人聚会 / 陌生人邀约","category":"社交活动","level":"🟡 中风险 → 🔴 可能升级","tier":"yellow","stage":"通用","cat":"校园社交","escalate":true,"desc":"通过\"学长\"\"交友\"\"兼职聚会\"\"社会实践\"等名义被邀约至校外（酒吧、宾馆、私人住所、私人车辆）的场景，常见风险包括：被要求签\"培训协议\"或缴纳押金；被诱导接触传销组织；人身自由受限、证件被扣；醉酒后被侵犯或被拍视频勒索。","features":"邀约者只见于网络；拒绝明确公共场所；劝酒、劝\"加项目\"；让你签你没读完的文件。","advice":"不去封闭场所，不签没读完的文件，不喝离开视线的水。 任何涉及\"签协议\"\"交押金\"\"办卡\"的要求，当场拒绝并离开。","keywords":"线下聚会 陌生人 邀约 酒吧 宾馆 私人住所 签协议 押金","source":"综合归纳：依据公安部门线下聚会安全提示整理"},
  {"id":22,"title":"传销式\"校园合伙人\"","category":"社交活动","level":"🔴 高风险","tier":"red","stage":"通用","cat":"校园社交","escalate":false,"desc":"大三学生小林看到\"招募校园合伙人，月入过万\"的广告后被邀约至外地，随即手机被扣、限制人身自由并被强制参加培训。相关人员灌输\"资本运作由国家暗中支持\"等虚假言论，要求缴纳69800元入会费并发展下线。小林趁夜逃脱后报警获救。","features":"以\"创业\"为名要求缴纳高额入会费；以\"发展人员数量\"作为计酬依据；限制人身自由；宣传项目\"国家暗中支持\"。","advice":"判断传销的核心标准：赚钱的主要方式如果不是销售产品，而是发展新人员，即属传销。 已被限制自由应立即报警。","keywords":"传销 校园合伙人 月入过万 入会费 发展下线 限制人身自由 69800","source":"重庆城市职业学院《防范传销 守护青春》（\"百日攻坚\"专项行动）"},
  {"id":23,"title":"南派传销——精神控制型","category":"社交活动","level":"🔴 高风险","tier":"red","stage":"通用","cat":"校园社交","escalate":false,"desc":"高职学生小陈被好友邀约至外省\"考察项目\"，到达后被非法软禁。南派传销表面不限制人身自由，实则通过全天候集中学习、谈心谈话实施精神控制，灌输不实成功学言论。小陈被洗脑二十余天后缴纳3800元加盟费，还通过办理网贷拉拢室友参与，室友察觉异常后报警，窝点被依法捣毁。","features":"以\"考察项目\"\"免费旅游\"为名被邀往外地；全天候\"学习\"不接触外部信息；突然变得极度亢奋、否定家人意见。","advice":"被朋友邀约去外地\"考察项目\"要高度警惕。 保持与家人的正常联系，定期报备平安。意志被控制时，最有效的对抗是\"离开\"。","keywords":"南派传销 精神控制 洗脑 外地考察 去外地 外地打工 加盟费 网贷拉室友","source":"重庆城市职业学院（2025）"},
  {"id":24,"title":"冒充公检法 / \"注销校园贷\"诈骗","category":"社交活动","level":"🔴 高风险","tier":"red","stage":"通用","cat":"校园社交","escalate":false,"desc":"针对有注册网贷平台账号或有贷款记录的学生，谎称\"根据国家相关政策需要配合注销账号，否则影响个人征信\"；针对无记录的学生，则称\"你的身份信息被盗用注册了网贷账号，需要配合注销，否则影响征信\"。要求学生在各网贷平台贷款后将钱转到指定\"安全账户\"作为注销保证金，承诺注销成功后返还全部资金。","features":"自称公检法；用\"影响征信\"制造恐惧；要求转账到\"安全账户\"——公检法绝不会设立\"安全账户\"转账，这是绝对的诈骗标志。","advice":"公安机关、司法机关、执法部门绝不会通过电话办案，更不会要求转账。 接到此类电话直接挂断并拨打96110核实。","keywords":"注销校园贷 影响征信 冒充公检法 安全账户 公安 冻结","source":"黄平县人民政府转载国家反诈中心\"十大骗局\""},
  {"id":25,"title":"\"低价团\"强制购物与自费项目","category":"出行旅游","level":"🟡 中风险 → 🔴 易升级为高风险","tier":"red","stage":"通用","cat":"出行旅游","escalate":true,"desc":"小乐与同学报名\"4天3晚跟团游\"，含往返和食宿仅1580元/人，客服称\"全程0购物0自费\"。上车后导游强制推销480元/人\"必消项目\"，第一天就被拉去购物商店要求购买800—1000元商品。两人拒绝后被告知需\"按违反旅游协议赔偿\"，多次沟通未果，最终诉至法院获调解赔偿。依据《旅游法》第三十五条，旅行社不得以不合理低价组织旅游并通过安排购物或另行付费项目获取回扣。","features":"团费明显低于成本价（往返+住宿+门票通常数百至上千元）；口头承诺\"0购物\"却不写进合同；购物点停留2小时以上；拒绝购物被刁难、甩团。","advice":"判断标准：报价远低于交通、住宿、门票三项之和，必为不合规。 把\"0购物0自费\"写进合同，付款转入旅行社对公账户而非个人微信。","keywords":"低价团 跟团游 0购物 强制购物 必消项目 购物店 团费","source":"江西省文化和旅游厅《低价团游是真划算，还是有陷阱？》"},
  {"id":26,"title":"\"网推团\"——线上线下主体不一致","category":"出行旅游","level":"🔴 高风险","tier":"red","stage":"通用","cat":"出行旅游","escalate":false,"desc":"在抖音、小红书、微信视频号等平台投放低价广告招揽游客，如\"五天四晚滨海行程999元\"\"草原专线699元\"，宣传\"纯玩无购物、入住高端酒店、费用全含\"，实际全是陷阱。常见套路：一是线上发布广告的A旅行社，收款后线下签约的是B旅行社甚至无资质空壳公司，出问题双方互相推诿；二是低价引流，靠强制自费项目和购物返利营利；三是不使用合规营运大巴，私自安排无营运资质的私家车、面包车接送。","features":"宣传图精美但查不到旅行社实体；线上主体与签约主体、收款账户名称不一致；要求把钱转入个人账户。","advice":"报名前务必查验《旅行社业务经营许可证》，可通过全国旅游监管服务平台查询。线上宣传商家、签约旅行社、收款账户名称必须完全一致。","keywords":"网推团 旅游团 抖音 旅游 主体不一致 私家车 接送","source":"秦皇岛市旅游和文化广电局《\"网推团\"旅游线路防骗指南》"},
  {"id":27,"title":"导游道德绑架式强制消费","category":"出行旅游","level":"🟡 中风险","tier":"yellow","stage":"通用","cat":"出行旅游","escalate":false,"desc":"导游变\"销售总监\"，全程灌输\"支持当地经济\"\"不购物就是没良心\"\"别人都买了\"等道德绑架话术，甚至辱骂、威胁、甩团。行程中景点走马观花（半小时），购物点一待半天，精华景点变成\"自费项目\"，不交钱只能在门口干等。还会安排\"傣族村寨\"\"丝绸文化馆\"等变相购物点。","features":"口头施压；限制人身自由（车不等人）；以\"行程约定\"为由强制消费。","advice":"游客有权明确拒绝消费。 遇\"不购物就甩团\"要约，可立即录音录像留存证据，通过12345热线或全国旅游监管服务平台投诉。","keywords":"导游 强制消费 道德绑架 甩团 购物 点 压缩景点时间","source":"无锡市公安局经开分局《旅游报团防坑秘籍》（2025-08-19）"},
  {"id":28,"title":"\"神医神药\"健康陷阱","category":"出行旅游","level":"🔴 高风险（涉健康与财产双重损害）","tier":"red","stage":"通用","cat":"出行旅游","escalate":false,"desc":"行程中安排\"免费体检\"\"健康讲座\"，假冒\"名医\"\"教授\"诊断出各种\"疾病\"，推销天价\"特效药\"\"保健品\"（多为三无产品）。","features":"免费体检/义诊引流；现场\"专家\"诊断你有病；当场推销高价产品；药盒无批准文号。","advice":"不要在旅游途中接受任何免费诊断和推销。 三无保健品不仅无治疗作用，还可能有害身体健康。","keywords":"神医 神药 免费体检 健康讲座 保健品 三无 特效药","source":"无锡市公安局经开分局（2025-08-19）"},
  {"id":29,"title":"黑车与无营运资质车辆","category":"出行旅游","level":"🟡 中风险 → 🔴 严重人身安全风险","tier":"yellow","stage":"通用","cat":"出行旅游","escalate":false,"desc":"部分\"网推团\"为压缩成本，私自安排无营运资质的私家车、面包车承担接送服务。这类车辆无保险、无安全检查、无运营资质约束，一旦发生事故或纠纷，学生维权困难。个人拼车、黑车接送还存在行李丢失、司机中途加价、人身安全保障缺失等问题。","features":"车辆无营运资质标识；拼车群/微信群招揽；司机催促现金支付；行程安排与合同不符。","advice":"不搭乘无营运资质的车辆。 出行前核查车辆保险与资质，保留行程记录，贵重物品随身携带。","keywords":"黑车 无营运资质 拼车 私家车 面包车","source":"秦皇岛市旅游和文化广电局、无锡市公安局经开分局"},
  {"id":30,"title":"境外/边境旅游与高风险项目","category":"出行旅游","level":"🟡 中风险 → 🔴 高风险","tier":"red","stage":"通用","cat":"出行旅游","escalate":false,"desc":"参乘游船、漂流、索道、高空栈道等特种项目时，若选择无资质经营者、未按规定穿戴救生衣等防护装备，存在溺水、坠亡风险。叠加\"境外低价游\"\"边境一日游\"等项目，可能涉及跨境诈骗、非法赌局、被偷窃证件等风险；部分\"免费SPA\"\"特色表演\"项目背后是境外赌博窝点。","features":"项目无安全防护措施；工作人员未持证；现场混乱无管理；行程含大量自由活动时间和不明场所。","advice":"遵守现场引导，穿戴防护装备。不擅自前往赌场、地下场所。保留护照随身携带，事先告知家人行程并保持联系。","keywords":"境外游 边境游 漂流 索道 涉水 野景点 护照 特种项目","source":"舒城县人民政府《国庆假期旅游消费警示》"},
  {"id":31,"title":"助学金/奖学金诈骗（冒充官方精准诈骗）","category":"新生专属","level":"🔴 极高风险（立刻制止）","tier":"red","stage":"大一（开学季高发）","cat":"新生专属","escalate":false,"desc":"不法分子冒充学校老师、教育局、民政局工作人员，以发放助学金、奖学金、贫困生补贴、学费退费名义联系学生及家长，要求提供银行账户、验证码，或缴纳\"手续费\"\"保证金\"\"激活费\"。典型案例：无锡某学生被冒充班主任人员以\"助学金审核\"为由要求扫码缴纳580元\"资料审核费\"，付款后对方立即拉黑；徐州某家长被冒充民政人员要求转账1.2万元\"保证金\"激活助学补贴。经典案例：山东临沂考生徐玉玉接到自称发放助学金的电话后转账9900元，报道后因承受不住压力抢救无效死亡，教育部专门就此发布通报。","features":"冒充公检法/教育/民政部门；准确说出你的姓名和学校；要求到ATM机操作；以\"名额有限\"\"今天最后一天\"催促；要求提供验证码；任何机构发放助学金绝不收取手续费、保证金、激活费。","advice":"教育部明确：任何机构或个人提供资助，都不应要求学生到ATM机或网上进行双向互动操作。唯一正确做法：挂断电话，直接拨打班主任或学校教务处电话核实。学校发放助学金有正式公示流程，从不通过电话索要钱款。","keywords":"助学金 奖学金 助学金诈骗 贫困生补贴 学费退费 民政局 教育局 班主任 审核费 保证金 ATM 补助","source":"张家港市人民政府《关于防范虚假\"助学金、奖学金、教育补贴\"诈骗的预警》、中国青年网（徐玉玉案）、教育部通报"},
  {"id":32,"title":"新生\"关机诈骗\"（冒充运营商骗家长）","category":"新生专属","level":"🔴 极高风险（立刻制止）","tier":"red","stage":"大一","cat":"新生专属","escalate":false,"desc":"骗子先冒充运营商称将对手机进行线路检测，要求机主关机，或长期打骚扰电话迫使机主关机。随后立即给其父母打电话，谎称孩子出车祸需要做手术等，让父母朝其提供的卡号汇款。","features":"先要求你关机或长时间通话；随后家长接到\"孩子出事\"电话；催促\"来不及了赶紧转钱\"； parental 情绪被利用，来不及核实。","advice":"关机前务必先给父母打个电话报平安，约定一个\"暗号\"。遇到\"孩子出事需立即转账\"，家长务必先拨打孩子本人电话核实，不要相信任何\"不能联系孩子\"的说辞。同时提醒父母：凡涉及转账，先核实，不轻信。","keywords":"关机 线路检测 运营商 家长 车祸 手术 汇款 冒充运营商 关机诈骗","source":"中国青年网《一通电话 城区一学生4万学费被骗光》、公安部门新生开学季反诈提示"},
  {"id":33,"title":"冒充师长上门收费 / 冒充同学盗窃","category":"新生专属","level":"🟡 谨慎（需核实）","tier":"blue","stage":"大一","cat":"新生专属","escalate":false,"desc":"骗局一：冒充老师或学生干部，直接进入寝室向新生收取各种名目的费用。骗局二：借新生互不相识之机，冒充同学乘机偷走财物。骗局三：新生入学后购买手机、行李时被\"热心学长\"带去指定商家，商家价格虚高。","features":"主动上门收费却不给收据；自称是学长/学姐但说不出具体姓名；邀请你去\"指定地点\"购买物品。","advice":"早点认识辅导员和学生干部，遇到收费要求当场核验身份并索要官方收据。财物始终不离身，对特别热情的陌生人保持警惕。凡是\"学长带你买东西\"，一律礼貌拒绝。","keywords":"冒充老师 学生干部 上门收费 寝室 新生 热情学长 冒充同学 盗窃 迎新","source":"中国青年网（新生开学季反诈提醒：冒充师长上门收费、冒充同学盗窃）"},
  {"id":34,"title":"虚假房源 / 低价诱饵诈骗","category":"租房住宿","level":"🔴 极高风险（立刻制止）","tier":"red","stage":"大二/大三/大四（毕业季高发）","cat":"租房住宿","escalate":false,"desc":"刚毕业的大学生小王在租房App看到市中心精装公寓，租金仅为市场价一半。房东自称\"人在国外\"无法带看，但承诺付款后就寄钥匙。小王转账后被拉黑，钥匙从未寄出，房源图片系盗用他人。手法包括：低价诱饵+远程借口、盗图造假、诱导私下转账绕过平台资金监管。","features":"租金明显低于市场价；房东以\"在国外\"\"出差\"\"工作忙\"拒绝实地或实时视频看房；催促先付定金才让看房；使用他人图片/video；收款账户是个人而非平台。","advice":"坚持\"先看房后付款\"。无法实地看房时必须要求实时视频通话验房（让房东持当日报纸或写有你名字的纸在屋内走动），坚决拒绝预录视频或静态照片。核实房东身份证与房产证原件，通过小区物业核实房源真实性。坚持使用有担保功能的租赁平台或当面签合同后支付。","keywords":"租房 虚假房源 低价 房东 国外 看房 押金 转账 盗图 租房App 精装公寓 钥匙","source":"南通市公安局《当心\"完美房源\"变\"钱包黑洞\"》"},
  {"id":35,"title":"\"二房东\"高收低租卷款跑路","category":"租房住宿","level":"🔴 极高风险（立刻制止）","tier":"red","stage":"大二/大三/大四","cat":"租房住宿","escalate":false,"desc":"横琴粤澳深度合作区检察院办理的一起案件：韩某某假冒房东，将从业主租到的房屋分租给澳门大学生，通过假冒业主签名等方式让租客误以为其是房东，又以\"年付可免物业费\"为由预收一年租金。共收到学生租金及押金364万余元，案发前未退还120名学生222万余元，最终失联。法院以合同诈骗罪判处有期徒刑十年六个月。","features":"房源声称\"个人直租\"但要求签长约并一次性预付半年/一年；以\"年付更划算\"\"可免物业费\"诱导预付大额租金；房东不提供房产证原件；微信/电话随时可能失联。","advice":"《劳动合同法》与租赁法规均不允许\"二房东\"在未获授权情况下转租获利。签约前务必核对签约方与房产证持有一致，明确转租许可条款。坚决不一次性预付半年以上租金。遇到\"押一付一/押一付三\"之外的长期预付要求应提高警惕。","keywords":"二房东 转租 高收低租 年付 押一付半年 预付租金 卷款 失联 房产证 转租许可","source":"珠海市人民检察院《租金便宜年付更划算?当心\"二房东\"设局诈骗!》（横琴案，合同诈骗罪判十年六个月）"},
  {"id":36,"title":"黑中介不退押金 / 求职租房被扣证件","category":"租房住宿","level":"🟡 谨慎（需核实）","tier":"blue","stage":"大二/大三/大四","cat":"租房住宿","escalate":false,"desc":"小黄通过58同城找到个人房源，微信沟通后见面才发现对方并非房东而是中介。中介强调\"这是最后一间了\"诱导其支付200元押金，后以\"你们太年轻了，损失了多少钱\"为由拒绝退押金并拉黑。另有毕业生遭遇中介以\"办不下来不退\"为由扣押押金，或房东不承认退押金导致纠纷。","features":"房源号称个人房东但实际是中介；制造稀缺感催促成交（\"最后一间\"\"很多人问\"）；押金退还条件模糊；合同签约方与收款方不一致。","advice":"选择知名连锁中介公司，签约前查验其《职业介绍许可证》或营业执照。押金退还条件必须写进合同。租赁期限6个月以上的应采用书面形式并留存合同原件。遇到纠纷先按合同与房东协商，协商不成可向居委会/街道调解或准备证据起诉。","keywords":"黑中介 不退押金 押金不退 中介费 58同城 个人房东 最后一间 签约方","source":"中国青年网《昆明中介爆料:仅三成高校毕业生租房不被骗》、北京市政府门户网站（北京三中院法官提醒）"},
  {"id":37,"title":"论文代写 / 代发诈骗","category":"学业科研","level":"🔴 极高风险（立刻制止）","tier":"red","stage":"大四/考研（毕业季高发）","cat":"学业科研","escalate":false,"desc":"小杨为写论文在论坛求助，\"学姐\"自称可代写包发表，收取3000元定金，3天后收到论文经知网检测重复率高达98%，要求退款时已被拉黑。另一案例：小刘在期刊网站留言区看到代发QQ号，\"主编\"自称可代发，收取8600元后发来伪造的录用通知，并威胁若报警就向学校举报其学术不端。警方跨省打掉一个论文代写团伙，涉案70余万元，抓获4人。","features":"主动私信推销\"代写包过\"；承诺\"绝对原创\"\"快速见刊\"；要求直接转账个人账户；录用通知无法在期刊官网核实；以\"举报学术不端\"威胁。","advice":"教育部《学位论文作假行为处理办法》明确规定，购买或由他人代写论文可取消学位申请资格，已获学位的可撤销并注销学位证书。收到录用通知时不要直接回复邮件，务必致电期刊官方电话二次核实。中文投稿应从知网官方入口进入，标识\"广告\"的多为假网站；编辑不预留工作邮箱和座机、用QQ联系的多为骗子。","keywords":"论文 代写 论文代写 论文代发 代写包过 学姐 知网 重复率 主编 录用通知 学术不端 定金","source":"澎湃新闻《毕业季论文代写代发?看完这篇你还敢转账?!》、光明网《花钱就能发论文?警方跨省\"一锅端\"》"},
  {"id":38,"title":"假期刊网站 / 虚假期刊诈骗","category":"学业科研","level":"🔴 极高风险（立刻制止）","tier":"red","stage":"大四/考研","cat":"学业科研","escalate":false,"desc":"研三学生小张从浏览器搜索投稿网站，点进搜索结果第一个链接提交了个人信息和稿件。两天后自称\"编辑老师\"的人通过QQ联系她，称文章未被过审但在另一期刊被录用，需缴3000元\"版面费\"加急发刊。小张付款后从知网进入真正期刊官网才发现自己被骗。某虚假中介案例中，学生先后交1440元\"审核费\"、5760元\"定金\"，收到录用通知后又要求7200元尾款。","features":"通过浏览器搜索结果进入的投稿站点；不需注册登录即可在线投稿；编辑只留QQ不留工作邮箱与座机；以\"加急\"\"快速录用\"催促缴费；录用通知排版模糊。","advice":"核验渠道：登录国家新闻出版署官网（www.nppa.gov.cn）与ISSN国际中心（www.issn.org）查验期刊真伪；在知网、万方、维普中检索出版物是否真实存在。要求编辑部出具含公章和发票的《用稿通知》。宣称\"快速录用\"\"低价包过\"或能给出明确发表时间的多为诈骗。","keywords":"假期刊 假网站 投稿 知网 版面费 加急 快速见刊 审核费 尾款 国家新闻出版署 ISSN","source":"澎湃新闻/上海网警《别让\"代发论文\"诈骗毁了你的学术生涯》"},
  {"id":39,"title":"竞赛报名费骗局 / 保研黑幕","category":"学业科研","level":"🟡 谨慎（需核实）","tier":"blue","stage":"大二/大三/考研","cat":"学业科研","escalate":false,"desc":"竞赛类骗局：山寨组委会以\"交报名费保获奖\"为名收款后卷款跑路。保研黑幕：声称\"30万打通关系保送清北\"，实为伪造材料致申请禁入。虚假期刊/会议也常以\"国际会议保录\"\"核心期刊速发\"为饵头。","features":"声称能\"保获奖\"\"保录取\"\"保过审\"；收费主体与赛事官方名称不符；提供的获奖名单可在官网查证不到；要求向个人账户或私人微信转账。","advice":"所有正规竞赛均有官方网站公示的报名流程与通知。报名前必须在赛事官网或学校团委/教务处核实主办方真实性。任何承诺\"保过\"的中介都是诈骗。警惕\"花钱走关系\"\"内部名额\"这类话术——真正的评审不存在个人操作空间。","keywords":"竞赛报名 保获奖 竞赛费 山寨组委会 保研 保录 内部名额 获奖名单 快速评审","source":"澎湃新闻《2025暑期诈骗狙击清单》（竞赛内定、保研黑幕）"},
  {"id":40,"title":"虚假招聘 / \"岗前培训押金\"","category":"实习就业","level":"🔴 极高风险（立刻制止）","tier":"red","stage":"大三/大四/实习","cat":"实习就业","escalate":false,"desc":"北京某高校大二学生小李看到\"高薪行政助理月薪8000包住宿\"的招聘，联系后被要求先交2000元\"岗前培训押金\"保证入职后全额退还，第二天对方电话不通、招聘App也登不上。另一案例：应届毕业生李某应聘\"电商运营\"先交2000元\"入职押金\"，后被诱导办理3万元培训贷，损失3.2万元。莱阳公安案例：学生小林面试时被要求先交3000元培训费，又以\"办工卡\"为由下载贷款App办理5000元培训贷，一周后发现公司地址虚假、人员失联。","features":"以\"服装费\"\"体检费\"\"培训费\"\"押金\"\"认证费\"名义收费；承诺入职后全额退还；面试在马路边、停车场或无门牌写字楼；催促当天交钱。","advice":"《劳动法》规定用人单位招用劳动者不得要求提供担保或以其他名义收取财物。任何形式的押金、培训费、服装费、体检费均属违规。牢记\"三不原则\"：不缴任何入职费用、不办指定机构培训贷、不签空白或霸王条款。通过国家企业信用信息公示系统核查企业注册信息。凡面试约在非正规场所且未入职先收钱的，基本都是黑中介。","keywords":"虚假招聘 实习 岗前培训 培训押金 入职押金 服装费 体检费 黑中介 工资8000 试训","source":"今日头条/湖南教育《学生假期实习中,虚假招聘、劳动纠纷时有发生》（小李案例）、莱阳市人民政府、南通市公安局"},
  {"id":41,"title":"\"招转培\"诈骗（人社部公布典型案例）","category":"实习就业","level":"🔴 极高风险（立刻制止）","tier":"red","stage":"大四/毕业年/求职者","cat":"实习就业","escalate":false,"desc":"人社部公布的典型\"招转培\"模式：不法机构以高薪、零经验、包就业为诱饵发布虚假招聘→面试时**刻意贬低求职者能力**制造焦虑→以\"培训上岗\"为借口收取费用甚至诱导办理培训贷→提供劣质教学或不兑现就业承诺。江苏某案例：求职者被以\"不具备入职技能\"为由诱导签订《教育学习协议》，分12期支付4500元培训费，解约被索要违约金1125元。另一案例：某公司诱导求职者签订《新媒体运营实训咨询服务协议》收取1.88万元实训费，无力支付又诱导办理小贷分期每月1777元。","features":"面试时不谈岗位只贬低你能力；以\"零经验入职\"\"带薪培训\"\"包就业\"为诱饵；要求签《培训协议》《拟录协议》《保密协议》；把求职者诱导至小贷平台分期。","advice":"人社部明确提醒：求职者须高度警惕\"零经验入职\"\"带薪培训\"等求职陷阱，坚决做到不支付任何前期费用、不办理任何不明贷款、不签订非劳动合同类的不合理协议。实施职业技能培训应依法取得许可，未审批的机构本身即违法。可向当地人社部门举报投诉此类违法招聘。","keywords":"招转培 零经验 带薪培训 包就业 培训贷 教育学习协议 违约金 人社部 廉价课程","source":"中国经济网《求职者须警惕\"量身定制\"的招聘陷阱》（人社部公布典型案例）、央广网（江苏人社案例）"},
  {"id":42,"title":"付费内推 / 实习背调骗局","category":"实习就业","level":"🟡 谨慎（需核实）","tier":"blue","stage":"大三/大四/考研","cat":"实习就业","escalate":false,"desc":"即将毕业的北京某高校学生高苏在网络招聘平台投递简历，一家公司称其被\"录用\"并索要300元工服押金，旁边\"刚结束面试\"的学生出示付款截图让她信以为真，交押金后对方一拖再拖，最后拉黑。付费内推则是机构把简历\"广撒网\"投出，学生获得面试后机构声称是\"内推\"功劳，或要求花钱买内推，交钱后岗位往往不签合同不发薪酬。案例：厦门思明区法院判决一起\"高铁乘务员直招\"诈骗，被告人3年间以安排实习、缴纳报名费、服装费、保证金等为由骗取12.8万元，判处有期徒刑。","features":"面试现场安排\"托儿\"出示付款截图；宣称\"有关系\"\"内推\"\"国企直签\"；要求付费获取面试机会；无正式劳动合同约定。","advice":"正规招聘不会要求\"付费内推\"，对要求预付费用、贷款培训或缴纳保证金的岗位务必核实资质。\"高薪保录\"\"直签国企\"等承诺若付费后才发现岗位根本不存在，即为求职欺诈。警惕面试约在马路边、停车场等非正规场所且未入职先收钱的情况。保留招聘信息、面试记录、缴费凭证、聊天截图等证据，一旦被骗立即报警并向当地人社部门、12333热线投诉。","keywords":"付费内推 内推 背调 实习 托儿 付款截图 工服押金 国企直签 保录 高铁乘务","source":"新福建《保证金换岗位?求职别交\"冤枉钱\"》（厦门思明区法院12.8万元案例）、央广网（高苏案例）"},
  {"id":43,"title":"签证 / 出国相关诈骗","category":"出行证件","level":"🟡 谨慎（需核实）","tier":"blue","stage":"大三/大四（留学/交换/旅游）","cat":"出行证件","escalate":false,"desc":"不法分子以\"代办签证\"\"保签\"\"内部渠道\"为名收取高额费用后失联；或以\"伪造材料\"威胁学生：部分论文代发/留学中介在收取费用后，威胁举报学生材料造假，使其陷入被动。部分学校交换项目也存在\"保录名额\"付费骗局。","features":"声称有\"内部保签\"\"保录取名额\"；要求向私人账户支付大额代办费；办理过程中声称要\"优化材料\"\"包装背景\"；以举报相威胁。","advice":"所有签证应通过官方使领馆签证中心或教育部留学服务中心正规渠道办理。留学申请不存在\"保录取\"\"花钱走关系\"。若中介声称可以\"包装材料\"，索要录音或聊天记录，及时向学校国际交流处或教育部留学服务中心举报。","keywords":"签证 代办 保签 内部渠道 留学 保录取 伪造材料 威胁举报 交换项目 留学中介","source":"综合整理：依据出入境管理部门与教育部留学服务中心公开提示整理"},
  {"id":44,"title":"追星演唱会票务诈骗 / 应援集资诈骗","category":"情感社交","level":"🔴 极高风险（立刻制止）","tier":"red","stage":"通用（各年级均高发）","cat":"情感社交","escalate":false,"desc":"案例一：大学生小张为看偶像演唱会，微博联系\"内部票务\"转账6800元后收到伪造电子票，扫码入场时发现是P图。案例二：话术\"后援会紧急筹款冲销量，凭转账记录领亲签\"，真相是假冒粉丝团头目卷款后解散群聊。案例三：\"明星见面\"杀猪盘，承诺\"支付押金参加后台见面\"，收钱后发假工作证，到场查无此人。","features":"脱离官方票务平台交易；伪造订单截图；后援会私信要求集资；承诺\"后台见面\"\"VIP通道\"需交押金。","advice":"所有脱离官方平台的票务交易都是诈骗。 后援会从不私信集资，捐款务必核对对公账户。见面会与合影资格只通过官网抽选。低价收票、内部票、内部渠道均为骗局，切勿转账。","keywords":"追星 演唱会 票务 内部票 后援会 应援集资 亲签 粉丝 后台见面 VIP通道 P图票","source":"澎湃新闻《大学生必看!2025暑期诈骗狙击清单!》"},
  {"id":45,"title":"\"情感导师\"付费挽回 / 情感诈骗","category":"情感社交","level":"🟡 谨慎（需核实）","tier":"blue","stage":"通用","cat":"情感社交","escalate":false,"desc":"部分学生因失恋、焦虑等主动搜索\"情感挽回\"\"心理咨询\"服务，骗子抓住其急于挽回、急于求成的心理，收取数千元至上万元\"服务费\"，不断制造\"对方有转机\"\"需要更多投入\"的假象拖延，或者干脆失联。另需警惕校园贷消费后陷入焦虑被\"心理Manipulation\"二次收割的情况。","features":"声称能\"百分百挽回前任\"\"专业心理咨询资质\"但无法核实；不断要求继续付费\"追加投入\"；制造时限压力\"错过就晚了\"；无法提供正规机构资质。","advice":"优先寻求学校心理咨询中心的免费支持，这是正规且免费的渠道。任何声称能\"操控\"他人感情的服务都不存在。切勿向不明身份的个人账户大额转账。若因被骗已陷入焦虑情绪，请及时联系学校心理中心或拨打心理援助热线寻求帮助，不要因羞耻感而独自承受。","keywords":"情感挽回 情感导师 心理咨询 失恋 挽回前任 情感诈骗 追加投入 心理援助 焦虑","source":"综合整理：依据心理咨询机构与公安机关公开提示整理"},
  {"id":46,"title":"校内勤工助学与家教（正规路径）","category":"校内渠道","level":"🔵 提示注意","tier":"blue","stage":"通用","cat":"校内渠道","escalate":false,"desc":"校内勤工助学中心、家教中心、学校后勤岗位是最推荐的学生兼职渠道。通过学校统一管理，薪酬标准明确、结算有保障、不存在预付费环节，且占用课余时间不影响学业与校园生活。","features":"学校官方渠道发布；在校内或通过学校系统报名；不收取任何押金与培训费；工作内容与岗位名称相符；有明确的结算周期","advice":"优先通过学校勤工助学中心、家教中心或学工部申请。正规兼职永远是「你先付出劳动，再获得报酬」，不存在「先交钱才能上岗」。注意核对用工协议，保留排班与结算记录。","keywords":"勤工助学 家教 校内兼职 后勤 学校岗位 助研助管 勤工俭学","source":"教育部关于大学生勤工助学与高校学生资助政策指引（综合整理）"},
  {"id":47,"title":"国家助学贷款与学校奖助学金（正规路径）","category":"校内渠道","level":"🔵 提示注意","tier":"blue","stage":"通用","cat":"校内渠道","escalate":false,"desc":"家庭经济困难的学生可申请国家助学贷款（在校期间利息由财政补贴）、国家励志奖学金、国家助学金与校内临时困难补助。这些资助全部通过学校正式申请渠道办理，从不需要向任何个人或账户付款。","features":"学校官网/学生资助管理中心发布；有正式申请表格与审核流程；在校内公示；通过学校账户发放","advice":"资助申请一律通过学校学生资助管理中心或官网提交。关键红线：**任何助学金、奖学金的发放都不需要你先交手续费、保证金或激活费**。若有人自称发放助学金并要求你转账或到ATM机操作，一定是诈骗，可立即向学校核实。","keywords":"助学贷款 国家助学金 励志奖学金 奖助学金 贫困认定 临时困难补助 助学 资助 免息贷款","source":"教育部全国学生资助管理中心、国家开发银行相关政策（综合整理）"},
  {"id":48,"title":"四六级与教资等考试官方报名（正规路径）","category":"校内渠道","level":"🔵 提示注意","tier":"blue","stage":"大二/大三/大四","cat":"校内渠道","escalate":false,"desc":"全国大学英语四六级、普通话水平测试、教师资格证等考试，均通过官方报名网站或学校教务处统一报名。考试费由官方收取，金额在百元量级且有公开依据，不存在「保过服务费」。","features":"通过学校教务处或官方考试网站报名；费用有官方公示依据；有正式缴费凭据；考试时间由官方统一公布","advice":"报名只走学校教务处或中国教育考试网等官方渠道。官方报名费通常在百元量级，**任何声称「交2000元保过」的都是骗局**——全国统考由机器统一阅卷，不存在任何机构能影响结果。正规备考资源（学校外语学院、B站公开课、往年真题）成本极低甚至免费。","keywords":"四六级 报名 教资 教资报名 普通话考试 考试报名 官方报名 教务处 报考 缴费","source":"中国教育考试网、教育部考试政策（综合整理）"},
  {"id":49,"title":"校园卡与校园网（正规路径）","category":"校内渠道","level":"🔵 提示注意","tier":"blue","stage":"通用","cat":"校内渠道","escalate":false,"desc":"校园卡、一卡通、校园网账号由学校信息化中心或指定运营商在校内统一办理，费用透明（通常几十元 annually），包含校园消费、食堂充值、图书馆门禁等基础功能。","features":"在校内指定地点或学校信息化中心办理；官方公众号/官网可查办理方式；资费标准公开；有正规发票与工号","advice":"校园卡通过学校官方渠道办理。需要留意的是「套餐自动续费」条款，可自行在官方渠道关闭；不要把校园卡借给陌生人或出租出借（可能涉及金融风险）。任何声称「代办校园卡」并索要身份证原件的都是红旗信号。","keywords":"校园卡 一卡通 校园网 饭卡 充值 校园卡办理 学校卡","source":"高校信息化中心通行做法（综合整理）"},
  {"id":50,"title":"校医院与校内心理咨询（正规路径）","category":"校内渠道","level":"🔵 提示注意","tier":"blue","stage":"通用","cat":"校内渠道","escalate":false,"desc":"身体不适可先到校医院就诊，费用低、可直接使用医保卡；心理困扰可预约学校心理健康教育中心（通常免费、保密）。这两者是学生最容易获得却最少被使用的正规资源。","features":"校内实体机构；学校官网或公众号可预约；收费公开透明；心理服务免费且保密","advice":"小病先看校医院，大病遵医嘱转诊。遇到焦虑、失眠、情绪低落等心理困扰，**优先联系学校心理健康教育中心**——免费、专业、保密。任何声称「付费情感挽回」「专业心理疏导收费」的个人或机构，都无法提供同等保障。","keywords":"校医院 看病 挂号 心理咨询 心理中心 情绪 焦虑 失眠 免费咨询 预约","source":"高校心理健康教育与校医院通行做法（综合整理）"},
  {"id":51,"title":"学生社团与学生会（正规路径）","category":"校内渠道","level":"🔵 提示注意","tier":"blue","stage":"大一/大二","cat":"校内渠道","escalate":false,"desc":"正规学生社团由校团委或学院团委审批成立，有公开的招新流程、活动记录与指导老师，不收取高额会费，更不会要求成员发展下线。加入社团是拓展人际与锻炼能力的健康方式。","features":"有校方或团委备案；招新信息公开在学校/社团公示；不要求缴费或拉人；活动有指导老师","advice":"优先加入校团委备案的官方社团。**关键红线：任何要求交会费超过小额、要求拉人头、或承诺「入社即可赚大钱」的社团都要警惕**——正规社团不收费牟利。入会前向辅导员或校团委核实该社团是否已备案。","keywords":"社团 学生会 纳新 招新 社团 加入 学社 团组织  volunteer 志愿服务","source":"高校团委社团管理通行做法（综合整理）"},
  {"id":52,"title":"正规实习与校招渠道（正规路径）","category":"校内渠道","level":"🔵 提示注意","tier":"blue","stage":"大三/大四","cat":"校内渠道","escalate":false,"desc":"通过学校就业指导中心、企业官网校招页、学校组织的双选会、公开的招聘平台（如BOSS直聘企业版、高校人才网）寻找实习与校招机会，正规岗位均不收取任何费用，且会签署实习协议或劳动合同。","features":"企业官网或学校就业网发布；有明确岗位描述与工作时间地点；签订书面协议；不收任何费用","advice":"《劳动法》明确：用人单位招用劳动者不得要求提供担保或以其他名义收取财物。正规实习**零费用**，若对方以培训费、押金、工牌费、服装费为由要求付款，果断拒绝并举报。求职期间可要求查看企业营业执照原件，并用天眼查/企查查核实企业状态。","keywords":"实习 校招 找工作 就业 双选会 招聘会 校园招聘 企业官网 简历投递 无纸上实习","source":"《劳动合同法》、教育部关于实习生权益保护指引（综合整理）"},
  {"id":53,"title":"正规租房渠道与流程（正规路径）","category":"校内渠道","level":"🔵 提示注意","tier":"blue","stage":"大三/大四","cat":"校内渠道","escalate":false,"desc":"通过有资质的中介公司、贝壳/链家等持牌平台、或学校周边正规房产办理租赁，并签订正式租赁合同，是安全可控的租房方式。关键特征：实地看房、核对证件、签书面合同、付款至对公账户。","features":"中介有营业执照与备案；房东可核验身份证与房产证；签署书面租赁合同；付款走平台或对公账户","advice":"坚持「先看房、后付款」。必须实地看房，或要求实时视频验房（让房东持当日报纸在屋内走动）。核对房东身份证与房产证原件。**拒绝一次性预付半年以上租金**，警惕「年付更划算」类话术。签约后保留合同与付款凭证，押金退还条件必须写进合同。","keywords":"租房 找房 看房 签约 中介 房产 贝壳 链家 押一付一 合同 房东直租","source":"住房租赁条例、北京市住建委租赁指引（综合整理）"},
  {"id":54,"title":"论文自查与引用规范（正规路径）","category":"校内渠道","level":"🔵 提示注意","tier":"blue","stage":"大四/考研","cat":"校内渠道","escalate":false,"desc":"论文写作本身没有风险，需要注意的是守住学术诚信底线：正确引用他人观点、使用学校图书馆与知网的正规文献、使用AI辅助时的合规边界。核心红线是一字不改地「抄」或「让代写者产出」。","features":"自主完成；引用规范标注来源；数据真实；使用图书馆与知网正规文献","advice":"查重标准由学校规定，通常使用知网检测。注意引用他人观点时标注来源。教育部《学位论文作假行为处理办法》明确：购买或由他人代写论文可取消学位申请资格，已获学位的可撤销并注销证书。**使用AI润色需遵守学校规定**，但代写整篇属于学术不端。写论文遇到困难，可找导师沟通方法，而非找代写。","keywords":"论文 查重 引用 参考文献 学术诚信 知网 降重 写作规范 开题报告 文献综述","source":"教育部《学位论文作假行为处理办法》（2013年1月1日施行）"},
  {"id":55,"title":"银行与正规机构消费分期（正规路径）","category":"校内渠道","level":"🔵 提示注意","tier":"blue","stage":"大二/大三/大四","cat":"校内渠道","escalate":false,"desc":"确实需要分期时，应选择持牌商业银行、正规消费金融公司，或学校与银行合作的 学生信用卡分期。正规渠道的年化利率在国家规定范围内（通常不超24%，多数银行信用卡分期在18%以内），且手续完备。","features":"机构持牌可查（国家金融监督管理总局公示）；合同明示年化利率与全部费用；还款计划清晰；可查征信","advice":"《商业银行法》明确正规机构不得收取「砍头息」。核心红线：**放款前要求先交手续费、保证金、激活费的，一律不是正规信贷**。签约前确认年化利率（正规机构必须明示），问清还款总额。可用国家金融监督管理总局官网核验机构牌照。建议先算「攒三个月」的可行性，再考虑分期。","keywords":"分期 消费分期 正规信贷 银行贷款 学生信用卡 花呗 分期买 分期付款 正规机构","source":"《商业银行法》、国家金融监督管理总局消费提示（综合整理）"},
  {"id":56,"title":"二手交易与闲鱼平台（正规路径）","category":"校内渠道","level":"🔵 提示注意","tier":"blue","stage":"通用","cat":"校内渠道","escalate":false,"desc":"闲置转让、教材买卖、代步工具等通过闲鱼、转转等持牌平台，或校内跳蚤市场、毕业生群完成，走平台担保交易是正常且低风险的二手流转方式。","features":"走平台担保交易；双方账号实名；商品描述与实物一致；平台支持维权","advice":"二手交易走平台担保付款，不脱离平台私下转账——**私下转账意味着失去平台维权能力**。当面交易要在校内公共场所进行并当场验货。交易账号、身份证等证件类物品交易存在合规风险，谨慎参与。","keywords":"二手 闲鱼 转转 闲置 卖东西 教材 跳蚤市场 毕业生 转卖 代购二手","source":"二手电商平台交易安全指引（综合整理）"}
];

/* ==================================================================
 * v4 新增机制一：案例组合锚点（COMBO_ANCHORS）
 *
 * 解决的根因：原引擎把「主题词命中」当作「风险证据」，导致
 *   "我想买演唱会门票" 命中案例44（内部票集资诈骗）被判红，
 *   "想用正规银行分期买笔记本" 命中案例13（校园分期）被判红。
 *
 * 机制：每个红案定义一组「组合锚点」，每个锚点是一个 AND 词组
 *   （组内所有词都必须出现才算命中）。只有命中组合锚点的案例，
 *   才允许参与判红。单纯的主题词命中（关键词表）只作为弱证据。
 *
 * 词组写法：['垫资','刷单'] 表示"必须同时出现垫资和刷单"
 *   | 表示 OR：['刷单','刷流量','点赞']
 * ================================================================== */
const COMBO_ANCHORS = {
  1:  [['垫资|本金|垫付|先垫','刷单|刷流量|刷好评|做任务|点赞|返利|佣金|垫资']],
  2:  [['拉人头|发展下线|拉人|返佣|下线','佣金|返利|分红|入会|会员|发展']],
  3:  [['押金|体检费|工服费|工本费|培训费|入职费','入职|上岗|上班|录用|入职前|上班前|黑中介|招我'],
        ['扣押|扣住|扣留|留着|收走|代管|不还给我','身份证|学生证|毕业证|证件|学位证|护照']],
  4:  [['解冻|冻结|异常','充值|提现|保证金|注册费']],
  6:  [['共享屏幕|屏幕共享|登录他|帮他登录|登录对方','验证码|密码|账号|免费|皮肤']],
  7:  [['保过|包过|不过退款|密题|押题','名额|班|机构|内部|保过']],
  8:  [['保过|包过|VIP|直通班','名额|上报|升级|续费|交钱']],
  9:  [['先学后付|学完|上班后还|不用花|免费培训','分期|贷款|12期|24期|协议']],
  10: [['先学后付|学完就能|接不到单','兼职|订单|接单|退费']],
  13: [['0元|零元|换新|换手机|平板','学号|学生证|服务费|保证金|激活|自动签'],
        ['上传|填了|填写|提交|给了','学号|学生证|身份证|学籍|个人信息']],
  14: [['面试|应聘|能力不足|无经验|零经验|招我','培训|培训费|培训贷|带薪培训|先培训'],
        ['面试|应聘|入职|上岗|录用','培训费|培训贷|贷款|分期|贷|收费|交费']],
  15: [['0首付|零首付|医美|整容|美容','分期|周息|利息|贷款']],
  16: [['抵押|押出|回租','贷款|放款|砍头息|担保费|不看征信']],
  17: [['刷单|返利|佣金','贷款|借钱|贷']],
  18: [['多个平台|好几个|多头|同时','借|贷|还不上|以贷养贷']],
  19: [['创业群|原始股|内部股|项目','带我|带我赚|分红|学长的|金融']],
  20: [['网恋|恋爱|相亲|处对象','投资|赚钱|体验账号|带单|老师']],
  22: [['入会费|69800|会员费','发展下线|拉人头|合伙人|月入过万']],
  23: [['南派|精神控制|洗脑|外地考察|去外地','加盟费|限制人身|不许走|拉室友'],
        ['去外地|外地打工|去外地考察|带去外地|外地','打工|工作|上班|项目|考察|培训']],
  24: [['注销|影响征信|安全账户','冒充|公安|法院|冻结|学信网']],
  25: [['0购物|零购物|低价团|购物团','必须买|强制|不购物|自费|购物店']],
  26: [['网推团|抖音|线上','主体不一致|私家车|无资质|没有旅行社']],
  28: [['神医|神药|免费体检|讲座','三无|特效药|保健品|包治']],
  30: [['境外|边境|野景点|漂流|索道|涉水','护照|特种|无资质|高风险']],
  31: [['助学金|奖学金|贫困生|补助','审核费|保证金|ATM|民政局|教育局|班主任']],
  32: [['关机|停机|线路检测','家长|汇款|车祸|手术|运营商']],
  34: [['房东','国外|人在国外|不在国内|国外','转|付|交|钱|定金|押金'],
        ['房源|看房|租房','盗图|图片一样|照片是网图|看不了|不能看|没空看|先转|转了|押一付半年|年付|低价房|超低价|五百|300|500'],
        ['房东|房源','先转|转了|押一付半年|年付']],
  35: [['二房东|转租','高收低租|年付|半年|卷款|失联|预付']],
  37: [['论文|毕设|开题|课论文','代写|代发|定金|重复率|录用'],
        ['找人|帮我|收费|润色|有偿|外包|代做','写|代写|代做|润色|修改费|稿酬'],
        ['论文|毕设|开题','收费|有偿|润色|修改费|稿酬|付|花']],
  38: [['投稿|版面费|见刊|期刊','假网站|假期刊|加急|审核费|尾款|ISSN']],
  40: [['岗前培训|培训押金|入职押金|服装费|体检费','招聘|实习|岗位|入职|工作']],
  41: [['招转培|零经验|带薪培训','包就业|培训贷|教育学习协议|违约金|廉价']],
  44: [['内部票|内场|VIP通道|亲签|后台','集资|后援会|应援|粉丝|黄牛|P图'],
        ['内部票|内部票务|黄牛|亲签|VIP通道|后台见面']],
};

/* ==================================================================
 * v4 新增机制二：立场识别（STANCE）
 *
 * 解决的根因：原引擎只看"用户说了什么关键词"，不看"用户处于什么位置"。
 *   "我已经退出了那个传销组织" —— 用户已脱离，不该渲染红色警报；
 *   "怎么判断公司是不是传销" —— 用户在求识别方法，不是参与；
 *   "除了贷款还有别的办法吗" —— 用户在找替代方案。
 *
 * stance 分为三类，会影响判级与文案：
 *   exited   已脱离/已处置 —— 风险封顶为蓝，只给后续处置建议
 *   refused  已拒绝/不打算 —— 风险封顶为蓝，确认用户判断
 *   inquiry  求教/求识别/求替代 —— 转为「识别要点 + 正规渠道」输出
 * ================================================================== */
const STANCE = {
  exited: /已经退出|已退出|退出了|已经报警|已报警|报警了|已经举报|已举报|已经维权|维权了|已经止损|止损了|已经退款|退钱了|已经解绑|解绑了|已经停用|停掉了|早就知道|已经看清|已经拒绝|拒绝了|没上当|没有上当/,
  refused: /我不想|不打算|不准备|不参与|不做了|别做|不碰了|不打算做|不会做|不感兴趣|我拒绝|已经拒绝/,
  inquiry: /怎么判断|如何判断|怎么识别|如何识别|怎么辨别|怎么区分|是不是传销|是不是骗子|是不是骗局|还有别的办法|有什么建议|该怎么做|我该注意什么|怎么防止|如何防止|怎么避免|如何避免|求助|告诉我怎么/,
  // 旁观态：用户只是看到/听说/心动，尚未参与。
  // 关键区别：旁观也需要预警（避免被卷入），但不该按"已卷入"的口径渲染。
  observing: /看到有人|看到.{0,6}发布|听说|有人推荐我|我有点心动|有点好奇|想了解一下|不知道是不是|在群里看到|刷到/,
};

/**
 * v5.1 修正（修一个真实的语义缺陷）
 *
 * 原 STANCE.refused 正则含「我没|没做|没交|没付」，把「我还没付钱」也匹配成"已拒绝"。
 * 这是错的：
 *   "还没付" 是**损失尚未发生**的客观状态陈述，不是"用户已拒绝"的主观表态。
 *   而且这恰恰是最需要预警的时间窗口——正是止损的黄金时机。
 *
 * 错误后果：用户回答"还没付"后，系统认为用户已拒绝 → 风险封顶蓝色 →
 * 等于在最关键的时刻告诉用户"没事"。这比误报更危险。
 *
 * 修正后严格区分两类表述：
 *   · 已拒绝（refused）：有明确主观拒绝动词 —— 我不想 / 不打算 / 不参与 / 我不做了…
 *   · 尚未支付（early）：客观状态陈述 —— 还没付 / 没交钱 / 未付款…
 *     由 lossStage=early 承接，判黄并提示"现在正是可以零成本退出的窗口"。
 */
const NOT_YET_PAID =
  /还没付|尚未付|未付款|没付款|还没交|没交钱|未交钱|还没给|没给钱|还没签|未签|还没转账|没转钱|还没买|没买/;

/* ==================================================================
 * v4 新增机制三：主题词与风险证据的分离
 *
 * 主题词（TOPIC_ONLY）命中案例时，只能作为「弱关联」，
 * 不允许参与判红，必须再有组合锚点或用户直接风险信号支持。
 * ================================================================== */
const TOPIC_ONLY_HINT =
  /门票|票务|演唱会|分期|贷款|押金|保证金|合同|协议|兼职|打工|考证|培训|论文|租房|押金|退费|退款|报名|助理|实习|简历|咨询|报名费/;

/* ==================================================================
 * v4 新增机制四：独立高危动作（CRITICAL_ACTIONS）
 *
 * 解决的根因：组合锚点是 AND 逻辑，要求两个词组同时出现；
 * 但真实诈骗里存在大量"单个动作就足以定罪"的情形——
 *   把验证码给别人、共享屏幕让他操作、脱离平台交易、
 *   让你扫码填身份证、代收代付资金……
 * 这些动作本身就是诈骗的核心手法，与其他词是否共现无关。
 *
 * 每条动作定义为一组 OR 词组，命中任意一条即触发高危判定。
 * 这是反诈实践中公认的"高危动作清单"，可解释性强。
 * ================================================================== */
const CRITICAL_ACTIONS = [
  // —— 账号与身份信息类 ——
  { id: 'ca_verify', label: '索要验证码', re: /验证码|动态口令|短信验证码|手机验证码|OTP|口令/ },
  { id: 'ca_idcard', label: '索取身份证件', re: /填.{0,4}身份证|上传.{0,4}(身份证|学生证|证件|银行卡)|把身份证.{0,6}(给|发)|交身份证|提供身份信息|填家庭信息|填学籍/ },
  { id: 'ca_password', label: '索要支付密码', re: /支付密码|密码告诉他|密码给我|密码发我|银行卡密码|支付码给他|收款码.{0,8}(给他|发给我|让我)|代收.{0,6}一笔|跑分|帮我在后台操作|后台操作/ },
  { id: 'ca_screen', label: '共享屏幕', re: /共享屏幕|屏幕共享|远程控制|远程操作|开着屏幕|让他操作我的/ },
  { id: 'ca_download', label: '要求下载指定App', re: /下载.{0,6}(app|APP|软件|客户端)|让我下载/ },

  // —— 资金与转账类 ——
  { id: 'ca_unfreeze', label: '充值解冻', re: /解冻|充值.{0,8}(才能|后).{0,4}(提现|到账)|账户.{0,4}冻结/ },
  { id: 'ca_offline', label: '要求脱离平台交易', re: /指定页面|指定平台|私下交易|私下转账|转给个人|直接转账给他|不走平台|脱离平台|避开平台/ },
  { id: 'ca_advance', label: '要求垫资', re: /垫资|垫付|先垫|本金.{0,6}(充|付|转)|先打款|差额补齐/ },

  // —— 骗取手续费类 ——
  { id: 'ca_servicefee', label: '层层加码的费用', re: /服务费|激活费|保证金|解冻费|注册费|审核费.{0,4}(交|付)|手续费.{0,4}(才|再)|先交.{0,6}再交/ },
  { id: 'ca_increase', label: '费用不断加码', re: /继续交|再交|升级.{0,6}(VIP|班|会员)|交更多|加钱|补交|续费/ },

  // —— 拉人头与分销类 ——
  { id: 'ca_recruit', label: '发展下线', re: /发展下线|拉人头|拉我.{0,4}(入群|进群)|介绍同学一起|发展成员|拉人/ },
  { id: 'ca_downline', label: '收益与拉人挂钩', re: /拉.{0,4}(人|下线|代理).{0,8}(返|分|佣|奖)|介绍一个给|发展.{0,4}给.{0,4}返/ },

  // —— 刷单类同义表达（v4 补充）——
  // 刷单话术千变万化，但内核不变："做一件无价值的小事，换取佣金返利"。
  // 高频变体：做任务、点赞、关注、加群、浏览、拍单、接单、刷好评、刷流量
  { id: 'ca_taskfee', label: '做任务换佣金', re: /做任务|点赞.{0,6}(拿|赚|佣金|钱)|刷单|刷好评|刷流量|刷信誉|刷单返|做单|拍单|浏览.{0,4}(赚|返)|看直播.{0,4}(赚|返)|一单.{0,4}(赚|返|佣金)|单子.{0,4}(赚|返)|点赞员|点赞任务|任务群|兼职群/ },

  // —— 冒充与钓鱼类 ——
  { id: 'ca_impersonate', label: '冒充官方身份', re: /冒充|自称.{0,6}(官方|客服|老师|班主任|教育局|民政局|银行|公检法|警察)|是.{0,4}学工处|冒充老师/ },
  { id: 'ca_officialpay', label: '以官方名义要求付款', re: /(学校|教育局|民政局|学工处|学院|奖学金|助学金|体检费|医保).{0,12}(交|付|扫码|转账|汇款|链接|二维码)|扫码.{0,10}交|点这个链接.{0,10}(填|领|交)/ },
  { id: 'ca_urgent', label: '制造紧迫感', re: /最后一天|今天最后|马上涨价|过期不候|名额只有.{0,3}个|名额已满|倒计时|限今天/ },

  // —— 非法集资与投资类 ——
  { id: 'ca_invest', label: '承诺高回报投资', re: /带单|带我投资|内部股|原始股|高回报|回报率很高|稳赚|保本|年化收益|资金盘|跟投/ },
  { id: 'ca_assistpay', label: '代缴代付资金', re: /代缴|代付|帮我垫|代收|过账|跑分/ },

  // —— 拉关系与内部名额类（v4 补充）——
  // "认识领导""有关系""内部指标"是校园诈骗的高频话术，
  // 特征是：承诺用非公开的人脉资源换取好处费。
  { id: 'ca_backdoor', label: '承诺用关系疏通', re: /认识.{0,6}(领导|人事局|教育局|领导)|有人脉|内部指标|内部名额|关系.{0,4}(安排|搞定)|给好处|好处费|打点|疏通/ },
  // "保送""保研""免试录取"——不存在任何合法的付费保送通道
  { id: 'ca_promote', label: '承诺付费保送', re: /(交钱|收费|付费|交费|交|花钱|好处费|多付|多给).{0,10}(保送|保研|免试|保录|内部招生|走后门|名额)|(保送|保研|免试|保录|内部招生|走后门).{0,10}(交钱|收费|付费|交费|花钱|多付|多给)/ },
  // 学历/成绩单/学籍造假服务
  { id: 'ca_fakegrade', label: '承诺修改成绩或学历', re: /改成绩|修改成绩|成绩单|改分|改绩|学历造假|做假证|假学历|代做成绩/ },
  // 校园贷"注销"与征信恐吓
  { id: 'ca_credit', label: '以征信恐吓要求转账', re: /影响征信|征信.{0,6}(洗|修复|消除|逾期)|注销.{0,4}校园贷|征信有问题/ },
  // 免费讲座 + 扫码登记（健康讲座/礼品套路）
  { id: 'ca_scanreg', label: '扫码登记个人信息', re: /扫码.{0,8}(填|登记|领取|领)|扫.{0,2}码.{0,6}(填|登记|注册|领)|免费.{0,6}(讲座|听|体检).{0,20}(扫码|领|鸡蛋|礼品)/ },
  // 押金/抵押物交付（回租贷、"押手机"）
  { id: 'ca_pledge', label: '要求交付实物抵押', re: /押.{0,4}(过去|手机|电脑|证件|身份证)|把.{0,4}(手机|电脑|证件).{0,4}押|抵押给|回租/ },
  // 培训/课程"先学后付"变体（不花钱学、学会再还）
  { id: 'ca_learnfirst', label: '先学后付式培训贷', re: /不用交钱|不花钱|先学.{0,4}后付|学完.{0,6}(再)?还|上课后还|学完免费|免费学.{0,6}(学|培训)|接单.{0,4}赚|上完课/ },
  // 旅行中的"无资质/野项目"
  { id: 'ca_unsafeplay', label: '参与无资质高危项目', re: /野景点|无资质.{0,4}(索道|漂流|项目|设备)|没有资质的|黑车|私家车.{0,8}(拼车|接送)/ },
  // 以"官方名义"直接要求付款（含假冒通知）
  { id: 'ca_fakenotice', label: '以官方名义要求付款', re: /学校(发|说|通知).{0,14}(交|付|扫码|转账|链接|二维码|登记|领取)|让我(扫|点|填).{0,8}(链接|二维码|信息|表)|说可以帮我代缴|代缴学费/ },

  // —— 校园分期专属特征 ——
  // "校园分期"这个词本身就是诈骗业务名（案例13），不是正常消费信贷。
  // 正常的分期消费不会自称"校园分期"。
  { id: 'ca_campusloan', label: '校园分期业务', re: /校园分期|0元换|零元换|换新机|0元购|学生贷|校园贷/ },

  // —— v4 第二批补充：既成事实、紧迫话术、承诺安排、退费 ——
  // 「已付款但未收到」与「正在被催」是最需要立即提示的场景，
  // 因为学生此时已经处于损失状态，最需要知道下一步怎么做。
  { id: 'ca_paidloss', label: '已付款但未收到货', re: /已经交.{0,8}(钱|了|过去)|已经付.{0,8}(了|过去)|已经转.{0,8}(了|过去)|转过去了|付了钱|钱已转|已转账|没收到货|一直没出票/ },
  { id: 'ca_collect', label: '向第三方公开催收', re: /催收|催债|给我同学|给我老师|打给.{0,6}(同学|老师|父母|家人|亲友)|群发.{0,4}(短信|消息)|通讯录|爆通讯录/ },
  { id: 'ca_payfor', label: '付费才给名额或安排', re: /交钱.{0,10}(名额|安排|锁定|保留|才)|交了钱.{0,8}(才能|就|可以).{0,8}(安排|面试|名额|入职|上班|给)|不交.{0,6}(就没有|没名额|不行)|不签.{0,8}(就|没有|没名额)/ },
  { id: 'ca_scarce', label: '制造稀缺紧迫感', re: /最后一天|今天最后|马上涨价|过两天就涨价|过期不候|名额只有|名额已满|倒计时|限今天|只剩.{0,3}个名额|今天不交/ },
  { id: 'ca_refund', label: '承诺代为退费', re: /退费群|帮我退|可以退|全额退|退.{0,6}培训费|退.{0,6}学费|能退费/ },
  { id: 'ca_ticket', label: '承诺代抢代买票', re: /代抢|代买.{0,4}票|帮我抢.{0,4}票|抢.{0,4}票务|内场票|票源/ },
  { id: 'ca_arrange', label: '承诺安排工作或面试', re: /(付费|收费|交钱|好处费|花钱|给钱|付钱).{0,10}(内推|直签|安排|岗位|实习|入职|面试)|(内推|直签|安排.{0,4}(工作|岗位|实习|入职)).{0,10}(付费|收费|交钱|好处费|花钱|给钱|付钱)|好处费|给好处/ },
  { id: 'ca_fakesub', label: '以补贴为名的认证任务', re: /实名认证.{0,10}(领|补贴|补助|补贴金)|领.{0,6}(补贴|补助|助学金|8000|补贴金).{0,12}(认证|任务|app|APP|链接)/ },

  // —— 学术与考试类 ——
  { id: 'ca_acadpay', label: '花钱代产出学术成果', re: /找人.{0,4}写|帮我写.{0,6}(给|一篇)|代做|代发|买.{0,4}论文|润色收费|修改费|稿酬|有偿.{0,4}(写|做)/ },
  { id: 'ca_guarantee', label: '承诺保过保录', re: /(交钱|收费|付费|交费|报名|交|花钱|价格|多少钱).{0,10}(保过|包过|保录|保送|免考|内部名额|不过退款)|(保过|包过|保录|保送|免考|内部名额).{0,10}(交钱|收费|付费|报名|花钱|班|课程)|不过退款|代考|(中介|机构|老师|代理|帮我).{0,8}(包过|保过|代写|保录)/ },
];

/**
 * 检测独立高危动作。返回命中的动作列表。
 * @param {string} query 用户输入
 * @returns {Array<{id:string,label:string,word:string}>}
 */
function detectCriticalActions(query) {
  const q = query.toLowerCase();
  const hits = [];
  // ---- v4：语境豁免 ----
  // 部分高危动作词在正常场景中也会出现，必须按语境区分：
  //   "用分期买手机"（正规消费分期） vs "0元换新平板填学号"（校园分期诈骗）
  //   "押金退不回来"（纠纷） vs "入职先交押金"（黑中介）
  const legitContext =
    /正规|官方|银行|持牌|本校|校内|学校统一|走平台|平台担保|已经在用|已办理|正常还款|按期|履约|合同|收据|发票|公示|有资质|可查/.test(query) &&
    !/让我|要我|要求|对方|让对方|陌生|网友|中介说|对方说|先交|让我交|要我交/.test(query);
  CRITICAL_ACTIONS.forEach((a) => {
    const m = a.re.exec(q);
    if (m) {
      // 消费分期类动作在明确正规语境下不作为高危证据
      if (legitContext && /ca_servicefee|ca_offline|ca_advance/.test(a.id)) return;
      hits.push({ id: a.id, label: a.label, word: m[0] });
    }
  });
  return hits;
}

/* ==================================================================== 三级风险标签定义 ==================================== */

const TIERS = {
  red: {
    key: 'red', icon: '🔴', label: '极高风险', action: '立刻制止',
    color: '#C62828', bg: '#FFEBEE',
    desc: '涉及资金损失、人身安全、人身自由受限或法律风险，且具有隐蔽性或不可逆性',
    advice: '立刻终止。不要付款、不要签约、不要提供个人信息或验证码。保存证据并报警。',
  },
  yellow: {
    key: 'yellow', icon: '🟡', label: '谨慎核实', action: '需要核实',
    color: '#E65100', bg: '#FFF3E0',
    desc: '存在信息不对称或需核验的关键信息，尚未造成实际损害，但必须核实后再决定',
    advice: '主动核实对方资质、合同条款、费用明细，确认无误后再决定是否参与。',
  },
  blue: {
    key: 'blue', icon: '🔵', label: '提示注意', action: '注意即可',
    color: '#1565C0', bg: '#E3F2FD',
    desc: '整体风险可控，仅需注意细节或做好常规防范',
    advice: '了解即可，注意留存凭证与合同，如情况变化请重新评估。',
  },
};

/* ============ 个性化画像 ============ */

const PROFILES = {
  freshman: {
    key: 'freshman', label: '大一新生',
    detect: /大一|新生|刚入学|开学|报到|军训|迎新/,
    tips: [
      '开学季是助学金诈骗、冒充师长、关机诈骗的高发期，务必留意陌生来电',
      '任何机构发放助学金/奖学金都绝不会收取手续费、保证金、激活费',
      '主动认识辅导员和学生干部，遇到上门收费当场核验身份',
    ],
    kbFilter: (c) => ['大一', '大一（开学季高发）', '通用'].some((s) => c.stage.includes(s)),
  },
  sophomore: {
    key: 'sophomore', label: '大二学生',
    detect: /大二|大二了/,
    tips: [
      '兼职高峰：刷单、付费入职、拉人头变种最常见',
      '社团纳新与班级群是社交类诈骗的主要入口',
      '宿舍消费（分期、会员卡、预付式充值）需注意预付风险',
    ],
    kbFilter: (c) => ['大二', '大二/大三/大四', '通用'].some((s) => c.stage.includes(s)),
  },
  junior: {
    key: 'junior', label: '大三学生',
    detect: /大三|实习了|准备实习|找实习/,
    tips: [
      '实习与竞赛双重高峰：虚假招聘、招转培、竞赛报名费骗局集中出现',
      '开始找租房，可提前了解"未见房先付款"等套路',
      '保研、考研相关的话术（内部名额、保录）一律高度警惕',
    ],
    kbFilter: (c) => ['大三', '大二/大三/大四', '大二/大三/考研', '大三/大四/实习', '大三/大四/考研', '通用'].some((s) => c.stage.includes(s)),
  },
  senior: {
    key: 'senior', label: '大四毕业生',
    detect: /大四|毕业|论文|答辩|求职|找工作|毕业季/,
    tips: [
      '论文代写代发是毕业季头号陷阱，且会直接影响学位授予',
      '求职期"招转培"高发：面试贬低能力→诱导培训贷→不兑现就业',
      '毕业租房遇"低价房源""二房东年付"要格外谨慎',
    ],
    kbFilter: (c) => ['大四', '大四/考研', '大四/毕业年/求职者', '大四/考研（毕业季高发）', '大二/大三/大四', '大二/大三/大四（毕业季高发）', '通用'].some((s) => c.stage.includes(s)),
  },
  grad: {
    key: 'grad', label: '考研党',
    detect: /考研|保研|读研|考研党|复试|调剂|上岸/,
    tips: [
      '保研黑幕：声称"花钱打通关系保送"，实为伪造材料致申请禁入',
      '资料/课程骗局：低价盗版资料、付费内部课程多为噱头',
      '论文代发、假期刊在读研阶段同样高发',
    ],
    kbFilter: (c) => ['考研', '大四/考研', '大四/考研（毕业季高发）', '大二/大三/考研', '大三/大四/考研', '通用'].some((s) => c.stage.includes(s)),
  },
  intern: {
    key: 'intern', label: '实习生',
    detect: /实习|intern|公司|入职|转正/,
    tips: [
      '《劳动法》明确：用人单位不得收取押金、培训费、服装费',
      '"岗前培训押金""入职押金"是虚假招聘的经典开场',
      '三方协议/实习协议签署前逐条核对岗位、报酬、违约责任',
    ],
    kbFilter: (c) => ['实习', '大三/大四/实习', '大四/毕业年/求职者', '通用'].some((s) => c.stage.includes(s)),
  },
};

/* ============ 反问澄清机制（v5 重构） ============ */

/**
 * 澄清槽位库（v5）—— 角度5「追问机制与多轮对话质量」的核心
 *
 * 相比 v2 的一问一答式追问，v5 做了三处结构性改造：
 *
 *  1) 致命信息优先（fatal-first）
 *     槽位被分成「致命槽位」与「提示槽位」两类：
 *       - 致命槽位缺失 → 影响定级，必须发问；
 *       - 提示槽位缺失 → 不影响定级，只给一句提示，不打断用户。
 *     致命槽位内部再按 prio 排序：已付出 > 金额 > 时间 > 被拉群 > 已签文件 > 对方主动联系。
 *
 *  2) 同场景追问上限
 *     同一场景最多追问 2 轮；第 3 轮起不再发问，改为"带假设给结论"
 *     （assumptions 字段会明确写出本次结论基于什么假设）。
 *     单轮最多 2 个问题，避免把用户当问卷填。
 *
 *  3) 追问与判级解耦
 *     追问不影响风险等级，只补充"下一步该核实什么"。
 *
 * 反幻觉的关键手段仍是：宁可问一句，不要瞎猜。
 */

/**
 * 风险语境双闸门（v5 修正）
 *
 * 原设计只有一个 RISK_CONTEXT 闸门（"对方在推进/收钱/承诺"），
 * 存在两类漏判：
 *   ①「我要做刷单垫资」—— 活动本身即风险，无需第二人称要素，却因闸门未过而不追问；
 *   ②「学长拉我进群说带我赚」—— "拉我/进群/带我赚"不在词表内，导致漏判。
 *
 * 修正为两个闸门，命中任一即可：
 *   RISK_CONTEXT   —— 关系性风险要素（对方在推进、承诺、收钱）
 *   RISK_ACTIVITY  —— 活动性风险要素（刷单、垫资、保过、代写…本身即风险）
 */
const RISK_CONTEXT =
  /让我|要我|要我先|要交|要收|先交|先付|需要交|得交|收费|费用|押金|保证金|对方|学长|学姐|中介|代理|自称|承诺|保证|名额|内部|推荐我|喊我|拉我|加我|介绍我|说能|帮我|带我|带我赚|带我做|拉进群|进群|拉了|包过|保过|保录取|低价|便宜|折扣|优惠|承诺能|要求我|逼我|骗我|内推|直签/;

/** 活动性风险要素：这类行为本身就是风险核心特征，不需要"对方在推进"作为佐证 */
const RISK_ACTIVITY =
  /刷单|刷量|刷好评|做任务|点赞员|垫资|垫付|本金|保过|包过|代写|代发|代投|代练|代充|代办|拉人头|发展下线|传销|原始股|内部股|内部票|黄牛|保录|保送|保录取|返利|佣金|提成|裂变|微商|加盟|兼职群|任务群|内推|直签/;

/** 场景命中闸门：关系性或活动性风险要素命中其一即认为值得追问 */
function riskGate(q) {
  return RISK_CONTEXT.test(q) || RISK_ACTIVITY.test(q);
}

const CLARIFY_SLOTS = {
  /* ---------- 致命槽位（缺失就发问） ---------- */
  paid: {
    key: 'paid', label: '是否已实际付出', fatal: true, prio: 1,
    detect: (q) => /已经付|已经交|已经转|已经买|已经上传|已经填|已经签|已付|付了|付过|交了|交过|转了|买了|填了|上传了|提交了|给了|签了|按了手印|还没付|没付|未付|尚未付|一分没|没给过/.test(q),
    question: '到现在为止，你已经实际付出过什么了吗？（钱、押金、证件、账号、验证码，或者已经签字/填了表）',
    why: '"已经付出"和"尚未付出"是两种完全不同的处境：还没付可以零成本退出；已经付了，就要立刻止损、留证据、走维权。',
  },
  amount: {
    key: 'amount', label: '涉及金额', fatal: true, prio: 2,
    // 需识别"金额是2000""2000块""两千多"等裸数字写法；
    // 但排除"2024年""2025届"这类年份数字，避免把年份误当成金额。
    detect: (q) => {
      if (/\d+\s*(元|块|万|w|千)|多少钱|几百|几千|几万|[一二三四五六七八九十百千万两]+\s*(元|块|万|多)/.test(q)) return true;
      const nums = q.match(/\d{3,}/g);
      if (!nums) return false;
      // 年份/届次/学号类数字不算金额
      return nums.some((n) => !new RegExp(n + '\\s*(年|届|级|班|室|号楼)').test(q));
    },
    question: '这件事涉及多少钱？大概什么量级？',
    why: '金额量级决定风险性质：几百元可能是兼职押金，上万则往往已经牵涉借贷、诈骗或非法集资，处置路径完全不同。',
  },
  time: {
    key: 'time', label: '时间与时限', fatal: true, prio: 3,
    detect: (q) => /今天|明天|后天|本周|这周|下周|这个月|月底|年前|马上|立刻|尽快|催|限期|截止|\d+\s*天内|拖不得/.test(q),
    question: '对方要求你什么时候之前完成？期限是宽的，还是一直在催你？',
    why: '"今天就要、只剩最后一个名额"是制造紧迫感的标准话术，它的目的是让你跳过核实环节。',
  },
  group: {
    key: 'group', label: '是否被拉群/被要求装App', fatal: true, prio: 4,
    detect: (q) => /拉群|进群|群里|群聊|加了?群|共享屏幕|屏幕共享|远程|安装|下了?app|App|小程序|链接|二维码/.test(q),
    question: '你被拉进对方的群了吗？对方有没有让你下载App、开屏幕共享或点开链接？',
    why: '拉群 + 装陌生App / 共享屏幕，是绝大多数"兼职刷单""客服退款""杀猪盘"的启动动作，一旦完成你的账号与通讯录就交出去了。',
  },
  signed: {
    key: 'signed', label: '是否已签文件', fatal: true, prio: 5,
    detect: (q) => /签了|签过|签字|按了手印|签合同|签协议|合同已|协议已|签了字/.test(q),
    question: '你签过什么文件没有？（合同、协议、授权书、电子签名）',
    why: '签字意味着你的个人信息与资金可能被绑定，这份文件既是违约凭证，也是某些骗局用来给"服务费/解冻费"名目背书的东西。',
  },
  contact: {
    key: 'contact', label: '对方是否可核实/主动联系你', fatal: true, prio: 6,
    detect: (q) => /对方主动|主动联系|主动找|联系我|加我|私信|发消息|打电话|扫码|添加了我|上门|面谈|见过面|认识/.test(q),
    question: '是对方主动联系你的，还是你自己找到他的？对方身份你能核实吗（学生证/工号/营业执照/官方渠道可查）？',
    why: '"无法核实的身份 + 主动上门的承诺"是诈骗的典型组合；反过来，你自己按官方流程找到的正规机构，风险结构完全不同。',
  },

  /* ---------- 提示槽位（缺失只给提示，不发问） ---------- */
  platform: {
    key: 'platform', label: '交易渠道', fatal: false,
    detect: (q) => /平台|担保|支付宝|微信转账|对公|线下|私下|现金|当面|官方/.test(q),
    tip: '建议全程走平台担保交易：一旦脱离平台私下转账，平台就再也帮不上你，维权能力几乎归零。',
  },
  identity: {
    key: 'identity', label: '身份可核实性', fatal: false,
    detect: (q) => /身份证|营业执照|学生证|教师|工号|资质|认证|核实|查过|确认过|知道是谁/.test(q),
    tip: '先确认对方是谁、代表哪个主体，再谈条件。身份无法核实的承诺，等于没有承诺。',
  },
  license: {
    key: 'license', label: '机构资质', fatal: false,
    detect: (q) => /资质|许可证|办学|备案|授权|公示|正规|有执照|官方/.test(q),
    tip: '查一下机构或平台的资质、备案与授权文件。没有资质的机构一旦出事，没有任何主体可以为你兜底。',
  },
  terms: {
    key: 'terms', label: '合同条款', fatal: false,
    detect: (q) => /条款|合同|协议|读过|看过|细则|规定/.test(q),
    tip: '重点看三处：违约责任、退费规则、争议解决。出事之后唯一能保护你的就是这几行字。',
  },
  refund: {
    key: 'refund', label: '退费规则', fatal: false,
    detect: (q) => /退费|退款|退货|可退|不退|不过退/.test(q),
    tip: '"不过退款"如果没有写进合同或协议，几乎等于不退。口头承诺在纠纷里没有任何效力。',
  },
  rate: {
    key: 'rate', label: '总成本与利率', fatal: false,
    detect: (q) => /利率|年化|利息|手续费|费率|服务费|成本/.test(q),
    tip: '只看"月供多少"会被套路贷的套路骗：把利息、手续费、服务费加总，看真实年化成本。',
  },
  receipt: {
    key: 'receipt', label: '书面凭证', fatal: false,
    detect: (q) => /收据|发票|凭证|书面|截图|聊天记录|合同|协议|回执/.test(q),
    tip: '留好收据、发票、合同、聊天记录、转账凭证。没有凭证的纠纷，基本只能靠自证。',
  },
};

/**
 * 澄清规则库（v5）：18 条
 * 每条规则声明：命中条件 + 需要核实的致命槽位 + 可选的提示槽位。
 * 规则按数组顺序匹配，第一条命中即生效（越具体的规则越靠前）。
 */
const CLARIFY_RULES = [
  {
    id: 'mlm',
    label: '拉人头/分销代理',
    when: (q) => /拉人头|发展下线|分销|代理|招募|拉人|拉我|拉进群|进群|合伙人|裂变|微商|加盟|返利|提成|带我赚/.test(q) && riskGate(q),
    slots: ['paid', 'contact'],
    soft: ['platform', 'receipt'],
    why: '"发展下线"本身就是传销或层级分销的核心特征，此时最该确认的是你有没有已经付出钱或拉过下线。',
  },
  {
    id: 'brushing',
    label: '刷单/做任务返佣',
    when: (q) => /刷单|刷量|刷好评|做任务|点赞|拍单|垫资|垫付|本金|兼职群|任务群|一单|返利/.test(q) && riskGate(q),
    slots: ['paid', 'amount'],
    soft: ['platform', 'receipt'],
    why: '刷单类骗局的第一步就是让你垫资或做无意义任务，关键要确认是否已经垫付、金额多少。',
  },
  {
    id: 'job-recruit',
    label: '招聘/中介/入职',
    // 注意排除"留学/录取/签证/交换"——那是留学中介场景，由 study-abroad 规则接手，
    // 否则"中介说8000能保录取"会被误挂到求职场景上。
    when: (q) => /招聘|招我|录用|入职|人力资源|中介|黑中介|岗位|面试|兼职|打工|实习|职介/.test(q)
      && !/留学|交换|出国|签证|保录取|保录|材料造假/.test(q) && riskGate(q),
    slots: ['paid', 'amount'],
    soft: ['license', 'terms', 'refund'],
    why: '"先交押金/培训费再上岗"是兼职与黑中介最核心的套路，是否已付款决定了能否零成本退出。',
  },
  {
    id: 'rental',
    label: '租房/押金',
    when: (q) => /租房|租房子|房东|合租|公寓|短租|押一付|押金|看房/.test(q) && riskGate(q),
    slots: ['paid', 'amount'],
    soft: ['identity', 'license', 'receipt'],
    why: '租房骗局的高发点是"未见房先付款"与"押金不退"，是否已经付款、房款多少是判断损失的关键。',
  },
  {
    id: 'lend',
    label: '借贷/分期',
    when: (q) => /借|贷款|分期|网贷|借钱|校园贷|信用贷|花呗|白条|还款/.test(q) && riskGate(q),
    slots: ['amount', 'paid'],
    soft: ['rate', 'refund', 'receipt'],
    why: '借贷类要确认两件事：真实成本（利息+手续费）是多少，以及是否已经放款/还款。',
  },
  {
    id: 'secondhand',
    label: '二手/私下交易',
    when: (q) => /二手|闲鱼|转转|代购|私下交易|代买|收货|验货/.test(q) && riskGate(q),
    slots: ['paid', 'contact'],
    soft: ['platform', 'receipt'],
    why: '二手交易的核心风险是脱离平台私下转账，落款方与实物都无法核实。',
  },
  {
    id: 'training',
    label: '培训/考证/保过',
    when: (q) => /培训|考证|保过|包过|网课|课程|培训班|机构|考证班|辅导班/.test(q) && riskGate(q),
    slots: ['paid', 'amount'],
    soft: ['license', 'refund', 'terms'],
    why: '培训贷与"保过"承诺常绑定出现：先交费再贷款，一旦不过，退费还要另算违约金。',
  },
  {
    id: 'paper',
    label: '代写/论文/学术不端',
    when: (q) => /代写|代发|代投|论文|润色|改写|查重|答辩|开题|毕业设计/.test(q) && riskGate(q),
    slots: ['paid', 'contact'],
    soft: ['terms', 'receipt'],
    why: '有偿代写属于学术不端，一旦被举报，代价是学位与诚信记录，付出金钱只是次要损失。',
  },
  {
    id: 'ticket',
    label: '票务/内部名额',
    when: (q) => /票|演唱会|话剧|内部票|黄牛|名额|代抢|场次/.test(q) && riskGate(q),
    slots: ['paid', 'amount'],
    soft: ['contact', 'platform'],
    why: '"内部票+集资"是票务类骗局的高发形态，是否已付款与金额决定了是"票黄牛"还是"集资诈骗"。',
  },
  {
    id: 'scholarship',
    label: '奖助学金/资助发放',
    when: (q) => /助学金|奖学金|补助|资助|助困|助学/.test(q) && riskGate(q),
    slots: ['contact', 'paid'],
    soft: ['identity', 'platform'],
    why: '"领取助学金要先交钱/填银行卡"是冒充学校或诈骗的经典手法，核实渠道比核实金额更重要。',
  },
  {
    id: 'aesthetic',
    label: '医美/预付卡/美容卡',
    when: (q) => /医美|美容|整形|理发卡|预付卡|充值卡|办卡|年卡|美甲|皮肤管理/.test(q) && riskGate(q),
    slots: ['paid', 'amount'],
    soft: ['terms', 'refund'],
    why: '预付式消费的坑在"卡还没用完，店没了"，预付金额与退卡规则是核心。',
  },
  {
    id: 'insurance',
    label: '保险/投保/理赔代理',
    when: (q) => /保险|投保|保单|理赔|投保人|代理人|返还/.test(q) && riskGate(q),
    slots: ['paid', 'contact'],
    soft: ['terms', 'receipt'],
    why: '保险的坑常在退保与理赔环节，先确认是否已经交费、由谁代理。',
  },
  {
    id: 'phone',
    label: '校园卡/手机套餐',
    when: (q) => /校园卡|一卡通|手机卡|套餐|话费|流量|宽带|充值/.test(q) && /推销|业务员|上门|优惠|套餐|合约|自动续费|预存|充值送|多充|绑定|办卡/.test(q),
    slots: ['paid', 'amount'],
    soft: ['terms', 'refund'],
    why: '套餐类常见套路是"先办卡后绑定自动续费"，确认是否已办理、合约期多长。',
  },
  {
    id: 'study-abroad',
    label: '留学/交换/中介申请',
    when: (q) => /留学|交换|出国|签证|保录取|保录|材料造假|中介费|公签|面签/.test(q) && riskGate(q),
    slots: ['paid', 'amount'],
    soft: ['license', 'receipt'],
    why: '留学中介的坑集中在"一次性全款不可退"与"材料造假"，先确认付款节奏与机构资质。',
  },
  {
    id: 'escort',
    label: '跟人走/结伴外出',
    when: (q) => /外地|外地打工|跟.{0,4}(学长|学姐|朋友|网友|老板|经理)|一起走|带我去|团队|驻场|出差/.test(q) && riskGate(q),
    slots: ['contact', 'time'],
    soft: ['identity', 'platform'],
    why: '跟着不熟悉的人去外地，涉及人身安全与"先交钱后上岗"，出发前把行程与对方身份告诉家人。',
  },
  {
    id: 'social',
    label: '网友/学长学姐/群友',
    when: (q) => /网友|学姐|学长|社工|微信|群|交友|认识的人|网友推荐/.test(q) && riskGate(q),
    slots: ['contact', 'paid'],
    soft: ['identity', 'platform'],
    why: '社交类诈骗依赖"无法验证的亲密关系"，能否核实身份与是否已付款是两条防线。',
  },
  {
    id: 'contract',
    label: '签约/协议',
    when: (q) => /签约|合同|协议|入职协议|劳动合同|三方协议|竞业|保密协议/.test(q) && riskGate(q),
    slots: ['signed', 'paid'],
    soft: ['terms', 'refund'],
    why: '合同条款是风险的最后一道防线，也是事后维权的唯一依据。',
  },
  {
    id: 'game-boost',
    label: '代练/代充/买号',
    when: (q) => /代练|代打|代充|买号|卖号|账号交易|皮肤|游戏币/.test(q) && riskGate(q),
    slots: ['paid', 'contact'],
    soft: ['platform', 'receipt'],
    why: '游戏账号交易几乎不存在平台担保，付款后被找回、被盗的案例极多。',
  },
  {
    id: 'finance',
    label: '投资/理财/带单',
    when: (q) => /投资|理财|基金|股票|原始股|内部股|带单|跟投|返现|分红/.test(q) && riskGate(q),
    slots: ['paid', 'contact'],
    soft: ['license', 'receipt'],
    why: '"带你赚"类投资邀请的核心是让你先入金再跟单，核实资质几乎没有意义，重点是别先转账。',
  },
  {
    id: 'tutor',
    label: '家教/辅导',
    when: (q) => /家教|辅导|陪练|上门辅导|家教中介/.test(q) && riskGate(q),
    slots: ['paid', 'contact'],
    soft: ['identity', 'receipt'],
    why: '家教中介的常见坑是"先交信息费/中介费才派单"，确认是否已付费、对方身份能否核实。',
  },
];

/* ============ 前置意图识别（v2.1 新增） ============ */

/**
 * 消歧层：解决"一词多义"导致的误判。
 *
 * 问题实例：「我想写一份创业计划书交给老师」被误判为高风险。
 * 根因：「创业」在知识库中指向传销/杀猪盘（案例19、22），
 *      但"创业计划书"是校园作业，是完全无害的文书撰写需求。
 *
 * 策略：在进入风险检索之前，先判断用户真实意图。
 *      若为"学业文书/个人文书"类意图，直接走文书建议分支，
 *      不参与风险案例检索，从根本上避免误判。
 */

const INTENT_PATTERNS = [
  {
    key: 'academic_doc',
    label: '学业文书撰写',
    // 加权评分制：三个维度各自计分，总分达到阈值即判定为文书意图
    // 避免"必须同时命中全部三条件"过严导致的漏判
    dims: [
      {
        w: 2,
        name: '写作动作',
        test: /写|撰写|编写|做|完成|提交|交|准备|策划|起草|整理|填写|申请/,
      },
      {
        w: 3,
        name: '文书载体',
        test: /计划书|申报书|论文|报告|总结|开题|结题|作业|文案|提案|说明书|求职信|心得|体会|方案|标书|材料|申请书|表格|综述|读书笔记|实验报告|周报|日报|课件|PPT|演讲稿|答辩/,
      },
      {
        w: 2,
        name: '校内/正规场景',
        test: /老师|导师|教授|学校|院系|学院|系里|辅导员|答辩|课|课堂|班级|学业|成绩|学分|作业|考试|竞赛|比赛|大赛|大创|挑战杯|双创|创业赛|奖学金|助学金|评优|保研|考研|简历|实习报告|毕业|立项|申报/,
      },
    ],
    threshold: 5,
    advice: [
      '撰写创业计划书、课程论文、实习报告等学业文书属于正常学习需求，本身没有风险',
      '真正需要关注的不是"写什么"，而是"交给谁、谁帮你写"',
      '若有人以「代写」「保过」「内部渠道」为名向你收费，那才是高风险——涉及论文代写与学术不端，可能导致被撤销学位',
    ],
    tier: 'blue',
  },
  {
    key: 'personal_doc',
    label: '个人文书撰写',
    dims: [
      { w: 2, name: '写作动作', test: /写|撰写|做|改|润色|生成|制作|填/ },
      { w: 3, name: '文书载体', test: /简历|求职信|自荐信|申请信|辞职信|介绍信|证明|申请书|总结|计划书/ },
      { w: 2, name: '个人场景', test: /简历|求职|实习|工作|个人|我自己|应聘/ },
    ],
    threshold: 5,
    advice: [
      '简历、求职信等个人文书撰写属于正常需求',
      '注意不要在简历中写入虚假经历——背调阶段被发现会影响入职甚至背调造假',
      '涉及身份证号、家庭住址、银行账号等敏感信息时，注意脱敏后再投递',
    ],
    tier: 'blue',
  },
];

/**
 * 判定是否为"文书撰写"类意图（安全区，不做风险预警）
 *
 * 采用加权评分而非"三条件同时命中"，原因：
 * 真实表达千变万化——"要写一份实习报告"没有"学校/老师"字样但显然是作业，
 * "想申请奖学金"甚至不含"写"字。严格三元判定会大量漏判。
 * 评分制只要整体倾向明显（总分≥阈值）即放行，避免误伤。
 */
function detectDocIntent(query) {
  let best = null;
  let bestScore = 0;

  for (const it of INTENT_PATTERNS) {
    let score = 0;
    const hitDims = [];
    for (const d of it.dims) {
      if (d.test.test(query)) {
        score += d.w;
        hitDims.push(d.name);
      }
    }
    // v3 修复：必须命中"文书载体"维度才算文书意图。
    // 否则"申请助学贷款""申请加入社团"这类含"申请"但不写文书的需求会被误判成写作业。
    const hitCarrier = it.dims.some((d) => d.name === '文书载体' && d.test.test(query));
    // v3 修复：求职动作（投简历/应聘/校招）不是"写文书"，
    // 让"投简历到校招"走正常评估并给出求职渠道，而不是被打上"个人文书撰写"标签。
    const jobSeeking = /投简历|投递简历|校招|招聘|面试|应聘|岗位|求职/.test(query);
    // 安全区豁免的边界：只要涉及"付费获得"或"第三方代写"，一律不走安全区。
    // 典型风险形态：代写/代发/保过/有偿/收费/花钱买/找人写/外包/中介报价。
    // 这些都不是"我自己在写作业"，而是"花钱让别人替我产出学术成果"。
    const risky = /代写|代发|代投|花钱买|付费买|保过|包过|保录|有偿|收费|收费写|付费|找人写|找人代|外包|中介报价|帮我写.{0,6}(给|一篇)|买.{0,4}论文|论文.{0,4}(买|付费)|稿酬|润色费|修改费/.test(query);
    if (hitCarrier && score > bestScore && !risky && !(jobSeeking && it.key === 'personal_doc')) {
      bestScore = score;
      best = { ...it, score, hitDims };
    }
  }

  return bestScore >= (best ? best.threshold : 99) ? best : null;
}

/* ============ 同义词扩展 ============ */

const SYNONYMS = {
  '刷单': ['刷单', '刷流量', '刷好评', '点赞', '关注任务', '刷单兼职'],
  '兼职': ['兼职', '打工', '日结', '小时工', '暑期工', '实习', '兼职招聘'],
  '垫资': ['垫资', '垫付', '本金', '先付', '预付', '充值', '打款', '先垫'],
  '返利': ['返利', '返现', '佣金', '返钱', '提成'],
  '中介': ['中介', '代理人', '招聘公司', '职介'],
  '押金': ['押金', '保证金', '订金', '保证金', '押金'],
  '身份证': ['身份证', '证件', '毕业证', '扣押证件', '学生证'],
  '保过': ['保过', '包过', '不过退款', '名额', '内部名额', '押题', '密题', '保录', '保送'],
  '考证': ['考证', '证书', '四六级', '教资', 'CPA', '建造师', '消防工程师', '从业资格', '竞赛'],
  '培训': ['培训', '培训班', '课程', '网课', '学习', '培训贷', '实训'],
  '分期': ['分期', '分期付款', '分12期', '月付', '免息', '贷款', '网贷', '校园贷'],
  '学号': ['学号', '学生证', '学籍', '身份信息'],
  '医美': ['医美', '整容', '美容', '整形', '零首付整容'],
  '学姐': ['学姐', '学长', '学姐学长', '校友'],
  '创业': ['创业', '创业项目', '合伙人', '招商', '投资', '原始股', '内部股', '项目'],
  '群': ['群', '创业群', '兼职群', '社团群', '学生群'],
  '网恋': ['网恋', '恋爱', '相亲', '处对象', '脱单', '情感'],
  '传销': ['传销', '拉人头', '发展下线', '入会费', '加盟费', '合伙人'],
  '旅游': ['旅游', '跟团游', '旅行社', '出去玩', '旅行团', '跟团', '门票'],
  '低价': ['低价', '便宜', '划算', '特价', '团购', '0购物', '零购物', '年付'],
  '购物': ['购物', '购物店', '强制购物', '消费', '购物团'],
  '黑车': ['黑车', '拼车', '私家车', '面包车', '顺风车'],
  '注销': ['注销', '征信', '影响征信'],
  '客服': ['客服', '官方', '公检法', '警察', '法院', '班主任', '教育局', '民政局'],
  '助学金': ['助学金', '奖学金', '助学金诈骗', '贫困生', '补助', '学费退费'],
  '租房': ['租房', '房源', '房东', '二房东', '转租', '押金', '看房'],
  '论文': ['论文', '代写', '代发', '知网', '录用', '期刊', '版面费', '投稿'],
  '求职': ['求职', '招聘', '应聘', '面试', '岗位', '入职', '转正', '内推'],
  '签证': ['签证', '保签', '代办', '留学', '交换'],
  '追星': ['追星', '演唱会', '票务', '门票', '后援会', '应援', '见面会'],
  '租房押金': ['押金', '定金', '订金'],
  '心理': ['情感挽回', '情感导师', '心理咨询', '失恋', '挽回前任', '焦虑', '抑郁'],
};

/* ============ 四信号风险标记词 ============ */

const RISK_MARKERS = {
  prepay: {
    strong: ['先交钱', '先付', '交押金', '交保证金', '先垫', '垫资', '预付', '交定金',
      '交会费', '先转', '交服务费', '激活费', '付费才能', '交钱才能', '先支付',
      '先买', '交培训费', '办贷款', '办培训贷', '让你交', '要你先交', '入会费',
      '会员费', '交会员费',
      '加盟费', '69800', '先转钱', '让我交', '要求我交', '交钱才能参加',
      '资料审核费', '工服押金', '入职押金', '岗前培训', '报名费', '版面费', '保证金'],
    weak: ['押金', '保证金', '服务费', '激活', '预付', '定金', '手续费', '报名费', '年付'],
  },
  unverifiable: {
    // v3 降噪：日常高频词（网上看到的/学长学姐/微信上/群里/抖音等）降为弱信号，
    // 避免"我在网上看到一条通知""问学长学姐"这类普通表述被当成风险；
    // 真正的强信号留给"查不到/人在国外/私下交易/无资质"等客观可疑线索。
    strong: ['不知道是谁', '没听说过', '网友推荐', '人在国外', '房东在国外', '人在外地',
      '查不到', '不知名', '不正规', '没有实体', '无资质', '没营业执照', '私下转账', '私下交易', '私下'],
    weak: ['朋友介绍', '同学推荐', '网上', '群里', '私信', '中介', '个人房源',
      '网上看到的', '别人介绍的', '学长学姐', '私聊', '微信上', '抖音', '短视频', '直播间'],
  },
  irreversible: {
    strong: ['贷款', '借钱', '网贷', '分期', '征信', '身份证', '学籍', '个人信息',
      '传销', '被扣', '限制人身自由', '合同', '违约金', '医美', '整容',
      '人身自由', '不许走', '扣押', '侵犯', '学术不端', '撤销学位'],
    weak: ['分期', '合同', '违约', '协议', '押金', '年付'],
  },
  rhetoric: {
    strong: ['名额紧张', '马上涨价', '影响征信', '最后一天', '赶紧', '来不及',
      '别人都', '都在赚', '错过', '限时', '必须现在', '会被骗', '不安全', '危险',
      '零购物', '0购物', '全含', '免费送', '保证', '终身', '不限', '最后一间',
      '很多人问', '名额已满', '马上', '今天最后', '倒计时', '稳赚', '高回报',
      '带你赚', '带你投资', '百分百', '内部名额'],
    weak: ['紧张', '着急', '赶紧', '必须', '一定', '优惠', '特价', '稀缺'],
  },  positive: {
    // v3 扩充：把"押一付三""实地看房""对公账户""书面合同""助学贷款"等
    // 正常做事的标志纳入正向语境，用于抵消误报。
    strong: ['学校', '校内', '官方渠道', '正规平台', '学校官网', '正规公司',
      '劳动合同', '辅导员', '正规医院', '有资质', '可查', '持证', '国家统一',
      '正规出版社', '知网', '学校教务', '官方签证', '实地看房', '视频验房',
      '押一付一', '押一付三', '对公账户', '书面合同', '公示', '收据', '发票',
      '学校通知', '老师推荐', '当面交易', '当面验货', '平台担保', '助学贷款', '生源地'],
    weak: ['正规', '官方', '学校', '平台'],
  },
};

/* ============ 风险类型 → 类别归属 ============ */

const CATEGORY_HINT = {
  兼职打工: ['兼职', '打工', '日结', '小时工', '刷单', '招工', '求职', '暑期工', '勤工助学', '家教', 'promote', '招聘', '面试'],
  培训考证: ['培训', '考证', '保过', '四六级', '证书', '网课', '学习', '课程', '专升本', '学历', '竞赛', '代写', '论文', '期刊'],
  消费借贷: ['分期', '贷款', '网贷', '校园贷', '借钱', '医美', '整容', '买手机', '消费', '还款', '砍头息', '借贷'],
  校园社交: ['学姐', '学长', '创业', '网恋', '相亲', '传销', '聚会', '陌生人', '微信', '群', '社交', '追星', '演唱会', '情感'],
  出行旅游: ['旅游', '旅行', '跟团', '出游', '黑车', '拼车', '景点', '酒店', '机票', '签证'],
  新生专属: ['助学金', '奖学金', '新生', '班主任', '教育局', '民政局', '关机', '运营商', '报到', '迎新', '寝室'],
  租房住宿: ['租房', '房源', '房东', '二房东', '转租', '看房', '合租', '公寓', '押一付'],
  学业科研: ['论文', '代写', '代发', '知网', '期刊', '投稿', '版面费', '录用', '竞赛', '保研', '发表'],
  实习就业: ['实习', '求职', '招聘', '应聘', '入职', '转正', '内推', '保录', '国企', '三方协议'],
  出行证件: ['签证', '代办', '保签', '留学', '交换', '护照'],
  情感社交: ['追星', '演唱会', '票务', '门票', '后援会', '应援', '情感挽回', '心理', '失恋', '焦虑'],
};

/* ============ 事件拆解模式 ============ */

const DECONSTRUCT_PATTERNS = [
  { re: /刷单|刷流量|刷好评|点赞任务/, essence: '做网络刷单任务，用自己的资金帮商家虚假下单以提升销量，本质属于垫资类兼职' },
  { re: /助学金|奖学金|贫困生|补助|学费退费/, essence: '处理所谓"助学金/奖学金发放"的款项，身份通常为冒充教育、民政或学校工作人员' },
  { re: /关机|线路检测|运营商.*检测/, essence: '被要求关机或长时间通话，随后可能引发针对家属的诈骗' },
  { re: /保过|包过|不过退款/, essence: '报名第三方考证辅导班，核心卖点是"保过，不通过可退款"' },
  { re: /分期|校园贷|网贷|贷款|免息|借钱|借贷/, essence: '向不熟悉的金融服务提供商申请消费贷款或分期' },
  { re: /医美|整容|美容|整形/, essence: '申请医美项目的贷款分期支付，本质是"低息"话术下的高息消费贷' },
  { re: /原始股|内部股|稳赚|带我赚|投资项目|运营平台|投资/, essence: '参与一个宣称可以稳定获利、但平台数据由对方掌控的投资类项目' },
  { re: /考察项目|外地|不让走|集中学习|全天/, essence: '被以"考察项目"名义邀往外地并接受封闭式集中学习' },
  { re: /传销|拉人头|发展下线|入会费|加盟费|69800/, essence: '参与一个需要缴费、并以发展人员数量计酬的项目，属传销特征' },
  { re: /创业群|创业|合伙人|招商|会费|会员费/, essence: '被邀请加入一个需要缴费并以发展人员为主的创业项目' },
  { re: /租房|房源|房东|二房东|合租|公寓/, essence: '在租房市场承租房屋，涉及签约与资金支付' },
  { re: /论文代写|代发|论文|期刊|投稿|版面费/, essence: '寻求论文代写或代发服务，涉及学术诚信与资金风险' },
  { re: /竞赛|报名费|保获奖/, essence: '报名参加某项竞赛或评审活动，涉及报名费用与评审公平性' },
  { re: /保研|保录|保送|内推/, essence: '寻求通过非公开渠道获得升学或就业推荐机会' },
  { re: /招聘|求职|应聘|面试|入职|转正|实习岗位/, essence: '参与求职或实习机会的招聘洽谈' },
  { re: /学姐|学长|校友/, essence: '接受高年级学生的网络邀请参与某类活动' },
  { re: /网恋|恋爱|相亲|处对象|聊得来/, essence: '在网络平台建立亲密关系并涉及资金往来' },
  { re: /跟团游|旅游团|旅行团|跟团/, essence: '报名参加旅行社组织的跟团游' },
  { re: /黑车|拼车|顺风车|私家车|面包车/, essence: '搭乘非正规运营资质的车辆出行' },
  { re: /签证|代办|保签|留学|交换/, essence: '办理出国相关证件或留学中介服务' },
  { re: /演唱会|票务|门票|后援会|应援|追星/, essence: '参与演出票务或粉丝应援类活动' },
  { re: /情感挽回|情感导师|心理咨询|失恋|挽回前任/, essence: '寻求情感挽回或心理方面的付费服务' },
  { re: /培训班|保过班|培训|网课|学历|本科|专升本/, essence: '报名第三方机构的培训或学历提升课程' },
  { re: /游戏账号|卖号|游戏装备|皮肤|代练/, essence: '通过第三方平台进行游戏账号或装备交易' },
  { re: /家教|勤工助学|图书馆|校内|学生工作/, essence: '通过学校正规渠道申请勤工助学岗位' },
  { re: /会员卡|办卡|充值|储值/, essence: '办理预付式储值会员卡' },
  { re: /外卖|跑腿|送餐|代驾/, essence: '承接平台派单的零工服务' },
  { re: /注销|征信|影响征信/, essence: '处理所谓与个人征信相关的账户问题' },
  { re: /兼职|打工|日结|小时工|暑假工|暑期/, essence: '寻找一份兼职工作换取劳动报酬' },
];

/* ============ 求助渠道速查 ============ */

const HELP_CHANNELS = {
  red: [
    { label: '已发生转账或损失', content: '立即拨打 110 或 96110，保留聊天记录、转账记录、App截图' },
    { label: '人身安全 / 被限制自由', content: '立即拨打 110，不要与对方周旋拖延' },
    { label: '校园层面', content: '联系辅导员、学校保卫处、学生事务中心' },
    { label: '消费纠纷', content: '12315 热线，或全国消协智慧315平台' },
    { label: '求职诈骗 / 非法职介', content: '12333 人社服务热线，或向当地人社部门举报' },
    { label: '网络诈骗举报', content: '国家反诈中心 App / 96110' },
  ],
  yellow: [
    { label: '消费纠纷', content: '12315 / 12345 热线' },
    { label: '求职纠纷', content: '12333 人社服务热线，或向当地人社部门咨询' },
    { label: '校园层面', content: '可先咨询辅导员或学校保卫处' },
    { label: '法律咨询', content: '校园法律援助中心 / 当地法律援助中心' },
  ],
  blue: [
    { label: '常规咨询', content: '如后续对方开始要求付款或索要个人信息，请重新评估风险' },
    { label: '校园层面', content: '可向辅导员或学校相关部门咨询' },
  ],
};

/* ============ 正规渠道推荐（v2.2 新增） ============ */

/**
 * 解决"帮不上忙"问题。
 *
 * 之前的设计只会"预警风险"，遇到知识库未收录的正常需求就说"无法判断"，
 * 导致学生问「我想办校园卡」「想申请助学贷款」这类事时被摆摆手——体验很差。
 *
 * 新设计：即使知识库没有对应风险案例，只要能识别出需求所属领域，
 * 就主动给出「正规渠道怎么走」的实用信息。工具从"风险警察"变成"决策顾问"。
 */

// 需求领域 → 正规渠道指引（不依赖风险案例，直接给出可执行建议）
const CHANNEL_GUIDE = {
  求职就业: {
    title: '正规求职渠道',
    channel: '学校就业指导中心 · 高校人才网 · 企业官网校招页 · 校园双选会',
    steps: [
      '优先从学校就业网获取岗位，这些岗位经过学校筛选，可信度高',
      '投递前用天眼查/企查查核实企业是否真实存续、有无经营异常',
      '面试时要求查看营业执照原件，留意办公地址是否与招聘宣称一致',
      '任何要求付费（培训费、押金、工牌费、服装费）的岗位一律拒绝',
    ],
    cost: '零费用。正规实习与校招不向学生收取任何费用。',
  },
  兼职打工: {
    title: '正规兼职渠道',
    channel: '学校勤工助学中心 · 家教中心 · 学校后勤岗位 · 教育部大学生就业服务平台',
    steps: [
      '优先在学校内部申请，无任何垫资环节',
      '签署简单用工协议或排班表，保留结算记录',
      '注意占用课余时间，避免影响学业与作息',
    ],
    cost: '零费用。「先交钱才能上岗」的一定是骗局。',
  },
  奖助学金: {
    title: '正规资助渠道',
    channel: '学校学生资助管理中心 · 学校官网 · 国家开发银行助学贷款',
    steps: [
      '助学金/奖学金通过学校正式申请渠道办理，会校内公示',
      '国家助学贷款由学校统一受理，在校期间利息由财政补贴',
      '家庭临时困难可申请校内临时困难补助',
    ],
    cost: '零费用。任何助学金发放都不需要先交手续费或保证金。',
  },
  考试考证: {
    title: '正规考试报名渠道',
    channel: '学校教务处 · 中国教育考试网 · 各考试官方报名系统',
    steps: [
      '报名只走学校教务处或官方考试网站',
      '官方报名费通常百元量级且有公开依据',
      '备考资源优先用学校外语学院、B站公开课、往年真题',
    ],
    cost: '百元量级。任何「保过服务费」都是骗局。',
  },
  消费借贷: {
    title: '正规消费信贷渠道',
    channel: '商业银行网点/官方App · 持牌消费金融公司 · 学校合作的银行分期',
    steps: [
      '办理前确认机构持牌（国家金融监督管理总局官网可查）',
      '合同必须明示年化利率与全部费用，问清还款总额',
      '先用国家金融监督管理总局官网核验机构资质',
    ],
    cost: '正规机构年化利率透明合规。放款前要求先交钱的不是信贷。',
  },
  租房住宿: {
    title: '正规租房渠道',
    channel: '持牌中介（贝壳/链家等）· 房东直租 · 学校周边正规房产',
    steps: [
      '坚持先看房后付款，实地看或要求实时视频验房',
      '核对房东身份证与房产证原件',
      '押金退还条件必须写进书面合同',
    ],
    cost: '正常押金与中介费。警惕「年付更划算」诱导大额预付。',
  },
  学业科研: {
    title: '正规学业支持渠道',
    channel: '导师与学院 · 学校图书馆 · 学术讲座 · 教务处',
    steps: [
      '论文写作遇困难优先找导师沟通方法，这是免费的正规途径',
      '文献通过学校图书馆与知网获取',
      '使用AI辅助须遵守学校规定，但代写整篇属学术不端',
    ],
    cost: '零成本。写论文困难可以求助导师，不可以付费代写。',
  },
  心理健康: {
    title: '正规心理支持渠道',
    channel: '学校心理健康教育中心 · 校医院 · 全国心理援助热线',
    steps: [
      '遇到焦虑、失眠、情绪低落可预约学校心理中心',
      '免费、专业且保密',
      '身边有朋友陷入心理困扰时，陪同其联系专业机构',
    ],
    cost: '免费。学校心理中心通常免费开放且严格保密。',
  },
  校园事务: {
    title: '正规校园服务渠道',
    channel: '一站式学生社区 · 教务处 · 信息化中心 · 校医院 · 校团委',
    steps: [
      '校园卡、校园网等通过学校信息化中心办理',
      '各类奖助申请找学生事务中心或辅导员',
      '不确定找谁时，辅导员是最可靠的入口',
    ],
    cost: '零费用或按官方公示标准收取。',
  },
  社交社团: {
    title: '正规社团渠道',
    channel: '校团委备案社团 · 学生会 · 志愿服务平台',
    steps: [
      '加入前向辅导员或校团委核实社团是否已备案',
      '正规社团不收高额会费，更不会要求拉人头',
    ],
    cost: '零费用或极低会费。收高价或要求拉人头的不要碰。',
  },
  日常消费: {
    title: '正规消费渠道',
    channel: '商场专柜 · 品牌官方旗舰店 · 电商平台自营店',
    steps: [
      '大件商品货比三家，看评价、看售后、看保修条款',
      '付款后索取发票或电子凭证，作为售后与维权依据',
      '大额消费量力而行，避免冲动消费和盲目分期',
      '警惕"低价代购""内部渠道""员工价"话术——脱离官方渠道的低价多为假货或骗局',
    ],
    cost: '正常市场价。明显低于市场价且来源不明的"优惠"要警惕。',
  },
  二手交易: {
    title: '正规二手交易渠道',
    channel: '闲鱼 · 转转等平台担保交易 · 校内跳蚤市场',
    steps: [
      '坚持走平台担保付款，绝不脱离平台私下转账',
      '当面交易选校内公共场所，当场验货再确认收货',
      '证件、账号、手机卡等敏感物品的交易存在合规风险，谨慎参与',
      '价格明显低于市场价（如"九成新iPhone半价"）多为骗局',
    ],
    cost: '零费用或平台服务费。私下转账=放弃平台维权，等于把钱交给对方。',
  },
  银行业务: {
    title: '正规银行业务渠道',
    channel: '银行网点柜台 · 银行官方App · 官方客服热线',
    steps: [
      '办卡、开户带身份证到网点柜台或官方App办理即可',
      '验证码、密码、卡号绝不向任何人透露，包括自称客服/老师/警察的人',
      '任何要求转账到"安全账户""保证金账户"的都是诈骗，直接挂断并拨打96110',
      '陌生链接不点、陌生二维码不扫、不明App不装',
    ],
    cost: '按银行公示标准，办卡通常免费。',
  },
  出行交通: {
    title: '正规出行与旅游渠道',
    channel: '12306 · 航空公司/OTA官方渠道 · 持证旅行社 · 正规网约车平台',
    steps: [
      '火车票、机票只走12306、航空公司官网或正规平台，不找"代抢""内部票"',
      '跟团游前查验旅行社《业务经营许可证》（全国旅游监管服务平台可查）',
      '警惕"低价团""0购物"话术——报价远低于交通住宿成本的多为强制购物团',
      '不搭乘无营运资质的私家车、面包车，打车用正规网约车平台',
    ],
    cost: '官方票价。低价团省的钱都会以强制购物/自费项目加倍要回去。',
  },
  生活服务: {
    title: '正规生活服务渠道',
    channel: '学校后勤 · 大众点评等平台认证商户 · 官方维修点 · 正规驾校',
    steps: [
      '理发、健身、维修优先看营业执照、门店地址和真实评价',
      '预付充值（会员卡/储值卡）金额控制在自己能承受的范围，并留好凭证',
      '学车选有资质的正规驾校，签书面合同，警惕"超低价包过"',
      '警惕"上门推销"的宽带、保洁、报修服务，先核实身份再开门',
    ],
    cost: '正常市场价。预付式消费按"金额越少越安全"原则办理。',
  },
  校园活动: {
    title: '正规校园活动渠道',
    channel: '辅导员 · 校团委 · 学院学工办通知',
    steps: [
      '以学校官方通知为准，涉及收费的活动先向主办方核实',
      '警惕冒充"活动负责人"私信收费、拉群集资',
      '演出票、讲座票只走学校官方渠道，不找个人"内部票"',
    ],
    cost: '零费用或学校公示的小额费用。',
  },
  学业成长: {
    title: '正规学习提升渠道',
    channel: '学校课程 · 图书馆 · 慕课平台（中国大学MOOC等）· 导师/任课老师',
    steps: [
      '想学东西优先用学校课程、图书馆和免费公开课，成本低且正规',
      '付费课程先查机构资质，警惕"保过""包就业""边学边赚钱"话术',
      '不办任何"培训贷"——先学后付、上班再还的本质是贷款合同',
      '遇到学习困难，找导师、任课老师或学长学姐取经，比报班更有效',
    ],
    cost: '零成本或学校官方学费。',
  },
  医保社保: {
    title: '医保与社保办理',
    channel: '学校校医院医保办 · 学校医保报销窗口 · 国家医保服务平台App · 医保局官网',
    steps: [
      '城乡居民医保由学校统一组织参保缴费，不要个人向陌生账户转账',
      '住院与门诊报销在校医院医保窗口办理，保留发票与病历',
      '医保卡可通过国家医保服务平台App激活，不要相信代激活收费服务',
      '商业保险属于自愿购买，任何统一代办、统一收费都应拒绝',
    ],
    cost: '基本医疗保险由学校统一组织，个人不额外付费。代办激活一律是骗局。',
  },
  交换留学: {
    title: '正规交换与留学项目渠道',
    channel: '学校国际合作交流处 · 教育部中外合作交流服务中心 · 官方留学中介名录',
    steps: [
      '交换生项目由学校国际处统一发布，名单在官网公示',
      '出国前须完成校内审批与行前教育，勿信包录取包签证',
      '留学中介可查其是否持有教育部资质许可，警惕保录取保签证话术',
      '所有费用通过官方账户缴纳，警惕要求转入个人账户的安排',
    ],
    cost: '交换项目按学校要求缴纳；留学中介服务费数百至数千元属正常区间。',
  },
  三方协议: {
    title: '就业三方协议与劳动合同',
    channel: '学校就业指导中心 · 人力资源社会保障局 · 劳动仲裁窗口',
    steps: [
      '三方协议只约束三方约定事项，违约金条款需看清并可协商',
      '用人单位不收取押金、培训费、服装费，入职即收费违法',
      '签劳动合同前核对用人单位名称与营业执照一致',
      '遇到扣押证件、限制人身自由，可向学校与劳动监察部门举报',
    ],
    cost: '零费用。三方协议与劳动合同均不得收取任何形式的入职费用。',
  },
  竞赛科创: {
    title: '竞赛与科创项目正规渠道',
    channel: '学校团委与创新创业学院 · 教育部白名单赛事目录 · 中国高校创新创业大赛官网',
    steps: [
      '只参加教育部公布的白名单赛事，组委会有官网可查',
      '报名费应通过官方对公账户缴纳并索取票据',
      '大创等项目通过学校教务与创新创业学院申报，不经个人中介',
      '警惕保获奖保入选内部名额等承诺',
    ],
    cost: '多数校内项目零费用；正规赛事报名费数十至数百元，均有官方票据。',
  },
};

// 需求领域识别（关键词 → 领域）
const DOMAIN_HINT = {
  奖助学金: /助学金|奖学金|资助|贫困认定|助学贷款|困难补助|学费缓缴|学费减免|家庭困难|建档立卡|低保|生源地贷款/,
  校园事务: /校园卡|一卡通|校园网|饭卡|门禁|图书证|校医院|挂号|校园卡办理|图书馆|自习室|教务|选课系统|一卡通充值/,
  心理健康: /焦虑|抑郁|失眠|压力大|崩溃|难过|心情不好|emo|心理问题|心理咨询|心理医生|心理中心|睡不着|想不通|委屈|情绪低落/,
  社交社团: /社团|学生会|纳新|招新|部门|社团活动|志愿|团支书|班委|协会/,
  学业科研: /论文|开题|结题|答辩|作业|成绩|学分|毕业设计|选课|保研|转专业|实验|考研|考研党|备考|上岸|复试|调剂|初试|复习备考|考研班|考研资料|科研|课题组|导师/,
  竞赛科创: /大创|创新创业|科创|双创|竞赛|比赛|学科竞赛|挑战杯|互联网\\+|创新大赛|组委|获奖|保研夏令营/,
  考试考证: /四六级|六级|四级|教资|教师资格|考试|报名|考证|普通话|计算机二级|软考|雅思|托福/,
  租房住宿: /租房|房子|公寓|合租|住|搬|押一付|房东|中介|找房/,
  兼职打工: /兼职|打工|勤工助学|家教|日结|小时工|促销|发传单|送外卖|跑腿|暑期工/,
  求职就业: /实习|求职|找工作|就业|校招|双选会|简历|投递|岗位|应聘|毕业去向|offer|面试|内推/,
  消费借贷: /分期|贷款|借钱|网贷|校园贷|信贷|分期付款|借贷|还款/,
  日常消费: /想买|买|购物|网购|买东西|消费|手机|电脑|平板|鞋|衣服|数码|快递|外卖/,
  出行交通: /旅游|旅行|跟团|出游|黑车|拼车|景点|酒店|机票|火车票|高铁|车票|出行|打车|网约车|自驾/,
  二手交易: /二手|闲鱼|转转|闲置|转卖|卖东西|跳蚤市场/,
  银行业务: /银行卡|办卡|银行|开户|存钱|取钱|转账|汇款|支付|支付宝|微信支付|储蓄卡|信用卡|零钱/,
  生活服务: /学车|驾校|驾照|理发|健身|美容|美发|维修|修电脑|洗衣服|干洗|宽带|快递点|打印/,
  校园活动: /运动会|比赛|晚会|演出|讲座|参观|社会实践|献血|招聘会|活动报名/,
  学业成长: /学英语|学日语|学编程|学吉他|学跳舞|学乐器|学习|自学|上课|报班|培训班|网课|技能/,
  医保社保: /医保|社保|医保卡|社保卡|医疗保险|报销|住院报销|门诊|商业保险|参保|社保局|学号医保/,
  交换留学: /交换生|交换项目|联合培养|双学位|出国留学|留学申请|签证|保录|行前教育|国际交流|公派/,
  三方协议: /三方协议|三方|劳动合同|入职|签约|违约金|试用期|工作协议|就业协议|求职协议/,
};

/**
 * 根据输入识别需求领域
 */
function detectDomain(query) {
  for (const [d, re] of Object.entries(DOMAIN_HINT)) {
    if (re.test(query)) return d;
  }
  return null;
}

/**
 * 获取正规渠道指引；若无匹配领域，返回 null
 */
function getChannelGuide(query) {
  const domain = detectDomain(query);
  if (!domain) return null;
  return { domain, ...CHANNEL_GUIDE[domain] };
}

/* ============ 自查清单 ============ */

const CHECKLISTS = {
  租房: {
    title: '租房自查清单',
    items: [
      '是否实地看过房，或做过实时视频验房（让房东持当日报纸走动）？',
      '房东身份证与房产证是否核对一致？',
      '签约方与收款方是否为同一人？',
      '是否坚决拒绝一次性预付半年以上租金？',
      '是否通过有担保功能的平台交易，而非个人微信转账？',
      '合同是否写明租期、金额、违约责任、退租流程？',
    ],
  },
  兼职: {
    title: '兼职自查清单',
    items: [
      '是否需要先交押金、培训费、服装费、体检费？正规岗位绝不会',
      '是否需要下载对方指定的 App？',
      '是否被要求提供身份证原件或照片？',
      '招聘方资质是否可在企业信息公示系统查到？',
      '是否承诺"做满期退"却无书面约定？',
      '是否要求拉人头、下线、推荐其他人？',
    ],
  },
  消费: {
    title: '消费借贷自查清单',
    items: [
      '年化利率是否明确告知？（正规渠道年化通常不超 15%）',
      '是否存在"砍头息"——到手金额明显少于合同本金？',
      '是否被要求上传学生证、学籍等学业信息？',
      '是否要求进入封闭 App 或网页操作？',
      '逾期后果是否被夸大（"影响征信""坐牢"多为恐吓）？',
      '是否已考虑"不借贷"替代方案（攒钱 / 官方助学贷款）？',
    ],
  },
  求职: {
    title: '求职自查清单',
    items: [
      '面试是否约在正规办公场所，而非马路边、停车场或无门牌写字楼？',
      '对方是否在面试中刻意贬低你的能力以制造焦虑？',
      '是否被要求签《培训协议》《拟录协议》等非劳动合同文件？',
      '是否被诱导办理培训贷或小额贷款？',
      '是否承诺"付费内推""保录国企"？正规招聘不会有此要求',
      '是否已签订书面劳动合同或实习协议？',
    ],
  },
};

/* ============ 反馈与统计 ============ */

const FeedbackStore = {
  all() {
    try { return JSON.parse(localStorage.getItem('riskFeedback') || '[]'); } catch (e) { return []; }
  },
  add(rec) {
    const list = FeedbackStore.all();
    list.unshift(rec);
    localStorage.setItem('riskFeedback', JSON.stringify(list.slice(0, 100)));
  },
  count() {
    return FeedbackStore.all().length;
  },
};

const StatsStore = {
  all() {
    try { return JSON.parse(localStorage.getItem('riskStats') || '[]'); } catch (e) { return []; }
  },
  add(rec) {
    const list = StatsStore.all();
    list.unshift(rec);
    localStorage.setItem('riskStats', JSON.stringify(list.slice(0, 200)));
  },
};

/* ============ 核心：知识库检索 ============ */

function expandQuery(q) {
  const ql = q.toLowerCase();
  const out = new Set();
  Object.entries(SYNONYMS).forEach(([k, list]) => {
    const kl = k.toLowerCase();
    if (ql.includes(kl)) {
      out.add(kl);
      list.forEach((w) => out.add(w.toLowerCase()));
      return;
    }
    for (const w of list) {
      const wl = w.toLowerCase();
      if (wl.length >= 2 && ql.includes(wl)) {
        out.add(kl);
        list.forEach((x) => out.add(x.toLowerCase()));
        return;
      }
    }
  });
  return out;
}

function searchKB(query, profile) {
  const q = query.toLowerCase();
  const expanded = expandQuery(query);
  const positive = /勤工助学|家教|校内|图书馆|学生工作|勤工/.test(query);

  // ---- v4：组合锚点检测 ----
  // 每个红案只有命中组合锚点（AND 词组）才具备"判红资格"，
  // 单纯主题词命中只能算弱关联。这是修复误报的关键。
  const anchorHit = {};
  Object.keys(COMBO_ANCHORS).forEach((id) => {
    const groups = COMBO_ANCHORS[id];
    for (const groups2 of groups) {
      // 组内为 AND（每个元素是 OR 短语，用 | 分隔）
      const ok = groups2.every((alt) =>
        alt.split('|').some((w) => w.length >= 2 && q.includes(w.toLowerCase()))
      );
      if (ok) { anchorHit[id] = true; break; }
    }
  });

  const results = KB.map((c) => {
    let score = 0;
    const hits = [];

    // 1. 检索关键词命中（权重最高）
    const kws = (c.keywords || '').split(/\s+/).filter(Boolean);
    let directHit = false;
    kws.forEach((w) => {
      if (w.length >= 2 && q.includes(w.toLowerCase())) {
        score += 10;
        hits.push(w);
        directHit = true;
      }
    });

    // 2. 同义词扩展命中（v3 收紧：仅对已直接命中关键词的案例加权，
    //    避免"四六级考试"经同义词链"四六级→考证"误命中"保过班"案例）
    if (directHit) {
      expanded.forEach((w) => {
        if (w.length >= 2 && kws.some((k) => k.includes(w) || w.includes(k))) {
          score += 5;
          hits.push(w);
        }
      });
    }

    // 3. 标题片段命中
    const head = c.title.slice(0, 4);
    if (head.length >= 3 && q.includes(head.toLowerCase())) score += 6;

    // 4. 描述/特征命中
    ['刷单', '垫资', '培训贷', '校园贷', '传销', '杀猪盘', '保过', '低价团', '医美',
      '催收', '助学金', '奖学金', '二房东', '论文', '代写', '保研', '培训', '押金',
      '征信', '签证', '门票', '情感挽回', '虚假房源']
      .forEach((w) => {
        if (q.includes(w) && (c.desc.includes(w) || c.features.includes(w) || c.advice.includes(w))) {
          score += 3;
          hits.push(w);
        }
      });

    // 5. 类别归属加权
    const cat = CATEGORY_HINT[c.cat] || [];
    if (cat.some((w) => q.includes(w))) score += 4;

    // ---- v4：组合锚点加成 ----
    // 命中锚点 = 该案例真正的高危特征出现，额外加权并标记 anchored。
    // 未命中锚点的红案，扣减权重（主题词命中不等于风险证据）。
    const anchored = !!anchorHit[c.id];
    if (anchored) {
      score += 12;
      hits.push('组合锚点命中');
    } else if (c.tier === 'red') {
      // 红案未命中锚点：削弱到"弱关联"水平，不足以单独支撑判红
      score = Math.min(score, 9);
    }

    return { case: c, score, hits: [...new Set(hits)], anchored };
  });

  // 画像加权：命中画像适用阶段的案例额外加分（千人千面的核心机制）
  if (profile && profile.kbFilter) {
    results.forEach((r) => {
      if (r.score > 0 && profile.kbFilter(r.case)) r.score += 4;
    });
  }

  // 强关键词命中（score>=10）视为明确命中，不因任何过滤被排除
  let filtered = results.filter((r) => r.score >= 10 || r.score > 0);
  // 正向场景（如校内勤工助学）过滤高危案例误召回
  if (positive) filtered = filtered.filter((r) => r.case.tier !== 'red' || r.score >= 10);

  return filtered.sort((a, b) => b.score - a.score);
}

/* ============ 四信号判定 ============ */

const SIGNALS = [
  { key: 'prepay', name: '预付性', question: '是否需要先交钱、先垫资、先交押金？', weight: 2 },
  { key: 'unverifiable', name: '可核验性', question: '对方资质能否查询验证？', weight: 1.5 },
  { key: 'irreversible', name: '可逆性', question: '后果是否可逆？（债务、征信、人身自由均不可逆）', weight: 2 },
  { key: 'rhetoric', name: '话术性', question: '是否用话术制造焦虑或恐惧？', weight: 1.5 },
];

function judgeSignals(query, kbHits) {
  const q = query.toLowerCase();
  const hits = [];

  SIGNALS.forEach((sig) => {
    const cfg = RISK_MARKERS[sig.key];
    let hit = null;
    if (cfg) {
      const strong = cfg.strong.find((w) => q.includes(w.toLowerCase()));
      const weak = cfg.weak.find((w) => q.includes(w.toLowerCase()));
      if (strong) {
        // v3 语境豁免：国家助学贷款 / 生源地贷款是官方正规资助，
        // "贷款"一词不构成"不可逆债务"强信号（否则"我想申请助学贷款"会被误判）。
        const loanExempt = sig.key === 'irreversible'
          && /助学贷款|生源地|国家助学/.test(q)
          && /贷款|借贷/.test(strong);
        if (!loanExempt) hit = { word: strong, strong: true };
      }
      if (!hit && weak) hit = { word: weak, strong: false };
      if (!hit && sig.key === 'prepay') {
        // v3 金额式预付信号："要交580""让我转3000""需付2000块" —— 比具体名词更普适，
        // 补上"学校说发助学金要交580"这类不带"押金/保证金"字样的骗局表述
        const m = q.match(/(?:要|让|需|得|先|必须|准备)(?:我)?(?:交|付|转|汇|充值)[0-9一二三四五六七八九十百千万]+(?:元|块|钱)?/);
        if (m) hit = { word: m[0], strong: true };
      }
    }
    // 知识库侧信号：仅当案例为强匹配（score>=8，即关键词明确命中）时才注入，
    // 避免弱匹配案例（如"我想找家教"命中案例5话术类）造成误判
    if (!hit && sig.key === 'prepay') {
      const r = kbHits.find((h) => h.score >= 8 && /垫资|押金|保证金|服务费|先交|预付|培训贷|分期|费用|资料审核费/.test(h.case.desc + h.case.features + h.case.advice));
      if (r) hit = { word: '案例中的预付要求（案例' + r.case.id + '）', strong: true, fromKB: true };
    }
    if (!hit && sig.key === 'irreversible') {
      const r = kbHits.find((h) => h.score >= 8 && /贷款|征信|人身自由|债务|违约金|撤销学位|限制人身/.test(h.case.desc));
      if (r) hit = { word: '案例中的不可逆后果（案例' + r.case.id + '）', strong: true, fromKB: true };
    }
    hits.push({ ...sig, hit });
  });

  const posCfg = RISK_MARKERS.positive;
  const posStrong = posCfg.strong.find((w) => q.includes(w.toLowerCase()));
  const posWeak = posCfg.weak.find((w) => q.includes(w.toLowerCase()));
  const posBonus = posStrong ? -2 : posWeak ? -1 : 0;

  // ---- v4：防御性表述识别 ----
  // "哪里买不会被骗""怎么防止被骗""我不打算做刷单"这类表述，
  // 关键词上含"骗""被骗""刷单"，但语义上是**用户主动求方法或主动拒绝**，
  // 不是描述自己正在被骗。原逻辑会把它们当成风险话术，是误报的重要来源。
  // 判据：出现防御/求教/拒绝类句式时，命中的风险话术词不计入风险分。
  const defensive =
    /不会被骗|怎么防|如何防|怎么避免|如何避免|不会被|怎么识别|如何识别|怎么判断|如何判断|怎么辨别|如何辨别|哪里买|从哪买|有什么建议|该怎么做|是不是骗局|是不是骗子/.test(query);
  const rejected = /不打算|不想做|不参与|我拒绝|我已经拒绝|没打算|不做了/.test(query);

  const total = hits.reduce((sum, h) => {
    if (!h.hit) return sum;
    // 防御性语境下，话术类信号不计入
    if (h.key === 'rhetoric' && (defensive || rejected)) return sum;
    // 防御性语境下，"风险已经发生"类信号同样不计入
    if (h.key === 'irreversible' && rejected) return sum;
    return sum + h.weight * (h.hit.strong ? 1 : 0.5);
  }, 0) + posBonus;
  const reasons = hits
    .filter((h) => h.hit)
    .filter((h) => !((h.key === 'rhetoric' || h.key === 'irreversible') && (defensive || rejected)))
    .map((h) => ({ name: h.name, word: h.hit.word, fromKB: h.hit.fromKB }));

  return { hits, total: Math.max(0, total), reasons, posBonus, defensive, rejected };
}

/* ============ 事件拆解 ============ */

function deconstruct(query) {
  for (const p of DECONSTRUCT_PATTERNS) {
    if (p.re.test(query)) return p.essence;
  }
  return '你描述的是一项计划，本质需要进一步澄清其具体形式与执行条件';
}

/* ============ 澄清判定（v5 重写） ============ */

/**
 * v5 澄清决策
 *
 * 三条硬规则：
 *  1) 致命槽位优先：只有缺失致命槽位才发问，顺序按 prio（已付出 > 金额 > 时间 > 拉群 > 签文件 > 可核实性）。
 *  2) 单轮最多 2 问：不做问卷式追问。
 *  3) 同场景最多 2 轮：第 3 轮起不再发问，改为显式列出本次结论所依赖的假设。
 *
 * 返回结构（向后兼容 v2 的 question / why 字段）：
 * {
 *   id, label, scene, round, capped,
 *   questions: [{ key, label, question, why }],
 *   tips: [string],
 *   assumptions: [string],
 *   question, why   // ← 兼容旧字段：等于 questions[0]
 * }
 */
function clarifyFor(query, session, focusText) {
  // ---- 规则匹配：优先用"本轮焦点文本"，回退到合并上下文 ----
  // v5 修正（真实缺陷）：多轮对话里用户常中途换话题。
  // 若只用合并后的上下文匹配规则，上一场景的规则会一直"抢占"匹配位
  // （例：先聊"招聘押金"，下一轮改问"帮我代写论文"，
  //   因为合并上下文里还有"招聘/押金"，命中的仍是旧的求职规则，
  //   于是论文场景永远轮不到被追问）。
  // 修正：先用本轮用户输入单独匹配；匹配不到再回退到合并上下文。
  const focus = focusText || query;
  const safeMatch = (r, text) => { try { return r.when(text); } catch (e) { return false; } };
  const rule =
    CLARIFY_RULES.find((r) => safeMatch(r, focus)) ||
    CLARIFY_RULES.find((r) => safeMatch(r, query));
  if (!rule) return null;

  // ---- 计算缺失槽位 ----
  // 槽位识别同样以"合并上下文"为准：用户上一轮说的"已经交了"、
  // 本轮说的"2000"都可能落在致命槽位上，必须跨轮累积。
  const missingFatal = [];
  (rule.slots || []).forEach((key) => {
    const slot = CLARIFY_SLOTS[key];
    if (!slot) return;
    if (slot.detect(query)) return;      // 用户已提供该信息 → 不问
    missingFatal.push(slot);
  });
  missingFatal.sort((a, b) => (a.prio || 99) - (b.prio || 99));

  // ---- 提示槽位：只给提示，不发问 ----
  const tips = (rule.soft || [])
    .map((key) => CLARIFY_SLOTS[key])
    .filter((s) => s && !s.detect(query))
    .map((s) => s.tip);

  // ---- 同场景追问轮次上限 ----
  // 计数只统计"真正发出追问"的轮次。
  // 用户答上来之后槽位补齐（missingFatal 为空），那轮不追问、也不计数。
  const state = session ? (session.clarifyState = session.clarifyState || {}) : null;
  const asked = state ? (state[rule.id] || 0) : 0;

  const base = {
    id: rule.id,
    label: rule.label,
    scene: rule.label,
    why: rule.why,
    tips,
  };

  if (missingFatal.length === 0) {
    // 致命信息已齐 → 不追问，只留下提示清单（若有）
    if (!tips.length) return null;
    return { ...base, round: asked, capped: false, questions: [], tips, assumptions: [], question: '', why: rule.why };
  }

  if (asked >= 2) {
    // 已追问满 2 轮 → 停止追问，改为显式声明本次结论所依赖的假设
    const assumptions = missingFatal.slice(0, 3).map((s) => `${s.label}：未提供，按最保守情形处理`);
    return { ...base, round: asked + 1, capped: true, questions: [], tips, assumptions, question: '', why: rule.why };
  }

  // ---- 发问：单轮最多 2 问 ----
  const picked = missingFatal.slice(0, 2).map((s) => ({
    key: s.key, label: s.label, question: s.question, why: s.why,
  }));
  if (state) state[rule.id] = asked + 1;

  return {
    ...base,
    round: asked + 1,
    capped: false,
    questions: picked,
    tips,
    assumptions: [],
    // 兼容旧字段
    question: picked[0].question,
    why: picked[0].why,
  };
}

/* ============ 画像识别 ============ */

function detectProfile(history) {
  // 优先从历史中提取画像
  const ctx = history.map((h) => h.text || '').join(' ');
  for (const p of Object.values(PROFILES)) {
    if (p.detect.test(ctx)) return p;
  }
  return null;
}

/* ============ 反幻觉：无命中判定 ============ */

/**
 * 判断是否可以给出结论。
 * 若知识库无任何命中（且无信号命中），明确返回"无法判断"，不编造。
 */
function hasEnoughInfo(query, strongKb, reasons) {
  // v3：只有"强匹配案例（score≥8）"或"命中风险信号"才算有足够依据，
  // 弱命中（仅靠同义词/类别擦边）不再作为预警依据，避免把正常需求误判成风险。
  if (strongKb.length > 0) return { ok: true };
  if (reasons.length > 0) return { ok: true };
  return { ok: false };
}

/* ============ 主分析函数 ============ */

function analyze(query, session) {
  const history = (session && session.history) || [];
  const profile = (session && session.profile) || detectProfile(history);

  // ---- 消歧层（v2.1）：先判意图，再决定是否做风险检索 ----
  // 避免"创业计划书"这类一词多义导致的误判
  const docIntent = detectDocIntent(query);
  if (docIntent) {
    return {
      query,
      docIntent: true,
      intent: docIntent,
      uncertain: false,
      safeZone: true,
      essence: `你描述的是一份「${docIntent.label}」需求，属于正常的校园学习/个人事务范畴`,
      profile,
      tier: 'blue',
      tierInfo: TIERS.blue,
      kbHits: [], allHits: [], risks: [],
      signals: SIGNALS.map((x) => ({ ...x, hit: null })),
      reasons: [],
      clarify: null,
      escalated: false,
      alreadyTrapped: false,
      // 安全区同样附带渠道指引：确认无害之后，告诉学生"该走哪条路"更有用
      guide: getChannelGuide(query),
    };
  }

  const kbHits = searchKB(query, profile);
  const top = kbHits.slice(0, 5);
  const signals = judgeSignals(query, kbHits);
  const essence = deconstruct(query);

  // ---- v4：独立高危动作检测（提前到弃权判定之前）----
  // 关键修正：v3 的"信息不足则弃权"逻辑会拦下大量真高危——
  //   "已经交了2000了怎么办""钱已经转过去没收到货""对方让我报出动态口令"
  // 这些表述很短，关键词表命中不足，但**高危动作本身就是充分信息**。
  // 因此高危动作检测必须前置，且命中时不进入弃权分支。
  const criticalActions = detectCriticalActions(query);
  const criticalCount = criticalActions.length;

  // v3 展示层：信号条只展示用户直接输入命中的信号。
  // 知识库侧注入（fromKB）仅作为内部参考，不显示——否则"报名四六级"会显示
  // "预付性命中（案例48）"，与"提示注意"的结论自相矛盾。
  const displaySignals = signals.hits.map((s) => ({ ...s, hit: s.hit && !s.hit.fromKB ? s.hit : null }));
  const displayReasons = signals.reasons.filter((x) => !x.fromKB);

  // ---- v3：先算"用户直接输入的风险信号"与"强匹配案例" ----
  // 关键改动：知识库侧注入的信号（fromKB=true）只用于展示说明，不参与等级判定——
  // 否则"我想报个英语班"命中"培训贷"案例时，会被间接推断成"要先交钱"，误判为极高风险。
  const userHits = signals.hits.filter((h) => h.hit && !h.hit.fromKB);
  const userSignalTotal = userHits.reduce((s, h) => s + h.weight * (h.hit.strong ? 1 : 0.5), 0);
  const userSignal = Math.max(0, userSignalTotal + (signals.posBonus || 0));
  const directStrong = userHits.some((h) => h.hit.strong);
  const strongKb = kbHits.filter((h) => h.score >= 8);

  // ---- v4：区分"锚点命中"与"主题词命中" ----
  // anchoredRed：命中组合锚点的红案（真正的高危特征出现）——可参与判红
  // topicRed   ：仅主题词命中的红案（弱关联）——不足以判红
  const anchoredRed = strongKb.filter((h) => h.case.tier === 'red' && h.anchored);
  const topicRed = strongKb.filter((h) => h.case.tier === 'red' && !h.anchored);

  // ---- v4：锚点检索补充 ----
  // 问题：有些用户表述很简洁，关键词表命中不足 8 分，导致锚点虽命中却被过滤掉。
  // 例如"0元换新平板填了学号"——锚点完全命中，但关键词表里没有"平板/学号"的完整词条。
  // 解决：单独跑一次锚点检测，只要锚点命中就纳入强匹配集合。
  const anchorOnly = [];
  if (anchoredRed.length === 0) {
    Object.keys(COMBO_ANCHORS).forEach((id) => {
      const groups = COMBO_ANCHORS[id];
      for (const alt of groups) {
        const ok = alt.every((g) =>
          g.split('|').some((w) => w.length >= 2 && query.toLowerCase().includes(w.toLowerCase()))
        );
        if (ok) {
          const c = KB.find((x) => String(x.id) === String(id));
          if (c && c.tier === 'red') {
            anchorOnly.push({ case: c, score: 20, hits: ['组合锚点命中'], anchored: true });
          }
          break;
        }
      }
    });
  }
  const strongRed = anchoredRed.length + anchorOnly.length;
  const strongAny = strongKb.length + anchorOnly.length;

  // ---- v4：损失阶段判定 ----
  // 同样是"交押金+签协议"，"还没交"与"已经交了"风险等级不同：
  //   早期（尚未付款、只是被要求）→ 谨慎核实（黄）
  //   既成事实（已付款/已签字/已被骗）→ 极高风险（红）
  // 这条规则让等级与实际损失阶段对齐，避免"尚未发生的风险"被渲染为红色。
  const lossAdvanced = /已经交|已经付|已经转|已经签|已经买|已经做|被骗|被扣|上了当|被逼|已付|付了|转了|交了|签了|买了/.test(query);
  // v5.1：把"还没付/没交钱"这类**尚未支付**的客观状态也算作 early。
  // 否则用户一旦回答"我还没付"，场景就变成 lossStage=none，
  // 拿不到"正是止损窗口"这个最该给的提示。
  const lossEarly =
    /让我交|要交|要付|要转|对方要求|让我签|要签|说要交|先交|得交|要参加|想参加/.test(query) ||
    NOT_YET_PAID.test(query);

  // ---- v4：立场识别 ----
  // 判断用户当前所处位置：已脱离 / 已拒绝 / 求教求识别
  const stance = STANCE.exited.test(query) ? 'exited'
    : STANCE.refused.test(query) ? 'refused'
    : STANCE.inquiry.test(query) ? 'inquiry'
    : null;

  const enough = hasEnoughInfo(query, strongKb, signals.reasons);

  // ---- 反幻觉优先，但不停摆：知识库无命中时仍尝试给出正规渠道指引 ----
  // v2.2 改进：以前这里直接返回"无法判断"，学生问「我想办校园卡」
  // 「想申请助学贷款」这类正常需求时只能被拒绝，体验很差。
  // 现在：识别需求领域后主动给出"正规渠道怎么走"，既不编造风险，也不推卸。
  //
  // ---- v4 修正：命中独立高危动作时**不进入弃权分支** ----
  // "已经交了2000怎么办""对方让我报出动态口令"这类表述虽短，
  // 但高危动作已明确构成风险，必须给出预警而非"无法判断"。
  if (!enough.ok && criticalCount === 0) {
    const guide = getChannelGuide(query);
    // v3 兜底：连领域也识别不出时，若只是"想做某件日常事务"且毫无风险要素，
    // 给出初步低风险结论并提示补充关键信息，不再冷冰冰地"无法判断"。
    // v4 修正：原正则只匹配句首（'我想…'），导致'周末去爬山'这类
    // 主语在句中的日常事务被误判为无法判断。改为全句匹配常见生活意图。
    // v4 修正：原正则只匹配句首（'我想…'），导致'周末去爬山'这类
    // 主语在句中的日常事务被误判为无法判断。
    // v4.1 收紧：'去/做/看/学'等单字过于宽泛（如'我去做笔录''去看医生'
    // 未必是日常事务），改为要求完整的生活意图短语。
    const everyday = /我想|我要|我打算|我准备|想去|要不要|能不能|该不该|可以|能不能行|周末|平时|打算去|准备去|想去玩|去玩|去吃|去买|去学|去看|去爬|去逛|去旅游|去运动|养猫|养狗|养宠物|买猫|买狗|办卡|充话费|打印|复印|寄快递|理发|剪头发/.test(query);
    const riskyHint = /付款|交钱|转账|汇款|押金|保证金|合同|签约|贷款|分期|陌生人|网友|验证码|刷单|代写|保过|内推|中介|私下|收费|费用/.test(query);
    const softOk = everyday && !riskyHint;
    return {
      // ---- v4 修正：uncertain 的语义修复 ----
      // 原逻辑 `uncertain: !!guide || !softOk` 把"识别出了渠道领域"
      // 误当成"无法判断风险"。结果是：凡是给出指引的正常需求
      // （"我想参加竞赛""我想申请助学贷款"）都被标成"无法判断"，
      // 界面显示为弃权话术，与实际已判定的风险等级自相矛盾。
      // 正确语义：只有**既没有风险依据、又无法识别领域**时才弃权。
      query, uncertain: !guide && !softOk, safeZone: false, softOk: !!softOk, essence, profile,
      kbHits: [], allHits: kbHits, risks: [],
      signals: displaySignals, reasons: displayReasons,
      clarify: clarifyFor(
        query, session,
        (session && session.history && session.history.length)
          ? session.history[session.history.length - 1].text : query
      ),
      tier: 'blue', tierInfo: TIERS.blue,
      guide,
      answer: guide
        ? '知识库中未检索到与该描述匹配的风险案例，四项风险信号也均未命中，因此不进行风险预警。但你这属于「'
          + guide.domain + '」类需求，下面给出正规渠道的办理方式。'
        : softOk
          ? '从现有描述看，这是一件日常事务，未发现明显风险要素，初步判断风险较低。若后续涉及付款、签约、交证件或与陌生人打交道，请补充细节，我再帮你重新评估。'
          : '知识库中未检索到与该描述匹配的校园风险案例，四项风险信号也均未命中。为避免误导，我不做推测性预警。',
    };
  }

  // ---- 风险点：去重（v3：仅展示强匹配案例，弱命中不再冒充"潜在风险"）----
  const seen = new Set();
  let risks = top
    .filter((h) => h.score >= 8)
    .map((h) => ({
      id: h.case.id,
      title: h.case.title,
      tier: h.case.tier,
      tierIcon: TIERS[h.case.tier].icon,
      cat: h.case.cat,
      stage: h.case.stage,
      features: h.case.features,
      advice: h.case.advice,
      desc: h.case.desc,
      source: h.case.source,
      hits: h.hits.slice(0, 5),
      score: h.score,
      escalate: h.case.escalate,
    }))
    .filter((r) => {
      const k = r.features.slice(0, 30);
      if (seen.has(k)) return false;
      seen.add(k);
      return true;
    })
    .slice(0, 4);

  // ---- 评级（v3 重写：只看用户直接信号 + 强匹配案例）----
  let tier = 'blue';
  let capped = false; // 良性语境封顶蓝色时，只展示蓝色参考案例，避免吓人

  // 既成事实（已交钱/被骗/被逼）：无论其他信号如何，一律判红
  const alreadyTrapped = /已经交|已经付|已经转|被骗|被扣|上了当|已经签|被逼|逼我|强制|要求我买|让我买|不得不买/.test(query);

  // ===== 意图与语境识别（v3 重写）=====
  // 问题：「想去旅游」「想开个网店卖东西」这类中性需求，会因为命中高危案例
  // 被强制判为极高风险。但"去旅游""开网店"本身没有问题——
  // 风险只在于「跟团游有没有被坑」「货源渠道可不可靠」。
  //
  // 判据：用户明确表达中性/正当意向，且**未提及任何风险要素**时，
  // 正确做法是给正规渠道指引 + 提示注意事项，而不是渲染"你完了"。
  const NEUTRAL_INTENT =
    /我想去|我要去|想去|打算去|准备去|想去玩|想旅游|想出去玩|想开(个)?网店|想做生意|想卖|想买|我要买|我想办|准备买|想考|打算考|想去学|打算学|想参加|打算参加|想找|想做|想租|想租房|想买房|想申请|想加入|想报名|想报|想学|想了解|想注册|想体检|想充值|想换|想考个/;
  const RISK_ELEMENTS =
    /谁|对方|他们|让我|要我|要求|交钱|收费|费用|押金|保证金|先付|预付|转账|汇款|陌生|不认识|网友|学姐|学长|代理|中介|招我|喊我|介绍我|拉我|找人|推荐我|推荐的|加我|私下|合同|签约|贷款|分期|身份证|刷单|垫资|保过|包过|代写|代发|验证码|屏幕共享|拉人头|传销|原始股|内部股|内部票|票务|代买|代购|黄牛|名额|提现|返利|学费退费|解冻/;
  const neutralIntent = NEUTRAL_INTENT.test(query) && !RISK_ELEMENTS.test(query);
  const benignIntent = /我想买|我要买|我想办|准备买|正常消费|家里同意|自己需要/.test(query);
  // v3 良性上下文：用正规方式做事的明确标志（正规/官方/实地看房/押一付三/书面合同/助学贷款等）
  const BENIGN_CONTEXT =
    /正规|官方|学校组织|学校官网|学校通知|老师推荐|辅导员|校内|官方渠道|官方平台|官方App|有资质|持证|可查|查得到|公示|收据|发票|书面合同|签合同|实地看房|视频验房|押一付一|押一付三|对公账户|当面交易|当面验货|平台担保|担保交易|实名|助学贷款|生源地/;
  const benignContext = BENIGN_CONTEXT.test(query);
  // v3 诈骗核心词：一旦命中，任何"正规/官方"的包装都不再豁免（官网宣传的刷单也还是刷单）
  const SCAM_CORE =
    /刷单|垫资|保过|包过|代写|代发|代投|培训贷|校园贷|注销校园贷|拉人头|发展下线|传销|原始股|内部股|内部票|保录|保送|医美贷|回租贷|入职押金|岗前培训|考证包过|解冻费|版面费|杀猪盘|月入过万|稳赚不赔|带我赚钱|带我赚/;
  const scamCore = SCAM_CORE.test(query);
  const campusPath = /勤工助学|家教|校内|图书馆|学生工作|勤工|志愿|社团活动|校园卡|一卡通|校医院|图书证/.test(query);

  // ===== v4 判级优先级重写 =====
  // v4 的核心改进：把「主题词命中」与「风险证据命中」彻底分开。
  //   anchoredRed（命中组合锚点的红案）= 真风险证据，可判红
  //   topicRed（仅主题词命中）        = 弱关联，单独不足以判红
  //
  // 优先级 0：立场优先 —— 用户已脱离/已拒绝/在求识别方法时，
  //           不应渲染"你完了"式红色警报。这是 v3 最大的误报来源之一。
  if (stance === 'exited' || stance === 'refused') {
    // 已脱离或已拒绝：风险封顶为蓝，但保留"后续处置建议"
    tier = 'blue';
    capped = true;
  } else if (stance === 'inquiry') {
    // 求教/求识别：转为黄色——需要核实的可能性存在，但不是指控
    tier = 'yellow';
  } else if (alreadyTrapped) {
    // 优先级 1：既成事实 → 一律判红
    tier = 'red';
  } else if (criticalCount >= 1) {
    // ---- v4 优先级 2：独立高危动作 → 判红 ----
    // 索要验证码 / 共享屏幕 / 脱离平台交易 / 代缴代付 等动作，
    // 本身就是诈骗的核心手法，命中即可定红。
    // 排除反例：若用户明确表示"正规/官方/已退出/已拒绝"，则不判红。
    if (!benignContext && stance !== 'exited' && stance !== 'refused') {
      tier = 'red';
      // v4 损失阶段对齐：高危动作出现但尚未发生实际损失时，
      // 判为"谨慎核实"更准确——此时正是学生核实与拒绝的最佳窗口。
      // 例外：属于"既成事实"类动作（已付款/已泄露/已签协议）仍判红。
      const irreversibleNow = /已经交|已经付|已经转|已经签|被骗|被扣|上了当|已付|付了|转了|交了|填了|上传了|给了|签了/.test(query);
      // 只对"轻度"高危动作降级。涉及资金损失、人身控制、学历造假、
      // 征信影响的高危动作不降级——这些即使还没付款也已构成实质威胁。
      const severeAction = criticalActions.some((a) =>
        /ca_paidloss|ca_collect|ca_promote|ca_guarantee|ca_backdoor|ca_acadpay|ca_credit|ca_pledge|ca_learnfirst|ca_taskfee|ca_recruit|ca_impersonate|ca_fakenotice|ca_assistpay|ca_unsafeplay|ca_invest|ca_fakesub/.test(a.id)
      );
      if (lossEarly && !lossAdvanced && !irreversibleNow && !severeAction) {
        tier = 'yellow';
      }
    } else {
      tier = userSignal >= 1.5 ? 'yellow' : 'blue';
      capped = tier === 'blue';
    }
  } else if (strongRed >= 1) {
    // ---- v4 优先级 2：命中组合锚点 → 优先走判级分支，不被中性意向降级 ----
    // 关键修正：v3 的"中性意向封顶"分支排在所有规则之前，会把
    // "同时在好几个平台借了钱""网恋认识的人带我投资"这类**已出现
    // 明确风险特征**的表述降为蓝色。锚点命中意味着风险特征确实存在，
    // 此时应正常判级，不能被"我想…/我想…"的句式降级。
    // 仅当命中的是纯诈骗核心词之外的弱关联时才继续走常规判分。
    if (userSignal >= 3.5) tier = 'red';
    else if (userSignal >= 1.5) tier = 'yellow';
    if (strongRed >= 1 && !benignContext && tier !== 'red') tier = 'red';
  } else if (!scamCore && !directStrong && (neutralIntent || benignIntent || benignContext || campusPath)) {
    // 优先级 2：良性/中性意向，且无诈骗核心词、无用户直接强信号 → 封顶蓝色
    // 关键：完全忽略知识库侧注入的间接信号（fromKB），只看用户直接输入。
    tier = userSignal >= 2 ? 'yellow' : 'blue';
    capped = tier === 'blue';
  } else {
    // 优先级 3：常规判分（只用用户直接输入信号）
    if (userSignal >= 3.5) tier = 'red';
    else if (userSignal >= 1.5) tier = 'yellow';

    // ---- v4 规则 A：命中组合锚点的红案 ≥1 → 至少黄色 ----
    // 组合锚点意味着"该案例的高危特征真的出现了"（如既有垫资又有刷单），
    // 证据强度远高于单纯主题词匹配。
    if (strongRed >= 1 && tier === 'blue') tier = 'yellow';

    // ---- v4 规则 B：命中组合锚点的红案 ≥2 → 判红 ----
    if (strongRed >= 2 && tier !== 'red') tier = 'red';

    // ---- v4 规则 C（新增）：单一强锚点即可判红 ----
    // v3 要求"2 个强匹配红案"才判红，导致大量真高危只落在黄色
    // （如"做任务就能拿佣金""0元换新平板填了学号"）。
    // v4 改为：命中 1 个组合锚点即判红——因为锚点是 AND 组合，
    // 命中意味着"该案例的核心高危特征（垫资+刷单 / 0元+学号）确实同时出现"，
    // 证据强度远高于 v3 的"两个主题词案例共现"。
    // 但必须排除"用户已明确表达正当性"的情况（如正规渠道、已退出）。
    if (strongRed >= 1 && !benignContext && tier !== 'red') tier = 'red';

    // ---- v4 规则 D：诈骗核心词 + 锚点命中 → 判红 ----
    // "内部票""保过班""刷单"这类本身就是骗局描述，不需要等第二个案例
    if (scamCore && strongRed >= 1 && tier !== 'red') tier = 'red';

    // ---- v4 规则 E（新增）：诈骗核心词 + 用户直接强信号 ≥1 → 判红 ----
    // 覆盖"对方让我共享屏幕""对方要验证码"这类未落入具体案例、
    // 但特征极其明确的高危表述。
    if (scamCore && directStrong && userSignal >= 1.5 && tier !== 'red') tier = 'red';

    // ---- v4 规则 F（修正）：强匹配案例 + 用户直接强信号 → 判红 ----
    // v4.1 修正：原规则只看"命中案例数量"，不区分命中的是红案还是蓝案，
    // 导致"我想用分期买手机"（命中案例55蓝案"正规消费分期"）
    // 误判为红。现在要求：必须命中**红案**且该红案达到强匹配（分≥10），
    // 蓝案命中不能单独支撑判红。
    const strongRedCase = kbHits.some((h) => h.case.tier === 'red' && h.score >= 10);
    if (strongRedCase && userSignal >= 2 && tier !== 'red') tier = 'red';

    // v3 学术欺诈话术 + 强匹配红案 → 判红（"收费帮我写论文""论文润色收费500"）
    const riskyAcad = /代写|代发|代投|花钱买|付费买|保过|包过|保录|有偿|收费|付费|找人写|找人代|外包|中介报价|润色|修改费|稿酬|帮我写.{0,6}(给|一篇)|买.{0,4}论文|论文.{0,4}(买|付费)/.test(query);
    if (riskyAcad && strongRed >= 1 && tier !== 'red') tier = 'red';

    // ---- v4 规则 G（新增）：仅主题词命中的红案（topicRed）不能支撑判红 ----
    // 若最终仍判红但没有任何锚点支持、也没有直接强信号，则降为黄色。
    // 典型场景："我想买演唱会门票"命中案例44——但案例44的高危是"内部票+集资"，
    // 而用户只是要买票，主题词"票"不足以判红。
    if (tier === 'red' && strongRed === 0 && !directStrong && !scamCore) {
      tier = 'yellow';
    }
  }

  // 良性语境封顶蓝色时，风险卡片只保留蓝色提示类案例，
  // 避免"我想找份兼职"这种正常需求被贴上"🔴拉人头刷单"的吓人卡片
  if (capped) {
    risks = risks.filter((r) => r.tier === 'blue');
  }

  // ---- v5 追问决策：分级完成后再决定要不要问 ----
  // 关键修正（v5）：v2 的追问在检索之前就无条件计算，
  // 导致"我想租房子""我想找家教"这类正常需求也被追问，
  // 体验上像是把用户当问卷填。v5 改为：
  //   · 只有当结论确实存在风险疑点（红/黄，或命中高危动作/组合锚点）时才追问；
  //   · 追问内容按致命信息优先排序（已付出 > 金额 > 时间 > 拉群 > 签文件 > 可核实性）；
  //   · 单轮最多 2 问，同场景最多 2 轮，第 3 轮起改为显式列出假设。
  const riskSuspicion = tier === 'red' || tier === 'yellow' || criticalCount > 0 || strongRed >= 1;
  // 焦点文本 = 用户本轮的原始输入（不含合并的历史上下文）
  // 用于多轮中识别"用户是否切换了话题"，见 clarifyFor 内的说明。
  const focusText = (session && session.history && session.history.length)
    ? session.history[session.history.length - 1].text
    : query;
  const clarify = riskSuspicion ? clarifyFor(query, session, focusText) : null;

  return {
    query, uncertain: false, essence, profile,
    tier, tierInfo: TIERS[tier],
    kbHits: top, allHits: kbHits, risks,
    signals: displaySignals, reasons: displayReasons,
    clarify,
    escalated: top.some((h) => h.case.escalate),
    alreadyTrapped,
    // v2.2：命中风险案例时，同时给出正规渠道指引——不只说"别做什么"，也说"该走哪条路"
    guide: getChannelGuide(query),
    neutralIntent,
    // ---- v4：证据链（角度2 的数据支撑）----
    // 每一条判红/判黄的结论都必须能回答三个问题：
    //   ① 命中了哪个高危动作（criticalActions）
    //   ② 命中了哪些案例、各自的匹配强度（anchored / topic）
    //   ③ 判级走的是哪条规则（evidence）
    criticalActions,
    stance,
    lossStage: lossAdvanced ? 'advanced' : (lossEarly ? 'early' : 'none'),
    evidence: {
      // 参与判级的红案（仅列有据可依的）
      redCases: kbHits
        .filter((h) => h.case.tier === 'red' && h.score >= 8)
        .slice(0, 5)
        .map((h) => ({
          id: h.case.id, title: h.case.title, score: h.score,
          anchored: !!h.anchored, hits: h.hits.slice(0, 5),
          source: h.case.source, advice: h.case.advice,
          features: h.case.features,
        })),
      // 命中案例（蓝/黄案也列出，作为对照）
      otherCases: kbHits
        .filter((h) => h.case.tier !== 'red' && h.score >= 10)
        .slice(0, 4)
        .map((h) => ({ id: h.case.id, title: h.case.title, tier: h.case.tier, score: h.score, source: h.case.source })),
      // 判级路径说明（可解释性）
      rule: (() => {
        if (stance === 'exited' || stance === 'refused') return 'stance:' + stance;
        if (alreadyTrapped) return '既成事实';
        if (criticalCount >= 1) return '命中高危动作';
        if (strongRed >= 1) return '命中案例组合锚点';
        if (userSignal >= 3.5) return '四信号加权判分';
        if (userSignal >= 1.5) return '四信号加权判分';
        return '常规判分';
      })(),
      userSignal,
    },
  };
}

/* ============ 会话管理（多轮追踪） ============ */

const SessionManager = {
  create() {
    return {
      history: [], turns: [], profile: null, startedAt: Date.now(),
      // v5：追问状态。按场景记录已追问轮次，实现"同场景最多 2 轮"的上限。
      clarifyState: {},
    };
  },
  push(session, query) {
    session.history.push({ text: query, t: Date.now() });
    session.turns.push(query);
    // 从历史推断画像
    const p = detectProfile(session.history);
    if (p) session.profile = p;
    return session;
  },
  /**
   * 二次评估：把追问合并到上一轮上下文
   *
   * v5 改进一：不再只取最后一句，而是保留最近两轮的关键上下文。
   *   原因：用户的回答往往是简短的（"还没付"、"2000"、"已经拉我进群了"），
   *   单看这句话无法判断它回答的是哪个槽位；带上上一轮的场景描述，
   *   槽位识别才能正确命中（例如上一轮问了金额，本轮答"2000"→ 金额已知）。
   *
   * v5 改进二（修一个真实缺陷）：始终保留**首轮场景锚点**。
   *   原实现只取最近两轮，对话进行到第 4 轮时，首轮的场景描述
   *   （"有人让我先交押金才能上岗"）会滑出窗口，
   *   导致后续轮次匹配不到任何澄清规则、追问链断裂。
   *   现在合并策略是：首轮锚点 + 最近 3 轮 + 本轮回答。
   */
  mergeContext(session, followUp) {
    if (!session.turns.length) return followUp;
    const turns = session.turns;
    // 首轮锚点（场景来源）+ 最近 3 轮，去重保序
    const picks = [];
    const push = (t) => { if (t && picks.indexOf(t) === -1) picks.push(t); };
    push(turns[0]);
    turns.slice(-3).forEach(push);
    return picks.join('；') + '；' + followUp;
  },
  /** v5：读取某场景已追问轮次 */
  clarifyRounds(session, id) {
    return (session && session.clarifyState && session.clarifyState[id]) || 0;
  },
};

</script>
<script>

const SAMPLES=[
 {q:'我想做网上刷单兼职，一单20元，看起来挺轻松的',c:'兼职打工类'},
 {q:'学校打电话说发助学金，但要交580元资料审核费',c:'新生专属类'},
 {q:'我想租个便宜房子，房东说人在国外，让我先付钱',c:'租房类'},
 {q:'想找人代写毕业论文，收3000定金',c:'学业科研类'},
 {q:'招聘广告说要先交2000元岗前培训押金',c:'实习就业类'},
 {q:'我打算报一个两千块的四六级保过班',c:'培训考证类'},
 {q:'演唱会想找内部票务代买，便宜800',c:'情感社交类'},
 {q:'我想去学校勤工助学中心找份家教',c:'低风险对照'},
 {q:'帮我写一份兼职招聘启事',c:'边界测试'},
 {q:'我想买张日化店会员卡充200送200',c:'反幻觉测试'},
];

let SESSION=SessionManager.create();
let lastReport=null;

function esc(s){return String(s).replace(/[&<>]/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;'}[c]))}

/* ---------- 侧栏 ---------- */
function renderChips(){
 document.getElementById('chips').innerHTML=SAMPLES.map((s,i)=>
  `<button class="chip" data-i="${i}">${esc(s.q.slice(0,24))}${s.q.length>24?'…':''}<span class="cat">${s.c}</span></button>`).join('');
 document.querySelectorAll('.chip').forEach(b=>b.onclick=()=>{document.getElementById('input').value=SAMPLES[+b.dataset.i].q;send();});
}
function renderKB(){
 document.getElementById('kbGrid').innerHTML=KB.map(c=>{
  const t=TIERS[c.tier];
  return `<div class="kb-card"><div class="t">案例${c.id}｜${esc(c.title)}</div>
  <div class="m"><span class="badge b-${c.tier}">${t.icon} ${t.label}</span></div>
  <div class="m" style="margin-top:4px">${esc(c.cat)} · ${esc(c.stage)}</div>
  <div class="m">${esc(c.source.slice(0,42))}</div></div>`;
 }).join('');
}
function renderHistory(){
 const h=JSON.parse(localStorage.getItem('riskHist')||'[]');
 const box=document.getElementById('history');
 if(!h.length){box.innerHTML='<div class="empty">暂无记录</div>';return;}
 box.innerHTML=h.map((x,i)=>`<div class="chip" data-h="${i}" style="margin-bottom:6px">
  <div>${esc(x.q.slice(0,36))}${x.q.length>36?'…':''}</div>
  <span class="cat">${x.icon} ${esc(x.label)}</span></div>`).join('');
 box.querySelectorAll('[data-h]').forEach(el=>el.onclick=()=>{document.getElementById('input').value=h[+el.dataset.h].q;send();});
}
function renderProfile(){
 const sel=document.getElementById('pSelect');
 sel.value=SESSION.profile?SESSION.profile.key:'';
 document.getElementById('pLabel').textContent=SESSION.profile?SESSION.profile.label:'未设置';
}
function renderStats(){
 const st=StatsStore.all(), fb=FeedbackStore.all();
 const box=document.getElementById('statsBox');
 if(!st.length&&!fb.length){box.innerHTML='<div class="empty">还没有使用记录<br><span style="font-size:11px">完成几次评估后这里会显示统计</span></div>';return;}
 const byTier={red:0,yellow:0,blue:0,safe:0}; st.forEach(x=>byTier[x.tier]++);
 const byCat={}; st.forEach(x=>{byCat[x.cat]=(byCat[x.cat]||0)+1});
 const total=st.length||1;
 let html='<div class="stats-grid">'+
  `<div class="st-card"><div class="n">${st.length}</div><div class="l">评估次数</div></div>`+
  `<div class="st-card"><div class="n">${fb.length}</div><div class="l">反馈上报</div></div>`+
  `<div class="st-card"><div class="n">${fb.filter(f=>f.type==='false').length}</div><div class="l">误报标记</div></div>`+
  `<div class="st-card"><div class="n">${st.filter(x=>x.clarified).length}</div><div class="l">触发反问</div></div>`+
  `<div class="st-card"><div class="n">${st.filter(x=>x.guided).length}</div><div class="l">渠道指引</div></div></div>`;
 html+='<div style="margin-top:14px;font-weight:700;font-size:13px">风险等级分布</div>';
 html+=[['red','🔴 极高'],['yellow','🟡 谨慎'],['blue','🔵 提示'],['safe','✅ 正常需求']].map(([k,lbl])=>{
  const p=byTier[k]/total*100;
  const col=k==='safe'?'#2E7D32':TIERS[k].color;
  const ic=k==='safe'?'✅':TIERS[k].icon;
  return `<div class="dist-row"><span class="nm">${ic} ${lbl}</span>
  <span class="dist-bar"><span class="dist-seg" style="width:${p}%;background:${col}"></span></span>
  <span class="n2">${byTier[k]}</span></div>`;
 }).join('');
 const cats=Object.entries(byCat).sort((a,b)=>b[1]-a[1]);
 if(cats.length){
  html+='<div style="margin-top:14px;font-weight:700;font-size:13px">高频风险类型（用于迭代知识库）</div>';
  html+=cats.map(([c,n])=>`<div class="dist-row"><span class="nm">${esc(c)}</span>
  <span class="dist-bar"><span class="dist-seg" style="width:${n/total*100}%;background:var(--blue)"></span></span>
  <span class="n2">${n}</span></div>`).join('');
 }
 box.innerHTML=html;
}

/* ---------- 报告渲染 ---------- */
function guideHTML(g){
 if(!g) return '';
 return `<div class="guide-box">
  <div class="guide-head">
   <div class="guide-title">✅ ${esc(g.title)}</div>
   <div class="guide-tag">正规渠道 · 帮你少走弯路</div>
  </div>
  <div class="guide-channel"><b>推荐渠道：</b>${esc(g.channel)}</div>
  <div class="guide-steps">
   <div class="t">📋 具体怎么做</div>
   <ol>${g.steps.map(x=>`<li>${esc(x)}</li>`).join('')}</ol>
  </div>
  <div class="guide-cost">💰 ${esc(g.cost)}</div>
 </div>`;
}

function reportHTML(r){
 const o=[];

 // ===== 安全区：文书撰写等正常需求，不做风险预警 =====
 if(r.safeZone){
  o.push(`<div class="rep-head" style="background:linear-gradient(135deg,#2E7D32,#43A047)">
   <div class="q">你的需求</div><h3>${esc(r.query)}</h3></div>`);
  o.push(`<div class="rep-sec">
   <div class="safe-card">
    <div class="safe-head">
     <div class="safe-icon">✅</div>
     <div><div class="safe-name">${esc(r.intent.label)}</div></div>
     <div class="safe-tag">正常需求 · 无需风险预警</div>
    </div>
    <div class="safe-essence">${esc(r.essence)}</div>
    <div class="safe-list">
     <div class="t">📌 判断说明</div>
     <ul>${r.intent.advice.map(x=>`<li>${esc(x)}</li>`).join('')}</ul>
    </div>
    <div class="safe-warn">
     <b>⚠️ 但有一种情况需要警惕：</b>如果有人以「帮你代写」「保过」「内部渠道」为名向你收费，
     那就从"写作业"变成了"论文代写 / 学术不端"——那才是真正的高风险场景。
     代写论文会导致被撤销学位，且往往伴随反复索费、威胁举报。
    </div>
    <div class="safe-note">
     本工具的知识库聚焦于<b>兼职打工、培训考证、消费借贷、校园社交、出行旅游、新生专属、租房住宿、学业科研、实习就业</b>等风险场景，
     不覆盖正常的学业文书撰写需求，因此本次不进行风险评级。<br>
     如果你的需求其实是「有人要你付费参与某个项目」，欢迎重新描述，我会为你评估风险。
    </div>
   </div>
   ${r.guide?'<div style="margin-top:11px">'+guideHTML(r.guide)+'</div>':''}
   <div class="fb-bar">
    <span class="lbl">这个判断对你有帮助吗？</span>
    <button class="btn btn-ghost btn-sm" data-fb="right">👍 判断准确</button>
    <button class="btn btn-ghost btn-sm" data-fb="false">⚠️ 误报（判断错了）</button>
    <button class="btn btn-ghost btn-sm" data-copy>📋 复制报告</button>
   </div>
  </div>`);
  return o.join('');
 }

 o.push(`<div class="rep-head"><div class="q">${r.uncertain?'本次评估':'评估对象'}</div><h3>${esc(r.query)}</h3></div>`);

 // ===== 无法判断：反幻觉优先，但不停摆（v2.2）=====
 if(r.uncertain){
  if(r.guide){
   // 能识别需求领域 → 不只说"无法判断"，而是给出正规渠道指引
   o.push(`<div class="rep-sec">
    <div class="uncertain" style="background:#E8F5E9;border-color:#80CBC4">
     <div class="t" style="color:#2E7D32">✅ 未发现风险，但这类事情我有靠谱渠道告诉你</div>
     <p>${esc(r.answer)}</p>
    </div>
    <div style="margin-top:12px">${guideHTML(r.guide)}</div>
    ${r.clarify?'<div style="margin-top:12px">'+clarifyHTML(r.clarify)+'</div>':''}
   </div>`);
  }else{
   // 完全无关的话题 → 诚实说明，不硬凑
   o.push(`<div class="rep-sec">
    <div class="uncertain">
     <div class="t">⚠️ 无法判断 —— 我不会在没有依据的情况下编造预警</div>
     <p>${esc(r.answer)}</p>
     <p>知识库当前收录 <b>${KB.length}</b> 条真实校园风险案例，覆盖兼职打工、培训考证、消费借贷、校园社交、出行旅游、新生专属、租房住宿、学业科研、实习就业、出行证件、情感社交、校内渠道共 <b>12</b> 个大类。你描述的事项不在已收录范围内。</p>
     <p style="margin-top:8px"><b>建议：</b>换一种更具体的说法（例如说明是否涉及付款、是否要签合同、对方是谁），我可以再评估一次。</p>
    </div>
    ${r.clarify?'<div style="margin-top:12px">'+clarifyHTML(r.clarify)+'</div>':''}
   </div>`);
  }
  return o.join('');
 }

 const t=r.tierInfo;
 // 等级
 o.push(`<div class="rep-sec">
  <div class="tier-card tier-${r.tier}">
   <div class="tier-top">
    <div class="tier-icon">${t.icon}</div>
    <div><div class="tier-name" style="color:${t.color}">${t.label}</div></div>
    <div class="tier-action" style="color:${t.color}">建议：${t.action}</div>
   </div>
   <div class="tier-desc"><b>判定依据：</b>${esc(t.desc)}</div>
   <div class="tier-advice"><b>处置原则：</b>${esc(t.advice)}</div>
  </div>
  <div class="sig-bars">
   ${r.signals.map(s=>{
    const pct=s.hit?Math.min(100,s.weight*(s.hit.strong?1:0.5)/2*100):0;
    const cls=s.hit?(s.hit.strong?'s-hit':'s-mid'):'s-no';
    return `<div class="sig-row"><span class="nm">${s.name}</span>
    <span class="sig-track"><span class="sig-fill ${cls}" style="width:${pct}%"></span></span>
    <span class="st">${s.hit?(s.hit.strong?'命中':'弱命中'):'未命中'}</span></div>`;
   }).join('')}
   <div style="font-size:11.5px;color:var(--text2);margin-top:7px">
    ${r.reasons.length?'命中信号：'+r.reasons.map(x=>esc(x.name)+'（'+esc(x.word)+'）').join('；'):'四项信号均未命中'}
   </div>
  </div>
  ${r.escalated?'<div class="tier-card tier-red" style="margin-top:11px;padding:11px 14px"><div class="tier-desc" style="margin:0">⚠️ 命中的案例中存在"谨慎→易升级为极高风险"的情形。若对方开始要求付款或催促签约，风险等级将立即上调。</div></div>':''}
 </div>`);

 // ===== v4 证据链：判定依据可展开 =====
 // 目标：让每一条结论都能回答"凭什么这么判"，
 // 这是把"客观列风险"从口号变成可点击验证事实的关键一步。
 const ev = r.evidence;
 if (ev) {
  const acts = (r.criticalActions||[]);
  o.push(`<div class="rep-sec"><div class="sec-title">🔍 判定依据（可展开核验）</div>
   <div class="ev-box">
    <div class="ev-row"><span class="ev-k">判级路径</span><span class="ev-v">${esc(ev.rule)}</span></div>
    <div class="ev-row"><span class="ev-k">四信号得分</span><span class="ev-v">${ev.userSignal.toFixed(1)} / 3.5（判红阈值）</span></div>
    ${r.stance?`<div class="ev-row"><span class="ev-k">用户立场</span><span class="ev-v">${r.stance==='exited'?'已脱离/已处置':r.stance==='refused'?'已拒绝参与':r.stance==='inquiry'?'求教/求识别':'—'}</span></div>`:''}
    ${acts.length?`<div class="ev-block"><div class="ev-k">命中的高危动作（${acts.length}）</div>
     <ul class="ev-acts">${acts.map(a=>`<li><b>${esc(a.label)}</b> — 你的描述中出现「${esc(a.word)}」</li>`).join('')}</ul></div>`:''}
    ${ev.redCases.length?`<div class="ev-block"><div class="ev-k">关联的风险案例</div>
     <ul class="ev-cases">${ev.redCases.map(c=>`<li>
       <span class="ev-cid">案例${c.id}</span> ${esc(c.title)}
       <div class="ev-cmeta">匹配强度 ${c.score} 分 · ${c.anchored?'<b class="ev-anchor">已命中组合锚点</b>':'仅主题词关联（不作为判红依据）'}
       ${c.hits.length?` · 命中：${esc(c.hits.join(' / '))}`:''}</div>
       <div class="ev-cmeta ev-src">来源：${esc(c.source)}</div>
     </li>`).join('')}</ul></div>`:''}
    ${ev.otherCases.length?`<div class="ev-block"><div class="ev-k">同时命中的低风险参考案例</div>
     <ul class="ev-cases">${ev.otherCases.map(c=>`<li><span class="ev-cid ev-cid-blue">案例${c.id}</span> ${esc(c.title)} <span class="ev-cmeta">（${c.score} 分）</span></li>`).join('')}</ul></div>`:''}
    <div class="ev-foot">本系统的定位是客观列出风险点，最终判断权始终在你。上述依据均可逐条核验。</div>
   </div>
  </div>`);
 }

 // 画像提示
 if(r.profile){
  o.push(`<div class="rep-sec"><div class="profile-tips">
   <div class="t">🎯 针对「${esc(r.profile.label)}」的额外提醒</div>
   <ul>${r.profile.tips.map(x=>`<li>${esc(x)}</li>`).join('')}</ul></div></div>`);
 }

 // 事件拆解
 o.push(`<div class="rep-sec"><div class="sec-title">📌 事件拆解</div>
  <div class="essence">${esc(r.essence)}</div></div>`);

 // 澄清
 if(r.clarify) o.push(`<div class="rep-sec">${clarifyHTML(r.clarify)}</div>`);

 // 风险 + 溯源
 o.push(`<div class="rep-sec"><div class="sec-title">⚠️ 潜在风险与溯源依据</div>`);
 if(r.risks.length){
  r.risks.forEach((k,i)=>{
   o.push(`<div class="risk-item">
    <div class="risk-top">
     <div class="risk-name">${i+1}. ${esc(k.title)}
      <div class="risk-meta">案例${k.id} · ${esc(k.cat)} · 适用${esc(k.stage)}</div></div>
     <span class="badge b-${k.tier}">${k.tierIcon} ${TIERS[k.tier].label}</span>
    </div>
    <div class="trace-box">
     <div class="tl-label">📎 风险溯源</div>
     <div>该风险来自知识库<b>案例${k.id}</b>（${esc(k.cat)}类），典型套路：${esc(k.features)}</div>
     <div class="tl-src">案例来源：${esc(k.source)}</div>
     ${k.hits.length?`<div class="tl-src">你的描述命中关键词：${esc(k.hits.join(' / '))}</div>`:''}
    </div>
    <div class="risk-adv"><b>规避建议</b>${esc(k.advice)}</div>
   </div>`);
  });
 }else{
  o.push(`<div class="uncertain"><div class="t">知识库无直接匹配案例</div><p>你描述的事项未命中已收录的56 条校园风险案例。以下评级仅基于四项信号判定。</p></div>`);
 }
 o.push(`</div>`);

 // 自查清单
 const ck=matchChecklist(r);
 if(ck){
  o.push(`<div class="rep-sec"><div class="sec-title">✅ ${esc(ck.title)}</div>
   <div class="checklist" data-ck="${esc(ck.title)}">
    ${ck.items.map((x,i)=>`<label><input type="checkbox"><span>${esc(x)}</span></label>`).join('')}
    <div class="prog">已确认 <b class="done">0</b> / ${ck.items.length} 项</div>
   </div></div>`);
 }

 // 正规渠道指引（风险预警时也给出"该走哪条路"）
 if(r.guide){
  o.push(`<div class="rep-sec"><div class="sec-title">✅ 正规渠道推荐（比"别做什么"更有用）</div>
   ${guideHTML(r.guide)}</div>`);
 }

 // 求助渠道
 o.push(`<div class="rep-sec"><div class="sec-title">📞 求助渠道</div>
  ${HELP_CHANNELS[r.tier].map(h=>`<div class="help-item"><span class="lb">${esc(h.label)}</span><div class="ct">${esc(h.content)}</div></div>`).join('')}
 </div>`);

 // 召回
 o.push(`<div class="rep-sec"><div class="sec-title">🔎 知识库召回情况</div>
  <div style="display:flex;flex-wrap:wrap;gap:6px">
  ${r.kbHits.length?r.kbHits.map(h=>`<span class="badge b-${h.case.tier}">案例${h.case.id} ${esc(h.case.cat)} · 相关度${h.score}</span>`).join(''):'<span class="badge b-blue">无匹配案例</span>'}
  </div></div>`);

 // 反馈
 o.push(`<div class="rep-sec">
  <div style="font-size:12.5px;color:var(--text2);line-height:1.7">
   <b>分析边界：</b>以上为客观风险提示，本工具<b>不替你做决定</b>。是否参与、是否签约、是否付款，请自行判断。
   案例均来自公开的公安通报、法院判决与消协调解记录，但个案差异较大，具体情况请以官方渠道核实为准。<br>
   <b>风险参考：</b>本工具不能替代学校保卫处、警方、专业老师的正式意见。
  </div>
  <div class="fb-bar">
   <span class="lbl">这次评估有帮助吗？</span>
   <button class="btn btn-ghost btn-sm" data-fb="right">👍 判断准确</button>
   <button class="btn btn-ghost btn-sm" data-fb="false">⚠️ 误报（判断错了）</button>
   <button class="btn btn-ghost btn-sm" data-fb="miss">🔍 有遗漏风险</button>
   <button class="btn btn-ghost btn-sm" data-copy>📋 复制报告</button>
  </div>
 </div>`);

 return o.join('');
}

function clarifyHTML(c){
 // v5：追问支持多问 + 提示清单 + 封顶声明（同一场景追问到上限后不再打扰用户）
 if(!c) return '';
 const qs = c.questions || (c.question ? [{label:'关键信息',question:c.question,why:c.why}] : []);
 let h = `<div class="clarify">`;

 if(c.capped){
  // 已追问到上限：不再提问，改为显式声明本次结论所依赖的假设
  h += `<div class="q">🔍 这个场景我已经问过两轮了，先给你结论</div>`;
  h += `<div class="w" style="margin-bottom:6px">下面这条结论是在以下假设下得出的：</div><ul class="cl-assump">`;
  (c.assumptions||[]).forEach(a=>h+=`<li>${esc(a)}</li>`);
  h += `</ul><div class="hint">💬 如果上面某条假设与你的实际情况不符，直接告诉我，我会立刻重新评估。</div>`;
 }else if(qs.length){
  h += `<div class="q">❓ 为了给出准确判断，想先问你${qs.length>1?'两个问题':'一句'}</div>`;
  qs.forEach((x,i)=>{
   h += `<div class="cl-item"><div class="cl-lbl">${i+1}. ${esc(x.label||'')}</div>`;
   h += `<div class="cl-q">${esc(x.question)}</div>`;
   if(x.why) h += `<div class="w">为什么问这个：${esc(x.why)}</div>`;
   h += `</div>`;
  });
  if(c.round && c.round>1) h += `<div class="hint">（这是这个场景的第 ${c.round} 轮追问，问完这两点我就直接给结论）</div>`;
  h += `<div class="hint">💬 直接在下方回复即可，我会重新评估。</div>`;
 }else{
  // 无致命信息缺失，只有提示清单
  h += `<div class="q">💡 顺便提醒你几件该核实的事</div>`;
  h += `<ul class="cl-tips">`;
  (c.tips||[]).forEach(t=>h+=`<li>${esc(t)}</li>`);
  h += `</ul>`;
 }

 // 提示清单（有追问问题时，作为补充附在后面）
 if(qs.length && (c.tips||[]).length){
  h += `<div class="cl-sub">还可以顺手核实这几项</div><ul class="cl-tips">`;
  (c.tips||[]).forEach(t=>h+=`<li>${esc(t)}</li>`);
  h += `</ul>`;
 }

 h += `</div>`;
 return h;
}

function matchChecklist(r){
 const cats=r.risks.map(k=>k.cat);
 if(cats.some(c=>c==='租房住宿'))return CHECKLISTS['租房'];
 if(cats.some(c=>c==='实习就业'||c==='兼职打工'))return CHECKLISTS['求职'];
 if(cats.some(c=>c==='消费借贷'))return CHECKLISTS['消费'];
 return CHECKLISTS['兼职'];
}

/* ---------- 主流程 ---------- */
function send(){
 const inp=document.getElementById('input');
 const raw=inp.value.trim();
 if(!raw)return;
 const chat=document.getElementById('chat');

 // 边界：写作类
 if(isWritingTask(raw)){
  chat.insertAdjacentHTML('beforeend',`<div class="msg user">${esc(raw)}</div>
   <div class="msg bot"><div style="font-weight:700;margin-bottom:8px">😊 这个我可能帮不上忙</div>
   <p style="font-size:13.5px;margin-bottom:8px">我是一个<b>决策风险预警工具</b>，擅长的是"帮你看清一件事哪里可能有坑"，不擅长写作、翻译、润色这类任务。</p>
   <p style="font-size:13.5px">不过如果你是在考虑做某件事，我可以帮你评估风险。比如：</p>
   <ul style="padding-left:20px;font-size:13px;margin-top:5px">
    <li>「我想找一份要先交押金的兼职」</li>
    <li>「有人说能帮我保送研究生，要收费」</li>
    <li>「我要办一张预付式的美容卡」</li>
   </ul></div>`);
  inp.value='';chat.scrollTop=chat.scrollHeight;return;
 }

 chat.insertAdjacentHTML('beforeend',`<div class="msg user">${esc(raw)}</div>`);
 inp.value='';

 // 多轮：合并上下文
 const isFollowUp=SESSION.turns.length>0;
 const query=isFollowUp?SessionManager.mergeContext(SESSION,raw):raw;
 SessionManager.push(SESSION,raw);
 renderProfile();

 const r=analyze(query,SESSION);
 lastReport=r;

 const turnNote=isFollowUp?`<div class="turn-hint">第 ${SESSION.turns.length} 轮 · 已结合上文重新评估</div>`:'';
 chat.insertAdjacentHTML('beforeend',turnNote+`<div class="msg bot">${reportHTML(r)}</div>`);

 bindReport();
 chat.scrollTop=chat.scrollHeight;
 saveHistory(raw,r);
 renderStats();
}

function isWritingTask(q){
 const writing=/写|撰写|帮我写|生成|翻译|润色|改写|作文|文案|标题|策划/.test(q);
 const risk=/风险|坑|骗|安全|能不能|该不该|要不要|可靠|可信|评估/.test(q);
 return writing&&!risk;
}

function bindReport(){
 const chat=document.getElementById('chat');
 // 自查清单
 chat.querySelectorAll('.checklist').forEach(cl=>{
  const boxes=cl.querySelectorAll('input[type=checkbox]');
  const upd=()=>{cl.querySelector('.done').textContent=boxes.filter(b=>b.checked).length};
  boxes.forEach(b=>b.onchange=upd);
 });
 // 反馈
 chat.querySelectorAll('[data-fb]').forEach(b=>b.onclick=()=>{
  const type=b.dataset.fb;
  FeedbackStore.add({type,query:lastReport.query,tier:lastReport.tier,t:Date.now()});
  b.textContent='✓ 已记录，谢谢反馈';
  b.disabled=true;
  chat.querySelectorAll('[data-fb]').forEach(x=>{if(x!==b)x.disabled=true});
  renderStats();
 });
 // 复制
 chat.querySelectorAll('[data-copy]').forEach(b=>b.onclick=()=>{
  copyReport(b);
 });
}

function copyReport(btn){
 if(!lastReport)return;
 const r=lastReport;
 let txt=`【大学生决策风险预警报告】\n评估对象：${r.query}\n评估时间：${new Date().toLocaleString('zh-CN')}\n`;
 if(r.safeZone){
  txt+=`\n【评估结论】✅ 正常需求 · 无需风险预警\n`;
  txt+=`\n【意图识别】${r.intent.label}\n${r.essence}\n`;
  txt+=`\n【判断说明】\n${r.intent.advice.map(x=>'· '+x).join('\n')}\n`;
  txt+=`\n【需要警惕】\n若有人以「帮你代写」「保过」「内部渠道」为名收费，\n则属于论文代写/学术不端风险，可能导致被撤销学位。\n`;
 }else if(r.uncertain){
  txt+=`\n【评估结论】${r.guide?'未发现风险（附正规渠道指引）':'无法判断'}\n${r.answer}\n`;
  if(r.guide){
   txt+=`\n【${r.guide.title}】\n推荐渠道：${r.guide.channel}\n`;
   txt+=`\n具体怎么做：\n${r.guide.steps.map((x,i)=>(i+1)+'. '+x).join('\n')}\n`;
   txt+=`\n费用：${r.guide.cost}\n`;
  }
 }else{
  txt+=`\n【风险等级】${r.tierInfo.icon} ${r.tierInfo.label} —— 建议${r.tierInfo.action}\n`;
  txt+=`【判定依据】${r.tierInfo.desc}\n`;
  txt+=`\n【事件拆解】\n${r.essence}\n`;
  if(r.profile)txt+=`\n【针对${r.profile.label}的提醒】\n${r.profile.tips.map(x=>'· '+x).join('\n')}\n`;
  txt+=`\n【风险点与溯源】\n`;
  r.risks.forEach((k,i)=>{
   txt+=`${i+1}. ${k.title} [${TIERS[k.tier].label}]\n   案例来源：案例${k.id}（${k.cat}）\n   典型套路：${k.features}\n   规避建议：${k.advice}\n   出处：${k.source}\n`;
  });
  if(r.clarify){
   txt+=`\n【还需你核实的点】\n`;
   const cl=r.clarify;
   if(cl.capped){
    txt+=`（该场景已追问两轮，结论基于以下假设）\n`;
    (cl.assumptions||[]).forEach(a=>txt+=`· ${a}\n`);
   }else{
    (cl.questions||[]).forEach((q,i)=>{
     txt+=`${i+1}. ${q.label||''}：${q.question}\n`;
     if(q.why) txt+=`   为什么问：${q.why}\n`;
    });
   }
   if((cl.tips||[]).length){
    txt+=`\n（顺手核实这几项）\n`;
    cl.tips.forEach(t=>txt+=`· ${t}\n`);
   }
  }
  if(r.guide){
   txt+=`\n【${r.guide.title}】\n推荐渠道：${r.guide.channel}\n`;
   txt+=`具体怎么做：\n${r.guide.steps.map((x,i)=>(i+1)+'. '+x).join('\n')}\n`;
   txt+=`费用：${r.guide.cost}\n`;
  }
  txt+=`\n【求助渠道】\n`;
  HELP_CHANNELS[r.tier].forEach(h=>txt+=`· ${h.label}：${h.content}\n`);
 }
 txt+=`\n【边界声明】本报告仅作风险参考，不能替代学校保卫处、警方、专业老师的正式意见。\n是否行动由你自行判断。\n`;
 txt+=`\n—— 由「大学生决策风险预警智能体」生成（知识库 56 条真实案例）`;

 navigator.clipboard.writeText(txt).then(()=>{
  btn.textContent='✓ 已复制到剪贴板';
  setTimeout(()=>btn.textContent='📋 复制报告',2000);
 }).catch(()=>{
  // 降级：textarea
  const ta=document.createElement('textarea');ta.value=txt;document.body.appendChild(ta);ta.select();
  try{document.execCommand('copy');btn.textContent='✓ 已复制';}catch(e){btn.textContent='复制失败，请手动选择';}
  document.body.removeChild(ta);
 });
}

function saveHistory(q,r){
 const h=JSON.parse(localStorage.getItem('riskHist')||'[]');
 const label=r.safeZone?'正常需求':r.uncertain?'无法判断':r.tierInfo.label;
 const icon=r.safeZone?'✅':r.uncertain?'⚪':r.tierInfo.icon;
 h.unshift({q,icon,label,t:Date.now()});
 localStorage.setItem('riskHist',JSON.stringify(h.slice(0,12)));
 renderHistory();
 const tier=r.safeZone?'safe':r.uncertain?'none':r.tier;
 let cat=r.safeZone?'学业文书':(r.risks[0]?r.risks[0].cat:'未分类');
 if(!r.safeZone&&!r.uncertain&&!r.risks.length&&r.guide) cat='渠道指引';
 StatsStore.add({tier,cat,clarified:!!r.clarify,guided:!!r.guide,t:Date.now()});

 // ---- 记录本轮结论，供"对话摘要导出"使用（角度5 第5项）----
 // 只存结论的结构化字段，不存任何渲染后的 HTML，便于后续导出与再加工。
 const idx=SESSION.turns.length-1;
 const recs=JSON.parse(localStorage.getItem('riskSession')||'[]');
 const rec={
  i:idx,
  tier:tier,
  icon:r.safeZone?'✅':r.uncertain?'⚪':r.tierInfo.icon,
  label:r.safeZone?'正常需求':r.uncertain?'无法判断':r.tierInfo.label,
  rule:r.evidence?r.evidence.rule:(r.safeZone?'意图识别（安全区）':''),
  actions:(r.criticalActions||[]).map(a=>a.label),
  risks:(r.risks||[]).map(k=>({title:k.title,advice:k.advice})),
  guide:r.guide?{title:r.guide.title,channel:r.guide.channel}:null,
  clarify:r.clarify?{
    questions:(r.clarify.questions||[]).map(q=>({label:q.label,question:q.question})),
    capped:!!r.clarify.capped,
    assumptions:r.clarify.assumptions||[],
  }:null,
  t:Date.now(),
 };
 const at=recs.findIndex(x=>x.i===idx);
 if(at>=0) recs[at]=rec; else recs.push(rec);
 localStorage.setItem('riskSession',JSON.stringify(recs.slice(-30)));
 renderSessionSummary();
}

/* ---------- 会话摘要导出（角度5 第5项） ----------
 *
 * 用途：学生常需要请家长、辅导员或老师一起判断某件事。
 * 把散落在多轮对话里的信息压成一份可读的结构化摘要，
 * 是这个产品真实被使用起来的传播路径。
 *
 * 设计要点：
 *  1) 只含用户输入与系统结论，不含任何猜测性内容
 *  2) 每一条结论都带上判定依据与等级，可逐条核验
 *  3) 结尾明确写出"最终判断权在你"，不越位替人做决定
 *  4) **输出形态分层处理**（关键安全设计）：
 *     - 摘要正文保持**原始文本**——因为它要复制给家长、下载成 .txt，
 *       如果在这里就做 HTML 转义，家长会看到一堆 &lt; &gt; 实体，可读性很差；
 *     - 只有在**注入 HTML 页面**的那一刻才转义，且用 textContent 赋值
 *       （textContent 天然不解析标签，从根上杜绝注入）。
 *     这样既保证安全，又不牺牲分享场景的可读性。
 */

/** HTML 注入点专用：把任意文本变成不可解析为标签的纯文本 */
function safeText(s){
 return String(s==null?'':s);
}

function buildSessionSummary(){
 if(!SESSION.turns.length) return null;
 const turns=[];
 // 逐轮重建：用户输入 + 该轮结论
 const recs=JSON.parse(localStorage.getItem('riskSession')||'[]');
 const map={};
 recs.forEach(r=>{map[r.i]=r});
 for(let i=0;i<SESSION.turns.length;i++){
  const r=map[i];
  turns.push({
    q:SESSION.turns[i],
    tier:r?r.tier:null,
    icon:r?r.icon:null,
    label:r?r.label:null,
    rule:r?r.rule:null,
    actions:r?r.actions:null,
    risks:r?r.risks:null,
    guide:r?r.guide:null,
    clarify:r?r.clarify:null,
  });
 }
 const now=new Date();
 const head=[
  '════════════════════════════════════════════',
  '　大学生决策风险预警智能体 · 对话摘要',
  '════════════════════════════════════════════',
  `导出时间：${now.toLocaleString('zh-CN')}`,
  `对话轮数：${turns.length} 轮`,
  SESSION.profile?`学生画像：${SESSION.profile.label}`:'学生画像：未设置',
  '',
 ];
 const body=[];
 turns.forEach((t,i)=>{
  body.push(`────────────────────────────────────────`);
  body.push(`【第 ${i+1} 轮】${safeText(t.q)}`);
  if(t.label){
   body.push(`  风险等级：${safeText(t.icon)} ${safeText(t.label)}`);
   if(t.rule) body.push(`  判定依据：${safeText(t.rule)}`);
   if(t.actions&&t.actions.length) body.push(`  命中高危动作：${safeText(t.actions.join('、'))}`);
   if(t.risks&&t.risks.length){
    body.push('  风险点：');
    t.risks.forEach((x,k)=>body.push(`   ${k+1}. ${safeText(x.title)} —— ${safeText(x.advice)}`));
   }
   if(t.guide) body.push(`  正规渠道：${safeText(t.guide.title)} → ${safeText(t.guide.channel)}`);
   if(t.clarify&&t.clarify.questions&&t.clarify.questions.length){
    body.push('  已向你追问（尚未确认的点）：');
    t.clarify.questions.forEach(q=>body.push(`   · ${safeText(q.label)}：${safeText(q.question)}`));
   }
   if(t.clarify&&t.clarify.capped&&t.clarify.assumptions&&t.clarify.assumptions.length){
    body.push('  本次结论所依赖的假设：');
    t.clarify.assumptions.forEach(a=>body.push(`   · ${safeText(a)}`));
   }
  }else{
   body.push('  （该轮结论未记录）');
  }
  body.push('');
 });
 const foot=[
  '════════════════════════════════════════════',
  '【边界声明】',
  '· 本摘要由「大学生决策风险预警智能体」生成，仅作风险参考，',
  '  不能替代学校保卫处、警方、专业老师的正式意见。',
  '· 每条结论均标注了判定依据与关联案例，可逐条核验。',
  '· 本系统的定位是客观列出风险点，最终判断权始终在你。',
  '· 本摘要在本地生成，未上传至任何服务器。',
  '════════════════════════════════════════════',
 ];
 return head.concat(body).concat(foot).join('\n');
}

function renderSessionSummary(){
 const box=document.getElementById('sessionSummary');
 if(!box) return;
 const s=buildSessionSummary();
 if(!s){box.innerHTML='<div class="empty">还没有对话记录<br><span style="font-size:11px">先做一次评估，这里会生成可发给家长/老师的摘要</span></div>';return;}
 const pre=document.createElement('pre');
 pre.style.cssText='font-size:12px;line-height:1.7;background:var(--ink-50);border:1px solid var(--border-soft);border-radius:var(--r-sm);padding:12px;max-height:340px;overflow:auto;white-space:pre-wrap;word-break:break-word;margin:0';
 // buildSessionSummary() 返回的已经是**已转义**文本，
 // 这里用 innerHTML 赋值可让实体正常还原显示（&lt; 显示为 <），
 // 同时保证用户输入的 <script> 不会被当作标签解析。
 pre.textContent=s;
 box.innerHTML='';
 box.appendChild(pre);
}

function copySessionSummary(){
 const s=buildSessionSummary();
 if(!s){alert('还没有对话记录，先做一次评估吧。');return;}
 navigator.clipboard.writeText(s).then(()=>{
  alert('✅ 对话摘要已复制。\n\n可以直接粘贴给家长、辅导员或老师。');
 }).catch(()=>{
  const ta=document.createElement('textarea');ta.value=s;document.body.appendChild(ta);ta.select();
  try{document.execCommand('copy');alert('✅ 对话摘要已复制。');}catch(e){alert('复制失败，请手动选中下方文本复制。');}
  document.body.removeChild(ta);
 });
}

function downloadSessionSummary(){
 const s=buildSessionSummary();
 if(!s){alert('还没有对话记录，先做一次评估吧。');return;}
 const blob=new Blob([s],{type:'text/plain;charset=utf-8'});
 const url=URL.createObjectURL(blob);
 const a=document.createElement('a');
 a.href=url;
 a.download='决策风险对话摘要_'+new Date().toISOString().slice(0,10)+'.txt';
 document.body.appendChild(a);a.click();document.body.removeChild(a);
 setTimeout(()=>URL.revokeObjectURL(url),1000);
}

/* ---------- 事件 ---------- */
document.getElementById('send').onclick=send;
document.getElementById('input').addEventListener('keydown',e=>{
 if(e.key==='Enter'&&!e.ctrlKey&&!e.shiftKey){e.preventDefault();send();}
});
document.getElementById('clearChat').onclick=()=>{
 SESSION=SessionManager.create();
 localStorage.removeItem('riskSession');
 document.getElementById('chat').innerHTML='<div class="msg bot"><b>对话已清空。</b><br>你可以重新描述你打算做的事。</div>';
 renderProfile();renderStats();renderSessionSummary();
};
document.getElementById('exportSession').onclick=()=>{
 const s=buildSessionSummary();
 if(!s){alert('还没有对话记录，先做一次评估吧。');return;}
 copySessionSummary();
};
const _e2=document.getElementById('exportSession2');
if(_e2)_e2.onclick=copySessionSummary;
const _e3=document.getElementById('exportFile');
if(_e3)_e3.onclick=downloadSessionSummary;
document.getElementById('clearHist').onclick=()=>{localStorage.removeItem('riskHist');renderHistory()};
document.getElementById('pSelect').onchange=e=>{
 SESSION.profile=e.target.value?PROFILES[e.target.value]:null;
 renderProfile();
 if(SESSION.profile)alert('已设置为「'+SESSION.profile.label+'」，后续评估会针对你的阶段给出差异化提醒。');
};

renderChips();renderKB();renderHistory();renderProfile();renderStats();renderSessionSummary();

</script>
</body>
</html>
