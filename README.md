
<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>김동건 | Portfolio</title>
<style>
*{box-sizing:border-box}
body{
 margin:0;
 font-family:Arial,sans-serif;
 background:#0d1117;
 color:white;
}
header{
 padding:25px 10%;
 display:flex;
 justify-content:space-between;
 border-bottom:1px solid #30363d;
}
header a{color:#58a6ff;text-decoration:none}
main{max-width:850px;margin:70px auto;padding:20px}
.profile{text-align:center}
.profile img{
 width:130px;height:130px;
 border-radius:50%;
 border:3px solid #58a6ff;
}
h1{font-size:38px;margin-bottom:10px}
.sub{color:#8b949e}
.card{
 background:#161b22;
 border:1px solid #30363d;
 border-radius:12px;
 padding:25px;
 margin-top:25px;
}
h2{color:#58a6ff}
.info{line-height:2}
.repo{
 padding:15px;
 margin-top:12px;
 border:1px solid #30363d;
 border-radius:8px;
}
.repo a{color:#58a6ff;text-decoration:none}
footer{text-align:center;padding:40px;color:#8b949e}
button{
 background:#238636;color:white;
 border:0;padding:12px 22px;
 border-radius:7px;cursor:pointer;
}
</style>
</head>
<body>

<header>
<strong>DK PORTFOLIO</strong>
<a href="https://github.com/gim798446" target="_blank">
GitHub ↗
</a>
</header>

<main>

<section class="profile">
<img id="avatar" src="https://github.com/gim798446.png">
<h1>안녕하세요! 김동건입니다.</h1>
<p class="sub">AI.SW 대학 | 202678076</p>
<p>끊임없이 배우고 성장하는 개발자입니다.</p>
<a href="https://github.com/gim798446">
<button>GitHub 방문하기</button>
</a>
</section>

<section class="card">
<h2>ABOUT ME</h2>
<div class="info">
이름 : 김동건<br>
학번 : 202678076<br>
소속 : AI.SW 대학<br>
GitHub : gim798446
</div>
</section>

<section class="card">
<h2>GITHUB PROFILE</h2>
<p id="bio">GitHub 정보를 불러오는 중...</p>
<div class="info" id="stats"></div>
</section>

<section class="card">
<h2>MY PROJECTS</h2>
<div id="repos">프로젝트를 불러오는 중...</div>
</section>

<section class="card">
<h2>MY GOAL</h2>
<p>
새로운 기술을 배우고 다양한 프로젝트를 경험하며
나만의 역량을 키워 나가는 것이 목표입니다.
</p>
</section>

</main>

<footer>
© 2026 KIM DONG GEON. All Rights Reserved.
</footer>

<script>
async function loadGitHub(){
 try{
  const user = await fetch(
   "https://api.github.com/users/gim798446"
  ).then(r=>r.json());

  document.getElementById("avatar").src=user.avatar_url;
  document.getElementById("bio").textContent=
   user.bio || "GitHub에서 개발 활동을 이어가고 있습니다.";

  document.getElementById("stats").innerHTML=
   "공개 저장소 : "+user.public_repos+
   "<br>팔로워 : "+user.followers+
   "<br>팔로잉 : "+user.following;

  const repos=await fetch(
   "https://api.github.com/users/gim798446/repos?sort=updated&per_page=10"
  ).then(r=>r.json());

  document.getElementById("repos").innerHTML=
   repos.map(repo=>`
    <div class="repo">
     <strong>${repo.name}</strong>
     <p>${repo.description || "프로젝트 설명이 없습니다."}</p>
     <a href="${repo.html_url}" target="_blank">
      프로젝트 보기 ↗
     </a>
    </div>
   `).join("");

 }catch(e){
  document.getElementById("bio").textContent=
   "GitHub 정보를 불러오지 못했습니다.";
 }
}
loadGitHub();
</script>

</body>
</html>
