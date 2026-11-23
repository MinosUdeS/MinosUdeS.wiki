# Déverminage - Vérification de l'alimentation de l'AMR

## Vérifications préliminaires

### 1. Mise à la terre du système 24 V
- Vérifier que le **0 V de l'alimentation 24 V** est correctement relié à la **terre (GND/PE)**.
- S'assurer que la connexion est solide et conforme au schéma électrique.

### 2. Vérification des protections
- Vérifier que tous les **disjoncteurs** sont en position **ON**.
- Vérifier qu'aucune protection n'est déclenchée.

### 3. Vérification de l'alimentation 48 V
- Mesurer la tension d'alimentation des moteurs et confirmer la présence de **48 VDC**.
- Vérifier que les **DEL des moteurs** sont allumées.

#### Si un moteur n'a pas de DEL allumée :
- Vérifier la présence du **48 VDC** à son entrée.
- Vérifier le câblage d'alimentation.
- Vérifier l'état et l'enclenchement des connecteurs.
- S'assurer qu'aucune broche n'est endommagée ou mal insérée.

### 4. Vérification de l'alimentation 24 V
- Mesurer la tension du bus de distribution et confirmer la présence de **24 VDC**.
- Vérifier que tous les équipements alimentés en 24 V sont sous tension.

#### Si un équipement n'est pas alimenté :
- Vérifier la présence du **24 VDC** à son entrée.
- Vérifier le câblage jusqu'à l'équipement.
- Vérifier l'état du **fusible** associé.
- Remplacer le fusible s'il est brûlé et identifier la cause avant la remise sous tension.

### 5. Vérification globale
- Confirmer que tous les équipements du robot sont alimentés :
  - Contrôleur principal
  - Variateurs de moteurs
  - Capteurs
  - Caméras
  - Modules de sécurité
  - Réseau industriel et équipements de communication
