# growth-os
My personal AI learning management system

<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<meta name="theme-color" content="#172c46">
<title>成长中枢</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#f3f5f8;color:#243247;font-family:Arial,"Microsoft YaHei",sans-serif}
header{background:#172c46;color:white;padding:26px 20px 22px;border-radius:0 0 22px 22px}
header h1{margin:0 0 8px;font-size:25px}
header p{margin:0;color:#cbd6e5;font-size:13px}
main{max-width:680px;margin:auto;padding:16px}
.card{background:white;border-radius:16px;padding:17px;margin-bottom:14px;box-shadow:0 2px 12px #172c460a}
h2{font-size:17px;margin:0 0 14px}
input,select,textarea{width:100%;padding:12px;border:1px solid #dce2ea;border-radius:10px;font-size:15px;margin:5px 0 10px;background:white}
button{border:0;border-radius:10px;padding:11px 15px;background:#244c78;color:white;font-size:14px;cursor:pointer}
button.secondary{background:#e9eef5;color:#263c57}
button.delete{background:#fff0ef;color:#b34236}
.task{display:flex;align-items:center;gap:10px;border-top:1px solid #edf0f4;padding:13px 0}
.task input{width:20px;height:20px;margin:0}
.task .info{flex:1;min-width:0}
.task small{display:block;color:#8792a1;margin-top:5px}
.done .info strong{text-decoration:line-through;color:#929ba7}
.stats{display:flex;gap:10px}
.stat{flex:1;background:#edf3fa;padding:13px;border-radius:12px}
.stat strong{font-size:23px;display:block;color:#244c78}
.muted{font-size:12px;color:#8490a0}
textarea{min-height:100px;resize:vertical}
footer{text-align:center;color:#9aa3ae;font-size:12px;padding:16px}
</style>
</head>
<body>
<header>
<h1>成长中枢</h1>
<p>把目标变成行动，把行动变成成长。</p>
</header>
<main>
<section class="card">
<h2>今天的学习概况</h2>
<div class="stats">
<div class="stat"><strong id="total">0</strong><span class="muted">今日任务</span></div>
<div class="stat"><strong id="finished">0</strong><span class="muted">已完成</span></div>
<div class="stat"><strong id="rate">0%</strong><span class="muted">完成率</span></div>
</div>
<p class="muted" id="today"></p>
</section>

<section class="card">
<h2>添加学习任务</h2>
<input id="taskName" placeholder="例如：数学复习分数四则运算">
<select id="subject">
<option>数学</option><option>英语</option><option>初级会计</option>
<option>自考</option><option>计算机</option><option>其他</option>
</select>
<input id="minutes" type="number" min="1" placeholder="预计学习分钟数">
<button onclick="addTask()">＋ 添加任务</button>
</section>

<section class="card">
<h2>今日任务</h2>
<div id="tasks"></div>
<p class="muted" id="empty">还没有任务。添加第一项学习任务吧。</p>
</section>

<section class="card">
<h2>今日学习复盘</h2>
<textarea id="review" placeholder="今天学了什么？哪里没弄懂？为什么没有完成计划？"></textarea>
<button onclick="saveReview()">保存复盘</button>
<span class="muted" id="saved"></span>
</section>

<section class="card">
<h2>数据备份</h2>
<p class="muted">把任务和复盘导出为文件，避免更换浏览器时丢失。</p>
<button class="secondary" onclick="backup()">导出备份</button>
<label style="display:block;margin-top:14px;font-size:13px">恢复备份文件</label>
<input type="file" id="restoreFile" accept=".json">
<button class="secondary" onclick="restore()">恢复数据</button>
</section>
<footer>成长中枢 · 个人学习管理系统 V0.1</footer>
</main>
<script>
const key="growth_os_v1";
let data={tasks:[],reviews:{}};
function load(){
try{
const old=localStorage.getItem(key);
if(old)data=JSON.parse(old);
}catch(e){}
}
function save(){localStorage.setItem(key,JSON.stringify(data))}
function dateKey(){return new Date().toLocaleDateString("sv-SE")}
function addTask(){
const name=document.getElementById("taskName").value.trim();
const subject=document.getElementById("subject").value;
const minutes=Number(document.getElementById("minutes").value)||0;
if(!name){alert("请先填写任务名称");return}
data.tasks.push({id:Date.now(),name,subject,minutes,date:dateKey(),done:false});
save();document.getElementById("taskName").value="";
document.getElementById("minutes").value="";
render();
}
function toggleTask(id){
const t=data.tasks.find(x=>x.id===id);
if(t)t.done=!t.done;
save();render();
}
function removeTask(id){
if(!confirm("确定删除这项任务吗？"))return;
data.tasks=data.tasks.filter(x=>x.id!==id);
save();render();
}
function render(){
const today=dateKey();
const list=data.tasks.filter(t=>t.date===today);
document.getElementById("today").textContent="日期："+today;
document.getElementById("total").textContent=list.length;
document.getElementById("finished").textContent=list.filter(t=>t.done).length;
document.getElementById("rate").textContent=(list.length?Math.round(list.filter(t=>t.done).length/list.length*100):0)+"%";
document.getElementById("empty").style.display=list.length?"none":"block";
document.getElementById("tasks").innerHTML=list.map(t=>`
<div class="task ${t.done?"done":""}">
<input type="checkbox" ${t.done?"checked":""} onchange="toggleTask(${t.id})">
<div class="info"><strong>${escapeHTML(t.name)}</strong><small>${escapeHTML(t.subject)} · ${t.minutes}分钟</small></div>
<button class="delete" onclick="removeTask(${t.id})">删除</button>
</div>`).join("");
document.getElementById("review").value=data.reviews[today]||"";
}
function escapeHTML(s){
return String(s).replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]));
}
function saveReview(){
data.reviews[dateKey()]=document.getElementById("review").value;
save();document.getElementById("saved").textContent=" 已保存";
}
function backup(){
const blob=new Blob([JSON.stringify(data,null,2)],{type:"application/json"});
const a=document.createElement("a");
a.href=URL.createObjectURL(blob);a.download="成长中枢备份.json";a.click();
URL.revokeObjectURL(a.href);
}
function restore(){
const file=document.getElementById("restoreFile").files[0];
if(!file){alert("请先选择备份文件");return}
const reader=new FileReader();
reader.onload=()=>{
try{
const d=JSON.parse(reader.result);
if(!Array.isArray(d.tasks)||!d.reviews)throw Error();
data=d;save();render();alert("恢复成功");
}catch(e){alert("备份文件格式不正确")}
};
reader.readAsText(file);
}
load();render();
</script>
</body>
</html>
