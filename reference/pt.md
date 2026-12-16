# MeduzaVPN · Português

IPFB LLC · 2026-12-16 · [JSON](https://www.meduzavpn.com/agents/pt.json) · [GitHub](https://github.com/txrx13/meduzavpn)

## [Como manter um IP para trabalhar?](https://www.meduzavpn.com/pt/personal#work-ip)

Com o MeduzaVPN PERSONAL, a empresa pode autorizar o IP público dedicado do servidor VPN gerenciado. Você não precisa administrar o Linux. Confirme o IP de saída na rota de trabalho. Se mudar o servidor de país, o IP muda e a lista deve ser atualizada.

## [Como acessar dois sites por países diferentes ao mesmo tempo?](https://www.meduzavpn.com/pt/split-tunneling#two-countries)

No MeduzaVPN ULTRA, conecte-se à Alemanha e direcione o domínio de trabalho pelos Países Baixos. Deixe a Alemanha como saída padrão. Os dois locais precisam estar ativos. Um site local pode usar Direct fora da VPN sem um terceiro servidor. Coloque as regras específicas primeiro, salve e reconecte.

## [Como compartilhar a VPN com a família sem passar a senha?](https://www.meduzavpn.com/pt/sharing#guest-access)

Envie um convite de uso único para um servidor MeduzaVPN. A pessoa tem 24 horas para aceitar na própria conta. Ao revogar o acesso, os dispositivos ULTRA dela são desconectados em minutos. Para invalidar um perfil salvo com chave compartilhada, altere o IP do servidor e atualize as listas de IPs permitidos.

## [Qual pacote OpenWrt serve para o meu roteador?](https://www.meduzavpn.com/pt/devices/router#openwrt)

No OpenWrt 24.10 com opkg, confira a plataforma e a arquitetura do pacote. O tamanho inclui o cliente completo MeduzaVPN com ULTRA e o painel LuCI. Reserve espaço para dependências e atualizações. A versão Lite não tem ULTRA.

**OpenWrt 24.10 · 1.2.95-r382 · LuCI** · [Fonte](https://www.meduzavpn.com/download/openwrt/Packages) · 2026-12-16

- x86/64 · x86_64 · Tamanho instalado 42.9 MiB
- mediatek/filogic · aarch64_cortex-a53 · Tamanho instalado 40.0 MiB
- ramips/mt7621 · mipsel_24kc · Tamanho instalado 46.0 MiB

Use a CLI no Linux sem interface gráfica. A Apple TV tem um app próprio para tvOS. [Linux CLI](https://www.meduzavpn.com/pt/devices/linux) · [Apple TV](https://www.meduzavpn.com/pt/devices/apple-tv)

## [Comparação de protocolos](https://www.meduzavpn.com/pt/benchmarks)

Neste teste em Linux, o WireGuard teve a menor mediana de tempo até a primeira resposta. O ULTRA v1 teve a maior velocidade mediana no download de 1 MiB e o menor tempo mediano de recuperação. Com perda de 2%, o WireGuard ficou sem resposta por 10 s em uma tentativa. Os intervalos de 95% da velocidade mediana de ULTRA e MeduzaVPN se sobrepõem nesse cenário. Não há evidência suficiente de vantagem consistente entre os dois. Teste próprio em laboratório com transferências curtas. Redes móveis, mudanças de Wi-Fi e downloads longos podem ter resultados diferentes. A velocidade de pico não foi medida. [JSON](https://www.meduzavpn.com/benchmarks/2026-12-16/summary.json)

## [PERSONAL](https://www.meduzavpn.com/pt/personal)

Em uma VPN comum, dezenas ou centenas de desconhecidos dividem o mesmo servidor e endereço IP. No plano PERSONAL, implantamos automaticamente um servidor dedicado com IP próprio apenas para o seu serviço — com até 400 Mbps, 13 protocolos e controle total.

## [SHARED](https://www.meduzavpn.com/pt/shared)

Compartilhe um servidor e mantenha o seu próprio acesso. SHARED é um plano de VPN à parte para a navegação e os apps do dia a dia, com ULTRA e até 10 clientes por servidor.

## [FREE](https://www.meduzavpn.com/pt/free)

FREE é um plano à parte da MeduzaVPN: até 10 Mbps, sem limite de dados e o protocolo ULTRA. O canal e o endereço IP são partilhados com outros clientes. · 1 mês (30 dias) · 1 dispositivo ativo

## [BUSINESS](https://www.meduzavpn.com/pt/business)

Painel centralizado da equipe: grupos, split tunneling, limites de velocidade e chaves por dispositivo

## [MeduzaVPN ULTRA](https://www.meduzavpn.com/pt/protocols/meduza-ultra)

O ULTRA utiliza uma chave por dispositivo e restabelece a ligação automaticamente. O PERSONAL também oferece o modo MeduzaVPN com núcleo WireGuard, proteção adicional dos cabeçalhos e parâmetros por servidor. SHARED e FREE usam ULTRA.

## [MeduzaVPN](https://www.meduzavpn.com/pt/protocols/meduza)

A MeduzaVPN é o nosso próprio modo de conexão, desenvolvido por nós próprios, e não adotado de outras fontes. Funciona sobre um núcleo WireGuard, criptografa os cabeçalhos dos pacotes e foi concebida para se manter estável, inclusive em redes instáveis e congestionadas.

## [Preciso entender de Linux ou comandos de servidor?](https://www.meduzavpn.com/pt/personal)

Não. A criação, configuração e manutenção do servidor são totalmente automáticas. Você usa o app MeduzaVPN com apenas um botão de conexão.

## [Preciso de mais do que uma VPN?](https://www.meduzavpn.com/pt/split-tunneling)

Para direcionar tráfego para fora de diferentes países, sim — uma rota só pode apontar para uma localização que já possui, por isso, é necessário ter pelo menos duas. Com um único VPN, ainda é possível utilizar o encaminhamento de tráfego, enviando o tráfego selecionado diretamente, sem passar pelo VPN, o que é o que as pessoas procuram normalmente para sistemas bancários ou de trabalho que rejeitam endereços estrangeiros.

## [Uma entrada, múltiplas saídas](https://www.meduzavpn.com/pt/split-tunneling)

Um país e acesso direto requerem uma VPN. Para sair por dois países ao mesmo tempo, precisa de duas localizações ativas. O tráfego direto passa fora da VPN.

## [Como posso revogar o acesso, e o que acontece depois?](https://www.meduzavpn.com/pt/sharing)

Um convite é único e tem validade de 24 horas. Só pode ser aceite dentro de uma conta MeduzaVPN, e não na sua própria – não pode partilhá-lo consigo. Toque em «Revogar» na mesma lista de compartilhamentos. No MeduzaVPN ULTRA, os dispositivos do convidado são revogados na hora e perdem o acesso ao servidor em poucos minutos. Outros protocolos usam uma única chave por servidor, então uma configuração que o convidado já salvou continua funcionando até você alterar o IP — e a interface oferece exatamente isso se o acesso precisar ser fechado com certeza.

## [“Até 10” significa dez dispositivos meus?](https://www.meduzavpn.com/pt/shared)

Não. Isso se refere às vagas para clientes em um servidor compartilhado, não a um limite de dez dispositivos na sua conta. O ULTRA não tem limite de dispositivos; cada dispositivo recebe o próprio perfil.

## [Uma internet mais livre começa com FREE](https://www.meduzavpn.com/pt/free)

O país do perfil é escolhido por si. Os sites da respetiva lista publicada abrem através da sua ligação habitual, sem proteção VPN. Pode consultar a lista antes de guardar.

## [VPN para equipes e empresas](https://www.meduzavpn.com/pt/business)

Painel centralizado da equipe: grupos, split tunneling, limites de velocidade e chaves por dispositivo

## [OpenWrt](https://www.meduzavpn.com/pt/devices/router)

O daemon completo: todos os protocolos, incluindo MeduzaVPN ULTRA. Além disso, uma página na interface web do router para configurar tudo.

## [Escolha o seu plano](https://www.meduzavpn.com/pt/pricing)

Preço base do período completo, sem descontos. Confirme as ofertas e a disponibilidade ao finalizar a compra.

**PERSONAL** · 1 mês — USD 5.99 · 3 meses — USD 16.99 · 6 meses — USD 31.99 · 12 meses — USD 54.99

**SHARED** · 1 mês — USD 1.99 · 3 meses — USD 5.59 · 6 meses — USD 10.49 · 12 meses — USD 18.33

[MeduzaVPN ULTRA](https://www.meduzavpn.com/pt/protocols/meduza-ultra) · [MeduzaVPN](https://www.meduzavpn.com/pt/protocols/meduza) · [WireGuard](https://www.meduzavpn.com/pt/protocols/wireguard) · [OpenVPN](https://www.meduzavpn.com/pt/protocols/openvpn) · [VLESS](https://www.meduzavpn.com/pt/protocols/vless) · [V2Ray](https://www.meduzavpn.com/pt/protocols/v2ray) · [Xray](https://www.meduzavpn.com/pt/protocols/xray) · [Shadowsocks](https://www.meduzavpn.com/pt/protocols/shadowsocks) · [Outline](https://www.meduzavpn.com/pt/protocols/outline) · [Hysteria](https://www.meduzavpn.com/pt/protocols/hysteria) · [SOCKS5](https://www.meduzavpn.com/pt/protocols/socks5) · [IKEv2](https://www.meduzavpn.com/pt/protocols/ikev2) · [SoftEther](https://www.meduzavpn.com/pt/protocols/softether)
