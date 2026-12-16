# MeduzaVPN · Italiano

IPFB LLC · 2026-12-16 · [JSON](https://www.meduzavpn.com/agents/it.json) · [GitHub](https://github.com/txrx13/meduzavpn)

## [Come usare un solo IP per il lavoro?](https://www.meduzavpn.com/it/personal#work-ip)

Con MeduzaVPN PERSONAL l’azienda può autorizzare l’IP pubblico dedicato del server VPN gestito. Non devi amministrare Linux. Verifica l’IP di uscita del percorso di lavoro. Se sposti il server in un altro Paese, l’IP cambia e occorre aggiornare l’elenco.

## [Come accedere a due siti da Paesi diversi nello stesso momento?](https://www.meduzavpn.com/it/split-tunneling#two-countries)

In MeduzaVPN ULTRA connettiti alla Germania e instrada il dominio di lavoro attraverso i Paesi Bassi. Mantieni la Germania come uscita predefinita. Entrambe le località devono essere attive. Un sito locale può usare Direct fuori dalla VPN senza un terzo server. Metti prima le regole specifiche, salva e riconnettiti.

## [Come condividere la VPN in famiglia senza dare la password?](https://www.meduzavpn.com/it/sharing#guest-access)

Invia un invito monouso per un server MeduzaVPN. Il familiare ha 24 ore per accettarlo dal proprio account. Dopo la revoca, i suoi dispositivi ULTRA si disconnettono in pochi minuti. Per invalidare un profilo salvato con chiave condivisa, cambia l’IP del server e aggiorna gli elenchi degli IP consentiti.

## [Quale pacchetto OpenWrt è adatto al mio router?](https://www.meduzavpn.com/it/devices/router#openwrt)

Per OpenWrt 24.10 con opkg verifica la piattaforma e l’architettura del pacchetto. Le dimensioni includono il client MeduzaVPN completo con ULTRA e il pannello LuCI. Lascia spazio per dipendenze e aggiornamenti. La versione Lite non include ULTRA.

**OpenWrt 24.10 · 1.2.95-r382 · LuCI** · [Fonte](https://www.meduzavpn.com/download/openwrt/Packages) · 2026-12-16

- x86/64 · x86_64 · Dimensioni dopo l’installazione 42.9 MiB
- mediatek/filogic · aarch64_cortex-a53 · Dimensioni dopo l’installazione 40.0 MiB
- ramips/mt7621 · mipsel_24kc · Dimensioni dopo l’installazione 46.0 MiB

Su Linux senza interfaccia grafica usa la CLI. Apple TV ha un’app dedicata per tvOS. [Linux CLI](https://www.meduzavpn.com/it/devices/linux) · [Apple TV](https://www.meduzavpn.com/it/devices/apple-tv)

## [Confronto dei protocolli](https://www.meduzavpn.com/it/benchmarks)

In questa prova su Linux, WireGuard ha registrato il tempo mediano più breve per la prima risposta. ULTRA v1 ha ottenuto la velocità mediana più alta nel download di 1 MiB e il tempo mediano di ripresa più breve. Con il 2% di perdita, WireGuard ha superato una volta il limite di 10 s. In queste condizioni gli intervalli al 95% delle velocità mediane di ULTRA e MeduzaVPN si sovrappongono. Resta incerto se uno dei due abbia un vantaggio costante. Test interno di laboratorio su trasferimenti brevi. Reti mobili, cambi di Wi-Fi e download lunghi possono dare risultati diversi. Non abbiamo misurato la velocità di picco. [JSON](https://www.meduzavpn.com/benchmarks/2026-12-16/summary.json)

## [PERSONAL](https://www.meduzavpn.com/it/personal)

In una VPN tradizionale, decine o centinaia di sconosciuti condividono lo stesso server e lo stesso indirizzo IP. Con PERSONAL attiviamo automaticamente un server dedicato con IP proprio solo per il tuo servizio — fino a 400 Mbps, 13 protocolli e controllo completo.

## [SHARED](https://www.meduzavpn.com/it/shared)

Condividi un server, mantieni il tuo accesso. SHARED è un piano VPN a sé per la navigazione e le app di ogni giorno, con ULTRA e fino a 10 clienti su un unico server.

## [FREE](https://www.meduzavpn.com/it/free)

FREE è un piano MeduzaVPN a sé: fino a 10 Mbps, nessun limite di dati e il protocollo ULTRA. Condividi il canale e l'indirizzo IP con altri clienti. · 1 mese (30 giorni) · 1 dispositivo attivo

## [BUSINESS](https://www.meduzavpn.com/it/business)

Spazio aziendale centralizzato: gruppi, split tunneling, limiti di velocità e chiavi per dispositivo

## [MeduzaVPN ULTRA](https://www.meduzavpn.com/it/protocols/meduza-ultra)

ULTRA usa una chiave per dispositivo e si riconnette automaticamente. PERSONAL offre anche la modalità MeduzaVPN con nucleo WireGuard, protezione aggiuntiva delle intestazioni e parametri per server. SHARED e FREE usano ULTRA.

## [MeduzaVPN](https://www.meduzavpn.com/it/protocols/meduza)

MeduzaVPN è la nostra modalità di connessione, sviluppata da noi piuttosto che adottata da altri. Funziona su un core WireGuard, crittografa le intestazioni dei pacchetti ed è progettata per restare stabile, anche su reti instabili e congestionate.

## [Servono competenze tecniche o comandi Linux per configurare il server?](https://www.meduzavpn.com/it/personal)

No. Creazione, configurazione e manutenzione del server avvengono in modo completamente automatico. Usi l’app MeduzaVPN con un solo pulsante.

## [Ho bisogno di più di un VPN?](https://www.meduzavpn.com/it/split-tunneling)

Per indirizzare il traffico verso paesi diversi, sì – un percorso può puntare solo a una posizione che si possiede, quindi è necessario avere almeno due. Con un singolo VPN, è comunque possibile utilizzare il "split tunneling" per inviare il traffico selezionato direttamente, senza il VPN, il che è quello che la maggior parte delle persone desidera per sistemi bancari o di lavoro che rifiutano indirizzi esteri.

## [Un accesso, molte uscite](https://www.meduzavpn.com/it/split-tunneling)

Una VPN basta per un paese e l’accesso diretto. Per uscire da due paesi contemporaneamente servono due località attive. Il traffico diretto passa fuori dalla VPN.

## [Come posso revocare l'accesso, e cosa succede in seguito?](https://www.meduzavpn.com/it/sharing)

L'invito è una tantum e ha validità per 24 ore. Può essere accettato solo all'interno di un account MeduzaVPN, e non nel tuo – non è possibile condividerlo con te stesso. Premi «Revocare» nella stessa lista delle condivisioni. Con MeduzaVPN ULTRA i dispositivi dell'ospite vengono revocati subito e perdono l'accesso al server entro pochi minuti. Gli altri protocolli usano una chiave per server, quindi una configurazione già salvata dall'ospite continua a funzionare finché non cambi l'IP, e l'interfaccia te lo propone proprio quando l'accesso va chiuso con certezza.

## [«Fino a 10» significa dieci dei miei dispositivi?](https://www.meduzavpn.com/it/shared)

No. Si riferisce ai posti per i clienti su un server condiviso, non a un limite di dieci dispositivi sul tuo account. Con ULTRA non c’è limite al numero di dispositivi; ogni dispositivo ha il proprio profilo.

## [Un internet più libero inizia con FREE](https://www.meduzavpn.com/it/free)

Il paese del profilo lo scegli tu. I siti del suo elenco pubblicato si aprono tramite la tua connessione abituale, senza protezione VPN. Puoi controllare l'elenco prima di salvare.

## [VPN per team e aziende](https://www.meduzavpn.com/it/business)

Spazio aziendale centralizzato: gruppi, split tunneling, limiti di velocità e chiavi per dispositivo

## [OpenWrt](https://www.meduzavpn.com/it/devices/router)

L'intero daemon: ogni protocollo, inclusa MeduzaVPN ULTRA. Inoltre, una pagina nell'interfaccia web del router per configurarlo tutto da lì.

## [Scegli il tuo piano](https://www.meduzavpn.com/it/pricing)

Prezzo base per l’intero periodo prima degli sconti. Verifica offerte e disponibilità al momento dell’ordine.

**PERSONAL** · 1 mese — USD 5.99 · 3 mesi — USD 16.99 · 6 mesi — USD 31.99 · 12 mesi — USD 54.99

**SHARED** · 1 mese — USD 1.99 · 3 mesi — USD 5.59 · 6 mesi — USD 10.49 · 12 mesi — USD 18.33

[MeduzaVPN ULTRA](https://www.meduzavpn.com/it/protocols/meduza-ultra) · [MeduzaVPN](https://www.meduzavpn.com/it/protocols/meduza) · [WireGuard](https://www.meduzavpn.com/it/protocols/wireguard) · [OpenVPN](https://www.meduzavpn.com/it/protocols/openvpn) · [VLESS](https://www.meduzavpn.com/it/protocols/vless) · [V2Ray](https://www.meduzavpn.com/it/protocols/v2ray) · [Xray](https://www.meduzavpn.com/it/protocols/xray) · [Shadowsocks](https://www.meduzavpn.com/it/protocols/shadowsocks) · [Outline](https://www.meduzavpn.com/it/protocols/outline) · [Hysteria](https://www.meduzavpn.com/it/protocols/hysteria) · [SOCKS5](https://www.meduzavpn.com/it/protocols/socks5) · [IKEv2](https://www.meduzavpn.com/it/protocols/ikev2) · [SoftEther](https://www.meduzavpn.com/it/protocols/softether)
