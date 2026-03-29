# LAB 5 — Convertisseur Température & Distance (Fragments + Onglets)

## Présentation

Ce projet Android met en œuvre une application de conversion composée de **deux onglets** navigables, chacun hébergeant un fragment dédié :

- **Onglet C ↔ F** : conversion entre degrés Celsius et Fahrenheit
- **Onglet KM ↔ MILES** : conversion entre kilomètres et miles

L'application intègre également un **menu de sortie** et une **boîte de dialogue de confirmation** lors de l'appui sur le bouton Retour.

---

## Démonstration vidéo

> 🎬 La vidéo ci-dessous montre le fonctionnement complet de l'application :
> navigation entre les onglets, saisie de valeurs, résultats affichés, et comportement du bouton Retour.


https://github.com/user-attachments/assets/83bd4e64-b831-43d8-9e0a-872c35aacdad




---

## Structure du projet

```
app/
└── src/main/
    ├── java/com/example/fragmentslab/
    │   ├── MainActivity.java          ← Contrôleur principal + menu + dialog
    │   ├── FragmentPagerAdapter.java  ← Adaptateur ViewPager2
    │   ├── TemperatureFragment.java   ← Logique conversion température
    │   └── DistanceFragment.java      ← Logique conversion distance
    └── res/
        ├── layout/
        │   ├── activity_main.xml      ← TabLayout + ViewPager2
        │   ├── fragment_temperature.xml
        │   └── fragment_distance.xml
        └── menu/
            └── main_menu.xml          ← Option "Quitter"
```

---

## Fonctionnalités

### Onglet Température (C ↔ F)
- Deux options via `RadioButton` : **C to F** ou **F to C**
- Saisie d'une valeur numérique
- Affichage du résultat après clic sur **OK**
- Exemple : `25°C → 77.00°F`

### Onglet Distance (KM ↔ MILES)
- Deux options via `RadioButton` : **KM to Miles** ou **Miles to KM**
- Saisie d'une valeur numérique
- Affichage du résultat après clic sur **OK**
- Exemple : `10 km → 6.21 miles`

### Menu & Navigation
- Menu **"Quitter"** accessible via les 3 points en haut à droite
- Appui sur **Retour** → boîte de dialogue : *"Voulez-vous vraiment quitter ?"*
- Boutons **Oui** (ferme l'app) / **Non** (annule)

---

## Formules de conversion

| Conversion | Formule |
|---|---|
| °C → °F | `(C × 9/5) + 32` |
| °F → °C | `(F − 32) × 5/9` |
| KM → Miles | `km × 0.621371` |
| Miles → KM | `miles ÷ 0.621371` |

---

## Navigation entre fragments

La navigation est gérée via `ViewPager2` + `TabLayoutMediator` :

```java
new TabLayoutMediator(tabLayout, viewPager, (tab, position) -> {
    if (position == 0) tab.setText("C ↔ F");
    else tab.setText("KM ↔ MILES");
}).attach();
```

Le glissement latéral est également supporté nativement par `ViewPager2`.

---

## Interception du bouton Retour

```java
@Override
public void onBackPressed() {
    new AlertDialog.Builder(this)
        .setTitle("Quitter")
        .setMessage("Voulez-vous vraiment quitter ?")
        .setPositiveButton("Oui", (d, w) -> finish())
        .setNegativeButton("Non", null)
        .show();
}
```

---

## Technologies utilisées

| Technologie | Version |
|---|---|
| Android Studio | Hedgehog+ |
| Java | 1.8 |
| Min SDK | 24 (Android 7.0) |
| Target SDK | 34 |
| Material Design | 1.11.0 |
| ViewPager2 | 1.0.0 |
| AndroidX Fragment | 1.6.2 |

---

## Notions apprises

- Mise en place d'un système d'onglets avec `TabLayout` + `ViewPager2`
- Création d'un `FragmentStateAdapter` personnalisé
- Gestion des `RadioGroup` et conversion de valeurs numériques
- Interception du bouton Retour avec `onBackPressed()`
- Affichage d'un `AlertDialog` de confirmation
- Création d'un menu options via `res/menu/`
