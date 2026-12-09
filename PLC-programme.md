# Projet PLC Minos

Ce dossier contient le projet PLC du robot mobile autonome **Minos**.

- **Logiciel :** Siemens TIA Portal V20
- **Version :** État du projet au 30 novembre 2026

> ⚠️ Ce projet doit être ouvert avec **TIA Portal V20** ou une version plus récente.

- 📄 **[Minos_V20_Final (Programme PLC)](https://github.com/MinosUdeS/MinosUdeS/blob/main/Hardware/Minos_V20_Final.zip)**


<img width="377" height="589" alt="image" src="https://github.com/user-attachments/assets/3d263f2f-5f90-46a4-966a-8d2f97eb63db" />

## Structure du projet PLC

Le projet est structuré autour de plusieurs blocs principaux qui assurent la gestion des communications, de la sécurité et du comportement du robot.

| Bloc | Description |
|--------|-------------|
| **Main (OB1)** | Programme principal du PLC. C'est dans ce bloc que toutes les fonctions (**FC**) et tous les blocs fonctionnels (**FB**) du système sont appelés à chaque cycle d'exécution. |
| **FC_RECV (FC1)** | Fonction responsable de la réception des données provenant de l'IPC. |
| **FC_SEND (FC2)** | Fonction responsable de l'envoi des données du PLC vers l'IPC. |
| **FB_Communication (FB4)** | Bloc qui centralise les communications PLC ↔ IPC. Il appelle les fonctions **FC_RECV** et **FC_SEND**, puis effectue les manipulations de registres nécessaires à la communication CAN avec les contrôleurs moteurs. |
| **FB_Lumières (FB2)** | Gère l'état des voyants lumineux des boutons du robot. |
| **FB_SafetyRobotState (FB5)** | Gère les états de sécurité du robot utilisés par les autres blocs du système. |
| **FB_StateMachine (FB3)** | Machine à états principale du robot. Ce bloc contrôle les différents modes de fonctionnement et les transitions entre ceux-ci. |
| **Main_Safety_RTG1 (FB1)** | Programme de sécurité principal. Il lit les entrées de sécurité et commande les sorties de sécurité du système. |



<br>

---
<br>

← Page précédente - [sllidar_ros2](Package-sllidar_ros2) | Section suivante - [Index des packages](Packages) →