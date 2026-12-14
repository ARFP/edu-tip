# TP : Créer une machine virtuelle Windows 11 avec Hyper-V

**Formation :** Technicien informatique de proximité (TIP)  
**Niveau :** Débutant  
**Durée indicative :** 2 à 3 heures  
**Outil :** Gestionnaire Hyper-V (Windows 11 Professionnel, Entreprise ou Éducation)  
**Système invité :** Windows 11 (64 bits)  
**Référentiel :** REAC TIP 2025, activité de mise en service des équipements numériques, compétence « Préparer et déployer des équipements numériques ».

## 1. Situation professionnelle

Vous travaillez dans un service informatique. Votre responsable vous demande de préparer un ordinateur virtuel Windows 11 pour effectuer des essais sans modifier l'ordinateur principal.

**Votre mission :** créer la machine virtuelle, installer Windows 11, vérifier son fonctionnement et fournir deux captures d'écran.

## 2. Objectifs

À la fin du TP, vous serez capable de :

- ouvrir le Gestionnaire Hyper-V ;
- créer et configurer une machine virtuelle de génération 2 ;
- installer Windows 11 à partir d'un fichier ISO ;
- vérifier le démarrage et arrêter correctement la machine virtuelle.

## 3. Avant de commencer

### Matériel et fichiers

- [ ] Un ordinateur sous Windows 11 Pro, Entreprise ou Éducation, avec Hyper-V activé.
- [ ] Un processeur compatible avec la virtualisation, activée dans l'UEFI/BIOS.
- [ ] Idéalement 16 Go de mémoire RAM sur l'ordinateur principal.
- [ ] Au moins 80 Go d'espace disque libre.
- [ ] Un fichier ISO officiel de Windows 11, fourni par le formateur.
- [ ] Une connexion réseau et, si nécessaire, un compte Microsoft pour la configuration initiale.

**Important :** le formateur vérifie au préalable qu'Hyper-V est disponible et que l'ISO est accessible. Si vous ne voyez pas une option indiquée, arrêtez-vous et demandez de l'aide. Ne modifiez pas d'autres paramètres au hasard.

## 4. Étape 1 : Ouvrir Hyper-V

1. Cliquez sur **Démarrer**.
2. Saisissez `Hyper-V`.
3. Ouvrez **Gestionnaire Hyper-V**.
4. Dans la colonne de gauche, cliquez sur le nom de votre ordinateur.

**Vérifiez :**

- [ ] Le Gestionnaire Hyper-V est ouvert.
- [ ] Le nom de votre ordinateur est visible à gauche.

## 5. Étape 2 : Commencer la création

1. Dans la colonne **Actions**, cliquez sur **Nouveau**.
2. Cliquez sur **Ordinateur virtuel**.
3. Cliquez sur **Suivant**.
4. Dans **Nom**, saisissez `Windows11-TP`.
5. Conservez l'emplacement proposé.
6. Cliquez sur **Suivant**.

**Vérifiez :**

- [ ] Le nom saisi est `Windows11-TP`.

## 6. Étape 3 : Choisir la génération

1. Sélectionnez **Génération 2**.
2. Cliquez sur **Suivant**.

**Pourquoi ?** La génération 2 permet notamment d'utiliser l'UEFI et le démarrage sécurisé nécessaires à Windows 11. Le choix de génération est définitif pour cette machine.

**Vérifiez :**

- [ ] La génération 2 est sélectionnée.

## 7. Étape 4 : Configurer la mémoire

1. Dans **Mémoire de démarrage**, saisissez `4096` **Mo**.
2. Décochez **Utiliser la mémoire dynamique pour cet ordinateur virtuel**.
3. Cliquez sur **Suivant**.

**Pourquoi ?** Vous attribuez 4 Go de RAM à Windows 11.

**Vérifiez :**

- [ ] La mémoire est de 4096 Mo.
- [ ] La mémoire dynamique est désactivée.

## 8. Étape 5 : Configurer le réseau

1. Dans la liste **Connexion**, choisissez **Default Switch** (ou **Commutateur par défaut**), si disponible.
2. Cliquez sur **Suivant**.

**Si ce commutateur n'apparaît pas :** demandez au formateur quel commutateur utiliser. Ne créez pas de commutateur sans consigne.

**Vérifiez :**

- [ ] Un commutateur réseau est sélectionné.

## 9. Étape 6 : Créer le disque dur virtuel

1. Choisissez **Créer un disque dur virtuel**.
2. Conservez le nom et l'emplacement proposés.
3. Saisissez `64` **Go** au minimum pour la taille.
4. Cliquez sur **Suivant**.

**Pourquoi ?** Ce disque virtuel contiendra Windows 11 et vos fichiers. Il ne s'agit pas d'un disque physique supplémentaire.

**Vérifiez :**

- [ ] La taille du disque est d'au moins 64 Go.

## 10. Étape 7 : Sélectionner le fichier ISO

1. Sélectionnez **Installer un système d'exploitation à partir d'un fichier image de démarrage**.
2. Cliquez sur **Parcourir**.
3. Sélectionnez le fichier ISO de Windows 11 fourni par le formateur.
4. Cliquez sur **Ouvrir**.
5. Cliquez sur **Suivant**.
6. Relisez le résumé.
7. Cliquez sur **Terminer**.

**Vérifiez :**

- [ ] `Windows11-TP` apparaît dans le Gestionnaire Hyper-V.

## 11. Étape 8 : Vérifier les paramètres de sécurité

**La machine virtuelle doit être arrêtée pendant cette étape.**

1. Faites un clic droit sur `Windows11-TP`.
2. Cliquez sur **Paramètres**.
3. Dans **Sécurité**, vérifiez que **Activer le démarrage sécurisé** est coché.
4. Vérifiez que le modèle de démarrage sécurisé est **Microsoft Windows**, si cette option est affichée.
5. Cochez **Activer le module de plateforme sécurisée** (TPM virtuel), si l'option n'est pas déjà cochée.
6. Dans **Processeur**, indiquez **2 processeurs virtuels**, si votre ordinateur le permet.
7. Cliquez sur **Appliquer**, puis sur **OK**.

**Vérifiez :**

- [ ] Le démarrage sécurisé est activé.
- [ ] Le TPM virtuel est activé.
- [ ] Deux processeurs virtuels sont attribués.

## 12. Étape 9 : Démarrer l'installation

1. Faites un clic droit sur `Windows11-TP`.
2. Cliquez sur **Se connecter**.
3. Dans la fenêtre qui s'ouvre, cliquez sur **Démarrer** (bouton vert).
4. Attendez l'apparition de l'écran d'installation de Windows.
5. Si le message **Press any key to boot from CD or DVD** apparaît, cliquez dans la fenêtre et appuyez rapidement sur une touche.

**Vérifiez :**

- [ ] L'écran d'installation de Windows 11 est visible.

## 13. Étape 10 : Installer Windows 11

1. Choisissez la langue **Français**.
2. Choisissez le clavier **Français**.
3. Poursuivez avec **Suivant**.
4. Sélectionnez l'installation de Windows 11 et confirmez si nécessaire la suppression des données **du disque virtuel**.
5. Si une clé de produit est demandée, cliquez sur **Je n'ai pas de clé de produit**, si cette option est proposée et autorisée dans votre environnement de formation.
6. Sélectionnez l'édition de Windows 11 indiquée par le formateur.
7. Acceptez les conditions de licence.
8. Sélectionnez l'**espace non alloué du disque virtuel** proposé.
9. Lancez l'installation.
10. Patientez pendant la copie des fichiers et les redémarrages.

**Attention :** n'éteignez pas la machine virtuelle pendant l'installation. Si l'installation redémarre sur l'ISO, n'appuyez plus sur une touche lors du message de démarrage sur CD/DVD.

**Vérifiez :**

- [ ] Windows a terminé la copie des fichiers.
- [ ] L'assistant de première configuration apparaît.

## 14. Étape 11 : Terminer la première configuration

1. Sélectionnez **France** comme pays.
2. Confirmez le clavier **Français**.
3. Suivez les écrans de connexion réseau et de création de compte.
4. Utilisez uniquement le compte ou la méthode indiqués par le formateur.
5. Choisissez les paramètres de confidentialité selon les consignes reçues.
6. Attendez l'affichage du **Bureau Windows 11**.

**Remarque :** une connexion Internet et un compte Microsoft peuvent être demandés selon l'édition et le mode de configuration. N'utilisez pas votre compte personnel sans consigne.

**Vérifiez :**

- [ ] Le Bureau Windows 11 est affiché.
- [ ] Le menu Démarrer s'ouvre.

## 15. Étape 12 : Tester la machine virtuelle

1. Dans la machine virtuelle, ouvrez le **Bloc-notes**.
2. Saisissez la phrase suivante :

   `Ma machine virtuelle Windows 11 fonctionne.`

3. Enregistrez le fichier sur le Bureau sous le nom `test-vm.txt`.
4. Fermez puis rouvrez le fichier.
5. Vérifiez que la phrase est toujours présente.

**Vérifiez :**

- [ ] Le fichier `test-vm.txt` est visible sur le Bureau.
- [ ] Le fichier s'ouvre et contient la phrase attendue.

## 16. Étape 13 : Arrêter proprement Windows

1. Dans la machine virtuelle, cliquez sur **Démarrer**.
2. Cliquez sur **Marche/Arrêt**.
3. Choisissez **Arrêter**.
4. Attendez l'arrêt complet.
5. Dans Hyper-V, vérifiez que l'état de `Windows11-TP` est **Désactivé**.

**Vérifiez :**

- [ ] La machine virtuelle est arrêtée.

## 17. En cas de difficulté

| Problème rencontré | Que faire ? |
|---|---|
| Le Gestionnaire Hyper-V est introuvable. | Vérifiez avec le formateur l'édition de Windows et l'activation d'Hyper-V. |
| Le fichier ISO est introuvable. | Demandez son emplacement au formateur. |
| La machine ne démarre pas sur l'ISO. | Vérifiez le lecteur DVD virtuel et l'ordre de démarrage dans les paramètres **Microprogramme**. |
| Windows indique que le PC n'est pas compatible. | Vérifiez génération 2, 4 Go de RAM, 2 processeurs, démarrage sécurisé et TPM virtuel. |
| Windows n'accède pas au réseau. | Vérifiez le commutateur virtuel sélectionné et demandez de l'aide. |
| La machine virtuelle est très lente. | Fermez les applications inutiles de l'ordinateur principal et signalez le problème. |

**Méthode :** lisez le message d'erreur, notez-le, puis demandez de l'aide. Ne changez pas plusieurs paramètres en même temps.

## 18. Travail à rendre

Créez un dossier nommé `TP-Hyper-V-Windows11` et placez-y :

1. **Capture 1 :** la machine `Windows11-TP` visible dans le Gestionnaire Hyper-V.
2. **Capture 2 :** le Bureau Windows 11 avec le fichier `test-vm.txt` visible.

Montrez également au formateur que vous savez démarrer et arrêter la machine virtuelle.

## 19. Critères de réussite

| Critère observable | Réussi |
|---|:---:|
| La machine `Windows11-TP` existe dans Hyper-V. | ☐ |
| Elle utilise la génération 2. | ☐ |
| Elle dispose de 4096 Mo de RAM et d'un disque d'au moins 64 Go. | ☐ |
| Le démarrage sécurisé et le TPM virtuel sont activés. | ☐ |
| Windows 11 démarre et affiche son Bureau. | ☐ |
| Le fichier `test-vm.txt` est créé et peut être rouvert. | ☐ |
| La machine virtuelle est arrêtée correctement. | ☐ |
| Les deux captures d'écran sont fournies. | ☐ |

## 20. Bilan

Vous avez créé un ordinateur virtuel, configuré ses ressources, installé Windows 11 et vérifié son fonctionnement. Ces gestes sont utiles pour préparer des postes de test dans un service informatique.

## Sources utiles

- [Microsoft Learn : installer Hyper-V](https://learn.microsoft.com/fr-fr/windows-server/virtualization/hyper-v/get-started/Install-Hyper-V)
- [Microsoft Learn : choisir la génération d'une machine virtuelle](https://learn.microsoft.com/fr-fr/windows-server/virtualization/hyper-v/plan/should-i-create-a-generation-1-or-2-virtual-machine-in-hyper-v)
- [Microsoft : télécharger Windows 11](https://www.microsoft.com/fr-fr/software-download/windows11)

*Note formateur : préparer l'ISO et le réseau à l'avance. Prévoir une validation après chaque étape pour accompagner les apprenants qui ont besoin de davantage de temps.*
