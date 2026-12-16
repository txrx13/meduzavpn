# MeduzaVPN · Deutsch

IPFB LLC · 2026-12-16 · [JSON](https://www.meduzavpn.com/agents/de.json) · [GitHub](https://github.com/txrx13/meduzavpn)

## [Wie nutze ich eine feste IP für die Arbeit?](https://www.meduzavpn.com/de/personal#work-ip)

Mit MeduzaVPN PERSONAL kann die IT die dedizierte öffentliche IP des verwalteten VPN-Servers freigeben. Sie müssen Linux nicht selbst betreuen. Prüfen Sie die Ausgangs-IP der Arbeitsroute. Bei einem Länderwechsel ändert sich die Server-IP und die Freigabe muss aktualisiert werden.

## [Wie verwende ich für zwei Websites gleichzeitig verschiedene Länder?](https://www.meduzavpn.com/de/split-tunneling#two-countries)

Verbinden Sie sich in MeduzaVPN ULTRA mit Deutschland und leiten Sie die Arbeitsdomain über die Niederlande. Deutschland bleibt der Standardausgang. Beide Standorte müssen aktiv sein. Eine lokale Website kann ohne dritten Server per Direct am VPN vorbeilaufen. Setzen Sie spezifische Regeln zuerst, speichern Sie und verbinden Sie sich erneut.

## [Wie teile ich das VPN mit der Familie ohne mein Passwort?](https://www.meduzavpn.com/de/sharing#guest-access)

Senden Sie eine einmalige Einladung für einen MeduzaVPN-Server. Der Gast hat 24 Stunden, um sie im eigenen Konto anzunehmen. Nach dem Widerruf werden seine ULTRA-Geräte innerhalb weniger Minuten getrennt. Um ein gespeichertes Profil mit gemeinsamem Schlüssel zu sperren, ändern Sie die Server-IP und aktualisieren Sie die IP-Freigaben.

## [Welches OpenWrt-Paket passt zu meinem Router?](https://www.meduzavpn.com/de/devices/router#openwrt)

Prüfen Sie bei OpenWrt 24.10 mit opkg die Zielplattform und die Paketarchitektur. Die Größe umfasst den vollständigen MeduzaVPN-Client mit ULTRA und die LuCI-Oberfläche. Abhängigkeiten und Updates brauchen zusätzlichen Platz. Lite enthält kein ULTRA.

**OpenWrt 24.10 · 1.2.95-r382 · LuCI** · [Quelle](https://www.meduzavpn.com/download/openwrt/Packages) · 2026-12-16

- x86/64 · x86_64 · Installierte Größe 42.9 MiB
- mediatek/filogic · aarch64_cortex-a53 · Installierte Größe 40.0 MiB
- ramips/mt7621 · mipsel_24kc · Installierte Größe 46.0 MiB

Für Linux ohne grafische Oberfläche gibt es die CLI. Apple TV hat eine eigene tvOS-App. [Linux CLI](https://www.meduzavpn.com/de/devices/linux) · [Apple TV](https://www.meduzavpn.com/de/devices/apple-tv)

## [Protokollvergleich](https://www.meduzavpn.com/de/benchmarks)

Im Linux-Test hatte WireGuard die kürzeste mediane Zeit bis zur ersten Antwort. ULTRA v1 erreichte beim Download von 1 MiB die höchste mediane Datenrate und die kürzeste mediane Erholungszeit. Bei 2 % Verlust überschritt WireGuard einmal die Frist von 10 s. Die 95-%-Intervalle für den medianen Durchsatz von ULTRA und MeduzaVPN überlappen sich hier. Ein dauerhafter Vorteil gegenüber dem jeweils anderen ist damit nicht belegt. Eigener Labortest mit kurzen Übertragungen. Mobilfunk, WLAN-Wechsel und lange Downloads können andere Ergebnisse liefern. Die Spitzengeschwindigkeit wurde nicht gemessen. [JSON](https://www.meduzavpn.com/benchmarks/2026-12-16/summary.json)

## [PERSONAL](https://www.meduzavpn.com/de/personal)

Bei einem herkömmlichen VPN teilen sich Dutzende oder Hunderte Fremde denselben Server und dieselbe IP-Adresse. Mit PERSONAL stellen wir automatisch einen eigenen Server mit eigener IP nur für Ihren Dienst bereit — mit bis zu 400 Mbit/s, 13 Protokollen und voller Kontrolle.

## [SHARED](https://www.meduzavpn.com/de/shared)

Server teilen, eigenen Zugang behalten. SHARED ist ein eigener VPN-Tarif für alltägliches Surfen und Apps – mit ULTRA und bis zu 10 Kunden auf einem Server.

## [FREE](https://www.meduzavpn.com/de/free)

FREE ist ein eigener MeduzaVPN-Tarif: bis zu 10 Mbit/s, kein Datenlimit und das ULTRA-Protokoll. Kanal und IP-Adresse teilen Sie mit anderen Kunden. · 1 Monat (30 Tage) · 1 aktives Gerät

## [BUSINESS](https://www.meduzavpn.com/de/business)

Zentraler Team-Workspace: Gruppen, Split-Tunneling, Tempolimits & Einzelschlüssel pro Gerät

## [MeduzaVPN ULTRA](https://www.meduzavpn.com/de/protocols/meduza-ultra)

ULTRA verwendet pro Gerät einen eigenen Schlüssel und verbindet sich automatisch neu. PERSONAL bietet auch den Modus MeduzaVPN mit WireGuard-Kern, zusätzlichem Schutz der Paketheader und serverspezifischen Parametern. SHARED und FREE nutzen ULTRA.

## [MeduzaVPN](https://www.meduzavpn.com/de/protocols/meduza)

MeduzaVPN ist unser eigener Verbindungsmodus, den wir selbst entwickelt und nicht von anderen übernommen haben. Er basiert auf einem WireGuard-Kern, verschlüsselt die Paket-Header und ist darauf ausgelegt, stabil zu bleiben, auch in instabilen und überlasteten Netzwerken.

## [Muss ich mich mit Linux oder Serverbefehlen auskennen?](https://www.meduzavpn.com/de/personal)

Nein. Bereitstellung, Einrichtung und Wartung des Servers laufen vollautomatisch. Sie nutzen die MeduzaVPN-App genauso einfach wie jeden gewohnten Dienst.

## [Benötige ich mehr als einen VPN?](https://www.meduzavpn.com/de/split-tunneling)

Um Datenverkehr aus verschiedenen Ländern zu leiten – ja – kann eine Route nur auf einen Ort verweisen, den man bereits besitzt, daher benötigt man mindestens zwei. Mit einem einzelnen VPN kann man jedoch weiterhin Split-Tunneling nutzen, um ausgewählten Datenverkehr direkt, ohne das VPN, zu leiten – was die meisten Leute für Bankgeschäfte oder Arbeitsumgebungen suchen, die ausländische Adressen ablehnen.

## [Eine Einleitung, viele Ausgänge](https://www.meduzavpn.com/de/split-tunneling)

Ein VPN reicht für ein Land und direkte Verbindungen. Für zwei VPN-Länder gleichzeitig sind zwei aktive Standorte nötig. Direkter Datenverkehr läuft außerhalb des VPN.

## [Wie kann ich den Zugriff widerrufen, und was passiert dann?](https://www.meduzavpn.com/de/sharing)

Eine Einladung ist einmalig und gilt 24 Stunden. Sie kann nur innerhalb eines MeduzaVPN-Kontos angenommen werden – nicht in Ihrem eigenen – Sie können sie nicht mit sich selbst teilen. Drücken Sie in derselben Liste der Freigaben auf „Aufheben“. Bei MeduzaVPN ULTRA werden die Geräte des Gastes sofort gesperrt und verlieren innerhalb weniger Minuten den Zugang zum Server. Andere Protokolle verwenden einen Schlüssel pro Server, daher funktioniert eine Konfiguration, die Ihr Gast bereits gespeichert hat, weiter, bis Sie die IP ändern – und die Oberfläche bietet genau das an, wenn der Zugriff sicher geschlossen werden soll.

## [Bedeutet „bis zu 10“ zehn meiner Geräte?](https://www.meduzavpn.com/de/shared)

Nein. Gemeint sind Kundenplätze auf einem gemeinsamen Server, nicht eine Begrenzung auf zehn Geräte in Ihrem Konto. Mit ULTRA gibt es keine Begrenzung der Geräteanzahl; jedes Gerät erhält ein eigenes Profil.

## [Ein freieres Internet beginnt mit FREE](https://www.meduzavpn.com/de/free)

Das Profilland wählen Sie selbst. Websites aus der veröffentlichten Liste werden über Ihre normale Verbindung geöffnet, ohne VPN-Schutz. Die Liste können Sie vor dem Speichern ansehen.

## [VPN für Teams und Unternehmen](https://www.meduzavpn.com/de/business)

Zentraler Team-Workspace: Gruppen, Split-Tunneling, Tempolimits & Einzelschlüssel pro Gerät

## [OpenWrt](https://www.meduzavpn.com/de/devices/router)

Die vollständige Lösung: alle Protokolle, einschließlich MeduzaVPN ULTRA. Außerdem eine Seite in der Web-Oberfläche des Routers, über die Sie alles einrichten können.

## [Wählen Sie Ihren Tarif](https://www.meduzavpn.com/de/pricing)

Grundpreis für die gesamte Laufzeit vor Rabatten. Angebote und Verfügbarkeit sehen Sie bei der Bestellung.

**PERSONAL** · 1 Monat — USD 5.99 · 3 Monate — USD 16.99 · 6 Monate — USD 31.99 · 12 Monate — USD 54.99

**SHARED** · 1 Monat — USD 1.99 · 3 Monate — USD 5.59 · 6 Monate — USD 10.49 · 12 Monate — USD 18.33

[MeduzaVPN ULTRA](https://www.meduzavpn.com/de/protocols/meduza-ultra) · [MeduzaVPN](https://www.meduzavpn.com/de/protocols/meduza) · [WireGuard](https://www.meduzavpn.com/de/protocols/wireguard) · [OpenVPN](https://www.meduzavpn.com/de/protocols/openvpn) · [VLESS](https://www.meduzavpn.com/de/protocols/vless) · [V2Ray](https://www.meduzavpn.com/de/protocols/v2ray) · [Xray](https://www.meduzavpn.com/de/protocols/xray) · [Shadowsocks](https://www.meduzavpn.com/de/protocols/shadowsocks) · [Outline](https://www.meduzavpn.com/de/protocols/outline) · [Hysteria](https://www.meduzavpn.com/de/protocols/hysteria) · [SOCKS5](https://www.meduzavpn.com/de/protocols/socks5) · [IKEv2](https://www.meduzavpn.com/de/protocols/ikev2) · [SoftEther](https://www.meduzavpn.com/de/protocols/softether)
