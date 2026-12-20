const express = require("express");
const path = require("path");

const app = express();
const PORT = process.env.PORT || 3000;

app.use(express.json());

// Fichiers du site (index.html, images, css…)
app.use(express.static(__dirname, { extensions: ["html"] }));

// Vérification que le serveur tourne
app.get("/api/health", (req, res) => {
  res.json({ status: "ok", service: "LugRide" });
});

// Toute autre adresse renvoie la page d'accueil
app.get("*", (req, res) => {
  res.sendFile(path.join(__dirname, "index.html"));
});

app.listen(PORT, () => {
  console.log(`LugRide en ligne sur http://localhost:${PORT}`);
});
