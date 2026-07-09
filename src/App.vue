<template>
  <div class="app-layout">
    
    <aside class="menu-lateral">
      <h2>Menu</h2>
      <nav class="liens-menu">
        <button 
          @click="ongletActif = 'clients'" 
          :class="{ actif: ongletActif === 'clients' }"
        >
          👤 Clients
        </button>
        <button 
          @click="ongletActif = 'produits'" 
          :class="{ actif: ongletActif === 'produits' }"
        >
          📦 Produits
        </button>
        <button 
          @click="ongletActif = 'factures'" 
          :class="{ actif: ongletActif === 'factures' }"
        >
          📄 Factures
        </button>
      </nav>
    </aside>

    <main class="contenu-principal">
      <header>
        <h1>Gestion Commerciale</h1>
        <p>Espace de travail / {{ ongletActif.toUpperCase() }}</p>
      </header>

      <hr />

      <section v-if="ongletActif === 'clients'">
        <h3>Ajouter un Client</h3>
        <form @submit.prevent="ajouterClient" class="form-simple">
          <input v-model="nouveauClient.nom" type="text" placeholder="Nom du client" required />
          <input v-model="nouveauClient.email" type="email" placeholder="Email" required />
          <button type="submit" class="btn-validation">Enregistrer</button>
        </form>

        <h3>Liste des Clients</h3>
        <ul class="liste-standard">
          <li v-for="c in listeClients" :key="c.id">
            <strong>{{ c.nom }}</strong> — {{ c.email }}
          </li>
        </ul>
      </section>

      <section v-if="ongletActif === 'produits'">
        <h3>Ajouter un Produit</h3>
        <form @submit.prevent="ajouterProduit" class="form-simple">
          <input v-model="nouveauProduit.designation" type="text" placeholder="Nom du produit" required />
          <input v-model.number="nouveauProduit.prix" type="number" placeholder="Prix (FCFA)" min="1" required />
          <button type="submit" class="btn-validation">Enregistrer</button>
        </form>

        <h3>Liste des Produits</h3>
        <ul class="liste-standard">
          <li v-for="p in listeProduits" :key="p.id">
            {{ p.designation }} — <strong>{{ p.prix }} FCFA</strong>
          </li>
        </ul>
      </section>

      <section v-if="ongletActif === 'factures'">
        <h3>Créer une Facture</h3>
        <form @submit.prevent="ajouterFacture" class="form-facture">
          <label>Choisir le client :</label>
          <select v-model="nouvelleFacture.clientId" required>
            <option value="">-- Sélection --</option>
            <option v-for="c in listeClients" :key="c.id" :value="c.id">{{ c.nom }}</option>
          </select>

          <label>Choisir le produit :</label>
          <select v-model="nouvelleFacture.produitId" required>
            <option value="">-- Sélection --</option>
            <option v-for="p in listeProduits" :key="p.id" :value="p.id">{{ p.designation }} ({{ p.prix }}FCFA)</option>
          </select>

          <label>Quantité :</label>
          <input v-model.number="nouvelleFacture.quantite" type="number" min="1" required />
          
          <button type="submit" class="btn-action-facture">Générer la facture</button>
        </form>

        <h3>Historique des Factures</h3>
        <div v-if="listeFactures.length === 0" class="vide">Aucune facture émise.</div>
        
        <div v-else v-for="f in listeFactures" :key="f.id" class="carte-facture">
          <p><strong>Facture N° :</strong> {{ f.id }}</p>
          <p><strong>Client :</strong> {{ f.nomClient }}</p>
          <p><strong>Détail :</strong> {{ f.quantite }} x {{ f.nomProduit }} ({{ f.prixUnitaire }} €)</p>
          <p class="total"><strong>Total : {{ f.total }} FCFA</strong></p>
        </div>
      </section>
    </main>

  </div>
</template>

<script setup>
import { ref } from 'vue'

// Onglet actif par défaut
const ongletActif = ref('clients')

// Variables de données (simulées)
const listeClients = ref([
  { id: 1, nom: 'Alpha Oméga', email: 'alphaomega@gmail.com' },
  { id: 2, nom: 'Bernard SAYA', email: 'bernardsaya@gmail.com' }
])
const nouveauClient = ref({ nom: '', email: '' })

const listeProduits = ref([
  { id: 101, designation: 'Spaghetti', prix: 400  },
  { id: 102, designation: 'Tomate en boîte', prix: 125 }
])
const nouveauProduit = ref({ designation: '', prix: '' })

const listeFactures = ref([])
const nouvelleFacture = ref({ clientId: '', produitId: '', quantite: 1 })

// Fonctions d'ajout
const ajouterClient = () => {
  listeClients.value.push({
    id: Date.now(),
    nom: nouveauClient.value.nom,
    email: nouveauClient.value.email
  })
  nouveauClient.value = { nom: '', email: '' }
}

const ajouterProduit = () => {
  listeProduits.value.push({
    id: Date.now(),
    designation: nouveauProduit.value.designation,
    prix: nouveauProduit.value.prix
  })
  nouveauProduit.value = { designation: '', prix: '' }
}

const ajouterFacture = () => {
  const clientTrouve = listeClients.value.find(c => c.id === nouvelleFacture.value.clientId)
  const produitTrouve = listeProduits.value.find(p => p.id === nouvelleFacture.value.produitId)

  if (clientTrouve && produitTrouve) {
    listeFactures.value.push({
      id: 'FAC-' + Date.now().toString().slice(-4),
      nomClient: clientTrouve.nom,
      nomProduit: produitTrouve.designation,
      prixUnitaire: produitTrouve.prix,
      quantite: nouvelleFacture.value.quantite,
      total: produitTrouve.prix * nouvelleFacture.value.quantite
    })
  }
  nouvelleFacture.value = { clientId: '', produitId: '', quantite: 1 }
}
</script>

<style scoped>
/* Conteneur principal en Flexbox pour mettre le menu à gauche */
.app-layout {
  display: flex;
  min-height: 100vh;
  font-family: Arial, sans-serif;
  color: #333;
}

/* Style du menu latéral gauche */
.menu-lateral {
  width: 220px;
  background-color: #2c3e50;
  color: white;
  padding: 20px;
  box-shadow: 2px 0 5px rgba(0,0,0,0.1);
}

.menu-lateral h2 {
  margin-top: 0;
  margin-bottom: 25px;
  font-size: 20px;
  text-align: center;
  border-bottom: 1px solid #34495e;
  padding-bottom: 10px;
}

.liens-menu {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.liens-menu button {
  background: transparent;
  color: #b8c2cc;
  border: none;
  padding: 12px;
  text-align: left;
  font-size: 16px;
  cursor: pointer;
  border-radius: 4px;
  transition: all 0.2s;
}

.liens-menu button:hover {
  background-color: #34495e;
  color: white;
}

.liens-menu button.actif {
  background-color: #3498db;
  color: white;
  font-weight: bold;
}

/* Zone de contenu à droite */
.contenu-principal {
  flex: 1;
  padding: 30px;
  background-color: #f8f9fa;
}

header h1 {
  margin: 0 0 5px 0;
}
header p {
  margin: 0;
  color: #7f8c8d;
  font-size: 14px;
}

hr {
  border: 0;
  height: 1px;
  background: #e0e0e0;
  margin: 20px 0;
}

/* Formulaires simples */
.form-simple {
  display: flex;
  gap: 10px;
  margin-bottom: 25px;
}

.form-facture {
  display: flex;
  flex-direction: column;
  gap: 8px;
  max-width: 350px;
  background: white;
  padding: 15px;
  border: 1px solid #e2e8f0;
  border-radius: 6px;
  margin-bottom: 25px;
}

input, select {
  padding: 8px;
  border: 1px solid #ccc;
  border-radius: 4px;
}

/* Boutons */
button {
  cursor: pointer;
}

.btn-validation {
  background-color: #2ecc71;
  color: white;
  border: none;
  padding: 8px 15px;
  border-radius: 4px;
}

.btn-action-facture {
  background-color: #e67e22;
  color: white;
  border: none;
  padding: 10px;
  border-radius: 4px;
  font-weight: bold;
  margin-top: 5px;
}

/* Affichages */
.liste-standard {
  padding-left: 20px;
}
.liste-standard li {
  margin-bottom: 8px;
}

.carte-facture {
  background: white;
  border: 1px solid #e2e8f0;
  padding: 15px;
  margin-bottom: 12px;
  border-radius: 6px;
  max-width: 450px;
}
.carte-facture p { margin: 4px 0; }
.total { color: #27ae60; border-top: 1px solid #eee; padding-top: 5px; }
.vide { color: #999; font-style: italic; }
</style>