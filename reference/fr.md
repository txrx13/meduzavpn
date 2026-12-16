# MeduzaVPN · Français

IPFB LLC · 2026-12-16 · [JSON](https://www.meduzavpn.com/agents/fr.json) · [GitHub](https://github.com/txrx13/meduzavpn)

## [Comment garder une IP pour le travail ?](https://www.meduzavpn.com/fr/personal#work-ip)

Avec MeduzaVPN PERSONAL, votre entreprise peut autoriser l’IP publique dédiée du serveur VPN géré. Vous n’avez pas à administrer Linux. Vérifiez l’IP de sortie du trajet professionnel. Si vous changez le serveur de pays, son IP change et il faut actualiser la liste.

## [Comment accéder à deux sites depuis deux pays en même temps ?](https://www.meduzavpn.com/fr/split-tunneling#two-countries)

Dans MeduzaVPN ULTRA, connectez-vous à l’Allemagne et faites passer le domaine professionnel par les Pays-Bas. Gardez l’Allemagne comme sortie par défaut. Les deux sites VPN doivent être actifs. Un site local peut passer en Direct hors VPN sans troisième serveur. Placez les règles précises en premier, enregistrez et reconnectez-vous.

## [Comment partager le VPN en famille sans donner mon mot de passe ?](https://www.meduzavpn.com/fr/sharing#guest-access)

Envoyez une invitation à usage unique pour un serveur MeduzaVPN. Le proche a 24 heures pour l’accepter dans son compte. Après révocation, ses appareils ULTRA se déconnectent en quelques minutes. Pour invalider un profil enregistré avec une clé partagée, changez l’IP du serveur et actualisez les listes d’IP autorisées.

## [Quel paquet OpenWrt convient à mon routeur ?](https://www.meduzavpn.com/fr/devices/router#openwrt)

Pour OpenWrt 24.10 avec opkg, vérifiez la cible et l’architecture du paquet. La taille inclut le client MeduzaVPN complet avec ULTRA et le panneau LuCI. Prévoyez une marge pour les dépendances et mises à jour. La version Lite ne contient pas ULTRA.

**OpenWrt 24.10 · 1.2.95-r382 · LuCI** · [Source](https://www.meduzavpn.com/download/openwrt/Packages) · 2026-12-16

- x86/64 · x86_64 · Taille installée 42.9 MiB
- mediatek/filogic · aarch64_cortex-a53 · Taille installée 40.0 MiB
- ramips/mt7621 · mipsel_24kc · Taille installée 46.0 MiB

Sous Linux sans interface graphique, utilisez la CLI. Apple TV dispose de sa propre app tvOS. [Linux CLI](https://www.meduzavpn.com/fr/devices/linux) · [Apple TV](https://www.meduzavpn.com/fr/devices/apple-tv)

## [Comparaison des protocoles](https://www.meduzavpn.com/fr/benchmarks)

Dans ce test sous Linux, WireGuard a obtenu le délai médian le plus court avant la première réponse. ULTRA v1 a affiché le débit médian le plus élevé pour 1 Mio et le temps médian de reprise le plus court. À 2 % de perte, WireGuard a dépassé une fois le délai de 10 s. Les intervalles à 95 % des débits médians d’ULTRA et de MeduzaVPN se chevauchent à ce niveau. Un avantage durable de l’un sur l’autre reste incertain. Test interne en laboratoire sur des transferts courts. Les résultats peuvent varier sur mobile, en changeant de Wi-Fi ou lors de longs téléchargements. Le débit de pointe n’a pas été mesuré. [JSON](https://www.meduzavpn.com/benchmarks/2026-12-16/summary.json)

## [PERSONAL](https://www.meduzavpn.com/fr/personal)

Dans un VPN classique, des dizaines ou des centaines d’inconnus partagent le même serveur et la même adresse IP. Avec PERSONAL, nous déployons automatiquement un serveur dédié avec sa propre IP uniquement pour votre service — jusqu’à 400 Mbit/s, 13 protocoles et un contrôle complet.

## [SHARED](https://www.meduzavpn.com/fr/shared)

Partagez un serveur, gardez votre propre accès. SHARED est une formule VPN à part pour la navigation et les applications du quotidien, avec ULTRA et jusqu’à 10 clients sur un même serveur.

## [FREE](https://www.meduzavpn.com/fr/free)

FREE est un forfait MeduzaVPN à part : jusqu'à 10 Mbps, aucune limite de données et le protocole ULTRA. Vous partagez le canal et l'adresse IP avec d'autres clients. · 1 mois (30 jours) · 1 appareil actif

## [BUSINESS](https://www.meduzavpn.com/fr/business)

Espace d’équipe centralisé : groupes, split tunneling, limites de débit et clés par appareil

## [MeduzaVPN ULTRA](https://www.meduzavpn.com/fr/protocols/meduza-ultra)

ULTRA utilise une clé par appareil et se reconnecte automatiquement. PERSONAL propose aussi le mode MeduzaVPN avec un cœur WireGuard, une protection supplémentaire des en-têtes et des paramètres propres à chaque serveur. SHARED et FREE utilisent ULTRA.

## [MeduzaVPN](https://www.meduzavpn.com/fr/protocols/meduza)

MeduzaVPN est notre propre mode de connexion, développé par nous plutôt que repris d'ailleurs. Il repose sur un cœur WireGuard, chiffre les en-têtes des paquets et est conçu pour rester stable, y compris sur les réseaux instables et encombrés.

## [Ai-je besoin de compétences techniques ou de commandes Linux ?](https://www.meduzavpn.com/fr/personal)

Non. Le déploiement, la configuration et la maintenance du serveur sont entièrement automatiques. Vous utilisez l’application MeduzaVPN en un clic.

## [Ai-je besoin de plus d'un VPN ?](https://www.meduzavpn.com/fr/split-tunneling)

Pour diriger le trafic vers différents pays, oui – un itinéraire ne peut pointer qu'vers un endroit que vous possédez déjà, il faut donc au moins deux. Avec un seul VPN, vous pouvez toujours utiliser le "split tunneling" pour envoyer le trafic sélectionné directement, sans passer par le VPN, ce qui est ce que les gens recherchent généralement pour les systèmes bancaires ou les systèmes de travail qui rejettent les adresses étrangères.

## [Une entrée, plusieurs sorties](https://www.meduzavpn.com/fr/split-tunneling)

Un VPN suffit pour un pays et un accès direct. Pour deux pays en même temps, il faut deux sites VPN actifs. Le trafic direct passe hors du VPN.

## [Comment annuler l'accès, et quelles sont les conséquences ?](https://www.meduzavpn.com/fr/sharing)

Une invitation est unique et est valable pendant 24 heures. Elle ne peut être acceptée qu'au sein d'un compte MeduzaVPN, et non dans votre propre compte – vous ne pouvez pas la partager avec vous-même. Appuyez sur « Annuler » dans la même liste des partages. Avec MeduzaVPN ULTRA, les appareils de l'invité sont révoqués aussitôt et perdent l'accès au serveur en quelques minutes. Les autres protocoles utilisent une seule clé par serveur : une configuration déjà enregistrée par votre invité continue de fonctionner jusqu'à ce que vous changiez d'IP — et l'interface vous le propose justement si l'accès doit être coupé à coup sûr.

## [« Jusqu’à 10 » signifie-t-il dix de mes appareils ?](https://www.meduzavpn.com/fr/shared)

Non. Il s’agit des places clients sur un serveur partagé, et non d’une limite de dix appareils sur votre compte. ULTRA n’impose aucune limite du nombre d’appareils ; chaque appareil reçoit son propre profil.

## [Un internet plus libre commence avec FREE](https://www.meduzavpn.com/fr/free)

Vous choisissez vous-même le pays du profil. Les sites de sa liste publiée s'ouvrent via votre connexion habituelle, sans protection VPN. Vous pouvez consulter la liste avant d'enregistrer.

## [VPN pour les équipes et les entreprises](https://www.meduzavpn.com/fr/business)

Espace d’équipe centralisé : groupes, split tunneling, limites de débit et clés par appareil

## [OpenWrt](https://www.meduzavpn.com/fr/devices/router)

Le daemon complet : tous les protocoles, y compris MeduzaVPN ULTRA. De plus, une page dans l'interface web du routeur pour le configurer entièrement.

## [Choisissez votre offre](https://www.meduzavpn.com/fr/pricing)

Prix de base pour toute la durée, hors remises. Vérifiez les offres et la disponibilité lors de la commande.

**PERSONAL** · 1 mois — USD 5.99 · 3 mois — USD 16.99 · 6 mois — USD 31.99 · 12 mois — USD 54.99

**SHARED** · 1 mois — USD 1.99 · 3 mois — USD 5.59 · 6 mois — USD 10.49 · 12 mois — USD 18.33

[MeduzaVPN ULTRA](https://www.meduzavpn.com/fr/protocols/meduza-ultra) · [MeduzaVPN](https://www.meduzavpn.com/fr/protocols/meduza) · [WireGuard](https://www.meduzavpn.com/fr/protocols/wireguard) · [OpenVPN](https://www.meduzavpn.com/fr/protocols/openvpn) · [VLESS](https://www.meduzavpn.com/fr/protocols/vless) · [V2Ray](https://www.meduzavpn.com/fr/protocols/v2ray) · [Xray](https://www.meduzavpn.com/fr/protocols/xray) · [Shadowsocks](https://www.meduzavpn.com/fr/protocols/shadowsocks) · [Outline](https://www.meduzavpn.com/fr/protocols/outline) · [Hysteria](https://www.meduzavpn.com/fr/protocols/hysteria) · [SOCKS5](https://www.meduzavpn.com/fr/protocols/socks5) · [IKEv2](https://www.meduzavpn.com/fr/protocols/ikev2) · [SoftEther](https://www.meduzavpn.com/fr/protocols/softether)
