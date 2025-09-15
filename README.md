# monappart-
vitrine de présentation de bien immobilier à louer ou à vendre 
<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Mon Agence - Appartements</title>
<link rel="stylesheet" href="https://unpkg.com/swiper/swiper-bundle.min.css"/>
<style>
body{font-family:sans-serif;margin:0;padding:0} 
header{padding:12px;background:#004aad;color:#fff;text-align:center;font-size:24px;font-weight:700}
.card{border:1px solid #ddd;border-radius:6px;overflow:hidden;margin:12px;display:inline-block;width:300px;vertical-align:top}
.card img{width:100%;height:180px;object-fit:cover}
.btn{padding:6px 12px;background:#004aad;color:#fff;border:none;border-radius:4px;cursor:pointer}
.muted{color:#555;font-size:14px}
#modal{position:fixed;top:0;left:0;width:100%;height:100%;background:rgba(0,0,0,0.6);display:none;align-items:center;justify-content:center;z-index:1000}
#modalContent{background:#fff;padding:12px;max-width:900px;width:95%;border-radius:6px;overflow:auto;max-height:90%}
#closeModal{position:absolute;top:12px;right:12px;background:#004aad;color:#fff;border:none;padding:6px 12px;border-radius:4px;cursor:pointer}
</style>
</head>
<body>

<header>Mon Agence Immobilière</header>

<div style="padding:12px">
  <input type="text" id="qVille" placeholder="Ville"/>
  <select id="qType">
    <option value="">Type</option>
    <option value="location">Location</option>
    <option value="vente">Vente</option>
  </select>
  <input type="number" id="minPrice" placeholder="Min XOF"/>
  <input type="number" id="maxPrice" placeholder="Max XOF"/>
  <input type="number" id="qPieces" placeholder="Pièces"/>
  <button id="searchBtn" class="btn">Rechercher</button>
</div>

<div id="listings" style="display:flex;flex-wrap:wrap;justify-content:center"></div>

<div id="modal">
  <button id="closeModal">Fermer</button>
  <div id="modalContent"></div>
</div>

<script src="https://unpkg.com/swiper/swiper-bundle.min.js"></script>
<script>
const API = "https://ton-backend.onrender.com/api"; // <- à remplacer si domaine personnalisé

function fmt(n){return new Intl.NumberFormat('fr-FR').format(n)+' XOF'}

async function loadListings(){
  const res = await fetch(API+'/listings');
  const j = await res.json();
  const container = document.getElementById('listings'); 
  container.innerHTML='';
  j.forEach(p=>{
    const el = document.createElement('div'); 
    el.className='card';
    el.innerHTML = `
      <img src="${p.images && p.images.length ? p.images[0] : 'https://images.unsplash.com/photo-1560448204-e02f11c3d0e2?w=1200&q=60'}"/>
      <div style="padding:10px">
        <div style="font-weight:700">${p.title}</div>
        <div class="muted">${p.city} • ${p.rooms} pièces</div>
        <div style="margin-top:8px;font-weight:700">${fmt(p.price)}</div>
        <div style="margin-top:8px"><button class="btn" data-id="${p.id}">Voir</button></div>
      </div>`;
    container.appendChild(el);
  });
  document.querySelectorAll('.card .btn').forEach(b=>b.addEventListener('click',e=>openDetail(e.target.dataset.id)));
}

async function openDetail(id){
  const res = await fetch(API+`/listings/${id}`);
  const p = await res.json();
  const modal = document.getElementById('modal');
  const content = document.getElementById('modalContent');
  const slides = (p.images||[]).map(u=>`<div class="swiper-slide"><img src="${u}" style="width:100%;height:400px;object-fit:cover"/></div>`).join('') || `<div class="swiper-slide"><div style="height:400px;background:#eee;display:flex;align-items:center;justify-content:center">Pas d'image</div></div>`;
  content.innerHTML = `
    <div style="display:grid;grid-template-columns:1fr 360px;gap:12px">
      <div>
        <div class="swiper mySwiper">
          <div class="swiper-wrapper">${slides}</div>
          <div class="swiper-pagination"></div>
          <div class="swiper-button-prev"></div>
          <div class="swiper-button-next"></div>
        </div>
      </div>
      <div style="padding:12px">
        <h3>${p.title}</h3>
        <div class="muted">${p.city} • ${p.rooms} pièces • ${p.type || ''}</div>
        <div style="margin-top:10px;font-weight:700">${fmt(p.price)}</div>
        <p style="margin-top:12px">${p.description}</p>
        <div style="margin-top:12px" class="muted">Propriétaire: ${p.owner_email || '—'}</div>
      </div>
    </div>`;
  modal.style.display='flex';
  new Swiper('.mySwiper', {loop:false, pagination:{el:'.swiper-pagination'}, navigation:{nextEl:'.swiper-button-next', prevEl:'.swiper-button-prev'}});
}

document.getElementById('closeModal').addEventListener('click',()=>document.getElementById('modal').style.display='none');

document.getElementById('searchBtn').addEventListener('click', async ()=>{
  const ville = document.getElementById('qVille').value.trim();
  const type = document.getElementById('qType').value;
  const min = document.getElementById('minPrice').value;
  const max = document.getElementById('maxPrice').value;
  const rooms = document.getElementById('qPieces').value;
  const qs = new URLSearchParams(); 
  if(ville) qs.set('city',ville); 
  if(type) qs.set('type',type); 
  if(min) qs.set('min',min); 
  if(max) qs.set('max',max); 
  if(rooms) qs.set('rooms',rooms);
  const res = await fetch(API+'/listings?'+qs.toString());
  const j = await res.json(); 
  document.getElementById('listings').innerHTML='';
  j.forEach(p=>{
    const el = document.createElement('div'); 
    el.className='card';
    el.innerHTML = `<img src="${p.images && p.images.length ? p.images[0] : ''}"/><div><strong>${p.title}</strong></div>`;
    document.getElementById('listings').appendChild(el);
  });
});

loadListings();
</script>
</body>
</html>
<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Mon Agence - Dashboard</title>
<link rel="stylesheet" href="https://unpkg.com/swiper/swiper-bundle.min.css"/>
<style>
body{font-family:sans-serif;margin:0;padding:0}
header{padding:12px;background:#004aad;color:#fff;text-align:center;font-size:24px;font-weight:700}
input,select,textarea{padding:6px;margin:6px 0;width:100%;box-sizing:border-box}
.btn{padding:6px 12px;background:#004aad;color:#fff;border:none;border-radius:4px;cursor:pointer}
.card{border:1px solid #ddd;border-radius:6px;overflow:hidden;margin:12px;padding:12px}
</style>
</head>
<body>

<header>Dashboard Utilisateur</header>

<div style="padding:12px;max-width:600px;margin:auto">
  <h3>Poster une annonce</h3>
  <input type="text" id="title" placeholder="Titre"/>
  <input type="text" id="city" placeholder="Ville"/>
  <input type="number" id="rooms" placeholder="Nombre de pièces"/>
  <select id="type">
    <option value="location">Location</option>
    <option value="vente">Vente</option>
  </select>
  <input type="number" id="price" placeholder="Prix XOF"/>
  <textarea id="description" placeholder="Description"></textarea>
  <input type="file" id="images" multiple/>
  <button id="postBtn" class="btn">Poster & Payer</button>
</div>

<div id="myListings" style="padding:12px;max-width:600px;margin:auto"></div>

<script>
const API = "https://ton-backend.onrender.com/api"; // <- à remplacer si domaine personnalisé

let token = localStorage.getItem('token') || '';

async function loadMyListings(){
  if(!token) return;
  const res = await fetch(API+'/my/listings',{headers:{Authorization:'Bearer '+token}});
  const j = await res.json();
  const container = document.getElementById('myListings');
  container.innerHTML='<h3>Mes annonces</h3>';
  j.forEach(p=>{
    const el = document.createElement('div');
    el.className='card';
    el.innerHTML=`<strong>${p.title}</strong> - ${p.city} - ${p.rooms} pièces - ${p.price} XOF - ${p.status}`;
    container.appendChild(el);
  });
}

document.getElementById('postBtn').addEventListener('click', async ()=>{
  if(!token){alert('Veuillez vous connecter');return;}
  const formData = new FormData();
  formData.append('title',document.getElementById('title').value);
  formData.append('city',document.getElementById('city').value);
  formData.append('rooms',document.getElementById('rooms').value);
  formData.append('type',document.getElementById('type').value);
  formData.append('price',document.getElementById('price').value);
  formData.append('description',document.getElementById('description').value);
  const imgs = document.getElementById('images').files;
  for(let i=0;i<imgs.length;i++) formData.append('images',imgs[i]);
  const res = await fetch(API+'/listings/create-checkout',{method:'POST',body:formData,headers:{Authorization:'Bearer '+token}});
  const j = await res.json();
  if(j.url) window.location.href=j.url;
});

loadMyListings();
</script>
</body>
</html>
<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Mon Agence - Admin</title>
<style>
body{font-family:sans-serif;margin:0;padding:0}
header{padding:12px;background:#004aad;color:#fff;text-align:center;font-size:24px;font-weight:700}
.card{border:1px solid #ddd;border-radius:6px;overflow:hidden;margin:12px;padding:12px}
.btn{padding:6px 12px;background:#004aad;color:#fff;border:none;border-radius:4px;cursor:pointer;margin-right:6px}
</style>
</head>
<body>

<header>Admin Panel</header>
<div id="listings" style="padding:12px;max-width:800px;margin:auto"></div>

<script>
const API = "https://ton-backend.onrender.com/api"; // <- à remplacer si domaine personnalisé
const token = localStorage.getItem('token') || '';

async function loadAdminListings(){
  const res = await fetch(API+'/admin/listings',{headers:{Authorization:'Bearer '+token}});
  const j = await res.json();
  const container = document.getElementById('listings');
  container.innerHTML='';
  j.forEach(p=>{
    const el = document.createElement('div');
    el.className='card';
    el.innerHTML=`<strong>${p.title}</strong> - ${p.city} - ${p.rooms} pièces - ${p.price} XOF - ${p.status}
      <div style="margin-top:6px">
        <button class="btn" data-id="${p.id}" data-action="approve">Approuver</button>
        <button class="btn" data-id="${p.id}" data-action="reject">Rejeter</button>
      </div>`;
    container.appendChild(el);
  });

  document.querySelectorAll('.card .btn').forEach(b=>{
    b.addEventListener('click',async e=>{
      const id = e.target.dataset.id;
      const action = e.target.dataset.action;
      await fetch(API+'/admin/listings/'+id+'/'+action,{method:'POST',headers:{Authorization:'Bearer '+token}});
      loadAdminListings();
    });
  });
}

loadAdminListings();
</script>
</body>
</html>
