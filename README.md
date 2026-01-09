# 🛠️ Setup C / C++ avec VS Code sur Windows (MSYS2 UCRT64)

Ce guide explique comment installer un environnement **C / C++ fonctionnel sur Windows**, en utilisant :
- **MSYS2 (UCRT64)**
- **GCC / G++**
- **Visual Studio Code**
- un workflow proche de Linux

---

## 📦 Prérequis
- Windows 10 / 11 (64 bits)
- Droits utilisateur standards
- Connexion internet

---

## 1️⃣ Installer MSYS2

Télécharger MSYS2 :  
👉 https://www.msys2.org/

Installer avec les options par défaut.

Après l’installation, **ouvrir le terminal** :
```
MSYS2 UCRT64
```

⚠️ Important : utiliser **UCRT64**, pas MSYS, pas MINGW64.

---

## 2️⃣ Installer le compilateur C / C++

Dans le terminal **UCRT64** :

```bash
pacman -S mingw-w64-ucrt-x86_64-toolchain
```

Quand le message suivant apparaît :
```
Enter a selection (default=all):
```
➡️ appuyer sur **Entrée**

---

### 🔍 Vérification
```bash
gcc --version
g++ --version
```

Si une version s’affiche → ✅ OK

---

## 3️⃣ Installer Visual Studio Code

Télécharger VS Code :  
👉 https://code.visualstudio.com/

Pendant l’installation, **cocher** :
- ✅ Add to PATH
- ✅ Add “Open with Code”
- ✅ Register Code as editor

---

## 4️⃣ Ajouter VS Code au PATH MSYS2

Par défaut, MSYS2 **ne voit pas** VS Code.

### 📄 Éditer le fichier `.bashrc`
Dans le terminal **UCRT64** :

```bash
nano ~/.bashrc
```

Ajouter **à la fin du fichier** :

```bash
export PATH="$PATH:/c/Users/lazar/AppData/Local/Programs/Microsoft VS Code/bin"
```

Sauvegarder :
- `Ctrl + O` → Entrée
- `Ctrl + X`

Recharger :
```bash
source ~/.bashrc
```

---

### 🔍 Vérification
```bash
which code
```

Résultat attendu :
```
/c/Users/lazar/AppData/Local/Programs/Microsoft VS Code/bin/code
```

---

## 5️⃣ Lancer VS Code depuis UCRT64

Toujours dans le terminal :

```bash
code .
```

👉 VS Code s’ouvre avec :
- le bon environnement
- GCC disponible
- terminal intégré fonctionnel

---

## 6️⃣ Installer les extensions VS Code

Dans VS Code :
- Ouvrir l’onglet **Extensions**
- Installer :
  - **C/C++** (Microsoft)
  - **C/C++ Extension Pack** (optionnel)
  - **Code Runner** (optionnel)

---

## 7️⃣ Compiler un premier programme C

### 📄 Fichier `main.c`
```c
#include <stdio.h>

int main(void) {
    printf("Hello C\n");
    return 0;
}
```

### ▶️ Compilation
```bash
gcc main.c -o main
```

### ▶️ Exécution
```bash
./main
```

Résultat attendu :
```
Hello C
```

---

## 8️⃣ Compiler un programme C++

### 📄 Fichier `main.cpp`
```cpp
#include <iostream>

int main() {
    std::cout << "Hello C++" << std::endl;
    return 0;
}
```

### ▶️ Compilation
```bash
g++ main.cpp -o main
```

### ▶️ Exécution
```bash
./main
```

---

## ⚠️ Notes importantes

- Toujours compiler depuis **UCRT64**
- Éviter PowerShell / CMD pour GCC
- Compiler dans :
  ```
  C:\msys64\home\<user>\
  ```
- Les antivirus peuvent générer des **faux positifs** sur les `.exe` compilés

---

## ✅ Résumé

✔️ MSYS2 UCRT64  
✔️ GCC / G++  
✔️ VS Code  
✔️ Extensions C/C++  
✔️ Compilation et exécution fonctionnelles  

---

## 🚀 Suite possible
- Makefile
- Debug C/C++
- Comparatif Python ↔ C ↔ C++
- Projets CLI

---

🧠 *Ce setup permet de travailler en C/C++ sur Windows comme sur Linux.*
