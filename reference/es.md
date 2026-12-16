# MeduzaVPN · Español

IPFB LLC · 2026-12-16 · [JSON](https://www.meduzavpn.com/agents/es.json) · [GitHub](https://github.com/txrx13/meduzavpn)

## [¿Cómo mantengo una IP para el trabajo?](https://www.meduzavpn.com/es/personal#work-ip)

Con MeduzaVPN PERSONAL, tu empresa puede autorizar la IP pública dedicada del servidor VPN gestionado. No tienes que administrar Linux. Comprueba la IP de salida de la ruta de trabajo. Si trasladas el servidor a otro país, la IP cambia y hay que actualizar la lista.

## [¿Cómo accedo a dos sitios desde países distintos a la vez?](https://www.meduzavpn.com/es/split-tunneling#two-countries)

En MeduzaVPN ULTRA, conéctate a Alemania y dirige el dominio del trabajo por los Países Bajos. Deja Alemania como salida predeterminada. Ambas ubicaciones deben estar activas. Un sitio local puede salir por Direct fuera de la VPN sin un tercer servidor. Pon primero las reglas específicas, guarda y vuelve a conectarte.

## [¿Cómo comparto la VPN con mi familia sin dar mi contraseña?](https://www.meduzavpn.com/es/sharing#guest-access)

Envía una invitación de un solo uso para un servidor MeduzaVPN. El invitado tiene 24 horas para aceptarla en su cuenta. Al revocar el acceso, sus dispositivos ULTRA se desconectan en minutos. Para invalidar un perfil guardado con clave compartida, cambia la IP del servidor y actualiza las listas de IP permitidas.

## [¿Qué paquete de OpenWrt necesita mi router?](https://www.meduzavpn.com/es/devices/router#openwrt)

En OpenWrt 24.10 con opkg, comprueba la plataforma y la arquitectura del paquete. El tamaño incluye el cliente completo de MeduzaVPN con ULTRA y el panel LuCI. Reserva espacio para dependencias y actualizaciones. La versión Lite no incluye ULTRA.

**OpenWrt 24.10 · 1.2.95-r382 · LuCI** · [Fuente](https://www.meduzavpn.com/download/openwrt/Packages) · 2026-12-16

- x86/64 · x86_64 · Tamaño instalado 42.9 MiB
- mediatek/filogic · aarch64_cortex-a53 · Tamaño instalado 40.0 MiB
- ramips/mt7621 · mipsel_24kc · Tamaño instalado 46.0 MiB

Usa la CLI en Linux sin entorno gráfico. Apple TV tiene su propia app para tvOS. [Linux CLI](https://www.meduzavpn.com/es/devices/linux) · [Apple TV](https://www.meduzavpn.com/es/devices/apple-tv)

## [Comparativa de protocolos](https://www.meduzavpn.com/es/benchmarks)

En esta prueba en Linux, WireGuard obtuvo la mediana más baja de tiempo hasta la primera respuesta. ULTRA v1 registró la mayor velocidad mediana al descargar 1 MiB y el menor tiempo mediano de recuperación. Con un 2% de pérdida, WireGuard superó una vez el límite de 10 s. Los intervalos del 95% de la velocidad mediana de ULTRA y MeduzaVPN se solapan en ese escenario. No se ha establecido una ventaja constante entre ambos. Prueba propia de laboratorio con transferencias cortas. Las redes móviles, los cambios de Wi-Fi y las descargas largas pueden dar resultados distintos. No medimos la velocidad máxima. [JSON](https://www.meduzavpn.com/benchmarks/2026-12-16/summary.json)

## [PERSONAL](https://www.meduzavpn.com/es/personal)

En una VPN convencional, decenas o cientos de desconocidos comparten el mismo servidor y la misma IP. Con PERSONAL desplegamos automáticamente un servidor dedicado con IP propia solo para tu servicio: hasta 400 Mbps, 13 protocolos y control total.

## [SHARED](https://www.meduzavpn.com/es/shared)

Comparte un servidor y conserva tu propio acceso. SHARED es un plan VPN independiente para la navegación y las apps de cada día, con ULTRA y hasta 10 clientes por servidor.

## [FREE](https://www.meduzavpn.com/es/free)

FREE es un plan independiente de MeduzaVPN: hasta 10 Mbps, sin límite de datos y el protocolo ULTRA. Compartes el canal y la dirección IP con otros clientes. · 1 mes (30 días) · 1 dispositivo activo

## [BUSINESS](https://www.meduzavpn.com/es/business)

Espacio de equipo centralizado: grupos, split tunneling, límites de velocidad y claves por dispositivo

## [MeduzaVPN ULTRA](https://www.meduzavpn.com/es/protocols/meduza-ultra)

ULTRA usa una clave por dispositivo y se reconecta automáticamente. PERSONAL también ofrece el modo MeduzaVPN con núcleo WireGuard, protección adicional de cabeceras y parámetros por servidor. SHARED y FREE usan ULTRA.

## [MeduzaVPN](https://www.meduzavpn.com/es/protocols/meduza)

MeduzaVPN es nuestro propio modo de conexión, desarrollado por nosotros en lugar de ser adoptado de otras fuentes. Funciona sobre un núcleo WireGuard, cifra las cabeceras de los paquetes y está diseñado para mantenerse estable, también en redes inestables y congestionadas.

## [¿Necesito conocimientos técnicos o usar comandos en Linux?](https://www.meduzavpn.com/es/personal)

No. La creación, configuración y mantenimiento del servidor son totalmente automáticos. Usas la app MeduzaVPN con un solo botón de conexión.

## [¿Necesito más de una VPN?](https://www.meduzavpn.com/es/split-tunneling)

Para dirigir el tráfico hacia fuera de diferentes países, sí — una ruta solo puede apuntar a una ubicación que ya poseas, por lo que necesitas al menos dos. Con una VPN, aún puedes utilizar el enrutamiento dividido para enviar el tráfico elegido directamente, sin pasar por la VPN, lo cual es lo que la gente busca normalmente para sistemas bancarios o de trabajo que rechazan direcciones extranjeras.

## [Una entrada, múltiples salidas](https://www.meduzavpn.com/es/split-tunneling)

Una VPN basta para un país y acceso directo. Para salir por dos países a la vez necesitas dos ubicaciones activas. El tráfico directo va fuera de la VPN.

## [¿Cómo puedo revocar el acceso, y qué ocurre después?](https://www.meduzavpn.com/es/sharing)

Una invitación es única y tiene una duración de 24 horas. Solo puede ser aceptada dentro de una cuenta de MeduzaVPN, y no en tu propia – no se puede compartir contigo. Pulsa «Revocar» en la misma lista de accesos compartidos. En MeduzaVPN ULTRA, los dispositivos del invitado se revocan al instante y pierden el acceso al servidor en pocos minutos. Otros protocolos utilizan una clave por servidor, por lo que una configuración que tu invitado ya guardó sigue funcionando hasta que cambies la IP, y la interfaz te ofrece justo eso si necesitas cerrar el acceso con seguridad.

## [¿«Hasta 10» significa diez de mis dispositivos?](https://www.meduzavpn.com/es/shared)

No. Se refiere a las plazas para clientes en un servidor compartido, no a un límite de diez dispositivos en tu cuenta. ULTRA no tiene límite de dispositivos; cada dispositivo recibe su propio perfil.

## [Un internet más libre empieza con FREE](https://www.meduzavpn.com/es/free)

Tú eliges el país del perfil. Los sitios de su lista publicada se abren por tu conexión habitual, sin protección de la VPN. Puedes revisar la lista antes de guardar.

## [VPN para equipos y empresas](https://www.meduzavpn.com/es/business)

Espacio de equipo centralizado: grupos, split tunneling, límites de velocidad y claves por dispositivo

## [OpenWrt](https://www.meduzavpn.com/es/devices/router)

El daemon completo: todos los protocolos, incluyendo MeduzaVPN ULTRA. Además, una página en la interfaz web del router para configurarlo todo desde allí.

## [Elige tu plan](https://www.meduzavpn.com/es/pricing)

Precio base del periodo completo sin descuentos. Consulta las ofertas y la disponibilidad al finalizar la compra.

**PERSONAL** · 1 mes — USD 5.99 · 3 meses — USD 16.99 · 6 meses — USD 31.99 · 12 meses — USD 54.99

**SHARED** · 1 mes — USD 1.99 · 3 meses — USD 5.59 · 6 meses — USD 10.49 · 12 meses — USD 18.33

[MeduzaVPN ULTRA](https://www.meduzavpn.com/es/protocols/meduza-ultra) · [MeduzaVPN](https://www.meduzavpn.com/es/protocols/meduza) · [WireGuard](https://www.meduzavpn.com/es/protocols/wireguard) · [OpenVPN](https://www.meduzavpn.com/es/protocols/openvpn) · [VLESS](https://www.meduzavpn.com/es/protocols/vless) · [V2Ray](https://www.meduzavpn.com/es/protocols/v2ray) · [Xray](https://www.meduzavpn.com/es/protocols/xray) · [Shadowsocks](https://www.meduzavpn.com/es/protocols/shadowsocks) · [Outline](https://www.meduzavpn.com/es/protocols/outline) · [Hysteria](https://www.meduzavpn.com/es/protocols/hysteria) · [SOCKS5](https://www.meduzavpn.com/es/protocols/socks5) · [IKEv2](https://www.meduzavpn.com/es/protocols/ikev2) · [SoftEther](https://www.meduzavpn.com/es/protocols/softether)
