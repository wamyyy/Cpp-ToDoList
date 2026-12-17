# Gestionnaire de tâches C++

Un gestionnaire de tâches en ligne de commande, écrit en C++17. Il fonctionne sur Windows, Linux et macOS.

Les tâches sont enregistrées dans `data/tasks.txt` et rechargées au prochain lancement.

📎 [Voir le projet sur Google Drive](https://drive.google.com/file/d/1w8q-FU22DUlJSarsX_WlapFWP506ZlQi/view)

## Fonctionnalités

- Ajouter, modifier et supprimer une tâche (par ID)
- Afficher toutes les tâches dans un tableau
- Trier par priorité (les urgentes en premier)
- Sauvegarde et chargement automatiques

Chaque tâche a un ID, un titre, une catégorie, une priorité et un statut.

**Priorités :** Urgent, Élevée, Normale, Faible

**Statuts :** À faire, En cours, En attente, Terminée, Annulée

La priorité et le statut se choisissent dans un menu numéroté, sans saisie libre.

## Compiler et lancer

Il faut CMake 3.14+ et un compilateur C++17 (GCC, Clang ou MSVC).

Sous Linux ou macOS, le script fait tout :

```bash
chmod +x run.sh
./run.sh
```

Sinon, à la main :

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
```

Puis :

```bash
./build/bin/todo_app          # Linux / macOS
build\bin\todo_app.exe        # Windows
```

Le dossier `data/` est créé automatiquement à la première sauvegarde.

## Structure

```text
Cpp-ToDoList/
├── CMakeLists.txt
├── run.sh
├── Projet/
│   └── Rapport de Projet.pdf
├── include/
│   ├── Task.h
│   ├── TaskManager.h
│   ├── FileManager.h
│   └── Notification.h
└── src/
    ├── main.cpp
    ├── Task.cpp
    ├── TaskManager.cpp
    └── FileManager.cpp
```

## Auteurs

Ayoub EL WAMY , Achraf KADDOURI , Abdellah OMALEK , Taha BENZAKI
