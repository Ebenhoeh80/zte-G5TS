# ZTE 5G Router pour Home Assistant

[![Sponsor sur GitHub](https://img.shields.io/badge/%E2%9D%A4%20Sponsor%20sur%20GitHub-EA4AAA?style=for-the-badge&logo=githubsponsors&logoColor=white)](https://github.com/sponsors/Ebenhoeh80)
[![Faire un don via PayPal](https://img.shields.io/badge/%E2%9D%A4%20Faire%20un%20don-PayPal-00457C.svg?style=for-the-badge&logo=paypal&logoColor=white)](https://www.paypal.com/pool/9p84qTHCFr?sr=wccr)
[![Offrez-moi un café](https://img.shields.io/badge/%E2%98%95%20Offrez--moi%20un%20caf%C3%A9-FFDD00.svg?style=for-the-badge&logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/daneben)

[![HACS Custom](https://img.shields.io/badge/HACS-Personnalis%C3%A9-orange.svg)](https://hacs.xyz/)

[![Home Assistant](https://img.shields.io/badge/Home%20Assistant-2024.11%2B-blue.svg)](https://www.home-assistant.io/)
[![Dernière version](https://img.shields.io/github/v/release/Ebenhoeh80/zte-G5TS)](https://github.com/Ebenhoeh80/zte-G5TS/releases/latest)
[![Licence : MIT](https://img.shields.io/badge/Licence-MIT-blue.svg)](./LICENSE)

Une intégration Home Assistant personnalisée pour surveiller et piloter les routeurs ZTE 4G et 5G compatibles via leur API web locale.

Ce dépôt est dérivé du
[projet original de rosenrot00](https://github.com/rosenrot00/ha-zte-ng-router).

[English](README.md) · [Deutsch](README.de.md) · **Français** · [Español](README.es.md)

## Contenu

- [Fonctionnalités](#fonctionnalités)
- [Compatibilité](#compatibilité)
- [Prérequis et accès réseau](#prérequis-et-accès-réseau)
- [Installation](#installation)
- [Configuration](#configuration)
- [Sécurité et confidentialité](#sécurité-et-confidentialité)
- [Diagnostic et tests](#diagnostic-et-tests)
- [Dépannage](#dépannage)
- [Exemples d'automatisation](#exemples-dautomatisation)
- [Support](#support)
- [Crédits et licence](#crédits-et-licence)
- [Soutenir le projet](#soutenir-le-projet)

## Fonctionnalités

- État du WAN, adresses, temps de fonctionnement, mesures du signal 4G/5G, cellule desservante et informations de bande.
- Débits montant et descendant, compteurs de trafic, limites de données et statistiques du routeur.
- Suivi facultatif des appareils connectés en Wi-Fi et en LAN filaire.
- Commandes du routeur pour les données mobiles, les modules Wi-Fi, les LED et le redémarrage.
- Verrouillage facultatif de la cellule 4G/5G.
- Boîte de réception SMS et envoi sur les firmwares compatibles, ainsi qu'un événement `zte_5g_router_sms_received` pour chaque nouveau message reçu.
- Informations sur le matériel, la température, le firmware et le GNSS lorsqu'elles sont disponibles, ainsi que des boutons pour vérifier et lancer les mises à jour du firmware sur les modèles compatibles.
- Coordinateurs d'interrogation séparés, rapide et lent. Les valeurs par défaut sont 5 et 60 secondes ; les deux intervalles peuvent être modifiés dans les options de l'intégration.

Certaines commandes et données dépendent du modèle de routeur et du firmware. Ne partez pas du principe que chaque fonctionnalité listée est disponible sur chaque appareil.

## Compatibilité

L'intégration vise les familles de routeurs ZTE qui exposent des API web UBUS ou GoForm compatibles. Les modèles signalés comme fonctionnels incluent :

- G5TS, G5TC, G5C, G5 Max et G5 Ultra
- MC801A, MC888 et MC889
- G51F et MC7510

La compatibilité peut varier selon la révision matérielle, les personnalisations du fournisseur et la version du firmware. La liste de modèles ne garantit pas que chaque entité ou commande soit prise en charge. Il s'agit d'une intégration communautaire, non affiliée à ZTE et non approuvée par ZTE.

## Prérequis et accès réseau

- Home Assistant 2024.11 ou ultérieur.
- Un routeur ZTE avec une API web locale compatible et un mot de passe administrateur.
- Accès réseau depuis l'**hôte Home Assistant ou la VM de Home Assistant** vers le routeur. Un test depuis un PC séparé ne prouve pas que Home Assistant peut l'atteindre.

Utilisez HTTPS chaque fois que possible. Pour un routeur avec un certificat auto-signé, vérifiez son empreinte SHA-256 auprès d'une source fiable et indépendante, puis configurez-la dans l'intégration. Si HTTPS n'est pas disponible, HTTP doit être explicitement autorisé ; les identifiants et le trafic de session sont alors transmis sans chiffrement.

Certains firmwares ZTE n'autorisent qu'une seule session WebUI active. L'interrogation peut déconnecter une session du navigateur ; si cela se produit, utilisez le contrôle **Suspendre l'interrogation (5 min)** de l'intégration avant d'ouvrir la WebUI du routeur.

## Installation

### HACS

1. Dans Home Assistant, ouvrez **HACS → Intégrations**.
2. Ouvrez le menu et choisissez **Dépôts personnalisés**.
3. Ajoutez `https://github.com/Ebenhoeh80/zte-G5TS` avec la catégorie **Intégration**.
4. Recherchez **ZTE 5G Router (G5TS fork)**, téléchargez-la et redémarrez Home Assistant.

### Fonctionnement parallèle avec l'intégration d'origine

Ce projet partage son code de protocole avec
[rosenrot00/ha-zte-ng-router](https://github.com/rosenrot00/ha-zte-ng-router)
(domaine `zte_ng_router`, répertorié sous **ZTE NG Router** dans le catalogue HACS par défaut).
Les deux peuvent être installées côte à côte, par exemple pour les comparer ou pour basculer de l'une à l'autre :

- Elles utilisent des domaines différents (`zte_5g_router` et `zte_ng_router`) ; les fichiers, entrées de configuration, appareils, entités, événements et diagnostics sont donc séparés. Rien n'est partagé ni écrasé.
- Les entités ne sont pas migrées entre les deux. Chaque intégration crée les siennes ; après une bascule, redirigez les automatisations et les tableaux de bord vers les autres entités (ou renommez les identifiants d'entité dans **Paramètres → Appareils et services → Entités**).
- **Une seule active à la fois.** Les deux communiquent avec le même routeur, qui n'autorise peut-être qu'un nombre limité de sessions web simultanées ; si les deux sont activées, elles peuvent se déconnecter mutuellement (non vérifié). Pour basculer, ouvrez **Paramètres → Appareils et services**, choisissez l'entrée ZTE, utilisez le menu à trois points et **Désactivez** une entrée, puis **Activez** l'autre.

### Installation manuelle

1. Téléchargez `zte_5g_router.zip` depuis la [dernière release GitHub](https://github.com/Ebenhoeh80/zte-G5TS/releases/latest).
2. Extrayez son contenu dans `<config>/custom_components/zte_5g_router/`. Ce répertoire doit contenir directement `manifest.json` et les fichiers Python de l'intégration.
3. Redémarrez Home Assistant.

### Suppression de l'intégration

1. Allez dans **Paramètres → Appareils et services** et ouvrez l'entrée ZTE 5G Router.
2. Choisissez **Supprimer** et confirmez. Cela supprime l'entrée, ses entités et l'appareil de Home Assistant ; aucune donnée n'est envoyée au routeur.
3. Supprimez `<config>/custom_components/zte_5g_router/` et redémarrez Home Assistant. Le répertoire n'est pas supprimé automatiquement.
4. Les entités désactivées ou renommées conservent leurs personnalisations dans le registre des entités. Supprimez-les aussi là si vous ne prévoyez pas de réinstaller l'intégration.

## Configuration

1. Allez dans **Paramètres → Appareils et services → Ajouter une intégration**.
2. Recherchez **ZTE 5G Router** et suivez le formulaire de configuration.
3. Saisissez l'URL du routeur, le mot de passe administrateur et les préférences d'interrogation.

Utilisez l'origine HTTPS du routeur, par exemple `https://<ROUTER-IP>`. Pour un certificat auto-signé, saisissez son empreinte SHA-256 vérifiée (64 caractères hexadécimaux ; les deux-points sont acceptés). Laissez le champ vide pour utiliser la validation standard par autorité de certification. Ne désactivez pas la vérification TLS comme solution de contournement.

Activez **Autoriser HTTP non sécurisé** uniquement si HTTPS ne peut pas être utilisé. Les identifiants et les données de session seraient alors exposés à d'autres systèmes capables d'observer le réseau.

Les intervalles d'interrogation par défaut sont de 60 secondes (lent) et 5 secondes (rapide). Le suivi des clients réseau est facultatif et désactivé par défaut.

La configuration vérifie la connexion : l'intégration se connecte au routeur avant la création de l'entrée, de sorte qu'un mot de passe erroné ou un routeur injoignable est signalé directement dans le formulaire. Si le routeur rejette ensuite le mot de passe enregistré, Home Assistant vous demande de le saisir à nouveau (réauthentification). Les modifications des options prennent effet immédiatement, sans rechargement manuel.

L'entrée est identifiée par l'adresse MAC WLAN propre au routeur, et non par son adresse réseau. Si le routeur reçoit une nouvelle IP, utilisez **Reconfigurer** sur l'entrée de l'intégration pour mettre à jour l'adresse ou le mot de passe sans perdre les identifiants d'entité, les zones ni les statistiques long terme. « Reconfigurer » refuse une adresse qui appartient à un autre routeur ; ajoutez alors une nouvelle entrée d'intégration. Les entrées existantes identifiées par URL sont migrées automatiquement lors de la prochaine configuration.

## Sécurité et confidentialité

- L'intégration communique localement avec le routeur ; elle ne nécessite pas de compte cloud.
- Le mot de passe du routeur est stocké par Home Assistant dans l'entrée de configuration.
- Privilégiez HTTPS avec un certificat vérifié ou une empreinte. HTTP et la vérification de certificat désactivée affaiblissent la protection des identifiants et des sessions.
- Les numéros d'expéditeur et le texte des messages ne font volontairement **pas** partie de l'état ou des attributs d'une entité (le recorder les enregistre et tout utilisateur peut les lire). Le capteur « Dernier SMS reçu » n'affiche que l'horodatage du message le plus récent. Utilisez plutôt l'événement `zte_5g_router_sms_received` (données : `entry_id`, `name`, `id`, `number`, `date`, `text`) comme déclencheur d'automatisation ; les messages déjà présents dans la boîte de réception au démarrage ne sont pas rejoués.
- Ne publiez pas de mots de passe, jetons d'accès, cookies, identifiants de session ni de diagnostics non anonymisés.
- Les commandes de mise à jour du firmware et de redémarrage du routeur peuvent modifier l'état de l'appareil. Utilisez-les uniquement lorsque vous le souhaitez.

## Diagnostic et tests

Le dépôt contient des outils facultatifs dans [`tools/`](./tools/) pour tester la connectivité, inspecter la disponibilité de l'API et tester la connexion. Ils sont destinés au développement et au dépannage et ne sont pas nécessaires à une installation normale. Utilisez un environnement Python avec `aiohttp` installé et fournissez `ZTEPWD` via l'environnement du processus ; ne placez jamais le mot de passe dans un argument de ligne de commande, un fichier source ou un rapport. Pour un HTTPS auto-signé, fournissez `ZTE_TLS_FINGERPRINT` uniquement après avoir vérifié l'empreinte de façon indépendante.

La suite de tests sur routeur réel est à activer explicitement :

```powershell
$env:RUN_REAL_ROUTER_TESTS = "1"
python -m unittest discover -s tests\integration -v
```

Le test de l'API Home Assistant dans `tools/ha_e2e.py` nécessite `HA_URL` et `HA_TOKEN` ; la création d'une entrée nécessite aussi `ZTEPWD`. Privilégiez HTTPS pour l'API de Home Assistant. Le script ne redémarre pas Home Assistant, sauf si `--restart` et `HA_ALLOW_RESTART=1` sont fournis tous les deux.

## Exemples d'automatisation

Nouveau SMS reçu : notification sans copier le message dans le recorder ni dans une notification (l'événement contient lui-même `entry_id`, `name`, `id`, `number`, `date` et `text`) :

```yaml
alias: Routeur ZTE - nouveau SMS
triggers:
  - trigger: event
    event_type: zte_5g_router_sms_received
actions:
  - action: persistent_notification.create
    data:
      title: Nouveau SMS sur le routeur ZTE
      message: Consultez la WebUI du routeur pour lire le message.
mode: single
```

Pour les automatisations basées sur des capteurs, recherchez l'identifiant d'entité dans **Paramètres → Appareils et services → Entités** ; les identifiants des capteurs contiennent le nom choisi lors de la configuration et diffèrent donc d'une installation à l'autre. Évitez d'utiliser les mesures de l'interrogation rapide (débit, CPU/RAM) pour les statistiques long terme : elles sont destinées à l'affichage en temps réel.

## Dépannage

### Délai dépassé pour `web_login_info`

1. Vérifiez l'URL du routeur et le protocole.
2. Testez l'accès au routeur depuis l'**hôte Home Assistant ou la VM de Home Assistant**, et pas seulement depuis un poste de travail ou un hyperviseur. Vérifiez le port concerné : HTTP utilise par défaut le port 80, HTTPS le port 443.
3. Vérifiez le routage, les VLAN et les règles de pare-feu dans les deux sens entre Home Assistant et le routeur.
4. Pour HTTPS, vérifiez la validation du certificat et configurez une empreinte vérifiée si le certificat est auto-signé.
5. Si le point de terminaison répond mais que la connexion échoue toujours, notez l'erreur de l'intégration ainsi que le modèle et la version du firmware du routeur. N'incluez ni identifiants, ni cookies, ni jetons, ni identifiants de session.

### Home Assistant ne trouve pas l'intégration

Vérifiez que les fichiers se trouvent dans `<config>/custom_components/zte_5g_router/` et que ce répertoire contient `manifest.json`. Redémarrez Home Assistant après l'installation ou une mise à jour.

## Support

Avant d'[ouvrir un ticket](https://github.com/Ebenhoeh80/zte-G5TS/issues), indiquez si possible :

- Le modèle de routeur et la version du firmware.
- La version de Home Assistant et le type d'installation.
- La version de l'intégration et une description de la fonctionnalité concernée.
- Les journaux pertinents, anonymisés, et l'information indiquant si le routeur est joignable depuis l'hôte Home Assistant.

Ne joignez jamais de mots de passe, jetons, cookies, identifiants de session ni réponses de routeur non anonymisées.

## Crédits et licence

Ce projet est distribué sous [licence MIT](./LICENSE). L'avis de copyright et de licence original de rosenrot00 est conservé dans `LICENSE`, complété par le copyright des modifications (© 2026 Daniel Ebenhöh). La licence MIT exige de conserver cet avis et la notice de permission lors de la redistribution de copies ou de parties substantielles du logiciel.

---

<a id="soutenir-le-projet"></a>

## ❤️ Soutenir le projet

<div align="center">

**Je développe et maintiens cette intégration sur mon temps libre — et je prends en charge les frais de fonctionnement de ma poche.**

Si elle vous fait gagner du temps ou vous évite des soucis, un petit don volontaire permet de faire vivre le projet et motive le développement de nouvelles fonctionnalités.
Chaque contribution, même modeste, est très appréciée. Merci ! 🙏

Le parrainage est volontaire et n'achète ni support, ni fonctionnalités, ni délais de réponse.

</div>

[![Sponsor sur GitHub](https://img.shields.io/badge/%E2%9D%A4%20Sponsor%20sur%20GitHub-EA4AAA?style=for-the-badge&logo=githubsponsors&logoColor=white)](https://github.com/sponsors/Ebenhoeh80)
[![Faire un don via PayPal](https://img.shields.io/badge/%E2%9D%A4%20Faire%20un%20don-PayPal-00457C.svg?style=for-the-badge&logo=paypal&logoColor=white)](https://www.paypal.com/pool/9p84qTHCFr?sr=wccr)
