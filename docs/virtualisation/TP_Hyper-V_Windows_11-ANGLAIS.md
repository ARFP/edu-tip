# TP : Créer une machine virtuelle Windows 11 en anglais, puis la passer en français

**Formation :** Technicien informatique de proximité (TIP)  
**Niveau :** Débutant  
**Durée indicative :** 2 à 3 heures  
**Outil :** Gestionnaire Hyper-V (Windows 11 Professionnel, Entreprise ou Éducation)  
**Système invité :** Windows 11 (64 bits)  
**Référentiel :** REAC TIP 2025, activité de mise en service des équipements numériques, compétence « Préparer et déployer des équipements numériques ».

---

## 1. Comprendre les notions (du concept à la pratique)

* **Machine virtuelle (VM)** : c'est un ordinateur « dans l'ordinateur ». Elle utilise une partie de la mémoire (RAM) et de l'espace disque de votre vrai PC. Si vous faites une erreur dedans, votre vrai PC ne risque rien.
* **Fichier ISO** : c'est le « disque d'installation » de Windows 11 sous forme de fichier.
* **Langue d'installation vs langue d'affichage** : installer Windows 11 en anglais permet de s'entraîner sur un système anglophone (utile pour lire des notices ou des menus techniques en anglais). Ajouter le français permet ensuite d'afficher les menus dans votre langue.



> **Règle d'or pour ce TP :** lisez une étape à la fois. Faites l'action. Passez à la suivante.

---

## 2. Préparer ce dont vous avez besoin

Avant de commencer, vérifiez que vous avez :

* un ordinateur avec au moins **8 Go de RAM** (16 Go conseillés) et **60 Go d'espace libre** ;


* le logiciel **VirtualBox** (ou **VMware Workstation**) déjà installé ;
* le fichier **ISO de Windows 11** téléchargé sur votre ordinateur.

---

## 3. Étape 1 : Créer la machine virtuelle

1. Ouvrez **VirtualBox**.
2. Cliquez sur le bouton **Nouvelle**.
3. Donnez un nom clair à la machine, par exemple : `Win11-EN-FR`.
4. Choisissez le dossier d'enregistrement si besoin.
5. Sélectionnez l'image ISO : cliquez sur **ISO image** et choisissez votre fichier **Windows 11**.
6. Cochez **Skip unattended installation** (Installation sans échec / sans assistance) pour faire l'installation vous-même, étape par étape.
7. Cliquez sur **Suivant**.

---

## 4. Étape 2 : Régler la puissance de la machine

1. Réglez la **Mémoire vive (RAM)** : mettez **4096 Mo** (soit 4 Go). Gardez la barre dans la zone verte.
2. Réglez les **Processeurs** : mettez **2** cœurs.
3. Cliquez sur **Suivant**.
4. Réglez la **Taille du disque dur virtuel** : mettez au moins **64 Go**.
5. Cliquez sur **Suivant**, puis sur **Terminer**.

---

## 5. Étape 3 : Installer Windows 11 en anglais

1. Sélectionnez votre machine `Win11-EN-FR` dans la liste à gauche.
2. Cliquez sur **Démarrer**.
3. Quand le message *« Press any key to boot from CD or DVD... »* apparaît, **appuyez tout de suite sur une touche** de votre clavier (par exemple Espace). Si vous attendez trop longtemps, redémarrez la machine.
4. Sur l'écran **Select language settings** :
* *Language to install* : laissez **English (United States)** (ou **English (World)**).
* *Time and currency format* : vous pouvez laisser **English (United States)** ou choisir **French (France)**.
* *Keyboard or input method* : choisissez **French** si vous avez un clavier AZERTY (plus simple pour taper).


5. Cliquez sur **Next**, puis sur **Install**.
6. Si un écran demande une clé produit (*Activate Windows*), cliquez sur **I don't have a product key**.
7. Choisissez l'édition **Windows 11 Pro** (ou **Windows 11 Home**), puis cliquez sur **Next**.
8. Acceptez les conditions (*Accept*).
9. Sur le choix du disque : cliquez sur **Next** (ou sélectionnez l'espace non alloué et cliquez sur **Next**).
10. Patientez pendant la copie des fichiers. La machine va redémarrer plusieurs fois. **Ne touchez plus au clavier** lors des redémarrages.

---

## 6. Étape 4 : Terminer le premier démarrage (en anglais)

1. Sur l'écran *Is this the right country or region?*, cliquez sur **Yes**.
2. Sur l'écran *Is this the right keyboard layout?*, cliquez sur **Yes** (ou **French** puis **Yes**).
3. Pour la question *Want to add a second keyboard layout?*, cliquez sur **Skip**.
4. Attendez la recherche de mises à jour.
5. Donnez un nom au PC (par exemple `PC-TEST-01`), puis cliquez sur **Next**.
6. Si un compte Microsoft est demandé ou si vous avez un compte local : suivez l'écran affiché jusqu'à l'arrivée sur le **Bureau (Desktop)** Windows.
7. Acceptez ou décochez les options de confidentialité selon la consigne, puis cliquez sur **Accept**.

**Vérification :** le bureau Windows 11 s'affiche et les menus sont en **anglais**.

---

## 7. Étape 5 : Passer Windows 11 en français

1. Cliquez sur le bouton **Start** (l'icône Windows en bas au milieu ou à gauche).
2. Cliquez sur **Settings** (l'icône d'engrenage).
3. Dans le menu de gauche, cliquez sur **Time & language**.
4. Cliquez sur **Language & region**.
5. Dans la zone *Preferred languages*, cliquez sur **Add a language**.
6. Dans la barre de recherche, tapez `French`.
7. Cliquez sur **French (France)**, puis sur **Next**.
8. Cochez **Set as my Windows display language** (Définir comme langue d'affichage Windows).
9. Laissez les autres cases cochées par défaut et cliquez sur **Install**.
10. Attendez la fin du téléchargement et de l'installation du pack de langue (cela peut prendre quelques minutes).
11. Quand Windows propose **Sign out** (Déconnexion) pour appliquer la langue, cliquez sur **Sign out**.
12. Reconnectez-vous : les menus de Windows sont maintenant en **français**.

---

## 8. Étape 6 : Vérifier que tout fonctionne bien

Faites ces 3 contrôles simples :

* **Le menu Démarrer** est bien en français (`Paramètres`, `Alimentation`, etc.).
* **Les touches de votre clavier** tapent les bonnes lettres (testez `A`, `Z`, `Q`, `M` et les chiffres dans le Bloc-notes).
* **Le réseau** fonctionne : ouvrez le navigateur et vérifiez l'accès demandé par votre formateur.

---

Souhaitez-vous que l'on ajoute une mini-fiche de dépannage pour les blocages fréquents (par exemple l'installation sans compte Microsoft ou le clavier mal reconnu) ?