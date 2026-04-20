
<style>
@import url('https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;600;700&family=DM+Sans:wght@300;400;500&display=swap');

* { margin: 0; padding: 0; box-sizing: border-box; }

:root {
  --gold: #C9A96E;
  --gold-light: #E8D5B0;
  --dark: #1A1612;
  --cream: #F9F5EE;
  --text: #2C2416;
  --muted: #8B7355;
}

body { font-family: 'DM Sans', sans-serif; background: var(--cream); color: var(--text); }

.nav {
  display: flex; align-items: center; justify-content: space-between;
  padding: 1.2rem 2rem;
  background: var(--dark);
  position: sticky; top: 0; z-index: 100;
  border-bottom: 1px solid rgba(201,169,110,0.3);
}
.nav-logo { font-family: 'Playfair Display', serif; color: var(--gold); font-size: 1.3rem; letter-spacing: 2px; }
.nav-links { display: flex; gap: 1.5rem; }
.nav-links a {
  color: rgba(255,255,255,0.7); font-size: 0.8rem; letter-spacing: 1.5px;
  text-transform: uppercase; cursor: pointer; text-decoration: none;
  transition: color 0.2s;
}
.nav-links a:hover { color: var(--gold); }
.nav-cta {
  background: var(--gold); color: var(--dark); border: none; padding: 0.5rem 1.2rem;
  font-family: 'DM Sans', sans-serif; font-size: 0.75rem; letter-spacing: 1px;
  text-transform: uppercase; cursor: pointer; border-radius: 2px; font-weight: 500;
}

.section { display: none; }
.section.active { display: block; }

/* HERO */
.hero {
  height: 520px; position: relative; overflow: hidden;
  background: var(--dark); display: flex; align-items: center; justify-content: center;
  flex-direction: column; text-align: center;
}
.hero-bg {
  position: absolute; inset: 0;
  background: 
    radial-gradient(ellipse at 30% 50%, rgba(201,169,110,0.08) 0%, transparent 60%),
    radial-gradient(ellipse at 70% 30%, rgba(201,169,110,0.05) 0%, transparent 50%);
}
.hero-pattern {
  position: absolute; inset: 0; opacity: 0.04;
  background-image: repeating-linear-gradient(45deg, var(--gold) 0px, var(--gold) 1px, transparent 1px, transparent 40px);
}
.hero-content { position: relative; z-index: 2; }
.hero-tag { color: var(--gold); font-size: 0.7rem; letter-spacing: 4px; text-transform: uppercase; margin-bottom: 1rem; }
.hero h1 { font-family: 'Playfair Display', serif; font-size: 3.5rem; color: #fff; line-height: 1.1; margin-bottom: 1rem; }
.hero h1 span { color: var(--gold); font-style: italic; }
.hero p { color: rgba(255,255,255,0.5); font-size: 0.95rem; margin-bottom: 2rem; letter-spacing: 0.5px; }
.hero-btns { display: flex; gap: 1rem; justify-content: center; }
.btn-primary {
  background: var(--gold); color: var(--dark); padding: 0.8rem 2rem;
  font-size: 0.8rem; letter-spacing: 1.5px; text-transform: uppercase;
  border: none; cursor: pointer; font-family: 'DM Sans', sans-serif; font-weight: 500;
  border-radius: 2px;
}
.btn-outline {
  background: transparent; color: #fff; padding: 0.8rem 2rem;
  font-size: 0.8rem; letter-spacing: 1.5px; text-transform: uppercase;
  border: 1px solid rgba(255,255,255,0.3); cursor: pointer; font-family: 'DM Sans', sans-serif;
  border-radius: 2px;
}

/* GALLERY */
.gallery-section { padding: 3rem 2rem; }
.section-header { text-align: center; margin-bottom: 2.5rem; }
.section-header h2 { font-family: 'Playfair Display', serif; font-size: 2rem; color: var(--text); margin-bottom: 0.5rem; }
.section-header p { color: var(--muted); font-size: 0.9rem; }
.divider { width: 40px; height: 2px; background: var(--gold); margin: 0.8rem auto; }

.gallery-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  grid-template-rows: 180px 180px;
  gap: 10px;
  max-width: 720px; margin: 0 auto;
}
.gallery-item {
  border-radius: 4px; overflow: hidden; position: relative;
  cursor: pointer;
}
.gallery-item:first-child { grid-column: 1; grid-row: 1 / 3; }
.gallery-item:nth-child(2) { grid-column: 2; grid-row: 1; }
.gallery-item:nth-child(3) { grid-column: 3; grid-row: 1; }
.gallery-item:nth-child(4) { grid-column: 2 / 4; grid-row: 2; }

.g-img {
  width: 100%; height: 100%;
  display: flex; align-items: center; justify-content: center;
  font-size: 3rem; position: relative;
  transition: transform 0.3s;
}
.gallery-item:hover .g-img { transform: scale(1.05); }
.g1 { background: linear-gradient(135deg, #3D2B1F, #6B4226); }
.g2 { background: linear-gradient(135deg, #1A2C1A, #2D5016); }
.g3 { background: linear-gradient(135deg, #2C1A2C, #4A2040); }
.g4 { background: linear-gradient(135deg, #2C2416, #5C4820); }
.g-label {
  position: absolute; bottom: 0; left: 0; right: 0;
  background: linear-gradient(transparent, rgba(0,0,0,0.7));
  color: #fff; font-size: 0.75rem; padding: 0.8rem 0.6rem 0.5rem;
  letter-spacing: 1px; text-transform: uppercase;
}

/* MENU */
.menu-section { padding: 3rem 2rem; background: var(--dark); }
.menu-section .section-header h2 { color: #fff; }
.menu-section .section-header p { color: rgba(255,255,255,0.4); }
.menu-cats { display: flex; gap: 0.5rem; justify-content: center; margin-bottom: 2rem; flex-wrap: wrap; }
.menu-cat-btn {
  padding: 0.4rem 1rem; font-size: 0.75rem; letter-spacing: 1px;
  text-transform: uppercase; border: 1px solid rgba(201,169,110,0.3);
  background: transparent; color: rgba(255,255,255,0.5); cursor: pointer;
  border-radius: 2px; transition: all 0.2s; font-family: 'DM Sans', sans-serif;
}
.menu-cat-btn.active, .menu-cat-btn:hover {
  background: var(--gold); color: var(--dark); border-color: var(--gold);
}

.menu-items { max-width: 680px; margin: 0 auto; display: flex; flex-direction: column; gap: 0; }
.menu-item {
  display: flex; align-items: flex-start; justify-content: space-between;
  padding: 1.2rem 0;
  border-bottom: 1px solid rgba(201,169,110,0.1);
}
.menu-item:last-child { border-bottom: none; }
.menu-item-info { flex: 1; }
.menu-item-name { font-family: 'Playfair Display', serif; color: #fff; font-size: 1rem; margin-bottom: 0.3rem; }
.menu-item-desc { color: rgba(255,255,255,0.4); font-size: 0.8rem; line-height: 1.5; }
.menu-item-badges { display: flex; gap: 0.4rem; margin-top: 0.5rem; }
.badge {
  font-size: 0.62rem; padding: 2px 8px; border-radius: 20px; letter-spacing: 0.5px;
  text-transform: uppercase;
}
.badge-v { background: rgba(45,80,22,0.4); color: #7BC950; }
.badge-s { background: rgba(180,40,40,0.3); color: #FF7070; }
.badge-h { background: rgba(180,120,0,0.3); color: #FFB830; }
.menu-price { font-family: 'Playfair Display', serif; color: var(--gold); font-size: 1rem; margin-left: 1.5rem; white-space: nowrap; }

/* LOCATION */
.location-section { padding: 3rem 2rem; }
.location-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 2rem; max-width: 720px; margin: 0 auto; align-items: start; }
.map-placeholder {
  border-radius: 8px; overflow: hidden; border: 1px solid rgba(201,169,110,0.2);
  position: relative; height: 280px;
  background: #e8e0d0;
  display: flex; align-items: center; justify-content: center; flex-direction: column;
}
.map-inner { text-align: center; }
.map-pin { font-size: 2.5rem; margin-bottom: 0.5rem; }
.map-label { font-size: 0.8rem; color: var(--muted); }
.map-streets {
  position: absolute; inset: 0; opacity: 0.3;
  background-image: 
    repeating-linear-gradient(0deg, #b8a880 0px, #b8a880 1px, transparent 1px, transparent 60px),
    repeating-linear-gradient(90deg, #b8a880 0px, #b8a880 1px, transparent 1px, transparent 80px);
}
.loc-info h3 { font-family: 'Playfair Display', serif; font-size: 1.3rem; margin-bottom: 1.2rem; }
.loc-item { display: flex; gap: 0.8rem; margin-bottom: 1rem; align-items: flex-start; }
.loc-icon { font-size: 1rem; margin-top: 2px; flex-shrink: 0; }
.loc-item strong { display: block; font-size: 0.75rem; text-transform: uppercase; letter-spacing: 1px; color: var(--gold); margin-bottom: 0.2rem; }
.loc-item p { font-size: 0.85rem; color: var(--muted); line-height: 1.5; }
.directions-btn {
  margin-top: 1.5rem; background: var(--gold); color: var(--dark); border: none;
  padding: 0.7rem 1.5rem; font-size: 0.75rem; letter-spacing: 1px;
  text-transform: uppercase; cursor: pointer; border-radius: 2px; font-weight: 500;
  font-family: 'DM Sans', sans-serif;
}

/* RESERVATION */
.reservation-section { padding: 3rem 2rem; background: var(--dark); }
.reservation-section .section-header h2 { color: #fff; }
.reservation-section .section-header p { color: rgba(255,255,255,0.4); }
.res-form { max-width: 560px; margin: 0 auto; }
.form-row { display: grid; grid-template-columns: 1fr 1fr; gap: 1rem; margin-bottom: 1rem; }
.form-group { display: flex; flex-direction: column; gap: 0.4rem; }
.form-group label { font-size: 0.7rem; text-transform: uppercase; letter-spacing: 1.5px; color: var(--gold); }
.form-group input, .form-group select, .form-group textarea {
  background: rgba(255,255,255,0.05);
  border: 1px solid rgba(201,169,110,0.2);
  color: #fff; padding: 0.7rem 0.9rem;
  font-family: 'DM Sans', sans-serif; font-size: 0.9rem;
  border-radius: 2px; outline: none;
  transition: border-color 0.2s;
}
.form-group input:focus, .form-group select:focus, .form-group textarea:focus {
  border-color: var(--gold);
}
.form-group select option { background: #2C2416; }
.form-group textarea { resize: vertical; min-height: 80px; }
.guests-selector { display: flex; gap: 0.5rem; flex-wrap: wrap; }
.guest-btn {
  width: 44px; height: 44px; border-radius: 50%;
  border: 1px solid rgba(201,169,110,0.25);
  background: transparent; color: rgba(255,255,255,0.5);
  font-size: 0.85rem; cursor: pointer; transition: all 0.2s;
  font-family: 'DM Sans', sans-serif;
}
.guest-btn:hover, .guest-btn.selected {
  background: var(--gold); color: var(--dark); border-color: var(--gold); font-weight: 500;
}
.guest-btn.plus {
  border-style: dashed; font-size: 1.2rem; color: rgba(201,169,110,0.5);
}
.submit-btn {
  width: 100%; background: var(--gold); color: var(--dark);
  border: none; padding: 1rem; font-size: 0.85rem; letter-spacing: 2px;
  text-transform: uppercase; cursor: pointer; font-family: 'DM Sans', sans-serif;
  font-weight: 500; border-radius: 2px; margin-top: 1.5rem;
  transition: opacity 0.2s;
}
.submit-btn:hover { opacity: 0.9; }

.success-msg {
  display: none; text-align: center; padding: 2rem;
  background: rgba(201,169,110,0.1); border: 1px solid rgba(201,169,110,0.3);
  border-radius: 4px; color: #fff; margin-top: 1rem;
}
.success-msg h3 { font-family: 'Playfair Display', serif; color: var(--gold); font-size: 1.3rem; margin-bottom: 0.5rem; }
.success-msg p { color: rgba(255,255,255,0.6); font-size: 0.85rem; }
</style>

<nav class="nav">
  <div class="nav-logo">LA MAISON</div>
  <div class="nav-links">
    <a onclick="showSection('home')">Accueil</a>
    <a onclick="showSection('gallery')">Photos</a>
    <a onclick="showSection('menu')">Menu</a>
    <a onclick="showSection('location')">Localisation</a>
  </div>
  <button class="nav-cta" onclick="showSection('reservation')">Réserver</button>
</nav>

<div id="home" class="section active">
  <div class="hero">
    <div class="hero-bg"></div>
    <div class="hero-pattern"></div>
    <div class="hero-content">
      <p class="hero-tag">Fine Dining · Casablanca</p>
      <h1>Une <span>expérience</span><br>gastronomique</h1>
      <p>Cuisine française raffinée au cœur de Casablanca</p>
      <div class="hero-btns">
        <button class="btn-primary" onclick="showSection('reservation')">Réserver une table</button>
        <button class="btn-outline" onclick="showSection('menu')">Voir le menu</button>
      </div>
    </div>
  </div>

  <div style="background: var(--dark); padding: 2rem; display: flex; justify-content: center; gap: 4rem; flex-wrap: wrap;">
    <div style="text-align:center;">
      <div style="font-family:'Playfair Display',serif; font-size:2rem; color:var(--gold);">12</div>
      <div style="font-size:0.7rem; color:rgba(255,255,255,0.4); letter-spacing:2px; text-transform:uppercase; margin-top:4px;">Ans d'expérience</div>
    </div>
    <div style="text-align:center;">
      <div style="font-family:'Playfair Display',serif; font-size:2rem; color:var(--gold);">★ 4.9</div>
      <div style="font-size:0.7rem; color:rgba(255,255,255,0.4); letter-spacing:2px; text-transform:uppercase; margin-top:4px;">Note moyenne</div>
    </div>
    <div style="text-align:center;">
      <div style="font-family:'Playfair Display',serif; font-size:2rem; color:var(--gold);">2K+</div>
      <div style="font-size:0.7rem; color:rgba(255,255,255,0.4); letter-spacing:2px; text-transform:uppercase; margin-top:4px;">Clients satisfaits</div>
    </div>
    <div style="text-align:center;">
      <div style="font-family:'Playfair Display',serif; font-size:2rem; color:var(--gold);">Chef</div>
      <div style="font-size:0.7rem; color:rgba(255,255,255,0.4); letter-spacing:2px; text-transform:uppercase; margin-top:4px;">Étoilé Michelin</div>
    </div>
  </div>

  <div style="padding: 3rem 2rem; text-align:center; max-width:600px; margin:0 auto;">
    <p style="font-size:0.7rem; color:var(--gold); letter-spacing:3px; text-transform:uppercase; margin-bottom:1rem;">Notre histoire</p>
    <h2 style="font-family:'Playfair Display',serif; font-size:1.8rem; margin-bottom:1rem; line-height:1.3;">L'art culinaire au service de l'émotion</h2>
    <p style="color:var(--muted); font-size:0.9rem; line-height:1.8;">Fondé en 2012, La Maison est un restaurant gastronomique qui allie la tradition française aux saveurs du Maroc. Chaque plat est une création unique, préparée avec des produits frais et locaux.</p>
    <div style="display:flex; gap:1rem; justify-content:center; margin-top:2rem;">
      <button class="btn-primary" onclick="showSection('gallery')">Voir les photos</button>
    </div>
  </div>
</div>

<div id="gallery" class="section">
  <div class="gallery-section">
    <div class="section-header">
      <p style="font-size:0.7rem; color:var(--gold); letter-spacing:3px; text-transform:uppercase; margin-bottom:0.5rem;">Notre espace</p>
      <h2>La galerie</h2>
      <div class="divider"></div>
      <p>Découvrez l'ambiance et les créations de notre chef</p>
    </div>
    <div class="gallery-grid">
      <div class="gallery-item">
        <div class="g-img g1" style="height:100%;">
          <span>🍷</span>
          <div class="g-label">La salle principale</div>
        </div>
      </div>
      <div class="gallery-item">
        <div class="g-img g2">
          <span>🥗</span>
          <div class="g-label">Entrées fraîches</div>
        </div>
      </div>
      <div class="gallery-item">
        <div class="g-img g3">
          <span>🎂</span>
          <div class="g-label">Desserts maison</div>
        </div>
      </div>
      <div class="gallery-item" style="height:180px;">
        <div class="g-img g4" style="height:100%;">
          <span>🍽️</span>
          <div class="g-label">Plats signatures du chef</div>
        </div>
      </div>
    </div>
  </div>
</div>

<div id="menu" class="section">
  <div class="menu-section">
    <div class="section-header">
      <p style="font-size:0.7rem; color:var(--gold); letter-spacing:3px; text-transform:uppercase; margin-bottom:0.5rem;">Gastronomie</p>
      <h2>Notre menu</h2>
      <div class="divider"></div>
      <p>Des saveurs authentiques, des produits de saison</p>
    </div>
    <div class="menu-cats">
      <button class="menu-cat-btn active" onclick="filterMenu('all', this)">Tout</button>
      <button class="menu-cat-btn" onclick="filterMenu('entree', this)">Entrées</button>
      <button class="menu-cat-btn" onclick="filterMenu('plat', this)">Plats</button>
      <button class="menu-cat-btn" onclick="filterMenu('dessert', this)">Desserts</button>
      <button class="menu-cat-btn" onclick="filterMenu('boisson', this)">Boissons</button>
    </div>
    <div class="menu-items" id="menu-items">
    </div>
  </div>
</div>

<div id="location" class="section">
  <div class="location-section">
    <div class="section-header">
      <p style="font-size:0.7rem; color:var(--gold); letter-spacing:3px; text-transform:uppercase; margin-bottom:0.5rem;">Nous trouver</p>
      <h2>Localisation</h2>
      <div class="divider"></div>
      <p>Nous sommes au cœur de Casablanca</p>
    </div>
    <div class="location-grid">
      <div class="map-placeholder">
        <div class="map-streets"></div>
        <div class="map-inner">
          <div class="map-pin">📍</div>
          <div style="background:var(--gold);color:var(--dark);font-size:0.75rem;padding:4px 12px;border-radius:2px;font-weight:500;">La Maison</div>
          <div class="map-label" style="margin-top:0.5rem;">Boulevard de la Corniche</div>
        </div>
      </div>
      <div class="loc-info">
        <h3>Venez nous rendre visite</h3>
        <div class="loc-item">
          <div class="loc-icon">📍</div>
          <div>
            <strong>Adresse</strong>
            <p>45 Boulevard de la Corniche<br>Ain Diab, Casablanca 20000</p>
          </div>
        </div>
        <div class="loc-item">
          <div class="loc-icon">🕐</div>
          <div>
            <strong>Horaires</strong>
            <p>Lun – Ven : 12h00 – 23h00<br>Sam – Dim : 11h00 – 00h00</p>
          </div>
        </div>
        <div class="loc-item">
          <div class="loc-icon">📞</div>
          <div>
            <strong>Contact</strong>
            <p>+212 522 123 456<br>contact@lamaison.ma</p>
          </div>
        </div>
        <div class="loc-item">
          <div class="loc-icon">🚗</div>
          <div>
            <strong>Parking</strong>
            <p>Parking privé gratuit<br>Valet disponible le soir</p>
          </div>
        </div>
        <button class="directions-btn" onclick="alert('Itinéraire vers La Maison ouvert dans Maps!')">Obtenir l'itinéraire →</button>
      </div>
    </div>
  </div>
</div>

<div id="reservation" class="section">
  <div class="reservation-section">
    <div class="section-header">
      <p style="font-size:0.7rem; color:var(--gold); letter-spacing:3px; text-transform:uppercase; margin-bottom:0.5rem;">Réservation</p>
      <h2>Réserver une table</h2>
      <div class="divider"></div>
      <p>Nous vous confirmons votre réservation par email ou SMS</p>
    </div>
    <div class="res-form">
      <div class="form-row">
        <div class="form-group">
          <label>Prénom</label>
          <input type="text" placeholder="Mohammed" id="f-prenom">
        </div>
        <div class="form-group">
          <label>Nom</label>
          <input type="text" placeholder="Alami" id="f-nom">
        </div>
      </div>
      <div class="form-row">
        <div class="form-group">
          <label>Téléphone</label>
          <input type="tel" placeholder="+212 6XX XXX XXX" id="f-tel">
        </div>
        <div class="form-group">
          <label>Email</label>
          <input type="email" placeholder="email@exemple.com" id="f-email">
        </div>
      </div>
      <div class="form-row">
        <div class="form-group">
          <label>Date</label>
          <input type="date" id="f-date">
        </div>
        <div class="form-group">
          <label>Heure</label>
          <select id="f-heure">
            <option value="">Choisir...</option>
            <option>12:00</option><option>12:30</option><option>13:00</option>
            <option>13:30</option><option>19:00</option><option>19:30</option>
            <option>20:00</option><option>20:30</option><option>21:00</option>
            <option>21:30</option>
          </select>
        </div>
      </div>
      <div class="form-group" style="margin-bottom:1rem;">
        <label>Nombre de personnes</label>
        <div class="guests-selector" id="guests-selector">
          <button class="guest-btn selected" onclick="selectGuests(this, 1)">1</button>
          <button class="guest-btn" onclick="selectGuests(this, 2)">2</button>
          <button class="guest-btn" onclick="selectGuests(this, 3)">3</button>
          <button class="guest-btn" onclick="selectGuests(this, 4)">4</button>
          <button class="guest-btn" onclick="selectGuests(this, 5)">5</button>
          <button class="guest-btn" onclick="selectGuests(this, 6)">6</button>
          <button class="guest-btn" onclick="selectGuests(this, 8)">8</button>
          <button class="guest-btn plus" onclick="selectGuests(this, 10)">+</button>
        </div>
      </div>
      <div class="form-group" style="margin-bottom:1rem;">
        <label>Occasion spéciale</label>
        <select id="f-occasion">
          <option value="">Aucune</option>
          <option>Anniversaire</option>
          <option>Fiançailles</option>
          <option>Dîner romantique</option>
          <option>Repas d'affaires</option>
          <option>Fête de famille</option>
        </select>
      </div>
      <div class="form-group">
        <label>Demandes spéciales</label>
        <textarea id="f-notes" placeholder="Allergies, préférences alimentaires, disposition de table..."></textarea>
      </div>
      <button class="submit-btn" onclick="submitReservation()">Confirmer la réservation</button>
      <div class="success-msg" id="success-msg">
        <div style="font-size:2rem;margin-bottom:0.5rem;">✓</div>
        <h3>Réservation confirmée !</h3>
        <p id="success-details"></p>
      </div>
    </div>
  </div>
</div>

<script>
const menuData = [
  { cat: 'entree', name: 'Carpaccio de Saint-Jacques', desc: 'Coquilles Saint-Jacques, huile de truffe, citron confit, herbes fraîches', price: '180 MAD', badges: ['h'] },
  { cat: 'entree', name: 'Velouté de homard', desc: 'Bisque de homard, crème fraîche, cerfeuil, caviar de hareng', price: '150 MAD', badges: ['h'] },
  { cat: 'entree', name: 'Salade de chèvre chaud', desc: 'Mesclun, fromage de chèvre grillé, miel d\'acacia, noix de Grenoble', price: '110 MAD', badges: ['v'] },
  { cat: 'plat', name: 'Filet de bœuf Rossini', desc: 'Bœuf Black Angus 250g, foie gras poêlé, sauce Périgueux, gratin dauphinois', price: '380 MAD', badges: ['h'] },
  { cat: 'plat', name: 'Loup de mer en croûte de sel', desc: 'Poisson entier, herbes de Méditerranée, légumes de saison, beurre blanc', price: '320 MAD', badges: [] },
  { cat: 'plat', name: 'Risotto aux cèpes et truffe', desc: 'Riz Arborio, cèpes sauvages, parmesan 24 mois, huile de truffe noire', price: '220 MAD', badges: ['v'] },
  { cat: 'plat', name: 'Agneau de lait rôti', desc: 'Carré d\'agneau de lait, jus de viande au thym, écrasé de pommes de terre', price: '290 MAD', badges: ['s'] },
  { cat: 'dessert', name: 'Soufflé au Grand Marnier', desc: 'Soufflé chaud à la liqueur d\'orange, glace à la vanille Bourbon', price: '120 MAD', badges: ['v'] },
  { cat: 'dessert', name: 'Crème brûlée à la rose', desc: 'Crème brûlée infusée à l\'eau de rose, pétales cristallisés', price: '95 MAD', badges: ['v'] },
  { cat: 'dessert', name: 'Tarte Tatin revisitée', desc: 'Pommes caramélisées, pâte feuilletée, glace à la fleur de sel', price: '110 MAD', badges: ['v'] },
  { cat: 'boisson', name: 'Cocktails signatures', desc: 'Création du bar : Rose du Désert, Mint Royal, Casa Sour...', price: '90 MAD', badges: [] },
  { cat: 'boisson', name: 'Sélection de vins', desc: 'Cave de 200 références, conseil du sommelier disponible', price: 'Sur devis', badges: [] },
  { cat: 'boisson', name: 'Jus fraîchement pressés', desc: 'Orange, grenade, mangue, mélanges maison sans sucre ajouté', price: '60 MAD', badges: ['v'] },
];

function renderMenu(filter) {
  const container = document.getElementById('menu-items');
  const items = filter === 'all' ? menuData : menuData.filter(i => i.cat === filter);
  container.innerHTML = items.map(item => `
    <div class="menu-item">
      <div class="menu-item-info">
        <div class="menu-item-name">${item.name}</div>
        <div class="menu-item-desc">${item.desc}</div>
        <div class="menu-item-badges">
          ${item.badges.includes('v') ? '<span class="badge badge-v">Végétarien</span>' : ''}
          ${item.badges.includes('s') ? '<span class="badge badge-s">Épicé</span>' : ''}
          ${item.badges.includes('h') ? '<span class="badge badge-h">Chef recommande</span>' : ''}
        </div>
      </div>
      <div class="menu-price">${item.price}</div>
    </div>
  `).join('');
}

function filterMenu(cat, btn) {
  document.querySelectorAll('.menu-cat-btn').forEach(b => b.classList.remove('active'));
  btn.classList.add('active');
  renderMenu(cat);
}

function showSection(id) {
  document.querySelectorAll('.section').forEach(s => s.classList.remove('active'));
  document.getElementById(id).classList.add('active');
  window.scrollTo(0, 0);
}

let selectedGuests = 1;
function selectGuests(btn, count) {
  document.querySelectorAll('.guest-btn').forEach(b => b.classList.remove('selected'));
  btn.classList.add('selected');
  selectedGuests = count;
}

function submitReservation() {
  const prenom = document.getElementById('f-prenom').value;
  const date = document.getElementById('f-date').value;
  const heure = document.getElementById('f-heure').value;
  if (!prenom || !date || !heure) {
    alert('Veuillez remplir les champs obligatoires (Prénom, Date, Heure)');
    return;
  }
  const d = new Date(date);
  const dateStr = d.toLocaleDateString('fr-FR', { weekday:'long', day:'numeric', month:'long', year:'numeric' });
  document.getElementById('success-details').textContent = 
    `Table pour ${selectedGuests} personne${selectedGuests > 1 ? 's' : ''} le ${dateStr} à ${heure} — Nous vous attendons, ${prenom} !`;
  document.getElementById('success-msg').style.display = 'block';
  document.querySelector('.submit-btn').style.display = 'none';
}

const today = new Date().toISOString().split('T')[0];
document.getElementById('f-date').min = today;

renderMenu('all');
</script>

