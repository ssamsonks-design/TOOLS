

<html lang="en"><head><meta charset="UTF-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>PUMA Energy PNG - Tool Inventory</title>
<script src="https://cdnjs.cloudflare.com/ajax/libs/html2pdf.js/0.10.1/html2pdf.bundle.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/tesseract.js@5/dist/tesseract.min.js"></script>
<style>
*{box-sizing:border-box;font-family:Arial,sans-serif;margin:0}body{background:#eef1f4;color:#222;line-height:1.55}
header{background:#006400;color:#fff;padding:10px 12px;display:flex;align-items:center;gap:10px;position:sticky;top:0;z-index:30;flex-wrap:wrap}
header img{height:42px;background:#fff;padding:3px;border-radius:6px}header b{font-size:17px;line-height:1.1}header span{font-size:11px;color:#ffcc80}
nav{display:flex;gap:6px;flex-wrap:wrap}nav button{color:#fff;background:transparent;border:0;padding:8px 10px;border-radius:20px;font-weight:bold;cursor:pointer;font-size:12px}nav button.active{background:#d32f2f}
.wrap{max-width:1150px;margin:auto;padding:14px}.hero{background:#006400;color:#fff;padding:22px;text-align:center;border-radius:12px}.hero img{width:100%;max-width:320px;background:#fff;padding:10px;border-radius:12px}
.section{background:#fff;padding:18px;border-radius:12px;margin:12px 0;box-shadow:0 1px 5px rgba(0,0,0,.08)}
.grid2{display:grid;grid-template-columns:1fr 1fr;gap:10px}.grid3{display:grid;grid-template-columns:1fr 1fr 1fr;gap:10px}.grid4{display:grid;grid-template-columns:1fr 1fr 1fr 1fr;gap:10px}
input,select,textarea{width:100%;padding:11px;margin:5px 0;border:1px solid #ccc;border-radius:8px}label{font-weight:bold;font-size:13px}.small{font-size:12px;color:#666}
.btn{background:#d32f2f;color:#fff;border:0;padding:11px 14px;border-radius:8px;font-weight:bold;cursor:pointer}.btn-g{background:#006400}.btn-b{background:#0b2c4a}.btn-o{background:#ff7a00}.btn-t{background:#00838f}
.hidden{display:none}.thumb{width:100%;max-height:180px;object-fit:cover;border-radius:8px;margin-top:6px}
table{width:100%;border-collapse:collapse;font-size:13px}th,td{border:1px solid #ddd;padding:7px;text-align:left;vertical-align:top}th{background:#006400;color:#fff}
.form-view{border:2px solid #006400;border-radius:12px;overflow:hidden;background:#fff}.form-head{background:#006400;color:#fff;padding:14px;text-align:center}.form-head img{height:50px;background:#fff;padding:4px;border-radius:6px}.form-body{padding:16px}
.scanbox{border:2px dashed #006400;border-radius:12px;padding:14px;text-align:center;background:#f9fff9}
.badge{background:#ff7a00;color:#fff;padding:5px 10px;border-radius:20px;font-size:12px;font-weight:bold;display:inline-block}
footer{background:#006400;color:#fff;text-align:center;padding:18px;margin-top:16px}
@media(max-width:800px){.grid2,.grid3,.grid4{grid-template-columns:1fr}}
</style></head><body>
<header><img src="puma-logo.jpg"><div><b>PUMA Energy<br>PNG Limited</b><br><span>Kokopo • Tool Inventory • Equipment Listing</span></div>
<nav>
<button class="active" onclick="showPage('home',this)">Home</button>
<button onclick="showPage('entry',this)">🧰 Tool Entry</button>
<button onclick="showPage('list',this)">📋 Equipment Listing (<span id="toolCount">0</span>)</button>
</nav></header>
<div class="wrap">
<div id="home"><div class="hero"><img src="puma-logo.jpg"><h1>PUMA Energy PNG Limited</h1><p>Tool Inventory • Auto Scan → Entry Form • Manual Entry • Equipment Listing • EQL Print to PDF</p><br>
<button class="btn" onclick="showPage('entry',document.querySelectorAll('nav button')[1])">🧰 New Tool Entry →</button> <button class="btn btn-g" onclick="showPage('list',document.querySelectorAll('nav button')[2])">📋 Equipment Listing →</button></div>
<div class="section"><h3>How To Use</h3><p><b>1. AUTO:</b> Photo of tool / label / receipt → Scan → Details auto-fill → Check → Save<br><b>2. MANUAL:</b> Select Tool from Dropdown → Size → Qty → Cost → Save<br><b>3. LISTING:</b> All tools in Equipment Listing → Tick → EQL Print to PDF (Exactly like Form) → Send to Samson.Savakumai@gmail.com</p></div></div>

<!-- ENTRY -->
<div id="entry" class="hidden">
<div class="section"><h2>🧰 Tools Entry Form</h2><p class="small">Company: <b>PUMA Energy PNG Limited</b> • Site: Kokopo</p>

<!-- AUTO FUNCTION -->
<div class="scanbox"><h3>📸 AUTO FUNCTION - Capture Image Scan & Extract Information</h3><p class="small">Take photo of Tool / Label / Receipt / Box. System will try to read Tool Name, Size, Qty, Cost and transfer to Entry Form below. You can edit after scan.</p><br>
<div style="display:flex;gap:8px"><label style="flex:1;background:#006400;color:#fff;padding:12px;border-radius:8px;cursor:pointer;text-align:center">📷 CAMERA - Scan Tool<input type="file" accept="image/*" capture="environment" style="display:none" onchange="scanImage(this)"></label>
<label style="flex:1;background:#d32f2f;color:#fff;padding:12px;border-radius:8px;cursor:pointer;text-align:center">🖼️ GALLERY - Scan Image<input type="file" accept="image/*" style="display:none" onchange="scanImage(this)"></label></div>
<img id="scanPreview" class="thumb" style="display:none">
<p id="scanStatus" class="small" style="margin-top:8px"></p>
<textarea id="scanText" rows="3" placeholder="Scanned text will appear here - you can edit it..." style="display:none"></textarea>
<button class="btn btn-t" id="applyScanBtn" style="display:none" onclick="applyScan()">✅ Apply Scanned Data To Entry Form ↓</button>
</div><br>

<!-- MANUAL FUNCTION -->
<h3>✍️ MANUAL FUNCTION - 1. Tools Entry Form</h3>
<div class="grid2"><div><label>1. Tool Name * - Select Tool</label><select id="toolName" onchange="onToolChange()"></select></div>
<div><label>Tool Code - Auto</label><input id="toolCode" readonly style="background:#e8f5e9;font-weight:bold"></div></div>

<div class="grid3"><div><label>2. Size *</label><select id="toolSize"></select><input id="toolSizeCustom" placeholder="Or type Size e.g. 17mm / 12&quot; / 6-64mm" style="display:none"></div>
<div><label>3. Qty *</label><input id="toolQty" type="number" value="1" min="1" oninput="calcToolTotal()"></div>
<div><label>3. Cost (K) - Per Item *</label><input id="toolCost" type="number" value="0" min="0" step="0.01" oninput="calcToolTotal()"></div></div>

<div class="grid3"><div><label>Condition</label><select id="toolCond"><option>New</option><option>Good - Used</option><option>Fair</option><option>Needs Repair</option></select></div>
<div><label>Location / Store</label><select id="toolLoc"><option>Kokopo Workshop</option><option>Rabaul</option><option>Port Moresby</option><option>Lae</option><option>Site - Timbur</option><option>Site - Gumur</option><option>Site - Other</option></select></div>
<div><label>Date Added</label><input id="toolDate" type="date"></div></div>

<label>Notes / Brand / Supplier</label><input id="toolNotes" placeholder="e.g. Stanley / Total / Brand, Supplier, Serial No">
<label>Tool Photo - Inside Report (Optional)</label><input type="file" accept="image/*" onchange="loadToolPhoto(this)"><img id="toolPhoto" class="thumb" style="display:none">

<div style="background:#fff3e0;padding:12px;border-radius:10px;font-weight:bold;text-align:right" id="toolTotal">Total: K 0.00 (Qty x Cost)</div><br>
<button class="btn btn-g" onclick="saveTool()" style="width:100%">✅ SAVE DATA → Transfer to Equipment Listing</button>
<button class="btn btn-b" onclick="clearEntry()" style="width:100%;margin-top:8px">Clear Form</button>
</div></div>

<!-- LISTING -->
<div id="list" class="hidden"><div class="section"><h2>📋 Equipment Listing - All Tools</h2>
<p class="small">All saved tools. Tick ✅ to select for PDF. PDF is <b>EXACTLY like the Form</b> - same table, same layout, same columns.</p><br>
<div class="grid2"><div><label>Search Tool / Size / Code</label><input id="searchTool" placeholder="Search e.g. Spanner, 17mm, BOLT..." oninput="renderList()"></div><div><label>Filter by Tool Type</label><select id="filterTool" onchange="renderList()"><option value="">ALL Tools</option></select></div></div>
<div style="display:flex;gap:8px;flex-wrap:wrap;margin:10px 0">
<button class="btn" onclick="selectAllTools(true)">✅ Select All</button><button class="btn btn-b" onclick="selectAllTools(false)">Clear</button>
<button class="btn btn-g" onclick="eqlPrintPDF()">🖨️ EQL Print to PDF - Exactly Like Form</button>
<button class="btn btn-t" onclick="exportToolsExcel()">📊 Export to Excel (CSV)</button>
<button class="btn" onclick="sendToolsEmail()">📧 SEND BY EMAIL - Samson.Savakumai@gmail.com</button>
<button class="btn btn-b" onclick="clearAllTools()" style="background:#607d8b">Clear All</button>
</div>
<div id="listTable"></div><br><div id="listCards"></div>
</div></div>

</div>
<div id="printArea" style="display:none"></div><div id="pdfTemp" style="position:absolute;left:-9999px;top:0;width:780px;background:#fff;padding:10px"></div>
<footer><img src="puma-logo.jpg" style="height:34px;background:#fff;padding:3px;border-radius:6px"><br><b>PUMA Energy PNG Limited</b><br>Kokopo, PNG • Tool Inventory • © 2026</footer>
<script>
const TOOLS=[
{name:"Combination Spanner",code:"COMB",sizes:["4","5","6","7","8","9","10","11","12","13","14","15","16","17","18","19","20","21","22","23","24","25","26","27","28","29","30","31","32","33","34","35","36","4-36 Set"]},
{name:"Swifter Spanner",code:"SWIFT",sizes:["8\"","12\"","24\""]},
{name:"Ring Spanner",code:"RING",sizes:["4","5","6","7","8","9","10","11","12","13","14","15","16","17","18","19","20","21","22","23","24","25","26","27","28","29","30","31","32","33","34","35","36","4-36 Set"]},
{name:"Pliers",code:"PLIERS",sizes:["Combination Pliers 8\"","Long Nose Pliers 6\"","Long Nose Pliers 8\"","Slip Joint Pliers","Water Pump Pliers 10\"","Water Pump Pliers 12\"","Circlip Pliers - Internal","Circlip Pliers - External","Locking Pliers / Vice Grip 10\""]},
{name:"Pipe Cutter",code:"PIPE-CUT",sizes:["6-64mm","3-32mm","6-42mm"]},
{name:"Bolt Cutter",code:"BOLT-CUT",sizes:["12\"","24\"","18\"","30\"","36\""]},
{name:"Rivet",code:"RIVET",sizes:["Rivet Gun - Hand","Rivet Gun - Pneumatic","Rivet 3.2mm","Rivet 4.0mm","Rivet 4.8mm","Rivet 6.4mm"]},
{name:"Aviation Snips",code:"AV-SNIP",sizes:["Straight Cut","Left Cut","Right Cut","Set of 3"]},
{name:"Podge Spanner",code:"PODGE",sizes:["17mm","19mm","21mm","24mm","27mm","30mm","32mm","36mm"]},
{name:"Other Tool",code:"OTHER",sizes:["Custom - Type Below"]}
];
let tools=JSON.parse(localStorage.getItem("puma_tools_v11"))||[];
let scannedData={tool:"",size:"",qty:1,cost:0};
let toolPhotoData="";
function fillToolSelect(){document.getElementById("toolName").innerHTML=TOOLS.map(t=>`<option value="${t.name}">${t.name}</option>`).join("");document.getElementById("filterTool").innerHTML=`<option value="">ALL Tools</option>`+TOOLS.map(t=>`<option>${t.name}</option>`).join("");onToolChange();}
function onToolChange(){let t=TOOLS.find(x=>x.name===toolName.value)||TOOLS[0];document.getElementById("toolCode").value=t.code+"-"+new Date().getFullYear()+"-"+String(Math.floor(1000+Math.random()*9000));document.getElementById("toolSize").innerHTML=t.sizes.map(s=>`<option>${s}</option>`).join("")+`<option value="CUSTOM">Custom Size - Type Below</option>`;document.getElementById("toolSizeCustom").style.display="none";}
document.getElementById("toolSize").addEventListener("change",e=>{document.getElementById("toolSizeCustom").style.display=e.target.value==="CUSTOM"?"block":"none";});
document.getElementById("toolDate").value=new Date().toISOString().slice(0,10);
function calcToolTotal(){let q=+toolQty.value||0,c=+toolCost.value||0;document.getElementById("toolTotal").innerText=`Total: K ${(q*c).toFixed(2)} (Qty ${q} x Cost K ${c.toFixed(2)})`;return q*c;}
function loadToolPhoto(inp){let f=inp.files[0];if(!f)return;let r=new FileReader();r.onload=e=>{toolPhotoData=e.target.result;let im=document.getElementById("toolPhoto");im.src=toolPhotoData;im.style.display="block";};r.readAsDataURL(f);}
function showPage(id,btn){["home","entry","list"].forEach(x=>document.getElementById(x).classList.add("hidden"));document.getElementById(id).classList.remove("hidden");document.querySelectorAll("nav button").forEach(b=>b.classList.remove("active"));if(btn)btn.classList.add("active");if(id==="list")renderList();window.scrollTo(0,0);}
// === AUTO SCAN - OCR ===
async function scanImage(inp){let f=inp.files[0];if(!f)return;let url=URL.createObjectURL(f);let im=document.getElementById("scanPreview");im.src=url;im.style.display="block";document.getElementById("scanStatus").innerText="⏳ Scanning image... Please wait 5-15 seconds (OCR reading text)...";document.getElementById("scanText").style.display="none";document.getElementById("applyScanBtn").style.display="none";
try{let res=await Tesseract.recognize(url,"eng",{logger:m=>{if(m.status==="recognizing text")document.getElementById("scanStatus").innerText="⏳ Scanning... "+Math.round(m.progress*100)+"%";}});let txt=res.data.text||"";document.getElementById("scanText").value=txt;document.getElementById("scanText").style.display="block";document.getElementById("scanStatus").innerText="✅ Scan Done! Check text below → Click Apply To Entry Form. Edit if needed.";document.getElementById("applyScanBtn").style.display="block";parseScan(txt);}catch(e){document.getElementById("scanStatus").innerText="⚠️ Scan failed. Type manually below. Error: "+e.message;document.getElementById("scanText").style.display="block";document.getElementById("applyScanBtn").style.display="block";}}
function parseScan(txt){let low=txt.toLowerCase();let found=TOOLS.find(t=>low.includes(t.name.toLowerCase().split(" ")[0]))||TOOLS.find(t=>{if(t.name.includes("Spanner")&&low.includes("spanner"))return true;if(t.name.includes("Pliers")&&low.includes("plier"))return true;if(t.name.includes("Bolt")&&low.includes("bolt"))return true;if(t.name.includes("Pipe")&&low.includes("pipe"))return true;if(t.name.includes("Rivet")&&low.includes("rivet"))return true;if(t.name.includes("Snips")&&low.includes("snip"))return true;return false;});
scannedData.tool=found?found.name:"Other Tool";
let sizeMatch=txt.match(/(\d+\s?-\s?\d+\s?mm|\d+\s?mm|\d+\s?\"|\d+\s?inch|6-64mm|4-36)/i);scannedData.size=sizeMatch?sizeMatch[0]:"";
let qtyMatch=txt.match(/qty[:\s]*(\d+)|x\s*(\d+)|(\d+)\s*pcs/i);scannedData.qty=qtyMatch?(qtyMatch[1]||qtyMatch[2]||qtyMatch[3]):1;
let costMatch=txt.match(/(?:K|PGK|Kina|\$)\s*([\d,]+\.\d{2}|[\d,]+)|cost[:\s]*([\d.]+)|price[:\s]*([\d.]+)/i);scannedData.cost=costMatch?parseFloat((costMatch[1]||costMatch[2]||costMatch[3]).replace(/,/g,"")):0;
document.getElementById("scanStatus").innerText+=`\nDetected → Tool: ${scannedData.tool} | Size: ${scannedData.size||"Not found - select manually"} | Qty: ${scannedData.qty} | Cost: K ${scannedData.cost}`;}
function applyScan(){if(document.getElementById("scanText").value)parseScan(document.getElementById("scanText").value);if(scannedData.tool)toolName.value=scannedData.tool;onToolChange();if(scannedData.size){let opts=[...toolSize.options].map(o=>o.value);if(opts.includes(scannedData.size))toolSize.value=scannedData.size;else{toolSize.value="CUSTOM";document.getElementById("toolSizeCustom").style.display="block";document.getElementById("toolSizeCustom").value=scannedData.size;}}toolQty.value=scannedData.qty;if(scannedData.cost)toolCost.value=scannedData.cost;toolNotes.value="Scanned from image: "+document.getElementById("scanText").value.slice(0,120);calcToolTotal();alert("✅ Scanned data transferred to Entry Form! Check Size / Qty / Cost, then SAVE.");document.getElementById("toolName").scrollIntoView({behavior:"smooth"});}
// === SAVE ===
function saveTool(){let size=toolSize.value==="CUSTOM"?toolSizeCustom.value:toolSize.value;if(!toolName.value||!size||!toolQty.value)return alert("Select Tool + Size + Qty");let total=calcToolTotal();let t={id:Date.now(),tool:toolName.value,code:toolCode.value,size:size,qty:+toolQty.value,cost:+toolCost.value,total:total,cond:toolCond.value,loc:toolLoc.value,date:toolDate.value,notes:toolNotes.value,photo:toolPhotoData,added:new Date().toLocaleString()};tools.unshift(t);localStorage.setItem("puma_tools_v11",JSON.stringify(tools));alert("✅ Saved! "+t.tool+" "+t.size+" → Transferred to Equipment Listing");clearEntry();showPage("list",document.querySelectorAll("nav button")[2]);}
function clearEntry(){toolQty.value=1;toolCost.value=0;toolNotes.value="";toolPhotoData="";document.getElementById("toolPhoto").style.display="none";toolCode.value=TOOLS.find(x=>x.name===toolName.value).code+"-"+new Date().getFullYear()+"-"+String(Math.floor(1000+Math.random()*9000));calcToolTotal();}
// === LISTING ===
function toolFormHTML(list,title){return `<div class="form-view"><div class="form-head"><img src="puma-logo.jpg"><br><b>PUMA Energy PNG Limited</b><br><span>TOOL INVENTORY - EQUIPMENT LISTING</span><br><small>${title||"All Tools"} | Generated: ${new Date().toLocaleString()} | Kokopo, PNG</small></div><div class="form-body">
<table><tr><th>No</th><th>Tool Code</th><th>1. Tool Name</th><th>2. Size</th><th>3. Qty</th><th>3. Cost (K) Per Item</th><th>Total (K)</th><th>Condition</th><th>Location</th><th>Date Added</th></tr>
${list.map((t,i)=>`<tr><td>${i+1}</td><td>${t.code}</td><td>${t.tool}</td><td>${t.size}</td><td>${t.qty}</td><td>K ${(+t.cost).toFixed(2)}</td><td>K ${(+t.total).toFixed(2)}</td><td>${t.cond}</td><td>${t.loc}</td><td>${t.date}</td></tr>`).join("")}</table>
<br><table><tr><th>Total Items (Qty)</th><th>Grand Total Cost (K)</th></tr><tr><td>${list.reduce((s,t)=>s+t.qty,0)} pcs</td><td>K ${list.reduce((s,t)=>s+t.total,0).toFixed(2)}</td></tr></table>
${list.some(t=>t.photo)?`<h3 style="margin:12px 0">Tool Photos - Inside Report</h3><table><tr>${list.filter(t=>t.photo).slice(0,4).map(t=>`<td><b>${t.tool} ${t.size}</b><br><img src="${t.photo}" style="width:100%;max-height:160px;object-fit:cover"></td>`).join("")}</tr></table>`:""}
<p class="small" style="text-align:center;margin-top:10px">--- End of Equipment Listing --- • PUMA Energy PNG Limited • Checked & Verified</p></div></div>`;}
function renderList(){document.getElementById("toolCount").innerText=tools.length;let q=(searchTool.value||"").toLowerCase(),f=filterTool.value;let list=tools.filter(t=>(!q||(t.tool+" "+t.size+" "+t.code).toLowerCase().includes(q))&&(!f||t.tool===f));if(!list.length){document.getElementById("listTable").innerHTML="<p>No tools yet. Add a tool in Tool Entry.</p>";document.getElementById("listCards").innerHTML="";return;}
document.getElementById("listTable").innerHTML=`<table><tr><th>✅</th><th>Tool Code</th><th>Tool</th><th>Size</th><th>Qty</th><th>Cost (K)</th><th>Total (K)</th><th></th></tr>`+list.map(t=>{let idx=tools.indexOf(t);return `<tr><td><input type="checkbox" class="toolBox" value="${idx}" style="width:20px" checked></td><td>${t.code}</td><td>${t.tool}</td><td>${t.size}</td><td>${t.qty}</td><td>K ${(+t.cost).toFixed(2)}</td><td>K ${(+t.total).toFixed(2)}</td><td><button class="btn btn-b" onclick="delTool(${idx})" style="padding:6px 8px">Delete</button></td></tr>`}).join("")+`</table>`;
document.getElementById("listCards").innerHTML=toolFormHTML(list,"Equipment Listing - "+(f||"All Tools"));}
function delTool(i){if(confirm("Delete this tool?")){tools.splice(i,1);localStorage.setItem("puma_tools_v11",JSON.stringify(tools));renderList();}}
function clearAllTools(){if(confirm("Clear ALL tools?")){tools=[];localStorage.removeItem("puma_tools_v11");renderList();}}
function selectAllTools(v){document.querySelectorAll(".toolBox").forEach(b=>b.checked=v);}
function getSelectedTools(){return [...document.querySelectorAll(".toolBox:checked")].map(b=>tools[+b.value]);}
async function makePDF(html,filename){let el=document.getElementById("pdfTemp");el.innerHTML=html;let opt={margin:8,filename,html2canvas:{scale:2,useCORS:true},jsPDF:{unit:"mm",format:"a4",orientation:"landscape"}};let blob=await html2pdf().set(opt).from(el).outputPdf("blob");return blob;}
async function eqlPrintPDF(){let sel=getSelectedTools();if(!sel.length)return alert("Tick at least 1 tool");let blob=await makePDF(toolFormHTML(sel,"Selected Equipment Listing"),"PUMA-EQL-Tool-Listing.pdf");let a=document.createElement("a");a.href=URL.createObjectURL(blob);a.download="PUMA-EQL-Tool-Listing.pdf";a.click();alert("✅ EQL PDF Downloaded - Exactly Like Form. Print it or attach to Email.");}
function exportToolsExcel(){let sel=getSelectedTools();if(!sel.length)return alert("Tick at least 1");let csv="Tool Code,Tool Name,Size,Qty,Cost (K),Total (K),Condition,Location,Date Added,Notes\n"+sel.map(t=>`"${t.code}","${t.tool}","${t.size}",${t.qty},${t.cost},${t.total},"${t.cond}","${t.loc}","${t.date}","${t.notes||""}"`).join("\n");let a=document.createElement("a");a.href=URL.createObjectURL(new Blob([csv],{type:"text/csv"}));a.download="PUMA-Tool-Inventory.csv";a.click();}
async function sendToolsEmail(){let sel=getSelectedTools();if(!sel.length)return alert("Tick at least 1");let blob=await makePDF(toolFormHTML(sel,"Selected Equipment Listing"),"PUMA-EQL-Tool-Listing.pdf");let file=new File([blob],"PUMA-EQL-Tool-Listing.pdf",{type:"application/pdf"});if(navigator.share&&navigator.canShare&&navigator.canShare({files:[file]})){await navigator.share({title:"PUMA Tool Listing",text:"PUMA Energy PNG Limited - Tool Inventory / Equipment Listing PDF attached",files:[file]});return;}let a=document.createElement("a");a.href=URL.createObjectURL(blob);a.download="PUMA-EQL-Tool-Listing.pdf";a.click();window.open("mailto:Samson.Savakumai@gmail.com?subject="+encodeURIComponent("Tool Inventory - EQL Listing - PUMA")+"&body="+encodeURIComponent("Equipment Listing attached as PDF - see downloaded file."),"_blank");}
fillToolSelect();calcToolTotal();renderList();
</script></body></html>
