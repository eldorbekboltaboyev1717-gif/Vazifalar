# Vazifalar
<!DOCTYPE html>
<html lang="uz">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Vazifalar Ro‘yxati</title>
<style>
body { margin:0; font-family:Arial,sans-serif; background:#6a11cb; background: linear-gradient(135deg,#6a11cb,#2575fc); display:flex; flex-direction:column; align-items:center; justify-content:center; min-height:100vh; color:#fff; padding:20px; }
h1{font-size:2em;margin-bottom:20px;}
.todo-container{background: rgba(255,255,255,0.1); padding:20px; border-radius:12px; width:100%; max-width:400px;}
input[type="text"]{width:70%; padding:10px; border-radius:8px; border:none; outline:none; margin-right:5px;}
button{padding:10px 14px; border:none; border-radius:8px; cursor:pointer; background:#ff6a00; color:#fff; font-weight:bold; transition:0.3s;}
button:hover{background:#ff9c33;}
ul{list-style:none;padding:0;margin-top:15px;}
li{background: rgba(255,255,255,0.1); margin-bottom:10px; padding:10px; border-radius:8px; display:flex; justify-content:space-between; align-items:center;}
li.done{text-decoration:line-through; opacity:0.6;}
li button{background:#ff4b2b;}
li button:hover{background:#ff6a00;}
</style>
</head>
<body>
<h1>Vazifalar Ro‘yxati</h1>
<div class="todo-container">
<div>
<input type="text" id="taskInput" placeholder="Yangi vazifa kiriting...">
<button id="addBtn">Qo‘shish</button>
</div>
<ul id="taskList"></ul>
</div>

<script>
// LocalStorage bilan saqlash
const input=document.getElementById('taskInput');
const addBtn=document.getElementById('addBtn');
const taskList=document.getElementById('taskList');

function saveTasks(){
  const tasks=[];
  taskList.querySelectorAll('li').forEach(li=>{
    tasks.push({text:li.firstChild.textContent, done:li.classList.contains('done')});
  });
  localStorage.setItem('tasks',JSON.stringify(tasks));
}

function loadTasks(){
  const tasks=JSON.parse(localStorage.getItem('tasks')||'[]');
  tasks.forEach(t=>{
    addTask(t.text,t.done);
  });
}

function addTask(val,done=false){
  const li=document.createElement('li');
  li.textContent=val;
  if(done) li.classList.add('done');

  const doneBtn=document.createElement('button');
  doneBtn.textContent='Bajarildi';
  doneBtn.onclick=()=>{li.classList.toggle('done'); saveTasks();};

  const delBtn=document.createElement('button');
  delBtn.textContent='O‘chirish';
  delBtn.onclick=()=>{li.remove(); saveTasks();};

  li.appendChild(doneBtn);
  li.appendChild(delBtn);
  taskList.appendChild(li);
  saveTasks();
}

addBtn.addEventListener('click',()=>{const val=input.value.trim(); if(val){addTask(val); input.value='';}});
input.addEventListener('keypress',e=>{if(e.key==='Enter'){const val=input.value.trim(); if(val){addTask(val); input.value='';}}});

loadTasks();
</script>
</body>
</html>
