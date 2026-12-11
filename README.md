# Composure

Calculatrice mesure et composantes Java (Swing) développée avec NetBeans.

## Structure

```
composure/
├── src/composure/
│   ├── Composure.java   # classe principale (main)
│   ├── compos.java      # fenêtre principale (JFrame)
│   └── compos.form      # design de l'interface (éditeur NetBeans)
├── nbproject/           # configuration du projet NetBeans
├── build.xml            # script de build Ant
└── manifest.mf
```

## Prérequis

- JDK (version configurée dans `nbproject/project.properties`)
- Apache NetBeans (recommandé) ou Apache Ant

## Lancer le projet

**Avec NetBeans :** *File → Open Project*, sélectionner le dossier, puis *Run*.

**Avec Ant :**

```bash
ant jar
java -jar dist/composure.jar
```

## Contribuer

1. Créer une branche : `git checkout -b ma-fonctionnalite`
2. Commiter : `git commit -m "Description"`
3. Pousser et ouvrir une Pull Request
