# Bannière des témoins de navigation (`utd-banniere-temoins-nav`)

Démo : https://lively-cliff-018a9540f.azurestaticapps.net/composants/affichagecontenu/banniereTemoinsNav · Bundle : `utd-webcomponents.min.js`

Consentement aux témoins (cookies), fixé au bas de la fenêtre ; préférences en option.

## Attributs

| Attribut | Défaut | Description |
|---|---|---|
| `titre` |  | Titre de la bannière. Défaut : "Gestion des témoins de navigation" / "Cookie management". |
| `tag-titre` | h2 | Balise du titre, selon la hiérarchie de la page : `h2` à `h6`. Défaut : h2. |
| `identifiant` |  | Clé sous laquelle le choix de l'utilisateur est conservé dans le `localStorage`. Lorsqu'elle est présente, la bannière n'est plus affichée une fois le choix fait. Les événements sont émis dans tous les cas. Si non spécifié, rien n'est conservé : vous devez gérer l'affichage du composant selon vos critères. Valeurs conservées : `accepte`, `refuse` ou `preferences`. |
| `duree-validite` |  | Nombre de jours pendant lesquels le choix conservé reste valide. Passé ce délai, le choix est effacé et la bannière s'affiche de nouveau. Utilisé seulement avec `identifiant`. Si non spécifié, le composant n'expire pas lui-même le choix. Le navigateur peut toutefois effacer le `localStorage` plus tôt. |
| `gerer-preferences` | false | Indique si le bouton « Gérer mes préférences » est disponible. Il ouvre une fenêtre modale dont le contenu est fourni dans le slot `preferences`. Défaut : false. |
| `titre-preferences` |  | Titre de la fenêtre des préférences. Défaut : "Gérer mes préférences" / "Manage my preferences". |
| `libelle-accepter` |  | Libellé du bouton d'acceptation. Défaut : "Accepter les témoins" / "Accept cookies". |
| `libelle-refuser` | "Refuser les témoins" / "Refuse cookies" | Libellé du bouton de refus. Défaut : "Refuser les témoins" / "Refuse cookies". |
| `libelle-gerer-preferences` |  | Libellé du bouton d'ouverture des préférences. Sert aussi de titre de la fenêtre si `titre-preferences` est absent. Défaut : "Gérer mes préférences" / "Manage my preferences". |
| `libelle-annuler` | "Annuler" / "Cancel" | Libellé du bouton d'annulation de la fenêtre des préférences. Défaut : "Annuler" / "Cancel". |
| `libelle-enregistrer` | "Enregistrer" / "Save" | Libellé du bouton d'enregistrement de la fenêtre des préférences. Défaut : "Enregistrer" / "Save". |
| `reinit` |  | Efface le choix conservé et réaffiche la bannière. Utile notamment lors de tests ou pour offrir à l'utilisateur de modifier son choix. |
| `focus` |  | Donne le focus à la bannière si elle est visible, puis l'attribut est remis à vide. Utile quand l'utilisateur a quitté la bannière encore visible. |

## Événements

Émis sur l'élément, sans `bubbles` : écouter avec `addEventListener` sur le composant lui-même.

| Événement | Clés de `detail` | Description |
|---|---|---|
| `accepter` | (aucune) | Déclenché au clic sur « Accepter les témoins ». |
| `refuser` | (aucune) | Déclenché au clic sur « Refuser les témoins ». |
| `enregistrerPreferences` | (aucune) | Déclenché au clic sur « Enregistrer » dans la fenêtre des préférences. Lire alors l'état des contrôles placés dans le slot `preferences`. |

## Slots

| Slot | Description |
|---|---|
| (défaut) | Slot par défaut. Aucun nom à fournir. **Obligatoire** : texte de la bannière, avec le lien vers la politique de confidentialité. |
| `preferences` | Contenu de la fenêtre des préférences (ex. cases à cocher par catégorie de témoins). Utilisé seulement avec `gerer-preferences="true"`. |

## Accessibilité

Placer le composant au tout début du `<body>`, **avant** `<utd-piv-entete>` (qui contient le lien « Passer au contenu »), pour qu'il soit le premier contrôle atteint au clavier. Comme il est fixé au bas de la fenêtre, son emplacement dans le code n'a aucun effet sur son apparence.

## Exemples

### Bannière avec texte et lien vers la politique, choix conservé 90 jours

```html
<utd-banniere-temoins-nav identifiant="temoins-site" duree-validite="90">
    <p>Nous utilisons des témoins de navigation afin d’améliorer l’expérience de navigation ainsi que la qualité des contenus et des communications publicitaires. Pour obtenir plus d’information, consultez la <a href="/politique-confidentialite">Politique de confidentialité</a>.</p>
</utd-banniere-temoins-nav>
<script>
    const banniere = document.querySelector('utd-banniere-temoins-nav');
    // Au chargement : choix encore valide (accepte, refuse, preferences) ou null.
    // Bannière dans la page : passer le composant, identifiant et duree-validite sont lus sur sa balise.
    if (utd.temoinsNavigation.obtenirChoix(banniere) === 'accepte') { /* activer les témoins facultatifs */ }
    banniere.addEventListener('accepter', () => { /* activer les témoins facultatifs */ });
</script>
```

### Lire le choix sur une page sans bannière

Passer la valeur de l'attribut `identifiant` de la bannière (pas son `id`) et la même durée que son attribut `duree-validite`. Sans la durée, le choix n'expire pas.

```js
if (utd.temoinsNavigation.obtenirChoix('temoins-site', 90) === 'accepte') { /* activer les témoins facultatifs */ }
```

### Bannière avec gestion des préférences

```html
<utd-banniere-temoins-nav identifiant="temoins-site" gerer-preferences="true">
    <p>Nous utilisons des témoins de navigation afin d’améliorer l’expérience de navigation ainsi que la qualité des contenus et des communications publicitaires. Pour obtenir plus d’information, consultez la <a href="/politique-confidentialite">Politique de confidentialité</a>.</p>
    <div slot="preferences">
        <utd-champ-form libelle="Témoins facultatifs" format="compact">
            <label><input type="checkbox" name="temoinsStatistiques"><span>Statistiques de fréquentation</span></label>
        </utd-champ-form>
    </div>
</utd-banniere-temoins-nav>
<script>
    const banniere = document.querySelector('utd-banniere-temoins-nav');
    banniere.addEventListener('accepter', () => { /* activer les témoins facultatifs */ });
    banniere.addEventListener('refuser', () => { /* les désactiver */ });
    banniere.addEventListener('enregistrerPreferences', () => {
        const statistiques = banniere.querySelector('[name="temoinsStatistiques"]').checked;
    });
</script>
```

Autres exemples : https://lively-cliff-018a9540f.azurestaticapps.net/composants/affichagecontenu/banniereTemoinsNav
