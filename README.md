# Rapport d'Analyse Statique : UnCrackable Level 1

## 🛠️ 1. Informations Générales & Intégrité
Avant l'analyse, l'intégrité de l'APK a été vérifiée par hachage SHA-256 pour garantir l'absence de modification tierce.

* **Package :** `owasp.mstg.uncrackable1`
* **Hash SHA-256 :** `1DA8BF57D266109F9A07C01BF7111A1975CE01F190B9D914BCD3AE3DBEF96F21`

**Preuves de préparation :**
![Preparation](./labsec4/1.png)
![Preparation2](./labsec4/2.png)
![Hash](./labsec4/3.png)

---

## 🔍 2. Constats Détaillés

### Constat #1 : Configuration de sauvegarde risquée (AllowBackup)
**Sévérité :** Faible/Moyenne 🟢  
**Description :** L'attribut `android:allowBackup` est défini sur `true`.  
**Impact :** Permet l'extraction des données privées via `adb backup` sans droits root.  
**Preuve :** 

![allowBackup="true"](./labsec4/4.png)

### Constat #2 : Secret et Clé AES codés en dur (Hardcoded Key)
**Sévérité :** Critique 🔴  
**Description :** L'application utilise une clé AES statique pour valider le secret. La clé et le secret chiffré sont visibles en clair.  
**Localisation :** Classe `sg.vantagepoint.uncrackable1.a`  
**Preuve :**

![clé HEX et Base64](./labsec4/6.png)

### Constat #3 : Absence de protection contre l'ingénierie inverse
**Sévérité :** Moyenne 🟡  
**Description :** Le code n'est pas obfusqué. Les noms de méthodes et de variables (ex: `verify`, `edit_text`) sont explicites dans les ressources.  
**Preuve :**

![identifiants explicites](./labsec4/5.png)

---

## 🔄 3. Comparaison JADX vs JD-GUI
Conformément aux objectifs pédagogiques, une analyse croisée a été réalisée pour comparer les outils.

| Aspect | JADX GUI (Analyse Directe) | JD-GUI (via dex2jar) |
| :--- | :--- | :--- |
| **Précision** | Reconstruit parfaitement le Java moderne. | Parfois limité sur les boucles complexes. |
| **Ressources** | Accès direct au Manifeste et XML. | Aucun accès (Bytecode Java uniquement). |
| **Utilité** | Outil principal d'audit. | Outil de validation (Plan B). |

---

## 🧹 4. Conclusion & Remédiations
1.  **Désactiver le backup :** Passer `android:allowBackup` à `false`.
2.  **Sécuriser les secrets :** Utiliser le **Android Keystore System** au lieu de coder les clés en dur.
3.  **Obfuscation :** Activer **R8/ProGuard** pour rendre le code illisible après décompilation.
