# Angular Avancé

Projet d'apprentissage Angular 18 basé sur la formation de Lior Chamla.  
Il regroupe deux applications dans un workspace multi-projets :

| Projet | Description |
|--------|-------------|
| `playground` | Bac à sable pour expérimenter les concepts Angular |
| `crm` | Application CRM avec rendu côté serveur (SSR) |

## Stack technique

- **Angular 18** avec SSR (`@angular/ssr`)
- **Bootswatch** (Bootstrap 5) pour le style
- **RxJS** pour la programmation réactive
- **Karma + Jasmine** pour les tests unitaires

## Démarrage rapide

```bash
# Installer les dépendances
npm install

# Lancer le playground en développement
ng serve playground

# Lancer le CRM en développement
ng serve crm

# Lancer le CRM en mode SSR (production)
npm run serve:ssr:crm
```

## Tests

```bash
ng test
```

## Build

```bash
ng build crm        # build production du CRM
ng build playground
```
